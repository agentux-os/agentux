# 0031. Nodes prove who they are with mTLS, with short-lived certificates from Command

- **Status:** Proposed
- **Date:** 2026-12-10
- **Relates to:** [agentux#58](https://github.com/agentux-os/agentux/issues/58), [agentux-core#155](https://github.com/agentux-os/agentux-core/issues/155), [agentux-core#156](https://github.com/agentux-os/agentux-core/issues/156), [agentux-protocol#26](https://github.com/agentux-os/agentux-protocol/issues/26) (agentux-protocol ADR 0022, signed commands: [agentux-protocol#27](https://github.com/agentux-os/agentux-protocol/pull/27), to be linked to its file once merged); within [0022](0022-core-command-responsibility-boundary.md), [0027](0027-command-single-host-production.md), [0030](0030-command-secrets-through-openbao.md) (merge 0030 first, so this link resolves)

## Context

**How a node proves its identity today.** When a node enrolls, it spends a single-use token and receives a credential of its own: `auxn1_` followed by 256 random bits, pinned to one Command instance and revocable. Command keeps only its SHA-256. The node sends the credential as a bearer token on every connection (`POST /v1/protocol/messages` and the commands WebSocket, `/v1/protocol/connect`). Nodes that cannot enroll use static tokens from `AGENTUX_COMMAND_NODE_TOKENS` the same way. That has two weaknesses:

- **A copy is enough.** Anyone who copies the credential (a backup, a proxy log, a leaked disk) can act as the node. Nothing ties it to the machine.
- **It crosses every hop.** Every connection carries it, so it is exposed wherever TLS ends.

The credential sits in `~/.config/agentux/node.json`. A power loss right after enrollment used to be able to wipe it; it is now written durably (agentux-core#156, fixed by agentux-core#158).

**What changed recently:**
- Nodes and Command now offer the hybrid post-quantum key exchange X25519MLKEM768 (agentux-core#157, agentux-command#120).
- Nodes trust the system's certificate authorities (#155).
- Command can terminate TLS itself, with a certificate it reloads when the files change.

The key exchange protects confidentiality, but identity still rests on the bearer credential.

**Requirements.** Command is one host (0027). It decides and nodes enforce (0022). Operators sign in through OIDC in a browser on the same origin as the Office and Console. A design for node identity must:
- keep enrollment as simple as a token;
- work without a public key infrastructure the organization does not have;
- make revocation immediate;
- survive restoring Command from a backup;
- have a path to post-quantum authentication.

## Decision

### Each node has a key that never leaves it

- **Where the key is made.** The node generates it at enrollment.
- **TPM when available.** Where the machine has a TPM 2.0, the key is created in it and cannot be exported. The TCG PC Client TPM profile (v1.06) requires RSA and ECC NIST P-256 and P-384. EdDSA is in the TCG algorithm registry but not in the profile, so it is optional and can not be relied on. TPM keys are therefore ECDSA P-256.
- **Without a TPM.** The key is an Ed25519 file, mode 0600, written durably (#156).
- **Signing.** The node signs TLS handshakes with the key. The key itself is never sent.

### Command is the certificate authority for its nodes

- **Enrollment.** The single-use token now authorizes one certificate request (CSR) sent with the enrollment. Command checks the token, records the node and signs the CSR. It returns:
  - the node certificate;
  - its CA certificate;
  - its command-signing public keys (agentux-protocol ADR 0022).

  `require_approval` still applies: an unapproved node has a certificate but is refused until approved.
- **The node checks what it receives.** A proxy at enrollment could otherwise swap the CA certificate or the command-signing key for its own. The enrollment token carries a trust anchor, a hash of both (the `auxe2_` token defined in agentux-protocol ADR 0022), and the node refuses an enrollment whose answer does not match it. The fields and the token format are defined there, in one place.
- **Enrollment reaches Command's own TLS.** Like node traffic (below), `POST /v1/enroll` must not be terminated by a proxy: a terminating proxy sees the single-use token and could redeem it first with a CSR of its own. A TLS terminator passes `/v1/enroll` through by SNI, on the nodes' host name.
- **Tokens and provisioning files name the nodes' host.** Command builds the URL in a provisioning file with `base_url` in `src/server.rs`: `AGENTUX_COMMAND_PUBLIC_URL`, which is also the Office's origin and the OIDC callback's, or without it the request's `Host`. A new setting, `AGENTUX_COMMAND_NODE_URL`, gives the nodes' URL when they use another host name; provisioning files and the Office's enrollment instructions use it, and fall back to `AGENTUX_COMMAND_PUBLIC_URL` when it is not set.
- **What the node keeps the CA certificate for.** To check that the certificates it receives at renewal come from its Command's CA, and later to verify mesh peers ([agentux#57](https://github.com/agentux-os/agentux/issues/57)). Command's own server certificate is still verified against the system trust store, as today.

### The CA's key: created by the operator, backed up with the secrets

- **The operator creates it**, once, with a command shipped in the bundle (for example `agentux-command-keys init`). It creates the CA (an ECDSA P-256 key, which every TLS stack and OpenBao `transit` support) and the command-signing key of agentux-protocol ADR 0022, prints their trust anchor, stores both as Podman secrets, and writes an encrypted copy, protected by a passphrase the operator chooses, for the operator to keep with the other secrets. Command does not create the CA: a container can not create Podman secrets, and a key made inside it would be in no backup, since the backup is a `pg_dump` (`deploy/scripts/backup.sh`).
- **Upgrade.** `profile-command` refuses a bundle whose Quadlets name a Podman secret that does not exist. The release that introduces the CA therefore documents running the command before installing the bundle, and `profile-command` points to it when the secret is missing.
- **With OpenBao (0030),** the CA key and the command-signing key can stay in OpenBao `transit`: Command asks `transit` to sign certificates and commands, and the keys never leave OpenBao. That is the only place where Command calls OpenBao directly; it does not use the `pki` engine as its node CA.
- **Restore.** After a restore, the same CA keeps every issued certificate valid. Losing the CA key means re-enrolling every node, and the backup docs say so.

### The CA's lifetime, rotation and compromise

- **Lifetime.** The CA certificate is valid for 10 years. The Office warns a year before it expires.
- **Planned rotation.** The operator creates a new CA. Command signs renewals with it, and announces it to nodes in a signed `node.keys` command (agentux-protocol ADR 0022), which carries the CA certificates and command-signing keys the node accepts from then on; the node computes the new trust anchor from them. Command accepts certificates from both CAs until every certificate from the old one has expired (30 days), then retires it.
- **Compromise.** A stolen CA key can issue certificates for any node. Recovery: create a new CA and command-signing key, revoke the old CA in Command (Command refuses every certificate it issued at once), and re-enroll every node with new tokens. The Office lists the nodes not yet re-enrolled.

### The certificate

- The identity is a SAN URI, `agentux://<instance-id>/<organization>/<node-id>`, and nothing else is trusted for identity.
- Lifetime is 30 days.
- The node renews when a third of the lifetime is left, over its authenticated connection, with a new key each time (an AUXP `node.certificate.renew` with a CSR). Each renewal rotates the key, which bounds how long a key copied without anyone noticing stays useful.
- **Command records the node's current certificate** (its serial and issue time) and accepts only that one, plus the previous one while a renewal completes: until the node first connects with the new certificate, or one hour after it was issued, whichever comes first. After that hour the previous certificate is still accepted for one thing only: a `node.certificate.renew` carrying the **pending CSR**, which gets the pending certificate back. Any other CSR presented with the previous certificate is refused and recorded in the audit trail, so whoever stole the previous key can not get a fresh certificate of their own. The node writes the pending key and CSR durably before it sends the renewal. This lasts until the renewal completes, and at most until the previous certificate expires, when the handshake refuses it; a node whose renewal answer was lost is not locked out.
- **Renewal is idempotent.** A `node.certificate.renew` with the same CSR as the pending renewal gets the same certificate back, so a retry after a lost answer does not issue a second one. An older certificate for the same URI is refused even before it expires. Without this, a copied key and certificate would stay usable until their own expiry (up to 30 days), whatever the renewals. The issue time, not only the serial, is compared, so that after Command is restored from a backup a certificate issued after the backup is still newer than the recorded one.
- **Enrollment replaces the record.** A revoked node's id may be enrolled again: `enroll.rs` updates the existing row (`ON CONFLICT … DO UPDATE`), and may even move it to another organization. The new node has the same URI. Enrollment therefore sets the new certificate as current and clears the previous one, so the old node's unexpired certificate is refused at once.
- A node offline past expiry re-enrolls with a new token, or renews within a grace period (open questions).

### Revocation is Command's own list, checked on every connection

- After the handshake, Command maps the certificate's URI to the node, and refuses it if the node is revoked, unapproved or in another organization, or if the certificate is not the node's current one (above). That is the check it makes on the bearer credential today.
- Revocation therefore takes effect at once, whatever the certificate's lifetime.
- There is no CRL or OCSP: Command is the only party that verifies these certificates. If mesh peers ([agentux#57](https://github.com/agentux-os/agentux/issues/57)) later verify each other's certificates, they need Command's list too; that is part of that decision.
- **Restoring a backup brings back the database's past.** Nodes revoked after the backup are active again, and a certificate that was current at the time of the backup is current again, even if it was stolen and replaced since. The restore procedure therefore re-applies every revocation made since the backup.
- **Revocations are kept off the host.** The audit trail can not tell what to re-apply: it lives in the database (and its outbox), and is restored with it. The host's journal is not enough either: on one host (0027) it is lost with the host, which is the usual reason for a restore, and it may have rotated. So every node revocation is also sent off the host as it happens: to the event sink (the outbox webhook), when one is configured, and to a revocations log that the off-site backup (`backup-offsite.sh`) uploads with each of its runs. The restore docs and the restore drill re-apply the revocations after the backup's time from that copy.
- **What remains.** A certificate that was current at the time of the backup and was stolen since is accepted again after the restore, until the legitimate node connects with its newer certificate (which then wins) or the node is revoked again. The restore docs say to watch for this. Without an event sink, revocations made after the last off-site upload (daily, by `backup-offsite.sh`'s timer) are lost with the host; organizations that need better should configure the event sink.
- Nodes that renewed after the backup are not affected: their newer issue time wins.

### Command verifies client certificates itself, on the same port

- With its own TLS (agentux-command#120), Command asks for a client certificate but does not require one: rustls `allow_unauthenticated`.
  - Nodes present a certificate.
  - Browsers present none and sign in with OIDC as today.
  - Service tokens keep working for automation.
  - rustls sends the CA's name as a hint (the verifier's default root hint subjects), so a browser offers a certificate only if it has one from Command's CA, and normally shows no prompt.
- **What Command's TLS code needs.** The server config uses `with_no_client_auth()` today, and `TlsListener` hands axum only the peer's socket address (`src/tls.rs`). It needs the client verifier and an address type that also carries the verified peer certificate, so the node endpoints can read it.
- The node endpoints (`POST /v1/protocol/messages` and the commands WebSocket `/v1/protocol/connect`) accept a verified node certificate, and during the migration also the bearer credential. The `/v1/nodes/...` routes are operator routes (list, approve, revoke, send a command) and keep OIDC and service tokens.
- **Behind a TLS terminator,** node traffic and enrollment must reach Command with its own TLS: the terminator passes them through by SNI, under a separate host name for nodes if needed. A terminator that verified certificates and forwarded the identity in a header would put node identity back in the proxy's hands, so it is not supported.

### Migration from bearer credentials

1. A Command release issues certificates at enrollment and renewal, and accepts both certificates and bearer credentials. The operator creates the CA first (above). `profile-command` checks readiness on `http://127.0.0.1:8080/readyz`; once Command serves its own TLS, that check moves to HTTPS.
2. A node release enrolls with a CSR. Nodes already enrolled get a certificate at their next connection: they authenticate once more with their bearer credential and send a CSR, and the answer carries only their certificate. They receive the CA certificates and command-signing keys through `node.keys`, trusted on first use until the operator confirms the anchor from the host or the node re-enrolls, as agentux-protocol ADR 0022 describes. From then on they connect with the certificate and delete the bearer credential.
3. An organization setting, `nodeAuthentication: certificate`, refuses bearer credentials (enrolled credentials and static `AGENTUX_COMMAND_NODE_TOKENS`) once every node has a certificate. The Office shows which nodes still use one. `AGENTUX_COMMAND_INSECURE_OPEN_NODES` stays a development switch and is refused with this setting.

### Post-quantum

- **Key exchange.** Hybrid X25519MLKEM768 from day one (already in place). This is the urgent part: traffic recorded today could be decrypted later.
- **Authentication.** Ed25519 and P-256 certificates for now. ML-DSA (FIPS 204) is already available in the stack Command and the nodes use: rustls 0.23.46 with aws-lc-rs verifies and signs ML-DSA-44/65/87 in TLS 1.3, rustls-webpki 0.103.16 verifies ML-DSA certificates, and rcgen 0.14 can issue them with its `aws_lc_rs` feature. What is missing is wide client and proxy support, and composite certificates (RFC 10073, November 2026) in rustls and webpki. Command's CA and new node keys move to ML-DSA or composite certificates, through a planned CA rotation and the next renewals, with no re-enrollment, once that is settled. A forged handshake needs a quantum computer at the time of the connection, so this can follow.
- **TPM keys** stay P-256 until TPMs offer post-quantum signatures. The TPM 2.0 library specification version 1.85 (March 2026) adds ML-DSA, but TPMs that implement it are not common yet. Until then a node can choose between a hardware-bound classical key and a post-quantum file key; that choice is open.

## Consequences

**Easier:**
- A copied file is no longer enough to act as a node once its key is in the TPM. Without a TPM, keys rotate at every renewal.
- Nothing secret crosses the wire after enrollment.
- One identity serves several later decisions: mesh peers ([agentux#57](https://github.com/agentux-os/agentux/issues/57)), signed node events (agentux-protocol#26), and audit ("which node said this" is proven by a key).
- Organizations need no PKI of their own.

**Harder:**
- Command runs a CA. The operator creates its key, backs it up with the secrets and rotates it, and its loss or compromise means re-enrolling every node.
- A restore must re-apply the revocations made since the backup, from a copy kept off the host.
- Renewal can fail. A node that cannot renew before expiry must re-enroll or use the grace period, so the Office has to show certificates close to expiry.
- TPM support adds a platform dependency (`tpm2` tooling on AgentUX OS, a signing path in the gateway), and a fallback for machines without a TPM.
- Deployments that terminate TLS before Command must pass node traffic and enrollment through.

**Given up:**
- Using the organization's own PKI for node certificates. It could be added later as an alternative CA, but it is not the default.

## Alternatives considered

- **Keep bearer credentials, rotated often.** Simpler, but a copy still works until the next rotation, and the secret still crosses every hop.
- **Request signatures with a shared secret (HMAC).** Command would have to keep each node's key in a form it can use, instead of a hash: a database leak would hand over every node. Rejected in the analysis that led to this ADR.
- **Asymmetric request signatures instead of mTLS** (HTTP Message Signatures, RFC 9421). They protect each request through proxies, but leave the WebSocket's frames to a custom scheme, and they duplicate what TLS client authentication gives for the connection. Signed commands from Command to nodes are handled separately (agentux-protocol ADR 0022).
- **The organization's PKI or OpenBao `pki` as the CA.** That would make every deployment depend on infrastructure a small one does not have. OpenBao stays an option for holding the CA key (`transit`, 0030).
- **Command creates the CA at its first start.** No step for the operator, but the key would exist only inside the container's secret storage and in no backup.
- **A terminator verifies certificates and forwards the identity.** This puts node identity back in a component Command cannot check.
- **Long-lived certificates with CRL or OCSP.** That means infrastructure to run. Short lifetimes plus Command's own list give immediate revocation without it.

## Open questions

- The TPM signing path in the gateway: PKCS#11 (`tpm2-pkcs11`) or the TSS API directly. How AgentUX OS provisions access for the node's user.
  - *Evidence:* either way the gateway implements rustls' `SigningKey` itself; rustls has no TPM support. `tpm2-pkcs11` adds a token store (an SQLite database or FAPI), a PIN and a C library between the gateway and the TPM. The TSS route uses `tss-esapi` (maintained, on top of the `tpm2-tss` C library) and keeps one key blob, wrapped by the TPM, next to `node.json`. tpm2-tss's udev rules give the `tss` group read and write on `/dev/tpmrm0`, the kernel's resource-managed device.
  - *Recommendation:* the TSS API through `tss-esapi`, with the key created under the storage hierarchy and its wrapped blob written durably. AgentUX OS adds the node's user to the `tss` group. PKCS#11 is worth it only if the same key must also serve other PKCS#11 tools.
- Whether renewal should also be possible over a fresh enrollment-like call when the node's certificate expired a short while ago (a grace period), to spare re-enrollment after a long holiday.
  - *Trade-off:* rustls' WebPKI verifier refuses an expired certificate in the handshake, so a grace period needs a separate renewal call where the node proves possession of the expired certificate's key (a signature over a nonce from Command, with the new CSR). It widens the window in which a stolen key is useful by the grace period, but only for the node's current certificate, which the current-certificate check above already limits.
  - *Recommendation:* allow it, bounded (for example one lifetime, 30 days, after expiry), only for the node's current certificate and a node that is neither revoked nor unapproved, and record it in the audit log. Beyond that, re-enroll.
- The exact AUXP messages and schemas, in agentux-protocol (`node.certificate.renew`; the enrollment fields and `node.keys` are in agentux-protocol ADR 0022).
