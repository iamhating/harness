# Observability, steering, and debugging

Because I keep accountability while delegating execution, I must be able to
**see, steer, and debug** what the agent teams do.

## Two tiers of observability (#83)

| Tier | What | Purpose |
|---|---|---|
| 🔍 **Rough traces** | Sub-agents' lines of reasoning, real-time (#84) | Spot-checking & debugging — occasional, on demand (#39) |
| 📄 **Formal artifacts** | PRDs, RFCs, design docs, DoDs, handoffs (#85) | Decisions, communication, durable record |

*Traces are for trust and debugging; artifacts are for decisions and
communication.*

## What I need to observe

- A **structured way to observe the decisions** a team of agents made for a
  task (#38).
- The ability to **debug** agent decisions/behavior during or after a run (#39).
- Sub-agents' **lines of reasoning**, so I can occasionally check them (#84).
- **Knowledge & visibility gaps** surfaced, not hidden (#62).

## Steering

- I must be able to **steer agents mid-task** — redirect work in flight (#40).

## Instrumenting me (growth)

Observability also serves my own growth: to evaluate my ability per hat (#76)
and track progression over time (#77), the harness must capture my decisions
and role-performance, not only the agents'. See
[`../improvement/tunable-layers.md`](../improvement/tunable-layers.md).
