# Operations

This page records the current maintenance loop for the neutral Tianlu repository.

## Local Checks

Run from the main repository:

```bash
node scripts/route-lint.mjs
node scripts/check-local-skill-inventory.mjs
node eval/run-oracle-check.mjs
node eval/run-answer-check.mjs eval/seed-answers.jsonl
git diff --check
```

Also run a private/source-name neutrality scan over:

```text
README.md docs eval Tiandao laws index adapters overlays incubator scripts
```

The scan should catch private project names, personal memory names, source-specific feed or repository names, local account details, credentials, and product-specific procedures that should not become neutral law.

## Fixed Sync

The local automation `tianlu-neutral-skill-sync` is active.

```text
schedule: daily 09:30 local time
workspace: <local path to tianlu-skills>
```

The sync job only reviews neutral repository work already present in the workspace. It runs checks, commits coherent neutral updates, and pushes `main` when appropriate.

It must not read X, use Chrome, install third-party tools, activate skills, mutate accounts, or add private/source-specific material to neutral files.

## Chrome And X Boundary

X/Twitter reading is a separate read-only activity through the Chrome channel. X is treated as signal, not authority. A feed item can become a note, eval, checklist, incubator entry, or inactive skill draft only after source verification and neutralization.

If Chrome communication is unavailable, do not fake X reading through another route. Continue repository, eval, inventory, or documentation work instead.
