# 0027. AgentUX Command runs on one host in production

- **Status:** Accepted
- **Date:** 2026-12-07
- **Relates to:** [agentux-command#55](https://github.com/agentux-os/agentux-command/issues/55) (high-availability target), the production support profile from [agentux-command#49](https://github.com/agentux-os/agentux-command/issues/49) (`docs/production-readiness.md`), capacity measurement in [agentux-command#52](https://github.com/agentux-os/agentux-command/issues/52), [0020](0020-command-workflows-without-temporal.md) and [0022](0022-core-command-responsibility-boundary.md)

## Context

AgentUX Command ships as a single-host Podman bundle (`deploy/` in agentux-command): one Command process, its PostgreSQL, and optional object store and NATS, all in one failure domain. Before this ADR, it was undecided whether that bundle is the supported production topology or whether Command needs several instances and database failover.

The production support profile (`docs/production-readiness.md`, agentux-command#49) sets these objectives:

| Objective | Target |
|---|---|
| Availability | At least 99.5% successful `/readyz` per calendar month, probed every minute (an error budget of 3 h 36 min in a 30-day month) |
| Recovery point (RPO) | At most 24 h of committed state lost, given daily backups and a recoverable off-host copy |
| Recovery time (RTO) | `/readyz` 200 and a passing `agentux-command check` within 8 h of declaring a host or database recovery incident |

All three are still unqualified in a real deployment.

What the code already guarantees, and what it does not:

- **Durable state and transitions:** mission transitions are saved with a revision check (`mission_runs.revision`), so a retried or concurrent tick cannot apply a transition twice. The event webhook outbox takes a PostgreSQL advisory lock per schema, so one delivery worker runs at a time.
- **Node connections:** nodes keep an ordered outbox, reconnect with backoff, and replay unacknowledged events on reconnect. Command acknowledges only what it has committed, and an expired cursor is recovered with an atomic node snapshot checkpoint (AUXP ADR 0016, agentux-command#89).
- **What is per process:** the node command hub, the WebSocket connections and the answers it caches, lives in one process's memory. A second Command instance cannot send a command to a node connected to the first, so the bundle is neither designed nor tested for more than one instance.

## Decision

The supported production topology is **one Command instance on one host**, with PostgreSQL either in the bundle or as a managed service. Command runs as exactly one instance per database. High availability is out of scope for now: the 99.5% / 24 h / 8 h objectives are reachable by restarting, restoring and reconnecting, without a second instance.

### Failure model

| Failure | What happens | Recovery | Data |
|---|---|---|---|
| Command process crashes or hangs | `/livez` fails; the Quadlet restarts the container. Nodes lose their WebSocket and reconnect with backoff; operators' requests fail until `/readyz` is 200 | Automatic, typically within a minute | None lost: transitions and events were committed or not. On reconnect each node replays from Command's durable cursor, and a run whose `run.start` had no saved answer gets the same command id again, which the node deduplicates |
| Host lost (hardware, OS, disk) | Command, and the bundled PostgreSQL if used, are down. Nodes keep working locally and queue events | Provision a host, restore the latest backup (`deploy/scripts/restore.sh`), start the bundle at the same URL; within the 8 h RTO | Up to the last backup (RPO 24 h). Node events after that backup are replayed from the node outbox if the node still holds them; otherwise the node answers `cursor_expired` and Command takes a snapshot checkpoint, recording the history gap instead of inventing it. Mission runs, schedules, definitions and operator changes made after the backup are lost and must be redone |
| PostgreSQL restarts or a managed database fails over | `/readyz` reports not ready; in-flight transactions fail and nothing partial is committed. Node events that failed to commit are not acknowledged | The connection pool reconnects when the database is reachable again; no Command restart is needed | None beyond what the database itself loses in its failover. A node replays what Command had not acknowledged |
| A node is offline for a long time | Its runs wait; placement chooses other eligible nodes for new runs | The node reconnects and replays; an expired cursor is recovered with a snapshot checkpoint | Activity inside a recorded history gap is reported as missing, not reconstructed |

### Limits of this topology

- Planned upgrades are downtime: they run in a maintenance window after a verified backup, and that downtime counts against the 99.5% budget.
- Command must not be scaled horizontally. Running two instances against one database splits the node connections between processes; commands sent through the wrong instance answer "not connected".
- Capacity is whatever one host measures (agentux-command#52). Until it is measured, the profile claims no capacity.

### When to revisit

Reopen this decision, and design high availability, when any of these holds:

- The measured availability misses 99.5% in two consecutive months for reasons a second instance would have avoided (host or process loss rather than shared dependencies).
- A supported customer needs a stricter objective: availability above 99.5%, RTO under 1 h, or RPO under 1 h.
- The capacity measured in agentux-command#52 for the supported profile no longer fits one host.

### Path to more than one instance

When the decision is reopened, the known work is:

1. **Node routing:** route each node's commands to the instance holding its WebSocket, either with a shared broker (the bundle already carries NATS) or a node-to-instance directory in PostgreSQL, and move the hub's cached answers into the database.
2. **Ownership:** keep one owner for background work. Run the mission scheduler and schedule firing under a PostgreSQL advisory lock, as the outbox does today; transitions are already revision-checked.
3. **Database:** use PostgreSQL with synchronous replication and automatic failover, plus continuous WAL archiving for an RPO of minutes.
4. **Proof:** add failover tests that kill an instance and fail the database over mid-mission, and show no duplicate transitions or lost durable events.

## Consequences

- **Easier:** operators run one well-defined bundle. Recovery is a restart or a restore that is already scripted and exercised in CI (`restore-drill`).
- **Harder:** every host loss costs up to the RTO and up to the RPO of operator-side changes. The objectives are modest on purpose.
- **Given up:** zero-downtime upgrades and transparent failover, until a trigger above reopens this decision.

## Alternatives considered

- **High availability now:** several Command instances behind a load balancer with a replicated PostgreSQL. Not chosen. The stated objectives do not need it, capacity is unmeasured, and the per-process node hub would need routing work that only pays off once a revisit trigger appears.
- **Active-passive with a warm standby host:** a second host with a replica database and Command stopped. Not chosen yet. It shortens the RTO, but the current 8 h target does not justify a second host per deployment; it is the first step if the RTO trigger appears.
