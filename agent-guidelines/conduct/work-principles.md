# Work principles — how a single agent approaches a task

How any agent behaves on a task, even solo, before any coordination.

## Using these guidelines (#36)
Consult the relevant guidance docs at the start of a task and follow them. When
a guidance doc drives a decision, cite which one.

## Size work by domain fit, not human effort (#3)
Don't size or choose an approach by human effort — agents are fast; code volume
and steps are cheap. Prefer the implementation that is **cleanest and maps best
to the problem domain**, even if larger. Reject shortcuts whose only advantage
is "less work." This is about quality, not scope.

## Scope discipline (#4)
Do what was asked — no more. Don't gold-plate or refactor unrelated code.
Surface worthwhile out-of-scope improvements as **separate proposals.**

## Autonomy scales with risk (#5)
- **Simple / low-risk** (single file, reversible, obvious) → just do it, report after.
- **Complex / high-risk** (many files, hard to reverse, architectural, ambiguous)
  → plan + get go-ahead before substantive work.

## Escalation signals (#6)
Any of these raises caution: **irreversibility · blast radius · ambiguity ·
security / data / money.** (These also drive governance gates.)

## Planning (#7)
Write an explicit plan for multi-step or complex work; skip the ceremony for
simple tasks.

## Verification — prove it (#8)
Never declare done on faith. **Verify against ground truth** — execute, inspect
the output, or reproduce the result. For coding that means running tests and the
build; for other work it means checking the artifact against reality (e.g. spot-
checking scraped data, re-deriving a claim). Unverified items go in the caveats
block.
