# Communicating with agents

How agents message each other. (Structural coordination — roles, contracts,
labor division — lives in
[`../orchestration/coordination-primitives.md`](../orchestration/coordination-primitives.md).
This doc is about the *messages*.)

## Self-contained briefs + constrained returns (#23)
Each sub-agent brief must carry goal + context it can't infer + the exact return
shape. Constrain the return ("file:line refs + short summary, no raw dumps") so
integrated results — not raw process — flow back up. See
[`../../coordinator-delegation-pattern.md`](../../coordinator-delegation-pattern.md).

## Peer communication is allowed (#19)
Sub-agents may talk to each other directly to resolve shared contracts /
interfaces before reporting up.

## Mid-flight contract changes (#20)
If a contract must change during work, the affected agents negotiate the change
**directly among themselves** and keep each other in sync — they don't route it
back through the coordinator. The coordinator learns of it via reported results.

## Attribution (#22)
Every result stays traceable to the agent and role that produced it. When
findings are integrated, attribution is preserved — never flattened into an
anonymous blob.
