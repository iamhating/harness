# Coordination primitives

The reusable governance layer shared by **every** flow, coding or not.

## Roles (#11, #17)

These are **task-agnostic** structural positions. They are described generically
here so any flow (coding or not) can adopt them; each flow names its own concrete
artifacts and deliverables.

| Role | Responsibility (generic) |
|---|---|
| **Planner** | Owns requirements; produces the flow's **requirements/spec artifact** (persisted to a file). |
| **Coordinator** | Sets shared contracts upfront, then steps back. Receives final results and reports to me. Does **not** arbitrate the working loop (#17). |
| **Generator(s)** | Own production of the deliverable. |
| **Evaluator(s)** | Own validation; **never author the deliverable they judge**; independent of both generator and coordinator, so validation stays honest. |

Concrete instances: in the feature flow the planner's artifact is a **PRD**, the
generator writes **production code**, and evaluators write **tests** — see
[`flows/feature-implementation.md`](flows/feature-implementation.md). A research
flow would fill these slots differently.

Roles are structural positions; **personas** (see [`personas.md`](personas.md))
are the points of view agents adopt within them.

## Shared contracts (#20, #21)
The coordinator defines contracts upfront — interfaces, data shapes, file
ownership, naming. Agents build to them and don't silently reinterpret. Mid-flight
changes are negotiated directly between affected agents (see
[`../conduct/communicating-with-agents.md`](../conduct/communicating-with-agents.md)).

## Division of labor — no overlap (#21)
Non-overlapping workstreams; **one writer per file** at a time. If two streams
need the same file, sequence them or assign a single owner. Agents stay in their
lane; out-of-lane work returns to the coordinator.

## Attribution (#22)
Results stay traceable to the producing agent/role; attribution survives
integration.
