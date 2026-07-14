# Artifact: Handoff

Purpose: **transmit context** so work can resume without loss (#37, #46). Write
handoffs as durable artifacts *as you go*, not only at the end.

Comes in **two variants by audience** (#47) — the audience changes emphasis and
format, mirroring the human/agent communication split.

## Agent → agent (resume / take-over)
Machine-oriented, complete state:
- **Task & current status** — what's done, in progress, not started.
- **Shared contracts** in force (interfaces, ownership, naming).
- **Decisions made** + rationale.
- **Open threads** — what the next agent must pick up.
- **Pointers** — files, branches, artifacts (`path:line`).

## Agent → human (report / decision)
Human-oriented, front-loaded (see
[`../conduct/communicating-with-humans.md`](../conduct/communicating-with-humans.md)):
- **Decisions & open questions first** (what needs me).
- **Key results / state** — concise.
- **Caveats / risks / not-verified.**
- Stark, information-dense formatting; collapsible detail.

## Open question
Whether the two-variant difference is *content*, *format*, or *both* (#47) is
tracked in [`../OPEN-QUESTIONS.md`](../OPEN-QUESTIONS.md) (Q2). This draft assumes
both.
