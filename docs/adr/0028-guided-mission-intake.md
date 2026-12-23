# 0028. Guided mission intake starts as a form, without a model

- **Status:** Accepted
- **Date:** 2026-12-08
- **Relates to:** [agentux-apps#20](https://github.com/agentux-os/agentux-apps/issues/20) (guided mission intake), [agentux-desktop#85](https://github.com/agentux-os/agentux-desktop/issues/85) (its single-computer counterpart), [0020](0020-command-workflows-without-temporal.md) and [0022](0022-core-command-responsibility-boundary.md)

## Context

Operators who are not developers need to turn an outcome they can describe into a mission request they can check before anything starts. In Command, a mission run is started from a mission of the organization's newest published definition, whose workflow fixes the steps (agent, gate, action). The run takes the same inputs for every mission: `missionId`, `repository`, `prompt`, an optional `title` and an optional `nodeId`. Placement then picks a node from what nodes report (online, command connection open, not draining, required harnesses installed and signed in).

So an intake never invents a mission. It chooses one the organization defined and fills in those inputs. A goal no defined mission covers is reported as such.

What reads the operator's everyday language was left open, with three options:

1. **A node's agent**: Command asks a designated node's helper agent to draft the proposal.
2. **A provider configured in Command**: an organization-level model credential, used only for intake.
3. **No model**: a guided form driven by what the definition declares (mission names, areas, owners, success criteria, workflow steps, gates, node requirements).

Whatever is chosen, option 3 is needed: it is the fallback when an interpreter is unavailable.

## Decision

Intake starts as **option 3, a guided form with no model**. Option 1 is the next step, layered on the same proposal.

- **Choosing:** the form lists the organization's missions by their names, areas and success criteria in plain words, and finds them by words from the operator's goal (matching names, areas and criteria, no interpretation). The operator picks one, or is told that none fits and that an organization editor (`organization.edit`) can add one.
- **Filling in:** the form asks only what a run takes. It asks what should be done (the `prompt`), in which repository, a title, and whether Command should choose the node or the operator names one.
- **The proposal:** before anything is sent, a review states in plain language:
  - the steps the workflow will take, including what an agent does, who approves at each gate (the gate's policy and required permissions), and what is only recorded;
  - the target nodes as Command knows them, eligible or not, with the reason (offline, no command connection, draining, missing or signed-out harness);
  - the access it takes (`node.command` to start it, `approval.decide` at gates);
  - the prerequisites still missing.
- **Starting:** nothing is submitted until the operator confirms the proposal. A request that is not allowed (no `node.command`, no published definition, no mission) is explained and creates nothing. Command still decides placement, node policy and gates; the review is a preview of the same rules. After starting, the run opens in the mission workspace's timeline.
- **Privacy and cost:** the goal text goes only to the organization's own Command, as the run's `prompt`, exactly as today. Intake has no model cost.

**When option 1 comes:** the node's agent only drafts the same proposal, which the operator reviews and confirms through the same form. When no designated node is online, the form is what remains. That step needs its own AUXP method and capability, and it decides which goal text reaches which node.

## Consequences

- Intake ships now, without a new provider, secret or protocol change, and behaves predictably. It works offline from any model.
- It cannot understand free text: an operator still has to recognise the right mission among those listed. Good mission names, areas and success criteria in the definition matter more.
- The review duplicates Command's placement rules to preview them. Command stays the authority, and the review says so; a difference shows up as a run that waits, with Command's reason.
- Adding option 1 later changes only who fills the form, not what is submitted or confirmed.

## Alternatives considered

- **A node's agent first**: no new provider in Command, but every intake depends on a node being online and on a new AUXP method and capability in protocol, Core and Command. The form is needed as its fallback anyway, so it comes first.
- **A provider configured in Command**: simple to reach, but it adds a model provider, an organization secret and rules for what goal text leaves the organization to Command, which today holds no model ([0022](0022-core-command-responsibility-boundary.md): Core executes, Command orchestrates).

## Amendment: Agent-assisted drafting (option 1)

- **Date:** 2026-12-23
- **Issue:** [agentux#55](https://github.com/agentux-os/agentux/issues/55)

When an organization designates at least one node for intake drafting, an operator may ask that node's agent to draft the same guided intake proposal. The plain form remains unchanged and is the fallback whenever drafting is unavailable.

- **Designated nodes and governance:** Drafting nodes are listed explicitly in the organization's published definition under `organization.intake.drafting_nodes` (array of node IDs referencing `nodes`). Only editors holding `organization.edit` / `organization.publish` (with review approval when `publication_policy` is `review-required`) may change that list. Each node's local policy (`/etc/agentux/node-policy.yaml`, `commands.intake.draft`, default `allow`) stays authoritative: a node that denies `intake.draft` does not advertise `intake.draft.v1` and refuses requests.
- **Goal text privacy and retention:** The operator's goal text is sent only to an online designated node of the caller's own organization — never to an undesignated node or another organization. Command does not persist goal text in PostgreSQL and never writes goal text to the audit trail or server logs by default.
- **What the drafting agent sees:** Only the bounded operator goal (at most 4,000 characters), the organization's startable published missions (`id`, `name`, `area`, `successCriteria`, `requiredHarnesses`), optional declared `organization.intake.repositories`, and the organization's online node IDs (names only). Never other organizations' data, secrets, worktrees, tools, or repository access: drafting runs through the node's read-only helper path.
- **Limits and timeout:** Per-operator rate limit of 10 drafts per minute, per-organization rate limit of 30 drafts per minute, a 45-second end-to-end timeout at Command, and a 35-second agent timeout on the node. On unavailability, refusal, timeout, or rate limit, Command returns a clear reason and the Console keeps the plain guided form usable.
- **Audit:** Every drafting attempt records an `intake.draft` audit entry with the actor, organization, designated node ID (if selected), outcome (`drafted`, `no_mission_fits`, `unavailable`, `timeout`, `refused`, `rate_limited`), and matched `missionId` (when drafted) — never the goal text.
- **Confirmation invariant unchanged:** A draft only fills the Console's form fields and marks them as agent-filled. Nothing is submitted until the operator reviews and confirms the proposal.
