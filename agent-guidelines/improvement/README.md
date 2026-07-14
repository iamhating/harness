# Improvement — the feedback loop

The harness is an instrument for improvement, not just an executor (#63). It
runs a continuous loop:

```
observe → steer → refine
```

- **Observe** and **steer** are *defined* in
  [`../governance/observability.md`](../governance/observability.md) (traces +
  artifacts, seeing reasoning, mid-task redirection). This loop consumes them as
  its first two stages rather than redefining them.
- **Refine** — improve the tunable layers based on what's observed (#45). This is
  what the improvement section owns.

## Why it exists (mission ties, #63, #69, #75)

Because I hold every role, the loop must both **offload/parallelize** org
functions and **surface the gaps I can't cover alone** (#69) — knowledge and
visibility gaps (#62). It also **gives me feedback** (#75), not just output.

See [`tunable-layers.md`](tunable-layers.md) for what gets refined.
