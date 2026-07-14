# Flow: large review / refactor (aspect-persona) — PARTIAL

Status: 🟡 partial — the pattern is clear; steps/artifacts need refinement on a
later pass.

## Idea
For large code review or refactor, stand up a **group of agents, each owning an
aspect** via a distinct persona (#52, #53). This mirrors real teams reviewing
major code from multiple points of view (#54).

## Aspects (personas)
- Correctness
- Performance
- Human-readability
- (extend: security, API design, test coverage, …)

Each persona brings its own skills (#57) and reviews/refactors only its aspect,
dividing responsibility and context. Findings are attributed per persona (#22)
and integrated by the coordinator.

## TODO (later pass)
- Define the steps (parallel review → integrate → resolve conflicts between
  aspects → revise).
- Define artifacts (per-aspect findings doc; consolidated review/refactor
  report).
- Decide the human checkpoint (which aspect conflicts need my judgment).
