# Repository Structure

```text
tianlu-skills/
|-- tiandao/   # Source principles: lifecycle, scope, promotion, conflicts
|-- laws/       # Method collection: concrete reusable methods
|-- index/      # Order: routing, dependencies, scope maps, conflicts
|-- adapters/   # Runtime-specific packaging
|-- overlays/   # Project, organization, machine, or personal method lineages
|-- incubator/  # Entrance for new unverified methods
|-- eval/       # Test prompts, expected behavior, seed oracles
|-- docs/       # English and Chinese documentation
`-- scripts/    # Local integrity checks
```

## Layer Rules

- Put source principles in `tiandao/`.
- Put concrete reusable methods in `laws/`.
- Put routing, dependencies, scopes, and conflicts in `index/`.
- Put runtime-specific packaging in `adapters/`.
- Put project, organization, machine, or personal method lineages in `overlays/`.
- Put new unverified methods in `incubator/`.
- Put validation prompts and expected behavior in `eval/`.
- Put repeatable repository checks in `scripts/`.

## Cycle Placement

- Scoped inputs enter through `incubator/`, reading notes, adapters, or overlays.
- Neutral mechanisms are generated into `tiandao/` or `laws/` only after scope, evidence, failure modes, and boundaries are clear.
- Relationships between methods are recorded in `index/`.
- Scoped variants are packaged in `adapters/` or `overlays/`.
- Evals decide whether a method should be promoted, retained, revised, or retired.

## Integrity Checks

Run these from the main repository:

```bash
node scripts/route-lint.mjs
node scripts/check-local-skill-inventory.mjs
node eval/run-oracle-check.mjs
node eval/run-answer-check.mjs eval/seed-answers.jsonl
```

These checks protect the current indexes and seed evals. They are not a substitute for independent review or runtime-specific adapter testing.
