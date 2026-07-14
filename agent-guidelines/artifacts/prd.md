# Artifact: PRD (Product Requirements Document)

Owner: **planner** (#12). **Always persisted to a file** — never ephemeral. It
is the source of truth for what a feature must do.

## Required structure

- **Summary** — what the feature is, in one paragraph.
- **Goals / non-goals** — what's in scope and explicitly out.
- **Requirements** — the behaviors the feature must deliver.
- **Customer-impact assessment** — required. Follow the canonical rule in
  [`../governance/gates-and-guardrails.md`](../governance/gates-and-guardrails.md)
  (identify + quantify impact; #92).
- **Constraints** — including "minimally intrusive to users" where impact is
  non-trivial (per the canonical customer-impact rule, #93).
- **Open questions / assumptions.**

Consumed by the DoD negotiation (see
[`definition-of-done.md`](definition-of-done.md)).
