# Governance

The machinery that makes accountability real. Governance lets me delegate to
agents I'm fully responsible for **without watching every keystroke.**

## The organizing axis: mechanical ↔ judgment

Almost every governance decision routes along one axis — how mechanical vs. how
much judgment a task demands (#86):

| Decision | Mechanical end | Judgment end |
|---|---|---|
| **What to delegate** (#86) | Agents: implementation, scraping | Me: validate, distill, define tests, steer |
| **Which model** (#90) | Small / cheap | Large / capable |
| **How much gating** (#88) | Autonomous | Approval or guardrails |

## The dual-gate principle (#89)

A gated action may proceed if **either** gate is satisfied:

```
Gated action
   ├─ can I define checks + guardrails?  → automate the gate (agents proceed)
   └─ can't / too risky?                 → escalate to human sign-off
```

Guardrails can substitute for a human. This is how oversight **scales**: I
author guardrails once, and only the undefinable cases reach me.

## In this section

| Doc | Covers |
|---|---|
| [`division-of-labor.md`](division-of-labor.md) | What I delegate vs. what I keep |
| [`gates-and-guardrails.md`](gates-and-guardrails.md) | Gated actions, the dual gate, customer-impact |
| [`cost-and-models.md`](cost-and-models.md) | Model tiering by cognitive load |
| [`observability.md`](observability.md) | Traces + artifacts, seeing reasoning, steering, debugging |
