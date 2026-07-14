# Artifacts

Formally-defined document structures the agents produce and consume. Formal
artifacts are the durable, decision-and-communication tier of observability
(#85) — distinct from rough traces.

## Two kinds (#50)

| Kind | Scope | Examples |
|---|---|---|
| **Context-transmission** | Cross-cutting — any flow | Handoff (#46, #47) |
| **Workflow-specific** | Belongs to one flow's spec (#49, #51) | PRD, DoD (feature flow) |

A flow definition includes its artifact schemas (#51); artifacts are not
free-floating.

## Catalog

| Artifact | Status | Purpose |
|---|---|---|
| [`prd.md`](prd.md) | ✅ | Product requirements — source of truth for a feature |
| [`definition-of-done.md`](definition-of-done.md) | ✅ | The test set that fulfills a PRD |
| [`handoff.md`](handoff.md) | ✅ | Transmit context across sessions/agents (two variants) |
| [`research-output.md`](research-output.md) | ✅ | Sourced research/argument with calibrated confidence |
| `rfc.md` | 🔲 stub | Proposal / decision record (#85) |
| `design-doc.md` | 🔲 stub | Implementation design (#85) |
| `role-scorecard.md` | 🔲 stub | Per-hat evaluation + progression tracking (#76, #77) |
