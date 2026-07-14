# Artifact: Definition of Done (DoD)

Negotiated by **generator(s) + evaluator(s)** (#13). Describes the **tests that
must pass** to fulfill the PRD.

## Requirements

- **Extensive** (#13): cover **all happy paths** and **all error cases**.
- **Document important behaviors or peculiarities** the tests encode.
- Reflect the **raised done-bar** when customer impact is non-trivial (see the
  canonical rule in
  [`../governance/gates-and-guardrails.md`](../governance/gates-and-guardrails.md), #93).

## Ownership split
I set the **test intent / bar**; evaluators **implement** the tests to it, and
write them **first** (TDD, #14). The definer-vs-implementer question (#87) is
tracked in [`../OPEN-QUESTIONS.md`](../OPEN-QUESTIONS.md) (Q1).
