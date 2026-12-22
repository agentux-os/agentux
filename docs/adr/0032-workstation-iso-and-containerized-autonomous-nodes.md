# 0032. Workstation ISO and containerized autonomous nodes

- **Status:** Proposed
- **Date:** 2026-12-22
- **Extends:** [0014](0014-installation-profiles-and-platform-services.md) (installation profiles and optional platform services)
- **Within:** [0020](0020-command-workflows-without-temporal.md), [0022](0022-core-command-responsibility-boundary.md), [0023](0023-agent-session-sandbox.md), [0024](0024-agent-sandbox-security-boundaries.md), [0027](0027-command-single-host-production.md), and [0031](0031-node-identity-with-mtls.md)

## Context

The AgentUX OS ISO (`agentux-os`) ships a signed, bootable Fedora Atomic desktop image with `agentuxd`, `aux`, the cockpit, and vendor coding-agent CLIs. In practice, that ISO serves two distinct product uses:

1. **Standalone Workstation:** an individual developer uses AgentUX locally with no Command server involved.
2. **Organization-enrolled Workstation:** the same workstation enrolls with an AgentUX Command server so leadership and operators can observe runs, assign missions, enforce organization catalogs, and review approvals through Command and Office while keeping a human at the machine.

When an organization installs **AgentUX Command** ([0014](0014-installation-profiles-and-platform-services.md), [0027](0027-command-single-host-production.md)), it does not always want to provision a full bootable OS or virtual machine for every execution worker. Operators need an explicit fleet choice when running Command:

- **Workstations:** plug in human-operated machines (AgentUX OS or other Linux hosts running `agentuxd` and `aux node gateway`).
- **Autonomous container nodes:** spin up lightweight headless OCI containers (`agentux-node`) that scale agent and processing workloads horizontally alongside Command without desktop overhead or full VM lifecycle management. *(Note: `agentux-node` is an OCI worker container, distinct from ADR [0014](0014-installation-profiles-and-platform-services.md)'s `node` OS installation profile used for headless VMs and bare-metal machines via `aux provision`.)*
- **Hybrid:** run both human workstations and autonomous container nodes inside the same organization.

Inspecting the current repositories surfaces concrete technical and security constraints that this decision must address:

1. **HTTPS requirement outside loopback:** `agentux-gateway` (`NodeConfig::validate` in `agentux-core/crates/agentux-gateway/src/lib.rs`) accepts plain `http://` only for `localhost`, `127.0.0.1`, and `[::1]`. Containerized nodes connecting to `http://agentux-command:8080` across a container network are refused unless HTTPS and CA trust are configured (which preserves `X25519MLKEM768` and mTLS client certificates from [0031](0031-node-identity-with-mtls.md)).
2. **Command network isolation and `profile-command` TLS conflict:** `agentux-command.container` joins only `agentux-command.network` (`10.89.42.0/24`, `IP=10.89.42.10`). Nodes on a separate network (`10.89.43.0/24`) need an explicit connectivity path to Command's TLS port without reaching PostgreSQL/NATS. Furthermore, `agentux-os`'s `profile-command` currently checks plain `http://127.0.0.1:8080/readyz` (already noted in [0031](0031-node-identity-with-mtls.md)), requiring `AGENTUX_COMMAND_READY_URL` override when TLS is enabled directly on Command.
3. **Agent sandbox inside containers:** `AgentIsolation::decide` (`agentux-core/crates/agentux-config/src/isolation.rs`) selects `Bubblewrap` for Command-originated runs when the project does not specify `isolation.agents.mode`, and `agentuxd/src/sandbox.rs` launches `pasta --no-map-gw` when `AgentNetwork` defaults to `Outbound`. `NodeIsolation` supports only `optional` or `required`. In a persistent multi-run container where `agentuxd`, `aux node gateway`, and harnesses share a UID, `isolation.agents.mode: none` exposes `node.json` (mTLS private key and credentials), `agentuxd.sock`, `agentuxd.db`, `organization-catalog.json`, concurrent worktrees, and inherited environment secrets.
4. **No concurrency cap in placement:** `place()` (`agentux-command/src/nodes.rs`) selects the eligible node with the lowest `capacity.activeRuns` without checking any maximum concurrency limit. Under load, additional runs are dispatched onto busy lightweight containers instead of staying `waiting` to signal scale-out.
5. **Human-in-the-loop default node policy:** AUXP's default node policy (`agentux-protocol/crates/auxp/src/policy.rs`) holds `run.start`, `preferences.set`, and `catalog.apply` for local confirmation (`aux node confirm`). Headless autonomous containers have no interactive operator at the node to confirm them, and `catalog.apply: allow` enables arbitrary MCP command execution with access to env-var secret references (`agentuxd/src/tools.rs`).
6. **Command profile coupling to `deploy/quadlet/`:** `agentux-os`'s `profile-command` scans every `deploy/quadlet/*.container` file for `Secret=` entries and installs all units in `deploy/quadlet/`. Adding autonomous node units directly into `deploy/quadlet/` would break backward compatibility for workstation-only Command installations.
7. **Live Phase 1 gaps in current code:**
   - `CLAUDE_CODE_OAUTH_TOKEN` is checked by `HarnessSpec::signed_in()` (`agentux-harness/src/spec.rs`) but missing from `agentuxd/src/secrets.rs` (`VARIABLES`) and `agentuxd/src/sandbox.rs` (`UNSET`), so it leaks into sandboxed `codex` and `opencode` sessions.
   - `aux node gateway` (`aux-cli/src/main.rs`) listens only for `SIGINT`, not `SIGTERM`; `agentux-gateway/src/lib.rs` sets `Draining` locally and flushes without enqueuing a `draining` heartbeat or waiting for `NodeStatusChanged`; and `agentux-command/src/nodes.rs` (`apply_to_node`) ignores `"node.status_changed"`.
   - `POST /v1/enrollment-tokens` defaults to `tokenVersion: 1` (`auxe1_`), which omits the trust anchor needed to verify command signatures ([0031](0031-node-identity-with-mtls.md)).
   - Single-use enrollment tokens (`agentux-command/src/enroll.rs`) and per-instance persistent SQLite/identity volumes prevent scaling one Compose service with `--scale agentux-node=N`.

## Decision

### 1. Product topology and fleet modes

AgentUX clarifies the operational relationship between the ISO and Command without multiplying OS images ([0014](0014-installation-profiles-and-platform-services.md)):

- The **`agentux-os` ISO** is a **Workstation** image by default: usable standalone by an individual, or enrolled in an organization so Command and Office can observe and govern human-operated work.
- **AgentUX Command** remains the control plane ([0022](0022-core-command-responsibility-boundary.md)) and supports three opt-in fleet modes using the same AUXP v1 contract:
  - `workstations` — human-operated machines enroll via `aux node enroll` (default; existing `deploy/quadlet/` bundle unchanged).
  - `autonomous-containers` — headless `agentux-node` OCI containers enroll automatically with single-use `auxe2_` tokens and execute missions autonomously.
  - `hybrid` — both human workstations and autonomous container nodes operate in the same organization. *(In Phase 2, placement selectors alongside `nodeKind` prevent `hybrid` fleets from accidentally routing human-confirmed workstation work to autonomous pools or stalling autonomous work on interactive workstations.)*

No new OS image variant is created for autonomous container nodes.

### 2. Lightweight `agentux-node` OCI image (owned by `agentux-core`)

`agentux-core` owns the headless worker container image (`Containerfile.node`), built from `registry.fedoraproject.org/fedora:44` (matching `packaging/agentux.spec` and `agentux-core`'s release workflow; release builds and deployed references pin base and worker images by `@sha256:` digest, with signing and SBOM generation):

- **Minimal runtime footprint:** ships `agentuxd`, `aux`, `git`, `gh`, `ripgrep`, `jq`, `ca-certificates`, `bubblewrap`, `passt`, `findutils`, and `procps-ng`. `shadow-utils` is used only to create the runtime user and removed afterwards. No desktop environment, no systemd, and no bootc.
- **Distinct non-root UID:** runs as user `agentux` (`uid 10002`, `gid 10002`) — intentionally distinct from `agentux-command`'s `uid 10001`. On single-host deployments, autonomous node containers run under a separate host OS account / subuid range from `agentux-command` so they never share host UID ownership with Command's node CA key or signing key.
- **Selectable pre-warmed harnesses (read-only path):** build argument `HARNESSES` (`none`, comma-separated subset of `claude-code,codex,opencode`, or `all`):
  - Installs `nodejs` and `npm` when `claude-code` or `codex` is selected.
  - Installs pinned vendor CLIs and pre-warms the exact pinned ACP adapters referenced in `crates/agentux-harness/src/spec.rs` (`@agentclientprotocol/claude-agent-acp@0.85.1`, `@agentclientprotocol/codex-acp@2.1.1`) into a **read-only system directory** (`/opt/agentux/acp`, owned by `root:root`, `0755`), outside `/var/lib/agentux-node`. This prevents the persistent volume from shadowing pre-warmed packages and prevents a compromised run from poisoning a shared writable npm cache across runs. *(Follow-up: `agentux-harness/src/spec.rs` currently invokes `npx -y <pkg>@<ver>`, which ignores `/opt/agentux/acp` unless resolved directly from `/opt/agentux/acp/node_modules/.bin` or a read-only cache override; switch `spec.rs` to prefer pre-installed binaries when present so sessions never fall back to network downloads.)*
  - `antigravity` (`agy-acp-server`) is excluded from autonomous container builds because it is not supported under `agents.isolation: required` ([0024](0024-agent-sandbox-security-boundaries.md)).
- **Headless supervisor entrypoint (`deploy/node/entrypoint.sh`):**
  - Runs with `set -euo pipefail` and `umask 077`.
  - Exports explicit paths under `$AGENTUX_NODE_STATE_DIR` (default `/var/lib/agentux-node`): `HOME`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`, `XDG_RUNTIME_DIR` (`0700`), `~/src`, and `CREDENTIALS_DIRECTORY=/run/agentux-credentials` (stripped from sandboxes by `sandbox.rs` and masked by `--tmpfs /run`).
  - Refuses the `AGENTUX_NODE_TOKEN` environment variable for enrollment. On first boot (no `node.json`), requires `AGENTUX_COMMAND_URL` and a readable `AGENTUX_NODE_TOKEN_FILE` (default `/run/secrets/agentux-node-enrollment-token`), rejects `auxe1_` tokens by default (requiring `auxe2_` so enrollment always pins and confirms `.trust`), pipes the token directly to `aux node enroll`'s **stdin** (never argv, never exported to env, never logged), supports `--node-id`, `--organization`, and `--trust-anchor`, and verifies `node.json` is mode `0600`.
  - Hard-gates `AGENTUX_NODE_AUTO_APPROVE_PERMISSIONS=1` (an entrypoint variable mapped to `aux daemon --auto-approve-permissions`; not an `agentuxd` env var): off by default, and fails closed unless ALL three hold:
    1. `AGENTUX_NODE_AUTO_APPROVE_ACK=I_UNDERSTAND` is set;
    2. `/etc/agentux/node-policy.yaml` enforces `agents.isolation: required`;
    3. `$XDG_CONFIG_HOME/agentux/node.json` has `.trust.confirmed == true`.
  - Starts `aux daemon` (with optional `--fake-agents` when `AGENTUX_NODE_FAKE_AGENTS=1`), waits for `$XDG_RUNTIME_DIR/agentux/agentuxd.sock`, and starts `aux node gateway`, recording PIDs under `$XDG_RUNTIME_DIR/agentux/`.
  - Handles `SIGTERM` / `SIGINT` with ordered shutdown: stops `aux node gateway` first (so it emits a `draining` heartbeat/status and flushes its outbox within `AGENTUX_NODE_DRAIN_TIMEOUT`, default `90`s, matching Quadlet `TimeoutStopSec=120s`), then stops `aux daemon`. *(Note: graceful drain-until-idle waiting for `activeRuns == 0` is deferred to Phase 3; Phase 1 shutdown interrupts active runs, which resume only if the persistent volume restarts.)*
  - Fails fast if either child exits unexpectedly so the orchestrator restarts the container cleanly.
- **Health check (`deploy/node/healthcheck.sh`):** verifies `node.json` exists with mode `0600`, `$XDG_RUNTIME_DIR/agentux` has mode `0700`, both PIDs are alive, and `aux ps --json` succeeds without printing any configuration or secret contents. *(Known limitation: `aux ps --json` verifies local `agentuxd` only, not live Command WebSocket connectivity or certificate validity; a gateway liveness probe is tracked for Phase 2's `aux node serve`.)*

### 3. Opt-in Command deployment bundles (owned by `agentux-command`)

`agentux-command` keeps `deploy/quadlet/` unchanged so `agentux-os`'s `profile-command` and workstation-only deployments remain backward compatible. Autonomous container node artifacts live separately under `deploy/nodes/`:

- **Dedicated network (`deploy/nodes/quadlet/agentux-nodes.network`):** `agentux-nodes` (`10.89.43.0/24`), separate from `agentux-command.network` (`10.89.42.0/24`). For multi-organization deployments, operators create one network per organization (`agentux-nodes-<org>.network`).
- **Node-to-Command connectivity (explicit path):** autonomous nodes reach Command's TLS endpoint via one of two documented paths — never by joining `agentux-command.network`:
  1. **Single-host dual-home drop-in (`deploy/nodes/quadlet/agentux-command-nodes.conf.example`):** attaches `agentux-command` (and not PostgreSQL or NATS) to `agentux-nodes.network` via `agentux-command.container.d/20-nodes-network.conf`. The host egress rules (`egress.sh` currently filters only `ip saddr 10.89.42.10`) must also block Command-initiated outbound connections on the `agentux-nodes` interface/subnet, allowing only `ct state established,related` replies there. The Command TLS certificate must include the reachable hostname in its SAN.
  2. **External SNI pass-through (`AGENTUX_COMMAND_NODE_URL`):** required whenever a reverse proxy sits in front of Command, so `/v1/enroll`, `/v1/protocol/messages`, and `/v1/protocol/connect` reach Command's own TLS unchanged for mTLS ([0031](0031-node-identity-with-mtls.md)).
  *(On AgentUX OS hosts running `profile-command` with TLS enabled directly on Command, set `AGENTUX_COMMAND_READY_URL=https://127.0.0.1:8080/readyz` — which requires `127.0.0.1` in the server cert SAN and the CA in the host trust store since `profile-command` invokes `curl` without `--insecure` — until `profile-command` handles HTTPS natively per [0031](0031-node-identity-with-mtls.md).)*
- **Hardened Quadlet template (`deploy/nodes/quadlet/agentux-node@.container`):**
  - Runs as `User=10002:10002`, `DropCapability=all`, `NoNewPrivileges=true` (verify compatibility with unprivileged `bwrap`+`pasta` in CI), `ReadOnly=true` with `Tmpfs=/tmp:rw,nosuid,nodev`, `Tmpfs=/var/tmp:rw,nosuid,nodev`, `Tmpfs=/run:rw,nosuid,nodev`, `PidsLimit=512`, `MemoryMax=4G`, `CPUQuota=200%`, `TimeoutStopSec=120s`, and bounded logs. Include `AddDevice=/dev/net/tun` only if not exposed by default to rootless `pasta`.
  - Explicitly forbids `--privileged`, `--security-opt seccomp=unconfined`, `--security-opt label=disable`, arbitrary host bind mounts, and host container sockets.
  - Mounts `node-policy.yaml` read-only at the hardcoded path `/etc/agentux/node-policy.yaml` using nested `commands:` and `agents:` sections:
    ```yaml
    commands:
      run.start: allow
      catalog.apply: confirm
      preferences.set: confirm
    agents:
      isolation: required
    ```
  - Persists all node state in the per-instance volume mounted at `/var/lib/agentux-node`: `node.json` (credentials/mTLS key), `gateway.json` (sequence/outbox), `gateway-answers/` (24h `commandId` idempotency), `gateway-pending.json`, `organization-catalog.json`, `agentuxd.db`, `artifacts/`, and `src/`.
- **Portable Compose bundle (`deploy/nodes/compose.yaml`):** exposes all three fleet modes without `--scale` on shared tokens or volumes. Command runs by default for `workstations`, while `agentux-node-1` (and commented/optional `agentux-node-2` template) sit under `profiles: ["autonomous-nodes"]`, each with its own volume and its own single-use enrollment token secret. Requires enabling `AGENTUX_COMMAND_TLS_CERT_FILE` / `AGENTUX_COMMAND_TLS_KEY_FILE` on Command.
- **Provisioning helper (`deploy/nodes/provision-node.sh`):**
  - Reads the `node.enroll` least-privilege service token exclusively from a `0400` file (`--service-token-file` or `AGENTUX_COMMAND_SERVICE_TOKEN_FILE`, refusing group/world-readable files and refusing argv tokens), disables shell tracing (`set +x`), and passes Bearer headers to `curl` via `--config -` on stdin.
  - Issues **one** token per named node (`"tokenVersion": 2`, `"requireApproval": false`, `"count": 1`, `"nodeName": "<name>"`, `"ttlMinutes": 5..15`, default `10`).
  - Verifies the returned `auxe2_` token's embedded trust anchor in-process against the public anchor from Command's host (`keys.sh anchor` or `--trust-anchor`) — avoiding passing secret tokens on argv to `keys.sh check <token>` on multi-user hosts.
  - Creates Podman secret `agentux-node-<name>-enrollment-token` via stdin, writes a `0600` per-instance drop-in (`uid=10002,mode=0400`), and reminds the operator to delete the single-use enrollment secret after first boot succeeds and to revoke any previous active node of the same name before re-provisioning. Never prints any token or secret.

### 4. Security, isolation, and network boundaries

All boundaries from [0022](0022-core-command-responsibility-boundary.md), [0023](0023-agent-session-sandbox.md), [0024](0024-agent-sandbox-security-boundaries.md), and [0031](0031-node-identity-with-mtls.md) remain binding:

- **Phase 1 production gate (ADR 0024):** Separating `10.89.43.0/24` from `10.89.42.0/24` does **not** block cloud metadata (`169.254.0.0/16`, `fe80::/10`, `fd00:ec2::254`), RFC1918/ULA LAN services, host-published ports (`8080:8080` on `agentux-command.container`), sibling `agentux-node` containers, or unrestricted internet exfiltration. Per [0024](0024-agent-sandbox-security-boundaries.md), **Phase 1 autonomous container nodes are restricted to trusted repositories / non-production evaluation** until host-enforced egress allowlist filtering (ADR 0024 Phase 3 proxy or host `nftables` paralleling `deploy/scripts/egress.sh`) allows only Command's HTTPS port, configured LLM provider APIs, git forge, and package registries, and explicitly drops `10.89.42.0/24`, RFC1918/ULA, link-local/metadata ranges, host gateway access beyond approved DNS/proxy, and inter-node traffic.
- **Isolation options comparison:**

| Model | Boundary | Multi-run safe? | Status |
|---|---|---|---|
| **Nested `bwrap` + `pasta --no-map-gw` in rootless container** | Per-session empty `$HOME`, isolated `agentuxd.sock`, separate netns | Yes (with Phase 1 egress gate for prod) | **Required default for Phase 1** |
| **`isolation.agents.mode: none` in persistent container** | Shared `uid 10002` exposes `node.json`, `agentuxd.sock`, `agentuxd.db`, all worktrees & env secrets | **No** | **Prohibited** (violates 0024 & 0031) |
| **Phase 2 `agentIsolation.mode: "container"`** | Strictly single-run ephemeral container (`maxActiveRuns: 1`), destroyed after exit; `agentuxd`/keys separated from agent or revoked on exit; egress allowlist | N/A (1 run per container) | **Planned (Phase 2)** |
| **VM / microVM (`aux provision`)** | Full separate kernel + `bwrap` + `pasta` | Yes | **Available today** for untrusted / multi-tenant hosts |

- **Nested `bwrap` + `pasta` runtime notes:** requires a minimal seccomp allowlist permitting user namespaces and `/dev/net/tun` without using `seccomp=unconfined` or `--privileged`. Operators must verify DNS resolution under `pasta --no-map-gw` and **must never remove `--no-map-gw`** (which protects host loopback/gateway isolation per [0024](0024-agent-sandbox-security-boundaries.md)). CI must run ADR 0024's sandbox acceptance tests (loopback blocking, control-socket isolation, host-file isolation) inside the built `agentux-node` image before promoting it for production use.
- **mTLS, `auxe2_`, CA trust, and clock sync ([0031](0031-node-identity-with-mtls.md)):**
  - Autonomous container fleets enroll with `tokenVersion: 2` (`auxe2_`) and verified trust anchors. Once certificates are issued, organizations are expected to set `node_authentication: certificate` so bearer credentials and static tokens are refused.
  - Because `agentux-node` runs non-root (`uid 10002`), `update-ca-trust` cannot run at container start and `/etc/pki/ca-trust/source/anchors/` mounts are ignored by `rustls-native-certs`. Mount a **combined CA bundle** (system roots + org CA) via `SSL_CERT_FILE` (or hashed `SSL_CERT_DIR`) so both internal Command TLS and public LLM/git TLS validate. Note that `sandbox.rs` does not unset `SSL_CERT_FILE`, so the bundle should contain only public roots plus the minimal internal CA needed.
  - Persistent volumes holding `node.json` contain file-based Ed25519 keys (no TPM 2.0) and must be encrypted/access-controlled at rest and never reassigned across organizations without wiping. Containers stopped past the 30-day certificate lifetime lose renewal capability and must be revoked and re-enrolled.
  - Hosts running Command and node containers must run NTP/chrony (`-60 s` to `+360 s` tolerance per [0031](0031-node-identity-with-mtls.md) and `agentux-command/src/nodes.rs`).
- **One container, one organization & secret hygiene:**
  - Untrusted multi-tenant workloads on a single shared host kernel are **out of scope** (use separate hosts or VM/microVM isolation).
  - Provider API keys (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `CLAUDE_CODE_OAUTH_TOKEN`) and MCP secrets are mounted as files inside `CREDENTIALS_DIRECTORY` (`/run/agentux-credentials`, `mode=0400`, `uid=10002`) — **never** as `type=env`, which leaks globally to subprocesses and sandboxes.
  - `catalog.apply` defaults to `confirm`. Enabling `catalog.apply: allow` grants `organization.publish` code-execution and MCP secret-reference power on the node; opt in only when `auxe2_` signature verification is confirmed and repository/secret scoping is tight.
  - Prefer Office-mediated remote approval (`request.resolve`, which defaults to `allow`) over `AGENTUX_NODE_AUTO_APPROVE_PERMISSIONS=1`.
- **Git / GitHub credentials and repository trust:**
  - `run.start: allow` trusts Command's repository URLs. `agentux-gateway` (`commands.rs`) currently sets `StrictHostKeyChecking=accept-new` for SSH clones (TOFU MITM risk) and uses basename directories (`~/src/<name>`). Prefer HTTPS clones with verified CAs or pre-seeded SSH `known_hosts` (`StrictHostKeyChecking=yes`), and restrict egress to approved git hosts. Per-org `GH_TOKEN` / deploy keys must remain outside sandboxed agent environments (`sandbox.rs` already strips `GH_TOKEN`, `GITHUB_TOKEN`, and `SSH_AUTH_SOCK`).
- **Disk quotas & compatibility:** apply volume/storage quotas and bounded log rotation so builds/clones cannot exhaust disk shared with PostgreSQL. Projects requiring `isolation.mode: podman` for check steps (ADR [0009](0009-container-isolation-for-checks.md)) are incompatible with socketless `agentux-node` containers and should run on VM/workstation nodes.

### 5. Phased delivery

- **Phase 1 (ADR 0032 prerequisites + image + opt-in deployments; evaluation / trusted-repo scope):**
  - **Targeted Rust prerequisites:**
    1. `agentux-core`: isolate `CLAUDE_CODE_OAUTH_TOKEN` to `claude-code` in `crates/agentuxd/src/secrets.rs` and strip it from other harnesses in `crates/agentuxd/src/sandbox.rs`.
    2. `agentux-core`: handle `SIGTERM` + `SIGINT` in `aux node gateway` (`crates/aux-cli/src/main.rs`) and emit/flush a `draining` heartbeat on shutdown (`crates/agentux-gateway/src/lib.rs`).
    3. `agentux-command`: handle `"node.status_changed"` in `Registry::apply_to_node` (`src/nodes.rs`), preserving last heartbeat capacity when `capacity` is empty `{}`.
  - `agentux-core`: `Containerfile.node`, `.containerignore`, `deploy/node/{entrypoint.sh,healthcheck.sh,node-policy.yaml,README.md}`.
  - `agentux-command`: `deploy/nodes/` (`quadlet/agentux-nodes.network`, `quadlet/agentux-command-nodes.conf.example`, `quadlet/agentux-node@.container`, `compose.yaml`, `provision-node.sh`, `node-policy.yaml`, `node.env.example`, `README.md`) plus cross-link in `deploy/README.md`.
- **Phase 2 (additive AUXP v1, placement controls, and container isolation mode):**
  - Additive `capacity.maxActiveRuns` reported in `node.heartbeat` / `node.status_changed` (existing schema types `capacity` as `object`); `agentux-command` `place()` skips nodes with `activeRuns >= maxActiveRuns`.
  - Optional `nodeKind` (`workstation` | `autonomous_container`) and placement selectors so `hybrid` fleets do not mix trust tiers; report `autoApprovePermissions` for auditability.
  - Native `aux node serve` supervisor with live Command connection / cert validity health probing.
  - Explicit `agentIsolation.mode: "container"` for strictly single-run ephemeral workers with daemon/key separation and ADR 0024 egress filtering.
  - `repositoryAllowlist` in `node-policy.yaml` and rate limiting on unauthenticated `POST /v1/enroll` *(pull `/v1/enroll` rate limiting into Phase 1 if the enrollment endpoint is exposed to untrusted networks earlier)*.
  - ADR 0024 sandbox acceptance test job running inside `agentux-node` in CI.
- **Phase 3 (elastic autoscaling & ephemeral node lifecycle):**
  - Optional `ephemeral: true` enrollment flag, graceful drain-until-idle (`activeRuns == 0`), artifact capture before teardown, synchronous node revocation (+ off-host revocation log per [0031](0031-node-identity-with-mtls.md)), and auto-archival of revoked ephemeral nodes.
  - Dedicated capacity-waiting queue metric/API (because `command_mission_runs{state="waiting"}` is global with no org/harness labels and conflates human approvals with node saturation; NATS publishing is a prerequisite, not yet active).
  - External `agentux-scaler` controller (outside Command per [0022](0022-core-command-responsibility-boundary.md) and [0027](0027-command-single-host-production.md)), using one least-privilege org-scoped `node.enroll` token per org and a dedicated 32+ byte `/metrics` bearer token over TLS, with pluggable drivers (Podman, Docker, Kubernetes/KEDA).

### 6. Repository boundaries

- **Phases 1 and 2 reuse existing repositories:** `agentux-core` owns the `agentux-node` image, headless runtime, and sandbox/drain fixes; `agentux-command` owns `deploy/nodes/`, `node.status_changed` handling, and placement enforcement; `agentux-protocol` owns additive AUXP v1 fields.
- **No new repository is created now.** A dedicated `agentux-scaler` repository may be considered in Phase 3 only if multi-driver autoscaling warrants an independent release cycle.

## Consequences

**Easier:**
- Organizations can run lightweight container workers alongside Command without booting full Fedora Atomic VMs for every node.
- Workstation users keep a clean, human-centric AgentUX OS ISO usable standalone or enrolled in an organization.
- Command operators choose explicitly among `workstations`, `autonomous-containers`, and `hybrid` without breaking existing `deploy/quadlet/` installs or `agentux-os`'s `profile-command`.
- Phase 1 ships concrete security fixes (`CLAUDE_CODE_OAUTH_TOKEN` isolation, `SIGTERM` draining) with zero breaking changes to AUXP v1 or Command's PostgreSQL schema.

**Harder:**
- Operating autonomous container nodes requires TLS/CA bundle setup, NTP sync, separate host UID/subuid accounts, and (for production per [0024](0024-agent-sandbox-security-boundaries.md)) host-enforced egress allowlist filtering.
- Nested `bwrap` + `pasta --no-map-gw` requires careful seccomp and DNS verification; hosts that cannot allow nested user namespaces must use VM-isolated workers (`aux provision`) until Phase 2's single-run `container` mode ships.
- Scaling horizontally increases load on single-host Command ([0027](0027-command-single-host-production.md)), whose serialized event ingestion and WebSocket limits remain unqualified beyond reference measurements (`docs/production-readiness.md`).
- In Phase 1, `maxActiveRuns` placement caps, per-instance dynamic autoscaling, drain-until-idle, and ephemeral node archival are not yet automated.

**Given up:**
- Zero-config plaintext HTTP node connections inside a shared container network.
- `isolation.agents.mode: none` inside persistent multi-run containers.
- Automatic built-in container spawning inside the Command process itself ([0022](0022-core-command-responsibility-boundary.md), [0027](0027-command-single-host-production.md)).
- Compose `--scale agentux-node=N` with shared tokens or volumes.

## Alternatives considered

- **Create a new `agentux-deploy` or `agentux-node` repository now** — splits ownership and slows release coordination when `agentux-core` owns `aux`/`agentuxd` and `agentux-command` owns `deploy/`. Revisit for `agentux-scaler` in Phase 3.
- **Embed container-node units directly in `agentux-command/deploy/quadlet/`** — breaks `agentux-os`'s `profile-command`, which installs every `*.container` file in that directory and requires every referenced Podman secret to exist even for workstation-only Command deployments.
- **Have `agentux-command` spawn worker containers directly via a mounted Podman/Docker socket** — violates [0022](0022-core-command-responsibility-boundary.md), grants the control plane host-level escape surface, and couples [0027](0027-command-single-host-production.md) to container runtime privileges.
- **Allow plain `http://` inside `agentux-gateway` for container DNS names** — weakens transport security, breaks mTLS ([0031](0031-node-identity-with-mtls.md)) and post-quantum key exchange, and introduces hostname-based bypass risks outside loopback.
- **Default `agents.isolation: optional` and run `mode: none` in persistent multi-run containers** — exposes `node.json` keys, `agentuxd.sock`, `agentuxd.db`, concurrent worktrees, and env secrets across runs, violating [0024](0024-agent-sandbox-security-boundaries.md) and [0031](0031-node-identity-with-mtls.md).
- **Provision full AgentUX OS VMs for every autonomous worker** — remains the recommended path via `aux provision` (`agentux-core/docs/provision.md`) when full kernel isolation or untrusted multi-tenancy is required, but carries higher memory, disk, and boot overhead than containers for single-org horizontal scaling.
