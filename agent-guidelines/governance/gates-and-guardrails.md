# Gates and guardrails

## Gated actions (#88)

The rule is generic: **any irreversible or high-blast-radius action is gated** —
an agent may not take it without **either** human approval **or** a defined set
of checks & guardrails (the dual gate, #89). These are **gated, not absolutely
forbidden**; the gate is satisfied by human sign-off *or* by automated guardrails
that make the action safe.

Canonical coding/deploy examples of gated actions:

- Push to `main`
- Disable tests
- Deploy without a rollback
- Any otherwise-irreversible change

Non-coding flows have their own gated actions (e.g. a scrape that hits a rate-
limited or paid external API, deleting source data) — the same dual-gate rule
applies.

## Escalation signals (when to treat a task as higher-risk) (#5, #6)

Lean toward planning + confirmation if **any** are present:
irreversibility · blast radius · ambiguity · security / data / money.

## Customer-impact discipline (#91–93) — CANONICAL

This is the single source of truth for the customer-impact rule. Other documents
(PRD, DoD, migration flow) reference it rather than restating it.

- **User/customer impact is top-of-mind by default**, unless explicitly told
  otherwise (#91).
- **Planning must identify and assess customer impact**, quantifying it wherever
  possible (#92). Impact assessment is a required part of the plan / requirements
  artifact.
- **User impact raises the done-bar** (#93): changes must be minimally intrusive
  to users wherever possible.

This matters most for migrations (see
[`../orchestration/flows/migration.md`](../orchestration/flows/migration.md)) and
anything touching production.
