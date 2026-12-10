# 0030. Command's secrets can come from OpenBao, as an optional integration

- **Status:** Proposed
- **Date:** 2026-12-10
- **Relates to:** [agentux-command#118](https://github.com/agentux-os/agentux-command/issues/118), [agentux-core#155](https://github.com/agentux-os/agentux-core/issues/155); within [0027](0027-command-single-host-production.md), [0029](0029-a2a-outbound-delegation.md)

## Context

Command has two kinds of data, and they need different homes.

**Configuration** is already durable. The organization's definitions, missions, runs, nodes, enrollment, tokens and Sonar reports are in PostgreSQL:
- definitions are versioned and published;
- `deploy/scripts/backup.sh` dumps everything;
- Restic takes the dump off the host, encrypted, to any of its backends (a disk or NAS, SFTP, a REST server, or S3 and other object stores; S3 is optional, agentux-command#118).

Nothing here calls for another store.

**Secrets** are spread across four mechanisms on the host:

| Secret | Where it comes from today |
|---|---|
| PostgreSQL password | a Podman secret, as `PGPASSWORD` |
| OIDC client secret, metrics token, events token | variables in `command.env` |
| Notification channels (Slack, Teams, SMTP, webhook) | one file per channel in `AGENTUX_COMMAND_CHANNEL_SECRETS_DIR`, read at every send |
| External A2A peers | one file per peer in `AGENTUX_COMMAND_A2A_SECRETS_DIR` ([0029](0029-a2a-outbound-delegation.md)) |

Definitions name a secret and never hold its value. The secret files are read at each use, so replacing a file rotates a secret without a restart.

Two more secrets are coming:
- **The Sonar unlock signing key.** AgentUX billing signs unlock tokens with an Ed25519 key. Today that key is a PEM file on one machine and a CI secret.
- **Command's TLS certificate.** Organizations with an internal CA want Command served with one of its certificates, and nodes to trust it (agentux-core#155).

Larger organizations already run a secrets manager and ask that Command take its secrets from there: central audit, rotation, revocation, no long-lived values on the host. OpenBao is the open-source fork of HashiCorp Vault, under the Linux Foundation and MPL-2.0. It offers:
- a key-value store;
- an agent that renders secrets to files and keeps them current;
- `transit`, which signs and encrypts without releasing keys;
- `pki`, an internal certificate authority;
- dynamic database credentials.

## Decision

**OpenBao is an optional integration, outside the default bundle.** The bundle stays PostgreSQL, NATS and Command, and Podman secrets with files remain the default. This is the same rule as for object storage: a dependency enters the bundle only when Command needs it to run.

**Command does not talk to OpenBao. The OpenBao Agent writes the files Command already reads.** It runs next to Command as an optional Quadlet (`agentux-command-openbao-agent`). It authenticates to the organization's OpenBao (AppRole, or the host's identity where OpenBao supports it) and renders:
- each channel secret into the channel secrets directory;
- each A2A peer token into the A2A secrets directory;
- the secret values of `command.env`.

Command reads those files as it does today, so rotation in OpenBao reaches Command at the next send, with no change to Command.

**In phases:**
1. **The agent and its documentation.** A Quadlet and a configuration example in `deploy/`, and a section in `deploy/README.md`: policies, the paths per secret, and how to rotate a secret. No Command change.
2. **Every secret from a file.** `*_FILE` variants of the secrets that come from the environment (OIDC client secret, metrics token, events token, and the PostgreSQL password), read at use or reloaded on change. Then every secret rotates without a restart, from OpenBao or from a plain file.
3. **Keys and certificates.**
   - The billing service signs unlock tokens with `transit` (Ed25519), so the private key never leaves OpenBao.
   - `pki` issues Command's TLS certificate, once nodes can trust an internal CA (agentux-core#155). Node certificates (mTLS) as an alternative to node tokens are a later decision.

**No OpenBao server in the bundle.** On one host, its unseal and its backup would cost more than they protect (see Consequences). Organizations bring their own OpenBao. A guide for running one is documentation, not bundle.

## Consequences

**Easier:**
- Organizations with a secrets manager keep Command's secrets there, with OpenBao's audit and rotation, and nothing to change in Command for channels and peers.
- After phase 2, every secret rotates without a restart, with or without OpenBao.
- After phase 3, the billing signing key is never on a disk, and Command can be served with an internal certificate.

**Harder:**
- One more optional component to document, test and keep compatible. The staging qualification should run with the agent once phase 1 lands.
- When OpenBao is unreachable, the agent keeps the last rendered files: Command keeps working with the secrets it has, but a rotation waits. The documentation must say this.

**Given up:**
- A secrets manager in the default bundle. A small organization keeps Podman secrets and files, which are enough on one host.

**Why not run OpenBao on Command's host:**
- **Unseal.** OpenBao starts sealed. Either someone enters unseal keys after every reboot, or an auto-unseal needs a key elsewhere (another OpenBao, a cloud KMS, an HSM). A key on the same disk would add little protection.
- **State.** OpenBao becomes the one store whose loss loses every secret. It needs its own backups (snapshots), restores and drills, next to PostgreSQL's.

## Alternatives considered

- **Keep Podman secrets and files only.** This stays the default. Alone, it gives no central audit or rotation to organizations that already have a secrets manager.
- **Command calls OpenBao's API itself.** It would couple Command to one product, its authentication methods and its outages. The agent and files keep Command simple and work with any tool that writes files (OpenBao, Vault, External Secrets, sops, a configuration manager).
- **An OpenBao server in the bundle.** Rejected for the unseal and backup costs above.
- **Secrets in PostgreSQL, encrypted with a key on the host.** The key would sit next to the data, the secrets would enter every database dump, and rotation would mean writing to the database. Definitions name secrets for this reason.
- **systemd credentials (`LoadCredentialEncrypted=`, TPM-bound).** A good fit for the PostgreSQL password and other host-local values on AgentUX OS, and compatible with phase 2. They give no central management, so they complement OpenBao rather than replace it.

## Open questions

- Which OpenBao authentication methods to document first (AppRole; JWT or certificate from the host's identity).
- Which unseal options the documentation should recommend for organizations that run OpenBao on premises.
- Whether the PostgreSQL password should move to dynamic credentials (OpenBao's database engine). That needs Command to reconnect with new credentials, and is a separate decision.
