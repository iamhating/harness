# Open questions (for review)

Unresolved decisions surfaced during convergence. Centralized here so provisional
answers don't drift across multiple documents. Each doc that touches these links
back here rather than restating a tentative resolution.

## Q1 — Who defines vs. implements tests? (idea #87)
Tension: I want to "define tests" (#81), but the feature-implementation flow has
evaluators write tests first (#14).

**Provisional resolution:** I set test *intent* and the definition-of-done bar;
evaluators *implement* the tests to that bar, and write them first (TDD).

Status: **confirm on review.** Canonical statement lives in
[`orchestration/flows/feature-implementation.md`](orchestration/flows/feature-implementation.md).

## Q2 — How do the two handoff variants differ? (idea #47)
Agent→agent vs. agent→human handoffs.

**Provisional resolution:** they differ in **both** content/emphasis and format
(agent→human is front-loaded + stark; agent→agent is complete machine-oriented
state).

Status: **confirm on review.** Draft in
[`artifacts/handoff.md`](artifacts/handoff.md).
