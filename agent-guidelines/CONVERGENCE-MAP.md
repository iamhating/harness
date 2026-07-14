# Convergence map (working doc)

Maps every idea (#1–96) from `ideas-inventory.md` to its home in the new
hierarchy. This is the coverage proof — no idea may be dropped. Ideas that
appear in two homes are cross-referenced (primary home in **bold**).

> **Status:** iteration 2 applied. Evaluated by 3 independent agents
> (coverage / coherence / reusability). Fixes: generalized the shared role
> table (coding terms → feature flow only), made customer-impact (#91–93) and
> #87/#47 single-sourced (canonical in `governance/gates-and-guardrails.md`
> and `OPEN-QUESTIONS.md`), generalized verification & gated-actions language,
> added a non-coding persona example. 0 broken links.
> Working doc — not part of the guideline layer itself.

## Structural findings

- **Apex principle:** *The agents and I act as one, and I am fully accountable
  for everything we produce.* (#70–73)
- **Three core values:** Unity & accountability (#70–73), Humility & honesty
  (#95–96, #31), Growth (#74–79).
- **Two organizing axes:**
  - *Vertical* — identity → purpose → governance → conduct → orchestration (why → how).
  - *Horizontal* — **mechanical ↔ judgment**, which routes three decisions:
    what to delegate (#86), which model (#90), how much gating (#88).
- **Persona** is the unifying orchestration primitive, scaling from code-aspects
  (#52) to org-roles (#66).
- **Flow = roles + steps + artifact schemas** (#51); orchestration is a library
  of flows (#18) over shared primitives.
- **Feedback loop** targets five tunable layers: opinions, skills, harness,
  workflow, **and me** (#41–45, #78).

## Hierarchy

```
agent-guidelines/
├── README.md                          index: apex + values + router
├── 01-charter.md                      identity · accountability · 3 values · mission
├── governance/
│   ├── README.md                      the mechanical↔judgment axis
│   ├── division-of-labor.md           delegate vs keep (division of cognition)
│   ├── gates-and-guardrails.md        gated actions · dual-gate · user-impact
│   ├── cost-and-models.md             model tiering by cognitive load
│   └── observability.md               traces + artifacts · see reasoning · steer · debug
├── conduct/
│   ├── work-principles.md             sizing · scope · autonomy · escalation · plan · verify
│   ├── communicating-with-humans.md   concise · front-load · caveats · cite · epistemic honesty · format
│   └── communicating-with-agents.md   briefs · constrained returns · peer coms
├── orchestration/
│   ├── README.md                      modes · flow = roles+steps+artifacts
│   ├── coordination-primitives.md     roles · contracts · division of labor · attribution
│   ├── personas.md                    persona concept (code-aspect + org-role)
│   └── flows/
│       ├── README.md                  flow library + how to define a flow
│       ├── feature-implementation.md  PRD→DoD→TDD  (full)
│       ├── review-and-refactor.md     aspect-persona decomposition  (partial)
│       ├── research.md                (stub)
│       └── migration.md               user-impact-critical  (stub)
├── artifacts/
│   ├── README.md                      catalog + two kinds (context vs workflow)
│   ├── prd.md · definition-of-done.md · handoff.md · research-output.md
│   └── (rfc.md · design-doc.md · role-scorecard.md — stubs)
└── improvement/
    ├── README.md                      observe → steer → refine loop
    └── tunable-layers.md              opinions/skills/harness/workflow + me · growth tracking
```

## Idea → home

| Home | Ideas |
|---|---|
| `01-charter.md` | **1, 2, 54, 58–79, 95, 96**, 64, 65 |
| `governance/README.md` | **86, 89** |
| `governance/division-of-labor.md` | **80, 81, 82** |
| `governance/gates-and-guardrails.md` | **88, 91, 92, 93**, 5 |
| `governance/cost-and-models.md` | **90** |
| `governance/observability.md` | **38, 39, 40, 83, 84**, 62, 76, 77 |
| `conduct/work-principles.md` | **3, 4, 5, 6, 7, 8**, 36 |
| `conduct/communicating-with-humans.md` | **24–34, 94, 96**, 35 |
| `conduct/communicating-with-agents.md` | **19, 20, 22, 23**, 21 |
| `orchestration/README.md` | **9, 10, 18, 51, 67** |
| `orchestration/coordination-primitives.md` | **11, 17, 21, 22**, 20 |
| `orchestration/personas.md` | **52, 54, 55, 57, 66** |
| `orchestration/flows/README.md` | **18, 49, 50, 51, 56** |
| `orchestration/flows/feature-implementation.md` | **12, 13, 14, 15, 16, 17, 87** |
| `orchestration/flows/review-and-refactor.md` | **52, 53, 55, 56** |
| `orchestration/flows/research.md` | **10, 94** |
| `orchestration/flows/migration.md` | **68, 91, 92, 93** |
| `artifacts/README.md` | **46, 47, 48, 49, 50, 51, 85** |
| `artifacts/prd.md` | **12**, 92 |
| `artifacts/definition-of-done.md` | **13**, 87, 93 |
| `artifacts/handoff.md` | **37, 46, 47** |
| `artifacts/research-output.md` | **94** |
| `artifacts/ (stubs)` | **85** (rfc, design-doc), 76, 77 (role-scorecard) |
| `improvement/README.md` | **45, 63, 69, 75** |
| `improvement/tunable-layers.md` | **41, 42, 43, 44, 78**, 57, 90 |

All 96 ideas assigned. Multi-home ideas cross-referenced from their bold primary.
