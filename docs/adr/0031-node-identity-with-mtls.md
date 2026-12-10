# 0031. Nodes prove who they are with mTLS, with short-lived certificates from Command

- **Status:** Proposed
- **Date:** 2026-12-10
- **Relates to:** [agentux#58](https://github.com/agentux-os/agentux/issues/58), [agentux-core#155](https://github.com/agentux-os/agentux-core/issues/155), [agentux-core#156](https://github.com/agentux-os/agentux-core/issues/156), [agentux-protocol#26](https://github.com/agentux-os/agentux-protocol/issues/26) ([agentux-protocol ADR 0022](https://github.com/agentux-os/agentux-protocol/pull/27)); within [0022](0022-core-command-responsibility-boundary.md), [0027](0027-command-single-host-production.md), [0030](0030-command-secrets-through-openbao.md)

## Context

**How a node proves its identity today.** When a node enrolls, it spends a single-use token and receives a credential of its own: `auxn1_` followed by 256 random bits, pinned to one Command instance and revocable. Command keeps only its SHA-256. The node sends the credential as a bearer token on every connection (`POST /v1/protocol/messages` and the commands WebSocket, `/v1/protocol/connect`). Nodes that cannot enroll use static tokens from `AGENTUX_COMMAND_NODE_TOKENS` the same way. That has three weaknesses:

- **A copy is enough.** Anyone who copies the credential (a backup, a proxy log, a leaked disk) can act as the node. Nothing ties it to the machine.
- **It crosses every hop.** Every connection carries it, so it is exposed wherever TLS ends.
- **It lives in a file.** It sits in `~/.config/agentux/node.json`. A power loss right after enrollment could wipe it (agentux-core#156, fixed by syncing writes).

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
- **TPM when available.** Where the machine has a TPM 2.0, the key is created in it and cannot be exported. The TPM profile for PCs requires RSA and ECC NIST P-256; EdDSA is in the TCG algorithm registry but not required, and TPMs in use do not offer it. So TPM keys are ECDSA P-256.
- **Without a TPM.** The key is an Ed25519 file, mode 0600, written durably (#156).
- **Signing.** The node signs TLS handshakes with the key. The key itself is never sent.

### Command is the certificate authority for its nodes

- **Enrollment.** The single-use token now authorizes one certificate request (CSR) sent with the enrollment. Command checks the token, records the node and signs the CSR. It returns:
  - the node certificate;
  - its CA certificate, which the node pins with the instance id;
  - its command-signing public key, for [agentux-protocol#26](https://github.com/agentux-os/agentux-protocol/issues/26).

  `require_approval` still applies: an unapproved node has a certificate but is refused until approved.
- **The CA.**
  - A per-instance CA, created at Command's first start and used for nothing else.
  - Its key is a Podman secret by default. With 0030, OpenBao `pki` can hold it, or Command can sign through `transit` so the key never leaves OpenBao.
  - The CA key is part of what the operator backs up with the secrets, not with the database. After a restore, the same CA keeps every issued certificate valid. Losing the CA key means re-enrolling every node, and the backup docs must say so.
- **The certificate.**
  - The identity is a SAN URI, `agentux://<instance-id>/<organization>/<node-id>`, and nothing else is trusted for identity.
  - Lifetime is 30 days.
  - The node renews when a third of the lifetime is left, over its authenticated connection, with a new key each time (an AUXP `node.certificate.renew` with a CSR). Each renewal rotates the key, which bounds how long a key copied without anyone noticing stays useful.
  - **Command records the node's current certificate** (its serial and issue time) and accepts only that one, plus the previous one for a short overlap while a renewal completes. An older certificate for the same URI is refused even before it expires. Without this, a copied key and certificate would stay usable until their own expiry (up to 30 days), whatever the renewals. The issue time, not only the serial, is what is compared, so that after Command is restored from a backup a certificate issued after the backup is still newer than the recorded one.
  - A node offline past expiry re-enrolls with a new token.

### Revocation is Command's own list, checked on every connection

- After the handshake, Command maps the certificate's URI to the node, and refuses it if the node is revoked, unapproved or in another organization, or if the certificate is not the node's current one (above). That is the check it makes on the bearer credential today.
- The current-certificate check matters for a second reason: a revoked node's id may be enrolled again (agentux-command `src/enroll.rs`), and the new node has the same URI. Checking only the URI would let the old node's unexpired certificate act as the new node.
- Revocation therefore takes effect at once, whatever the certificate's lifetime.
- There is no CRL or OCSP: Command is the only party that verifies these certificates. If mesh peers ([agentux#57](https://github.com/agentux-os/agentux/issues/57)) later verify each other's certificates, they need Command's list too; that is part of that decision.

### Command verifies client certificates itself, on the same port

- With its own TLS (agentux-command#120), Command asks for a client certificate but does not require one: rustls `allow_unauthenticated`.
  - Nodes present a certificate.
  - Browsers present none and sign in with OIDC as today.
  - Service tokens keep working for automation.
  - rustls sends the CA's name as a hint (the verifier's default root hint subjects), so a browser offers a certificate only if it has one from Command's CA, and normally shows no prompt.
- The node endpoints (`POST /v1/protocol/messages` and the commands WebSocket `/v1/protocol/connect`) accept a verified node certificate, and during the migration also the bearer credential. The `/v1/nodes/...` routes are operator routes (list, approve, revoke, send a command) and keep OIDC and service tokens.
- **Behind a TLS terminator,** node traffic must reach Command with its own TLS: the terminator passes it through by SNI, under a separate host name for nodes if needed. A terminator that verified certificates and forwarded the identity in a header would put node identity back in the proxy's hands, so it is not supported.

### Migration from bearer credentials

1. A Command release issues certificates at enrollment and renewal, and accepts both certificates and bearer credentials.
2. A node release enrolls with a CSR. Nodes already enrolled get a certificate at their next connection: they authenticate once more with their bearer credential and send a CSR. From then on they connect with the certificate and delete the bearer credential.
3. An organization setting, `nodeAuthentication: certificate`, refuses bearer credentials (enrolled credentials and static `AGENTUX_COMMAND_NODE_TOKENS`) once every node has a certificate. The Office shows which nodes still use one. `AGENTUX_COMMAND_INSECURE_OPEN_NODES` stays a development switch and is refused with this setting.

### Post-quantum

- **Key exchange.** Hybrid X25519MLKEM768 from day one (already in place). This is the urgent part: traffic recorded today could be decrypted later.
- **Authentication.** Ed25519 and P-256 certificates for now. ML-DSA (FIPS 204) is already available in the stack Command and the nodes use: rustls 0.23.46 with aws-lc-rs verifies and signs ML-DSA-44/65/87 in TLS 1.3, rustls-webpki 0.103.16 verifies ML-DSA certificates, and rcgen 0.14 can issue them behind its `aws_lc_rs_unstable` feature. What is missing is wide client and proxy support, and composite certificates (RFC 10073, November 2026) in rustls and webpki. Command's CA and new node keys move to ML-DSA or composite certificates at renewal, with no re-enrollment, once that is settled. A forged handshake needs a quantum computer at the time of the connection, so this can follow.
- **TPM keys** stay P-256 until TPMs offer post-quantum signatures. The TPM 2.0 library specification added ML-DSA in version 1.85 (March 2026), but TPMs that implement it are not common yet. Until then a node can choose between a hardware-bound classical key and a post-quantum file key; that choice is open.

## Consequences

**Easier:**
- A copied file is no longer enough to act as a node once its key is in the TPM. Without a TPM, keys rotate at every renewal.
- Nothing secret crosses the wire after enrollment.
- One identity serves several later decisions: mesh peers ([agentux#57](https://github.com/agentux-os/agentux/issues/57)), signed node events (agentux-protocol#26), and audit ("which node said this" is proven by a key).
- Organizations need no PKI of their own.

**Harder:**
- Command runs a CA. Its key joins the secrets that must be backed up, and its loss means re-enrolling every node.
- Renewal can fail. A node that cannot renew before expiry must re-enroll, so the Office has to show certificates close to expiry.
- TPM support adds a platform dependency (`tpm2` tooling on AgentUX OS, a signing path in the gateway), and a fallback for machines without a TPM.
- Deployments that terminate TLS before Command must pass node traffic through.

**Given up:**
- Using the organization's own PKI for node certificates. It could be added later as an alternative CA, but it is not the default.

## Alternatives considered

- **Keep bearer credentials, rotated often.** Simpler, but a copy still works until the next rotation, and the secret still crosses every hop.
- **Request signatures with a shared secret (HMAC).** Command would have to keep each node's key in a form it can use, instead of a hash: a database leak would hand over every node. Rejected in the analysis that led to this ADR.
- **Asymmetric request signatures instead of mTLS** (HTTP Message Signatures, RFC 9421). They protect each request through proxies, but leave the WebSocket's frames to a custom scheme, and they duplicate what TLS client authentication gives for the connection. Signed commands from Command to nodes are handled separately (agentux-protocol#26).
- **The organization's PKI or OpenBao as the only CA.** That would make every deployment depend on infrastructure a small one does not have. OpenBao stays an option for the CA key (0030).
- **A terminator verifies certificates and forwards the identity.** This puts node identity back in a component Command cannot check.
- **Long-lived certificates with CRL or OCSP.** That means infrastructure to run. Short lifetimes plus Command's own list give immediate revocation without it.

## Open questions

- The TPM signing path in the gateway: PKCS#11 (`tpm2-pkcs11`) or the TSS API directly. How AgentUX OS provisions access for the node's user.
  - *Evidence:* either way the gateway implements rustls' `SigningKey` itself; rustls has no TPM support. `tpm2-pkcs11` adds a token store (an SQLite database or FAPI), a PIN and a C library between the gateway and the TPM. The TSS route uses `tss-esapi` (maintained, on top of the `tpm2-tss` C library) and keeps one key blob, wrapped by the TPM, next to `node.json`. tpm2-tss's udev rules give the `tss` group read and write on `/dev/tpmrm0`, the kernel's resource-managed device.
  - *Recommendation:* the TSS API through `tss-esapi`, with the key created under the storage hierarchy and its wrapped blob written durably. AgentUX OS adds the node's user to the `tss` group. PKCS#11 is worth it only if the same key must also serve other PKCS#11 tools.
- Whether renewal should also be possible over a fresh enrollment-like call when the node's certificate expired a short while ago (a grace period), to spare re-enrollment after a long holiday.
  - *Trade-off:* rustls' WebPKI verifier refuses an expired certificate in the handshake, so a grace period needs a separate renewal call where the node proves possession of the expired certificate's key (a signature over a nonce from Command, with the new CSR). It widens the window in which a stolen key is useful by the grace period, but only for the node's current certificate, which the current-certificate check above already limits.
  - *Recommendation:* allow it, bounded (for example one lifetime, 30 days, after expiry), only for the node's current certificate and a node that is neither revoked nor unapproved, and record it in the audit log. Beyond that, re-enroll.
- The exact AUXP messages and schemas, in agentux-protocol.
