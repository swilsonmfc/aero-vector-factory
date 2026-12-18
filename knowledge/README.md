# knowledge/

This folder is **your project's accumulated memory** — it grows every time
you run a plan through the prod-code pipeline. It is *not* shipped by
prod-code; the installer seeds an empty skeleton here on first install,
and every entry below belongs to this project.

## Two tiers (dec-044)

prod-code is **always-control-plane**. Knowledge lives in two tiers, and retrieval
unions a repo's tier with the control tier — so building in a repo sees both:

- **Control tier** — *this* folder (`knowledge/`). Portfolio-wide: the collective
  `alignment.md`, the *system map* `domain/architecture.md` (how the repos interrelate),
  and the cross-cutting `decisions/` · `idioms/` · `changes/`.
- **Per-repo tier** — `knowledge/repos/<name>/`, one per managed repo: that repo's own
  `alignment.md`, `domain/architecture.md`, `domain/conventions.md`, and optional
  repo-local `decisions/` / `idioms/`. It lives here (under the control plane) so the
  code checkout stays clean; a branch-divergent repo can set `knowledge_location: repo`
  in `repos.yaml` to keep its tier in the checkout instead.

A repo's **`CLAUDE.md`** lives at its *checkout root* (not under `knowledge/`) — that's
where the harness reads it. The control-tier `CLAUDE.md` sits at the control-plane root
and auto-loads as an ancestor for every repo.

All knowledge is authored with the single **`setup-kb`** skill: pick a tier and a
doc-type (`alignment` · `architecture` · `conventions` · `claude-md`). Browse with
`kb-view`, rebuild indexes with `kb-rebuild`, refresh stale docs with `kb-update`.

## Commit policy

**Commit this folder** (including `repos/`). Every file is project context the next
planning run (and the next contributor) benefits from. The one exception is any
`index/store.db`, a derived FTS5 index rebuilt by `prod-code-index-update` — gitignored via
`knowledge/**/index/store.db`.

## Layout

```
knowledge/
├── alignment.md   Compressed summary of PORTFOLIO STRATEGY (setup-kb, alignment).
├── decisions/     Cross-cutting ADR-lite entries, one markdown file per decision
│                  (flat `---` frontmatter + prose sections). Each carries
│                  `status: proposed | ratified`; only ratified records feed planning
│                  retrieval (the integrity gate).
├── idioms/        Reusable patterns (markdown + frontmatter). Shape in idioms/_schema.md.
├── domain/        Living STANDING reference (setup-kb; don't hand-edit at length):
│                  architecture.md (at the control tier, the SYSTEM MAP of how the repos
│                  interrelate), plus any cross-cutting project facts.
├── changes/       Initiative records — one dated YYYY-MM-<slug>.md per effort/workset,
│                  written by workset-wrap; see changes/README.md.
├── repos/         Per-repo tiers, one dir per managed repo (control mode). Each mirrors
│   └── <name>/    the standing-doc shape: alignment.md, domain/architecture.md,
│                  domain/conventions.md, optional decisions/ · idioms/, index/.
├── plans/         Optional historical precedent (framing + spec + tasks), hand-populated.
│                  The live plan-of-record is the committed `work/<TICKET>/`, not here.
└── index/         FTS5 store.db — derived, gitignored, rebuilt on demand.
```

The organizing rule: durable knowledge is filed by *what it is* — a **standing fact**
(update the relevant `domain/`/`alignment.md` doc in place via `setup-kb`), a **decision**
(`dec-NNN`), or a **completed initiative** (`changes/` record). Knowledge stays fresh
because it's recorded *in-flow*: `gc-groom`/`task-build` prompt to record a decision when
one is made, `workset-wrap` writes the change record at close, and the post-commit
freshness hook nudges a `kb-update` when a doc drifts — prompted, never gated.

## How things land here

- **decisions/** — authored as work surfaces a decision worth recording
  (`gc-groom`/`task-build` prompt for this in-flow), named `dec-NNN-<slug>.md`
  (markdown + flat frontmatter — parsed dependency-free, no PyYAML).
  A new record starts `status: proposed` and is withheld from planning retrieval
  until you ratify it with `prod-code-ratify <dec-id>` (flips it to `ratified`).
  A **repo-tier** decision uses a `<name>-dec-NNN` id (e.g. `web-dec-001`) so it can't
  collide with a control-tier `dec-NNN` in the unioned index.
- **domain/** — `setup-kb` (the `architecture` / `conventions` doc-types) maintains
  these in place, per tier; add other project facts by hand.
- **changes/** — `workset-wrap` writes a dated record at initiative close; see
  `changes/README.md`. Append-only.
- **repos/<name>/** — stood up by `setup-kb` add-repo (or `setup-portfolio`) from the
  per-repo skeleton; authored with `setup-kb --repo <name>`.
- **plans/** — optional; hand-copy a finished `work/<TICKET>/` here to retain as
  retrievable precedent.
- **idioms/** — hand-authored (for now). Copy `_schema.md`, fill it in, name it
  `idiom-<slug>.md`.
- **index/** — rebuilt by `prod-code-index-update` (or `kb-rebuild`) after editing
  `decisions/`, `idioms/`, `domain/`, or archiving a plan.

## How things leave here

Planning skills (e.g. `gc-groom`, `task-build`) query the FTS5 index via
`core.retrieve` while drafting, pulling in relevant decisions (ratified only),
idioms, past plans, and (optionally) project source code. No knowledge entry is
"used" directly — the planner retrieves it as context, and cites it by path in
the resulting spec.
