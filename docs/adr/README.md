# Architecture Decision Records

Each ADR records one decision: the context, what was decided, and what it costs. ADRs are immutable once accepted; a later ADR supersedes or amends an earlier one instead of editing it, and the index below records the link.

| # | Title | Status |
|---|---|---|
| [0001](0001-linux-distribution-on-fedora-atomic.md) | AgentUX is a Linux distribution, built as a bootc image on Fedora Atomic | Accepted |
| [0002](0002-harness-integration-via-acp.md) | Integrate harnesses through ACP, with headless CLIs as fallback | Accepted |
| [0003](0003-workflow-engine.md) | Start with an embedded state machine, not Temporal | Accepted |
| [0004](0004-unified-interface-and-agent-bus.md) | Unified interface over existing CLIs, and an agent bus so they talk to each other | Accepted; terminal mode amended by [0007](0007-terminal-mode-is-a-session-handoff.md) |
| [0005](0005-agentux-yaml.md) | Pipelines are declared in `agentux.yaml` | Accepted; amended by [0009](0009-container-isolation-for-checks.md) |
| [0006](0006-rust-and-tauri.md) | Rust for agentuxd and aux; Tauri 2 with React and TypeScript for the cockpit | Accepted |
| [0007](0007-terminal-mode-is-a-session-handoff.md) | Terminal mode is a handoff of the vendor session, not a second driver | Accepted; amends [0004](0004-unified-interface-and-agent-bus.md) |
| [0008](0008-releases-and-image-pinning.md) | Releases and image pinning | Accepted; amended by [0010](0010-image-variants-and-system-identity.md) and [0011](0011-release-channels-and-iso-distribution.md) |
| [0009](0009-container-isolation-for-checks.md) | Optional container isolation for check commands | Accepted; amends [0005](0005-agentux-yaml.md) |
| [0010](0010-image-variants-and-system-identity.md) | Image variants and system identity | Accepted; amends [0008](0008-releases-and-image-pinning.md); amended by [0011](0011-release-channels-and-iso-distribution.md), [0012](0012-system-version-and-release-identity.md) and [0018](0018-retire-the-hyprland-variant.md) |
| [0011](0011-release-channels-and-iso-distribution.md) | Release channels, ISO distribution and the release gate | Accepted; amends [0008](0008-releases-and-image-pinning.md) and [0010](0010-image-variants-and-system-identity.md); amended by [0012](0012-system-version-and-release-identity.md), [0018](0018-retire-the-hyprland-variant.md) and [0019](0019-updates-without-reinstalling.md) |
| [0012](0012-system-version-and-release-identity.md) | System version, release identity and the branded installer | Accepted; amends [0010](0010-image-variants-and-system-identity.md) and [0011](0011-release-channels-and-iso-distribution.md) |
| [0013](0013-first-run-wizard.md) | A first-run wizard, and how developer tools install | Accepted |
| [0014](0014-installation-profiles-and-platform-services.md) | Installation profiles and optional platform services | Accepted; amended by [0020](0020-command-workflows-without-temporal.md) |
| [0015](0015-organization-command-office-contract.md) | Organization definitions are versioned domain contracts | Accepted |
| [0017](0017-help-mascot.md) | A help mascot that knows AgentUX, offline first | Accepted |
| [0018](0018-retire-the-hyprland-variant.md) | Retire the Hyprland variant | Accepted; amends [0010](0010-image-variants-and-system-identity.md) and [0011](0011-release-channels-and-iso-distribution.md) |
| [0019](0019-updates-without-reinstalling.md) | Updates without reinstalling: small, automatic image patches, and Flatpak for new apps | Accepted; amends [0011](0011-release-channels-and-iso-distribution.md) |
| [0020](0020-command-workflows-without-temporal.md) | AgentUX Command runs its workflows on PostgreSQL, with NATS for delivery, and is written in Rust | Accepted; amends [0014](0014-installation-profiles-and-platform-services.md) |
| [0021](0021-tool-permission-policies.md) | Tool permission policies per project and role | Accepted |
| [0022](0022-core-command-responsibility-boundary.md) | Core executes locally; Command orchestrates organizations | Accepted; clarifies [0003](0003-workflow-engine.md), [0015](0015-organization-command-office-contract.md), [0020](0020-command-workflows-without-temporal.md) and [0021](0021-tool-permission-policies.md) |
| [0023](0023-agent-session-sandbox.md) | Agent sessions in a Bubblewrap sandbox | Accepted; extends [0009](0009-container-isolation-for-checks.md), within [0022](0022-core-command-responsibility-boundary.md); amended by [0024](0024-agent-sandbox-security-boundaries.md) |
| [0024](0024-agent-sandbox-security-boundaries.md) | Security boundaries for agent session sandboxes | Accepted; amends [0023](0023-agent-session-sandbox.md) |
| [0025](0025-a2a-at-command-edge.md) | Speak A2A at AgentUX Command's edge | Accepted; revisits the A2A alternative in [0004](0004-unified-interface-and-agent-bus.md), within [0022](0022-core-command-responsibility-boundary.md) and [0024](0024-agent-sandbox-security-boundaries.md) |
| [0026](0026-tool-catalog-skills.md) | Tool-catalog skills are delivered per session, never into vendor directories | Accepted; within [0023](0023-agent-session-sandbox.md) and [0024](0024-agent-sandbox-security-boundaries.md) |
| [0027](0027-command-single-host-production.md) | AgentUX Command runs on one host in production | Accepted; within [0020](0020-command-workflows-without-temporal.md) and [0022](0022-core-command-responsibility-boundary.md) |
| [0028](0028-guided-mission-intake.md) | Guided mission intake starts as a form, without a model | Accepted; within [0020](0020-command-workflows-without-temporal.md) and [0022](0022-core-command-responsibility-boundary.md) |
| [0029](0029-a2a-outbound-delegation.md) | Outbound A2A delegation is a Command-run workflow step | Accepted; within [0025](0025-a2a-at-command-edge.md), [0020](0020-command-workflows-without-temporal.md) and [0027](0027-command-single-host-production.md) |
| [0030](0030-command-secrets-through-openbao.md) | Command's secrets can come from OpenBao, as an optional integration | Accepted; within [0027](0027-command-single-host-production.md) and [0029](0029-a2a-outbound-delegation.md) |
| [0031](0031-node-identity-with-mtls.md) | Nodes prove who they are with mTLS, with short-lived certificates from Command | Accepted; within [0022](0022-core-command-responsibility-boundary.md), [0027](0027-command-single-host-production.md) and [0030](0030-command-secrets-through-openbao.md) |
| [0032](0032-workstation-iso-and-containerized-autonomous-nodes.md) | Workstation ISO and containerized autonomous nodes | Proposed; extends [0014](0014-installation-profiles-and-platform-services.md), within [0020](0020-command-workflows-without-temporal.md), [0022](0022-core-command-responsibility-boundary.md), [0023](0023-agent-session-sandbox.md), [0024](0024-agent-sandbox-security-boundaries.md), [0027](0027-command-single-host-production.md) and [0031](0031-node-identity-with-mtls.md) |

New ADRs copy [`template.md`](template.md) and take the next number.
