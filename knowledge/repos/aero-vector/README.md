# knowledge/repos/<name>/ — a managed repo's knowledge tier

This is **one managed repo's** knowledge tier (dec-044). In the default `control` mode it
lives here, under the control plane, so the code checkout stays clean of prod-code
artifacts; a branch-divergent repo can set `knowledge_location: repo` in `repos.yaml` to
keep this tier in its checkout instead.

Retrieval **unions** this tier with the control tier, so a build in this repo sees both its
own knowledge and the portfolio's cross-cutting knowledge.

Author everything here with **`setup-kb`** (pick this repo's tier, then a doc-type). The
repo's `CLAUDE.md` is **not** here — it lives at the checkout root, where the harness reads
it.

## Layout

```
repos/<name>/
├── alignment.md            This repo's local strategy/context (setup-kb, alignment).
├── domain/
│   ├── architecture.md     This system's STRUCTURE (setup-kb, architecture).
│   └── conventions.md      This repo's conventions & standards (setup-kb, conventions).
├── decisions/              Optional repo-LOCAL decisions. Use a `<name>-dec-NNN` id
│                           (e.g. web-dec-001) so it can't collide with a control-tier
│                           `dec-NNN` in the unioned index. status: proposed | ratified.
├── idioms/                 Optional repo-local reusable patterns.
└── index/                  FTS5 store.db — derived, gitignored.
```

Delete this README once the tier has real content.
