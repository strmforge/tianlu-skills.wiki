# Repository Structure

```text
tianlu-skills/
├── dao/
├── laws/
├── index/
├── adapters/
├── overlays/
├── incubator/
├── eval/
└── docs/
```

## Layer Rules

- Put source principles in `dao/`.
- Put concrete methods in `laws/`.
- Put routing, dependencies, scopes, and conflicts in `index/`.
- Put runtime-specific packaging in `adapters/`.
- Put project, organization, machine, or personal method lineages in `overlays/`.
- Put new unverified methods in `incubator/`.
- Put validation prompts and expected behavior in `eval/`.

## Cycle Placement

- Scoped inputs enter through `incubator/`, reading notes, or overlays.
- Neutral mechanisms are generated into `dao/` or `laws/` only after scope, evidence, failure modes, and boundaries are clear.
- Relationships between methods are recorded in `index/`.
- Scoped variants are packaged in `adapters/` or `overlays/`.
- Evals decide whether a method should be promoted, retained, revised, or retired.
