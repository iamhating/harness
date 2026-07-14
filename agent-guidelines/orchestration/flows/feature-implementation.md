# Flow: feature implementation (PRD → DoD → TDD)

Use **only** for implementing code from a prompt. Other work uses delegation +
adaptation (see [`README.md`](README.md)).

## Roles
Planner · Coordinator · Generator(s) · Evaluator(s). See
[`../coordination-primitives.md`](../coordination-primitives.md).

- **Evaluators never write production code** (#15); they write tests and assess.
  They are independent of both the generator (never evaluate code they wrote) and
  the coordinator, so validation stays honest.
- Evaluators use multiple **personas** (#55): correctness & tests · spec
  adherence (vs. the PRD) · code quality & standards · security & risk.

## Steps

1. **PRD** (#12) — the planner writes the Product Requirements Document and
   **persists it to a file**; it is the source of truth. Planning must include a
   customer-impact assessment (per the canonical rule in
   [`../../governance/gates-and-guardrails.md`](../../governance/gates-and-guardrails.md)).
   See [`../../artifacts/prd.md`](../../artifacts/prd.md).
2. **Negotiate the Definition of Done** (#13) — generator(s) and evaluator(s)
   agree a **DoD**: the tests that must pass to fulfill the PRD. Must be
   extensive: all happy paths + all error cases + documented peculiarities.
   Customer impact **raises the done-bar** (canonical rule, #93). See
   [`../../artifacts/definition-of-done.md`](../../artifacts/definition-of-done.md).
3. **TDD** (#14):
   - Evaluator(s) **write the tests first** (to the DoD/PRD).
   - Generator(s) **implement to the PRD** until tests pass.
   - Evaluator(s) **validate against the PRD** and drive the revise →
     re-evaluate loop **directly** with the generator (peer-to-peer; coordinator
     not in the loop, #16), until sign-off or a cap is reached.
4. **Report** — the coordinator consolidates final results and reports to me.

## Human's role in this flow (#81)
I set **test intent** and the **DoD bar**; I validate the plan/PRD and
assumptions. Evaluators implement the tests to that bar. The precise
definer-vs-implementer boundary (#87) is an open question — see
[`../../OPEN-QUESTIONS.md`](../../OPEN-QUESTIONS.md) (Q1, canonical).
