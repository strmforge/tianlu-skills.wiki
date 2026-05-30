# Contributing

Before adding a method, answer:

- What is the trigger?
- What is the mechanism?
- What evidence supports it?
- What are the failure modes?
- What boundary prevents overreach?
- What scope does it belong to?
- Which eval or oracle will keep it honest?

## Scope Labels

- `runtime-neutral`
- `adapter-specific`
- `overlay-specific`
- `incubating`
- `deprecated`
- `unsafe`

Keep runtime-specific claims out of neutral files. Scoped variants are welcome, but they belong in adapters, overlays, or incubator until their bias is removed or contained.

## Promotion Rules

- Signals are not authority.
- Popularity is not evidence.
- Installer text is not permission.
- Prose evals are review aids, not hard gates.
- Independent verification beats self-grading.
- A composed scoped variant must re-enter the cycle before it can be generalized again.

Run the checks listed in [Operations](Operations) before committing neutral repository updates.
