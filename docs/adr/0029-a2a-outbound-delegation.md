# 0029. Outbound A2A delegation is a Command-run workflow step

- **Status:** Accepted
- **Date:** 2026-12-08
- **Relates to:** [agentux-command#71](https://github.com/agentux-os/agentux-command/issues/71); within [0025](0025-a2a-at-command-edge.md), [0020](0020-command-workflows-without-temporal.md) and [0027](0027-command-single-host-production.md)

## Context

[0025](0025-a2a-at-command-edge.md) puts A2A at Command's edge in both directions. It fixes the outbound boundary:
- only peers an administrator registered;
- HTTPS only, with DNS-rebinding and SSRF controls;
- per-peer credentials;
- a minimized prompt;
- remote results kept as evidence, never commands;
- for an interrupted remote task, one `CancelTask` and then reconciliation.

The inbound half is implemented ([agentux-command#105](https://github.com/agentux-os/agentux-command/pull/105)): skills are listed in the published definition under `a2a.skills`.

0025 leaves the shape open. It does not say:
- where peers are registered, or by whom;
- where their credentials live;
- how a workflow names a delegation;
- what crosses the boundary;
- how a delegation survives a Command restart;
- what happens to the result afterwards.

Command already has the pieces to build on:
- **Workflow steps:** each step has a `kind`. `agent` steps run on a node. `gate` steps wait for a decision. Any other kind completes at once.
- **Run engine:** runs advance on a periodic tick from durable state ([0020](0020-command-workflows-without-temporal.md)).
- **Notification-channel secrets:** a channel is declared in the definition by a secret name. The secret itself is a file in an operator-configured directory, read at each send, so replacing the file rotates the secret without a restart.

## Decision

### Peers are part of the published definition

- **Declaration.** A peer is declared in the definition, under `a2a.peers`. It is reviewed and published like the rest of the organization: whoever may publish a definition (`organization.publish`) is the administrator 0025 requires. A peer has:
  - an `id`;
  - an `https` `url` (A2A endpoint);
  - the `skills` of that peer the organization may call;
  - a `secret` name;
  - when the peer is internal, an `allowed_cidrs` list.
- **Credentials.** The credential is not in the definition. It is a file named by `secret` in `AGENTUX_COMMAND_A2A_SECRETS_DIR`, as notification channels do. The same rules apply: read at each use, safe names only, never logged, never sent to a node.
  - The file holds the value sent as `Authorization: Bearer`.
  - Other authentication schemes are out of scope until a peer needs one.
- **Validation at publish.** Publishing refuses a peer that 0025 forbids:
  - a URL that is not `https`;
  - a URL with credentials, a query or a fragment;
  - an IP literal instead of a hostname;
  - a port other than 443, unless `port` is set explicitly;
  - an `allowed_cidrs` entry that is or overlaps loopback, link-local, multicast, unspecified or the cloud metadata ranges.
- **Agent Cards.** Command does not fetch a peer's Agent Card to decide where to send anything. Routing uses the registered URL only. A card may be fetched to show an operator what the peer claims, but nothing in it is trusted.

### A `delegate` step kind

A workflow step with `"kind": "delegate"` names a `peer_id`, one of that peer's enabled `skill_id`s, and the text to send:

```json
{ "id": "triage", "kind": "delegate", "peer_id": "vendor-support",
  "skill_id": "triage-ticket", "instructions": "Classify the reported problem.",
  "send_input": true, "timeout_minutes": 60, "next": ["implement"] }
```

**What is sent.** Only `instructions`, plus the run's prompt when `send_input` is true, as text parts. Nothing else crosses the boundary:
- no repository URL;
- no node name or path;
- no operator, token or other step's output;
- no files.

Artifacts are out of scope until a reference-based transfer is designed.

**Where it runs.** Command runs the step itself. No node is involved, and node policy has nothing to decide, because nothing runs on a machine. A gate before the step is how an organization requires a person to approve sending data out.

**Turning it on.** The step runs only on a server where outbound A2A is on (`AGENTUX_COMMAND_A2A_OUTBOUND=on`), separately from inbound. Elsewhere it fails with a clear reason instead of completing silently as an unknown kind does today. Publishing a definition with `delegate` steps does not require the switch: the definition may be shared by servers configured differently.

### How the step runs

The step is a small state machine on the run's durable step record, advanced by the engine's tick. It never holds a request open across ticks.

1. **`sending`.** The step records a `messageId` derived from the run and step ids, then calls `SendMessage` with `returnImmediately: true`.
   - **Retries:** a transport failure is retried on later ticks with the same `messageId`, up to the step's deadline. A2A does not require peers to deduplicate, so a peer that does not may run the request twice; the audit trail records each attempt.
   - **Answer is a direct `Message`:** it completes the step at once (0025).
   - **Answer is a `Task`:** the step stores the remote task and context ids and moves to `waiting`.
2. **`waiting`.** On each tick due, the step calls `GetTask`, with backoff from 15 seconds up to 5 minutes.
   - `completed` completes the step.
   - `failed` and `rejected` fail it.
   - `canceled` fails it, unless Command asked for the cancel.
   - `input-required` and `auth-required` are handled as 0025 says: one `CancelTask`, then reconciliation, and the step fails with "the peer asked for an interaction AgentUX does not support".
3. **Deadline.** `timeout_minutes` defaults to 60 and has a maximum of 1440. At the deadline, or when an operator cancels the run, the step sends `CancelTask` and becomes `cancel_pending`. Reconciliation follows 0025: bounded `GetTask` checks, then, if nothing terminal is confirmed, an unresolved delegation that operators can see and an alert. A local failure never marks the remote task terminal.

**What the run engine sees.** Retries stay inside the step, so the run fails only when the step fails. A failed delegation fails the run like any failed step, and an operator may resume it (a resume sends a new message, with a new `messageId`).

**The connection.** Each call resolves the peer's hostname, checks every address and connects to one that passed, with TLS verified against the registered hostname. This follows the 0025 rules: no redirects, and no pooled connection that could re-resolve to an address nobody checked. On the single production host ([0027](0027-command-single-host-production.md)), the deployment bundle also restricts Command's egress, so a resolver or proxy change cannot bypass these checks.

### What comes back

The remote result is kept as evidence on the step:
- the text parts of the final message or artifacts, up to 64 KiB in total, truncated with a marker beyond that;
- the media types and names of any other parts, which are not fetched;
- the peer and remote task id.

Operators see it in the run. It is audited with the peer, skill and remote task id, but not its text.

The evidence is not passed to later steps, which keeps remote content from becoming instructions to an agent on a node. A later decision may let a step opt in to receive it as marked, untrusted input.

### Audit and limits

- **Audit events:** `a2a.delegation.sent`, `a2a.delegation.completed`, `a2a.delegation.failed`, `a2a.delegation.cancel_requested` and `a2a.delegation.unresolved`. They carry the run, step, peer, skill and remote task ids. They never carry instructions, input or results.
- **Concurrency limit:** delegations in flight are capped per organization at `AGENTUX_COMMAND_A2A_MAX_DELEGATIONS` (default 10). A step over the cap waits in `sending` without calling the peer.
- **Timeouts:** connection 10 seconds, request 30 seconds.
- **Response size:** at most 1 MiB, larger answers are refused.

## Consequences

- **Review:** whoever reviews a definition sees exactly which outside services it can reach, and with which skills. Changing a peer is a reviewed publication, not a runtime setting.
- **Secrets:** credentials stay out of the definition and its history, and they rotate like channel secrets.
- **Restarts:** a delegation survives a Command restart because its state is the run's own record. The price is that an answer is noticed on the next poll, not at once. Streaming and push stay out, as in 0025.
- **Results:** without evidence passed to later steps, a delegation is most useful at the end of a workflow or before a gate where a person reads it. Feeding remote output to an agent needs its own decision.
- **Duplicates:** a peer that does not deduplicate `messageId` may receive the same task twice after a transport failure. The audit trail shows it.

## Alternatives considered

- **Peers as a runtime registry with their own API:** this is faster to change, but a change to what an organization can reach would bypass the review that publication gives. Command has no per-organization settings outside the definition today, and adding a second source of truth for egress is the riskier path.
- **Credentials in the definition:** they would be kept in every definition version and shown to anyone who can read the organization. Rejected.
- **The node makes the call:** nodes would need network egress to arbitrary peers and the peer credentials, crossing the boundary 0025 and [0024](0024-agent-sandbox-security-boundaries.md) draw. Rejected.
- **A blocking call held for the whole remote task:** a remote task can take hours, and Command restarts. Polling from durable state matches how runs already advance.
- **Passing the result to the next agent step now:** this is the most useful option, and the one most open to prompt injection from a third party. Deferred to its own decision.
