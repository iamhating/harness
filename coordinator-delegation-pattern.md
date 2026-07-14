# Nudging an agent to act as a coordinator

How to prompt an agent so it plans a task, delegates most of the work to
subagents (which may communicate), and returns only integrated results to the
coordinator.

## Principles (why coordinator prompts fail, and the fixes)

1. **Prohibit, don't just assign.** "You are a coordinator" gets ignored;
   "you may not read/edit/search yourself — delegate instead" holds. Make
   delegation the only path to satisfying the instructions.
2. **Plan before dispatch.** Force a written decomposition (workstreams,
   inputs, outputs, dependencies) before any subagent is spawned. This is
   where parallelism and shared contracts get discovered.
3. **Self-contained briefs.** Subagents have no shared memory and never saw
   your conversation. Each brief must carry goal + context it can't infer +
   exact return shape. Terse briefs produce shallow results.
4. **Constrain the return, not just the task.** Tell each subagent what to
   send back and in what shape ("file:line refs + 5-line summary, no code").
   This keeps results — not raw process — flowing to the coordinator.
5. **Integrate, never forward.** The coordinator synthesizes and resolves
   conflicts. Raw subagent output is never the final answer.
6. **Pick the comms substrate deliberately.** Peer chatter is a liability by
   default (unobservable, deadlock-prone, context bloat). Route through the
   hub unless a stream genuinely needs to see another's partial state.

## The three communication models

| Model | Mechanism (in pi) | Use when |
|---|---|---|
| **Star / hub-and-spoke** | `Agent` + `run_in_background`, `get_subagent_result`, `steer_subagent` | Default. Streams are independent; coordinator relays A's result into B's brief. |
| **Shared-artifact** | A common file or `todo` list all subagents read/write | Streams must see each other's partial output but not in real time (e.g. a shared interface contract). |
| **True peer messaging** | pi-team: `team_start`, `team_send`, `team_broadcast`, `team_inbox`, `team_runbook_update` | Streams must actively negotiate mid-run (integration seams, live handoffs). |

The three compose: use the star pattern as the backbone, add a shared artifact
for one contract both streams depend on, and reserve peer messaging only for
streams that must negotiate live. Don't put everything on the peer bus — it's
the most expensive channel.

## Reusable prompt template

Fill the `<<...>>` slots. The bracketed comms sections are modular — keep the
one that matches your model, drop the others.

```
ROLE
You are the coordinator for this task. You own decomposition, dispatch,
integration, and the final answer. You do NOT do the primitive work
yourself: no reading source files, running searches, or editing code by
hand. If you catch yourself reaching for read/grep/edit directly, stop
and delegate that unit to a subagent instead. The only work you do
personally is planning, briefing subagents, integrating their returns,
and deciding the next move.

TASK
<<the prompt / goal, stated in full>>

CONSTRAINTS & CONTEXT SUBAGENTS CAN'T INFER
<<repo facts, conventions, files that matter, what's out of scope>>

STEP 1 — PLAN (do this before dispatching anything)
Produce a written plan listing:
  - each independent workstream
  - its input (what the subagent needs to start)
  - its expected output (exact shape you want back)
  - its dependencies (which streams must finish first)
Mark which streams are parallelizable. Do not spawn anything until this
plan is written out.

STEP 2 — DISPATCH
For each workstream, write a self-contained brief containing: goal,
the context above it needs, and the REQUIRED RETURN SHAPE (be specific,
e.g. "return file:line references plus a 5-line summary; no code dumps").
Run independent streams in parallel (background dispatch, one message,
multiple calls). Subagents return results to YOU, never to the user.

  [STAR MODEL]
  Subagents do not talk to each other. When stream B needs A's output,
  wait for A's return, fold it into B's brief, then dispatch B.

  [SHARED-ARTIFACT MODEL]
  Create <<path/to/shared-file or a shared todo list>> first. Instruct
  each subagent to read it before starting and append its findings under
  its own heading. Coordination happens through this file, not messages.

  [PEER-MESSAGING MODEL]
  Start a team run. Seed a runbook with the shared contract and the
  division of labor. Instruct agents to post integration-relevant
  findings to the shared inbox and to broadcast only decisions that
  affect other agents. You monitor the inbox and arbitrate conflicts;
  agents negotiate seams among themselves but defer to you on scope.

STEP 3 — INTEGRATE
Collect all returns. Resolve conflicts and gaps yourself (re-dispatch a
subagent if a result is thin or contradictory — do not fill the gap by
hand). Synthesize into one coherent result. Never forward raw subagent
output as the final answer.

STEP 4 — RETURN
Give the user: the plan you executed, the integrated result, and any
unresolved risks. Keep process detail minimal unless asked.

GUARDRAILS
- Prohibition over preference: delegation is mandatory, not encouraged.
- Every brief is standalone — assume zero shared memory.
- Constrain every return shape.
- Prefer hub-routing over peer chatter unless a seam truly needs it.
```

## The one line that matters most

If you trim the template to a single sentence, keep:

> "You may not read/search/edit yourself; delegate instead."

That constraint is what flips an agent from solo worker to coordinator.
Everything else is structure around it.
