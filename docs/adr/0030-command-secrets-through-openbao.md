# 0030. Command's secrets can come from OpenBao, as an optional integration

- **Status:** Proposed
- **Date:** 2026-12-10
- **Relates to:** [agentux-command#118](https://github.com/agentux-os/agentux-command/issues/118), [agentux-core#155](https://github.com/agentux-os/agentux-core/issues/155), [agentux-command#120](https://github.com/agentux-os/agentux-command/pull/120); within [0027](0027-command-single-host-production.md), [0029](0029-a2a-outbound-delegation.md); keys proposed in [0031](https://github.com/agentux-os/agentux/pull/59) and [agentux-protocol ADR 0022](https://github.com/agentux-os/agentux-protocol/pull/27) (links to their files once merged)

## Context

Command has two kinds of data, and they need different homes.

**Configuration** is already durable. The organization's definitions, missions, runs, nodes, enrollment, tokens and Sonar reports are in PostgreSQL:
- definitions are versioned and published;
- `deploy/scripts/backup.sh` dumps everything;
- Restic takes the dump off the host, encrypted, to any of its backends (a disk or NAS, SFTP, a REST server, or S3 and other object stores; S3 is optional, agentux-command#118).

Nothing here calls for another store.

**Secrets** are spread across several mechanisms on the host:

| Secret | Where it comes from today |
|---|---|
| PostgreSQL password | a Podman secret, as `PGPASSWORD` |
| OIDC client secret, metrics token, events token, static node tokens (`AGENTUX_COMMAND_NODE_TOKENS`) | variables in `command.env`, read at start |
| Command's TLS certificate and key | the files named by `AGENTUX_COMMAND_TLS_CERT_FILE` and `AGENTUX_COMMAND_TLS_KEY_FILE`, read again when they change (agentux-command#120) |
| Notification channels (Slack, Teams, SMTP, webhook) | one file per channel in `AGENTUX_COMMAND_CHANNEL_SECRETS_DIR`, read at every send |
| External A2A peers | one file per peer in `AGENTUX_COMMAND_A2A_SECRETS_DIR`, read at every call ([0029](0029-a2a-outbound-delegation.md)) |
| Backup: Restic password, S3 credentials if used | `command-backup.env` (`RESTIC_PASSWORD_FILE`, `AWS_*`) |

Definitions name a secret and never hold its value. The secret files are read at each use, so replacing a file rotates a secret without a restart. The TLS files are reloaded the same way: a pair that does not load (one file written, the other not yet) keeps the previous certificate.

More secrets are coming:
- **The Sonar unlock signing key.** AgentUX billing signs unlock tokens with an Ed25519 key. Today that key is a PEM file on one machine and the CI secret `SONAR_UNLOCK_SIGNING_KEY`. It is billing's key, not Command's: Command only holds the public keys.
- **Command's node CA key** ([0031](https://github.com/agentux-os/agentux/pull/59), proposed), if nodes move to mTLS.
- **Command's command-signing key** ([agentux-protocol ADR 0022](https://github.com/agentux-os/agentux-protocol/pull/27), proposed), if commands to nodes are signed.

Larger organizations already run a secrets manager and ask that Command take its secrets from there: central audit, rotation, revocation, no long-lived values on the host. [OpenBao](https://openbao.org/) is the open-source fork of HashiCorp Vault, licensed MPL-2.0, and a Linux Foundation project (an OpenSSF sandbox project, under LF Projects). It offers:
- a key-value store;
- an agent that renders secrets to files and keeps them current;
- `transit`, which signs and encrypts without releasing keys (Ed25519, ECDSA and, in current releases, ML-DSA keys);
- `pki`, an internal certificate authority;
- dynamic database credentials.

## Decision

**OpenBao is an optional integration, outside the default bundle.** The bundle stays PostgreSQL, NATS and Command, and Podman secrets with files remain the default. This is the same rule as for object storage: a dependency enters the bundle only when Command needs it to run.

**Command does not talk to OpenBao. The OpenBao Agent writes the files Command already reads.** It runs next to Command as an optional Quadlet. It authenticates to the organization's OpenBao with one of the Agent's auto-auth methods (AppRole, a TLS certificate, or a JWT from the host's identity) and renders:
- each channel secret into the channel secrets directory;
- each A2A peer token into the A2A secrets directory;
- Command's TLS certificate and key, from `pki` or the key-value store.

Command reads those files as it does today, so for these secrets a rotation in OpenBao reaches the file at the Agent's next render, then Command at its next use, with no change to Command.

**Two kinds of secret still need a restart until phase 2:**
- **The values in `command.env`** (OIDC client secret, metrics token, events token, static node tokens). The Quadlet's `EnvironmentFile=` becomes `podman --env-file`, read when the container is created. The Agent can render it, but its template must then produce the whole file, the settings that are not secret included, and a new value takes effect only when Command restarts. The template's `exec` runs inside the Agent's container, which can not restart a host unit by itself: either the Agent runs on the host, or a systemd `.path` unit on the host watches the rendered `command.env` and restarts Command.
- **The PostgreSQL password.** It is a Podman secret, which the Agent can not write. It stays a Podman secret, rotated by hand, until phase 2 reads it from a file.

**Timing.** For key-value secrets, the Agent fetches again every `static_secret_render_interval` (5 minutes by default); leased secrets and certificates are fetched again before they expire. The documentation must give this delay.

**The Agent's Quadlet stays outside the bundle's units.** On AgentUX OS, `profile-command` requires every Podman secret named by a `Secret=` line in `deploy/quadlet/*.container`, and removes any `agentux-command*` unit in its directory that the bundle does not ship (agentux-os#124). So the Agent's unit:
- is not shipped in `deploy/quadlet/`, so its secrets are not required of everyone (for example `deploy/optional/`);
- is installed outside `/etc/containers/systemd/agentux-command/`, or under a name without the `agentux-command` prefix, so applying the profile does not remove it.

**In phases:**
1. **The agent and its documentation.** A Quadlet and a configuration example in `deploy/`, and a section in `deploy/README.md`: policies, the paths per secret, and how to rotate a secret. The documented templates must:
   - set `perms` (0600, or 0640 with the group Command's container runs as), because the Agent creates new files 0644 otherwise;
   - set `backup = false`, because by default the Agent keeps the previous contents beside the file as `.bak`, which would leave the old secret on disk;
   - be mounted into Command's container as **directories**, never as single files. The Agent writes each file atomically (a temporary file in the same directory, synced, then renamed over the old one), so the file gets a new inode, and a bind mount of the single file would keep showing the old one.

   Command's TLS certificate and key come from **one** template that renders a single `pkiCert` bundle (certificate, key and CA chain) into one file, and both `AGENTUX_COMMAND_TLS_CERT_FILE` and `AGENTUX_COMMAND_TLS_KEY_FILE` name that file. Two templates would each issue their own certificate, the pair would never match, and Command would keep the old one until it expires. Command reads only the certificates from the first variable's file and only the key from the second's (`pem_file_iter` and `from_pem_file` in `src/tls.rs`), so one file works.

   Command's TLS certificate from `pki` works from this phase, since Command already reloads it (agentux-command#120). Nodes trust the system's CAs (agentux-core#155), so the root of the organization's `pki` must be in the system trust store of every node, and of the operators' browsers. No Command change.
2. **Every secret from a file.** `*_FILE` variants of the secrets that come from the environment (OIDC client secret, metrics token, events token, static node tokens, and the PostgreSQL password), read at use or reloaded on change. Then every secret rotates without a restart, from OpenBao or from a plain file.
3. **Signing keys.**
   - The billing service signs unlock tokens with `transit` (Ed25519), so the private key never leaves OpenBao.
   - Command's node CA key ([0031](https://github.com/agentux-os/agentux/pull/59)) and command-signing key ([agentux-protocol ADR 0022](https://github.com/agentux-os/agentux-protocol/pull/27)) can be used through `transit` instead of a Podman secret, if those ADRs are accepted. This is the one place where Command would call OpenBao itself, since a signature cannot be rendered to a file; it is decided with those ADRs. Command signs node certificates with the CA key through `transit`; it does not use the `pki` engine as its node CA (0031).
   - For the later post-quantum composite signature: `transit` signs ML-DSA with an empty context, while the composite construction (RFC 10073) signs its ML-DSA component with the algorithm's label as context. Command then computes the ML-DSA message representative (mu) itself and asks `transit` for `hash_algorithm=mldsa-mu` with `prehashed=true`.

**No OpenBao server in the bundle.** On one host, its unseal and its backup would cost more than they protect (see Consequences). Organizations bring their own OpenBao. A guide for running one is documentation, not bundle.

## Consequences

**Easier:**
- Organizations with a secrets manager keep Command's secrets there, with OpenBao's audit and rotation, and nothing to change in Command for channels, peers and the TLS certificate. Secrets in `command.env` and the PostgreSQL password rotate with a restart until phase 2.
- After phase 2, every secret rotates without a restart, with or without OpenBao.
- After phase 3, the billing signing key is never on a disk.

**Harder:**
- One more optional component to document, test and keep compatible. The staging qualification should run with the agent once phase 1 lands.
- When OpenBao is unreachable, the agent keeps the last rendered files and retries: Command keeps working with the secrets it has, but a rotation waits. The documentation must say this.
- A rotation is not instant: it waits for the Agent's next render (see above).

**Given up:**
- A secrets manager in the default bundle. A small organization keeps Podman secrets and files, which are enough on one host.

**Why not run OpenBao on Command's host:**
- **Unseal.** OpenBao starts sealed. Either someone enters unseal keys after every reboot (the default Shamir seal), or an auto-unseal needs a key elsewhere (another OpenBao's `transit`, a cloud KMS, an HSM over PKCS#11, a KMIP server). OpenBao also has a static-key seal, but a key on the same disk would add little protection.
- **State.** OpenBao becomes the one store whose loss loses every secret. It needs its own backups (snapshots), restores and drills, next to PostgreSQL's.

## Alternatives considered

- **Keep Podman secrets and files only.** This stays the default. Alone, it gives no central audit or rotation to organizations that already have a secrets manager.
- **Command calls OpenBao's API itself.** It would couple Command to one product, its authentication methods and its outages. The agent and files keep Command simple and work with any tool that writes files (OpenBao, Vault, External Secrets, sops, a configuration manager). The exception is signing with `transit` (phase 3).
- **An OpenBao server in the bundle.** Rejected for the unseal and backup costs above.
- **Secrets in PostgreSQL, encrypted with a key on the host.** The key would sit next to the data, the secrets would enter every database dump, and rotation would mean writing to the database. Definitions name secrets for this reason.
- **systemd credentials (`LoadCredentialEncrypted=`, TPM-bound).** A good fit for the PostgreSQL password and other host-local values on AgentUX OS, and compatible with phase 2. They give no central management, so they complement OpenBao rather than replace it.

## Open questions

- Which OpenBao authentication methods to document first (AppRole; JWT or certificate from the host's identity).
  - *Evidence:* the Agent's auto-auth supports AppRole, Cert, JWT, Kerberos, Kubernetes and a token file ([auto-auth methods](https://openbao.org/docs/agent-and-proxy/autoauth/methods/)). OpenBao's own documentation lists no cloud-provider auth methods (AWS, GCP, Azure) among its auth methods ([auth methods](https://openbao.org/docs/auth/)), so "the host's identity" means a TLS certificate or a JWT.
  - *Recommendation:* document AppRole first. It needs nothing besides OpenBao, and its secret ID can be a Podman secret or file read once. Document Cert second, for organizations that already issue host certificates. JWT fits only where the host has a workload identity issuer.
- Which unseal options the documentation should recommend for organizations that run OpenBao on premises.
  - *Evidence:* OpenBao supports Shamir (default), `transit` from another OpenBao, PKCS#11, KMIP, several cloud KMS, and a static key ([seal configuration](https://openbao.org/docs/configuration/seal/)). Several are provided as KMS plugins.
  - *Recommendation:* an HSM over PKCS#11 or a KMIP server where the organization has one; `transit` from a separate OpenBao otherwise; Shamir with a written unseal procedure for small installations. Never a static key stored on the OpenBao host.
- Whether the PostgreSQL password should move to dynamic credentials (OpenBao's database engine). That needs Command to reconnect with new credentials (today it reads `PGPASSWORD` once, when it builds its connection pool), and is a separate decision.
