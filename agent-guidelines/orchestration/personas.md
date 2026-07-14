# Personas

A **persona** = a point of view + a responsibility + a skillset an agent adopts.
Personas are the unifying orchestration primitive, and they scale across two
altitudes.

## Aspect-based decomposition (#52)

For well-defined tasks, subdivide the task into **aspects** and assign each to an
agent with a distinct persona + its own skills, dividing both responsibility and
context toward a common goal.

Example — large review / refactor (#53): a group of agents, each owning an
aspect:

- Correctness
- Performance
- Human-readability
- (extend as needed)

This generalizes the evaluator personas of the feature flow (#55): persona-per-
aspect is a **reusable pattern**, not a coding-only detail.

## Two altitudes of persona

| Altitude | Personas | Source |
|---|---|---|
| **Code aspects** | correctness, performance, readability, security | #52 |
| **Research aspects** | breadth-scout, deep-diver, skeptic / red-team, synthesizer | (non-coding example) |
| **Org roles** | product manager, project manager, tech lead, oncall, roadmap planner, migration lead | #66 |

The research row shows the pattern is not coding-specific — any well-defined task
decomposes into aspects, each an independent persona.

Same mechanism, different scale. The org-role personas are how the harness
becomes "the organization I don't have" (see [`../01-charter.md`](../01-charter.md)).

## Personas pair with skills (#57)
Different aspects/roles invoke different agent skills. Persona selection implies
skill selection — which ties personas into the skills layer of the feedback loop
(see [`../improvement/tunable-layers.md`](../improvement/tunable-layers.md)).

## Rationale (#54)
This mirrors real software teams: major code is authored and reviewed by multiple
people with different preferences and points of view. Modeling agents on that
reality is deliberate.
