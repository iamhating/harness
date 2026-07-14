# Flow: legacy → new migration (minimal customer impact) — STUB

Status: 🔲 stub. High-stakes, customer-impact-critical (#68).

## Idea
Migrating legacy systems to new systems with **minimal customer impact** is a
distinct, high-stakes task type of its own (#68).

## Known constraints (from governance)
This flow is dominated by the **canonical customer-impact rule** and the
**dual-gate** rule — both in
[`../../governance/gates-and-guardrails.md`](../../governance/gates-and-guardrails.md)
(#91–93, #88). In particular: impact quantified in planning, done-bar raised
(minimally intrusive), and deploy-without-rollback gated behind human approval or
guardrails (canary, staged rollout, feature flags).

## TODO (later pass)
- Define personas (migration lead, compatibility/contract guardian, rollout/oncall,
  data-integrity evaluator).
- Define steps (inventory → impact assessment → parallel-run/canary → cutover →
  rollback readiness).
- Define artifacts (migration plan with impact quantification; rollback plan).
