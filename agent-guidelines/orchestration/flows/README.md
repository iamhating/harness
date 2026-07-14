# Flow library

Orchestration is a **library of per-task flows** over shared primitives (#18).
Feature implementation is the first; more are added over time (#56).

## How to define a flow (#49, #51)

Every flow specifies three things:

```
flow = roles + steps + artifact schemas
```

- **Roles / personas** — who acts, and the POV they adopt.
- **Steps** — the sequence, including the human's judgment checkpoints.
- **Artifacts** — the documents it produces/consumes, with schemas (#49, #50).
  Workflow-specific artifacts belong to the flow; cross-cutting ones (handoff)
  are shared. See [`../../artifacts/README.md`](../../artifacts/README.md).

## The flows

| Flow | Status | For |
|---|---|---|
| [`feature-implementation.md`](feature-implementation.md) | ✅ Defined | Implementing code from a prompt |
| [`review-and-refactor.md`](review-and-refactor.md) | 🟡 Partial | Large code review / refactor via aspect-personas |
| [`research.md`](research.md) | 🔲 Stub | Research / investigation |
| [`migration.md`](migration.md) | 🔲 Stub | Legacy → new migration, minimal customer impact |

Other hats (PM, project manager, oncall, roadmap) are candidate future flows (#67).
