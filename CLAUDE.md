# aero-vector-factory

This directory is the **control plane** for aero-vector: the shared layer that holds the
team's prod-code configuration, knowledge, and ticket routing. It is not a product
codebase. The code lives in the repos cloned under `repos/` (gitignored; each developer
clones their own with `/setup-portfolio`).

aero-vector predicts how US domestic airline passenger demand responds to a flight
schedule (a gravity model for market size, a vectorized QSI for itinerary share,
calibrated on DOT DB1B), and uses an LLM loop to search for better schedules.

## Read first

- `knowledge/repos/aero-vector/alignment.md` — what aero-vector is for, its constraints
  (US domestic, public data only) and non-goals.
- `repos.yaml` — the repo registry and how tickets route to repos.
- `hitl_rules.md` — which review gates a human decides and which an agent decides.

## How work is routed

- Tickets live in the factory store (`tracker_backend: store`, Postgres).
- `repos.yaml` maps a ticket's prefix to a repo: `AV-N` builds in `repos/aero-vector`.
  Ticket for aero-vector work with `prod-code-tracker save-issue --team AV`.
- `AVF-N` (the default prefix) is control-plane work: config, knowledge, process.

## What lives where

- **Here:** `skill-config.yaml` (team config and the people directory), `hitl_rules.md`,
  `repos.yaml`, and all knowledge — cross-cutting `knowledge/{decisions,idioms,changes}/`
  and each repo's tier under `knowledge/repos/<name>/`.
- **In a repo checkout:** the code, and that repo's own `CLAUDE.md` for repo-specific rules.
- **Never committed:** `.env` (the store URL and other secrets), `.sdlc/`, `repos/`.

## Finishing a piece of work

Don't end multi-step work with a list of things to "consider" or "be aware of."

- If something is actually broken or risky, **fix it or file an issue** — don't just mention it.
- If it's not broken, don't caveat it. A clean completion is the goal, not a hedge list.
- Raise something directly only when it needs **a decision only the human can make** — a real fork with real stakes, not one manufactured to look useful.

That last bullet is the escape valve: genuine ambiguity still gets surfaced, so there is no need to invent minor risk in order to sound useful. What this cuts is the reflexive "three things worth your attention" tail appended to a run that actually finished. The pull toward that hedging *grows* as a session gets longer, so this section is worth re-reading late in a long session, not only at the start of one.
