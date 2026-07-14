# Orchestration

How multiple agents are structured and run. Orchestration = **shared
coordination primitives + a library of per-task flows** (#18).

## Two modes of work (#9, #10)

| Ask | Mode |
|---|---|
| Code implementation from a prompt | Structured flow: `flows/feature-implementation.md` |
| Large review / refactor | Aspect-persona flow: `flows/review-and-refactor.md` |
| Research / scraping / analysis / other | Delegate heavily and **adapt** — no fixed pipeline |

Delegate heavily by default (#9); shape the process to the task for
non-structured work.

## A flow is defined by three things (#51)

```
flow = roles + steps + artifact schemas
```

Artifacts are part of a flow's spec, not free-floating. Each hat/role I wear is
a candidate persona and/or flow the harness can stand up on demand (#67).

## In this section

| Doc | Covers |
|---|---|
| [`coordination-primitives.md`](coordination-primitives.md) | Roles, contracts, division of labor, attribution — shared by every flow |
| [`personas.md`](personas.md) | The persona concept: code-aspect and org-role personas |
| [`flows/`](flows/README.md) | The flow library and how to define a new flow |
