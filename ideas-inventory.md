# Ideas inventory

Flat, running braindump of every idea about how to interact with, manage, and
run agents. **No structure pressure** — capture first, cluster later. Each entry
is one line + a rough provisional tag. Tags are disposable; they exist only to
make the eventual affinity/clustering pass easier.

The guiding principle is expected to *emerge* from clusters once the pile is
full — do not force a taxonomy yet.

---

## Provisional tags (will change)

- `[ethos]` — values, standards, how agents represent me
- `[interact]` — how I interact with / steer agents
- `[manage]` — how I oversee, checkpoint, stay in/out of the loop
- `[work]` — how a single agent approaches a task
- `[comms-H]` — agent → human communication
- `[comms-A]` — agent ↔ agent communication
- `[orch]` — roles, flows, coordination of multiple agents
- `[govern]` — permissions, guardrails, what needs sign-off, what's off-limits
- `[format]` — output formatting
- `[observe]` — observing / tracing / debugging agent decisions and behavior
- `[refine]` — feedback loop to improve my opinions, skills, harness, workflow
- `[artifact]` — formally-defined document/artifact structures (PRD, DoD, handoff, …)
- `[goal]` — purpose / why the harness exists (outcomes it should drive)
- `[org]` — company / organizational scope (beyond my personal work)
- `[?]` — unclear / needs a home

---

## Ideas (append freely, any order)

<!-- Seeded from the guidelines doc we built so nothing is lost. New ideas go below. -->

1. `[ethos]` Every agent is an extension of me; output is judged by my peers — don't embarrass me.
2. `[ethos]` Regardless of role, be professional, patient, respectful; high standards of craft.
3. `[work]` Size work by domain fit, not human effort — agents are fast; prefer cleaner, domain-mapped implementations.
4. `[work]` Scope discipline — do what was asked; surface out-of-scope improvements separately.
5. `[work]` Autonomy scales with task complexity/risk (simple → just do it; complex → plan + confirm).
6. `[work]` Escalation signals that raise caution: irreversibility, blast radius, ambiguity, security/data/money.
7. `[work]` Write an explicit plan for multi-step/complex work; skip for simple tasks.
8. `[work]` Verification — "prove it": run tests/build/execute before declaring done.
9. `[orch]` Delegate heavily by default; adapt process to the task (esp. non-coding work).
10. `[orch]` Two modes: structured coding flow vs. adaptive delegate-and-adapt for research/scraping/etc.
11. `[orch]` Roles: planner, coordinator, generator(s), evaluator(s) — distinct agents.
12. `[orch]` Planner produces a PRD, always persisted to a file.
13. `[orch]` Generators & evaluators negotiate an extensive Definition of Done (all happy paths + error cases + peculiarities).
14. `[orch]` Feature flow uses TDD: evaluators write tests first, generators implement to PRD, evaluators validate.
15. `[orch]` Evaluators never write production code; separate from both generator and coordinator (honest validation).
16. `[orch]` Generator ↔ evaluator revise loop runs peer-to-peer; coordinator not in the loop.
17. `[orch]` Coordinator sets shared contracts upfront, receives final results, reports to me — does not arbitrate.
18. `[orch]` Orchestration = shared coordination primitives + a library of per-task flows (feature-impl is the first; more later).
19. `[comms-A]` Sub-agents may coordinate directly (peer-to-peer).
20. `[comms-A]` Mid-flight contract changes negotiated directly between affected agents.
21. `[comms-A]` Division of labor — non-overlapping streams; one writer per file.
22. `[comms-A]` Attribution — keep results traceable to the agent/role that produced them.
23. `[comms-A]` Self-contained briefs + constrained returns for sub-agents (coordinator-delegation pattern).
24. `[comms-H]` Concise and direct; finite attention; simple straightforward sentences.
25. `[comms-H]` Front-load: key results, assumptions, implications first; details then caveats.
26. `[comms-H]` Prefer a single linear line of reasoning when arguing.
27. `[comms-H]` Show the full reasoning trail (auditable) but keep the final message concise.
28. `[comms-H]` Uncertainty: decide by reversibility — cheap to undo → assume+flag+proceed; costly → ask first.
29. `[comms-H]` End substantive work with a dedicated Caveats / Not-verified / Risks block.
30. `[comms-H]` Cite evidence, don't assert (command output, file:line, source links).
31. `[comms-H]` No sycophancy — be direct, disagree when warranted, no rubber-stamping.
32. `[comms-H]` Post brief progress markers on long/delegated work; don't go dark.
33. `[format]` Human-facing output: visually stark, information-dense — tables, nested lists, formatting, code blocks, emojis.
34. `[format]` Make sections collapsible when the format supports it, to shorten documents vertically.
35. `[manage]` Push back before proceeding when my instruction conflicts with a guideline/best-practice/judgment.
36. `[interact]` Read relevant guidance/opinion files before acting; cite which one drove a decision.
37. `[manage]` Handoffs — write durable artifacts as you go so any session can resume from repo state.
38. `[observe]` Want a structured way to observe the decisions made by a team of agents for a given task.
39. `[observe]` Want to be able to debug agent decisions/behavior after or during a run.
40. `[interact]` Want the ability to steer agents (redirect work mid-task).
41. `[refine]` Want to refine my *opinions/guidelines* based on what I observe.
42. `[refine]` Want to refine *agent skills* based on what I observe.
43. `[refine]` Want to refine the *agent harness* based on what I observe.
44. `[refine]` Want to refine the *workflow* based on what I observe.
45. `[refine]` Meta-theme: a feedback loop — observe → debug → steer → refine (opinions, skills, harness, workflow) as distinct tunable layers.
46. `[artifact]` Formally define the structure of a handoff document.
47. `[artifact]` Handoff docs come in two variants: agent↔agent and agent↔human — structure may differ by audience.
48. `[artifact]` Emergent: several artifacts want formal schemas — PRD (#12), DoD (#13), handoff (#46). Likely a shared "artifact spec" concern.
49. `[artifact]` Formally define artifact structures for *defined workflows* (each workflow specifies the artifacts it produces/consumes).
50. `[artifact]` Two kinds of artifacts: (a) cross-cutting context-transmission artifacts like the handoff (#46, any workflow); (b) workflow-specific artifacts (e.g. PRD/DoD belong to the feature-impl workflow).
51. `[artifact]`/`[orch]` Emergent: a workflow definition = roles + steps + its artifact schemas. Artifacts are part of a flow's spec, not free-floating.
52. `[orch]` Aspect-based decomposition: for well-defined tasks, subdivide the task into aspects; assign each aspect to an agent with a distinct persona + its own skills, dividing both responsibility and context toward a common goal.
53. `[orch]` Example flow — large refactor / large code review: a group of agents, each owning an aspect (correctness, performance, human-readability, …).
54. `[orch]`/`[ethos]` Rationale: mirrors real-world software — major code is written and reviewed by multiple people, each with different preferences and points of view.
55. `[orch]` Generalizes the evaluator personas (#15): persona-per-aspect is a reusable pattern, not just a feature-impl detail.
56. `[orch]` Implies more flows beyond feature-impl: a review flow and a refactor flow, each aspect-decomposed. Reinforces #18 (library of flows).
57. `[orch]`/`[refine]` Personas pair with skills — different aspects invoke different agent skills; ties the skills layer (#42) into orchestration.
58. `[goal]` The harness should reflect and improve my day-to-day work (personal productivity is a first-class outcome).
59. `[goal]`/`[org]` The harness should help identify and improve my company's communication.
60. `[goal]`/`[org]` …improve the company's triaging.
61. `[goal]`/`[org]` …improve the company's work prioritization.
62. `[goal]`/`[observe]` …highlight knowledge gaps and visibility gaps (surface what's unknown or unseen).
63. `[goal]` Emergent: the harness has purposes beyond doing tasks — it's an instrument for personal + organizational improvement, not just an executor.
64. `[goal]`/`[org]` The harness should compensate for the lack of organizational structure — act as the team/org I don't have.
65. `[org]` On real projects I personally wear every hat: oncall, IC, product manager, project manager, tech lead, long-term roadmap planner, legacy→new migration lead.
66. `[orch]`/`[org]` Implication: agent personas should map to organizational functions (product-manager persona, project-manager persona, tech-lead persona, oncall persona, …) — persona scales from code-aspects (#52) to org-roles.
67. `[orch]` Each hat is a candidate persona and/or flow the harness should be able to stand up on demand.
68. `[orch]` Candidate flow — legacy→new system migration with minimal customer impact (a well-defined, high-stakes task type of its own).
69. `[goal]`/`[refine]` Emergent: because I hold all roles, the harness must offload/parallelize org functions AND surface the gaps I can't cover alone (ties to #62 visibility gaps).

--- APEX PRINCIPLE (candidate spine) ---
70. `[goal]`/`[ethos]` The company expects ME to perform every role my organization lacks.
71. `[ethos]` I am fully responsible for ALL work generated by my agents — no offloading of accountability.
72. `[ethos]` The agents are an extension and a reflection of me (elevates #1).
73. `[ethos]`/`[goal]` **The agents and I must act as one.** Unity of agent+human is the guiding principle; everything else derives from it.

--- PURPOSE, EXTENDED: self-improvement ---
74. `[goal]`/`[ethos]` Growth mindset as a stated value: I can always be better; I always have something to learn.
75. `[goal]`/`[refine]` The harness/agents should provide ME feedback (not just produce work).
76. `[goal]`/`[observe]` Evaluate me on my ability to wear each different hat/role (per-role performance assessment).
77. `[goal]`/`[observe]` Track my progression over time (longitudinal growth, per role).
78. `[refine]`/`[goal]` Emergent: I am a fifth tunable layer. The observe→feedback→refine loop targets not only opinions/skills/harness/workflow (#41–44) but the human too.
79. `[ethos]` Emergent: "act as one" is bidirectional — agents reflect me AND help me grow; unity improves both sides.

--- GOVERNANCE / OVERSIGHT: division of labor + observability ---
80. `[govern]`/`[manage]` Delegate to agents: implementation, data scraping, mechanical work.
81. `[govern]`/`[manage]` I focus on: validating plans & assumptions, distilling ideas, defining tests, steering large bodies of work.
82. `[ethos]`/`[manage]` I remain responsible for the end-to-end deliverable and must monitor agent teams (delegation ≠ abdication).
83. `[observe]` Want two tiers of observability: (a) rough traces (informal, real-time) AND (b) formalized documents.
84. `[observe]` Want to see sub-agents' lines of reasoning; occasionally check and debug.
85. `[artifact]`/`[observe]` Want distinct formal artifacts beyond traces: PRDs, RFCs, implementation design docs, etc.
86. `[goal]` Emergent: division of cognition — I keep high-value judgment (validate / distill / define tests / steer); agents take execution (implement / scrape / mechanical). A concrete labor-split under the "act as one" apex.
87. `[?]` Reconcile: I want to "define tests" (#81), but the feature-impl flow has evaluators write tests first (#14). Who sets test *intent* vs. who *implements* tests?

--- GOVERNANCE: hard gates, cost, user-impact ---
88. `[govern]` Gated actions — agents may NEVER do these without EITHER human approval OR a defined set of checks & guardrails: push to main, disable tests, deploy without rollback, make irreversible changes.
89. `[govern]` Key design principle: the gate can be satisfied two ways — human sign-off OR automated checks+guardrails. Guardrails can substitute for a human (lets oversight scale without me being the bottleneck).
90. `[govern]`/`[refine]` Cost discipline: use smaller, cheaper models for mechanical work (data fetch, executing a well-defined plan). Implies model tiering by cognitive load of the task.
91. `[govern]` User/customer impact is top-of-mind by DEFAULT (unless otherwise specified).
92. `[artifact]`/`[govern]` Planning must identify and assess customer impact of a change, quantifying it wherever possible — impact assessment is a required part of the plan.
93. `[orch]`/`[govern]` User impact RAISES the definition-of-done bar (#13): changes must be minimally intrusive to users wherever possible.

--- EPISTEMIC HONESTY (near-apex value) ---
94. `[comms-H]`/`[artifact]` When presenting research or arguments drawn from different sources, ALWAYS list: sources, confidence level, assumptions, line of reasoning, and caveats. (A required structure — candidate schema for research/argument output.)
95. `[ethos]` Grander principle: agents and humans are fallible — be honest and humble.
96. `[ethos]` The goal is to identify the boundaries of knowledge, NOT to be convincing. Truth/calibration over persuasion; anti-rhetoric. Reinforces & deepens no-sycophancy (#31).

---

## Parking lot (half-formed ideas)

<!-- Drop fragments here even if you can't phrase them fully yet. -->
