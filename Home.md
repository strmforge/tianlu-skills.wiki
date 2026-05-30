# Tianlu Skills Wiki

Tianlu Skills is a neutral, layered method system for agent workflows.

It records methods, scopes, dependencies, conflicts, adapters, overlays, and evals so agent workflow knowledge can evolve without being tied to one runtime or project.

中文首页：[首页](Home-zh-CN)

## Start Here

- [Concepts](Concepts)
- [Method Cycle](Method-Cycle)
- [Repository Structure](Repository-Structure)
- [Contributing](Contributing)
- [中文首页](Home-zh-CN)

## Short Model

```text
dao   = source
laws  = collection
index = order
```

Tianlu is not just a list of skills. It is a method system: methods enter through incubation, receive scope, connect through indexes, get packaged by adapters, and are validated by evals.

## Method Cycle

```text
absorb scoped input -> generate neutral method -> compose scoped variant -> absorb scoped input
```

The cycle starts with scoped material: a repo, incident, runtime, tool, project, or task. Tianlu absorbs it as evidence-bearing input, generates a neutral reusable method by extracting the mechanism and containing local bias, then composes neutral methods into a new scoped variant for practical use. That scoped variant can later re-enter the system as fresh input when its source, scope, evidence, and boundaries remain visible.

Neutrality is the reusable middle of the cycle, not the final destination. Scoped variants are useful because they fit real contexts; they become risky only when they hide their scope or claim universal status without evidence review.

The cycle is not one-way promotion. It is a circle: absorb scoped input, generate neutral method, compose scoped variant, then let useful practice return as new scoped input.

The compact invariant is: absorb is scoped, generate is neutral, and compose is scoped again. Tianlu receives biased practice, extracts a neutral reusable middle, and recombines that middle into new biased practice. The loop is combinatorial; scoped variants are expected, but they must keep source, scope, evidence, and boundaries visible.

Absorb and compose are scoped phases. Generate is the neutral middle. A composed variant does not become broad law just because it was assembled from neutral methods; after use, it returns as scoped input for the next cycle.

See [Method Cycle](Method-Cycle) for the phase invariants.

## Current Seed Law Families

- Agent orchestration
- Browser and runtime
- CI and DevOps workflows
- Evidence and eval
- Install and supply chain
- MCP, tools, and authorization
- Memory and learning

## Current Housekeeping

- Local skill inventory: https://github.com/strmforge/tianlu-skills/blob/main/docs/local-skill-inventory.md
- Skill role catalog: https://github.com/strmforge/tianlu-skills/blob/main/docs/skill-role-catalog.md
- Codex feed-to-method adapter: https://github.com/strmforge/tianlu-skills/blob/main/adapters/codex/feed-to-method.md

## Repository

Main repository: https://github.com/strmforge/tianlu-skills
