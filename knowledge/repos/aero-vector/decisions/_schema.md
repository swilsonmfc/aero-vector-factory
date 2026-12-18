<!--
Decision schema — ADR-lite template (PER-REPO tier).

Every decision file under knowledge/repos/<name>/decisions/ is markdown: a flat `---`
frontmatter block plus prose sections. Copy this file to <name>-dec-<N>-<slug>.md and
fill in the blanks. Fields marked REQUIRED must be filled before committing.

NAMESPACE THE ID. A repo-tier decision MUST use a `<name>-dec-NNN` id (e.g. web-dec-001),
NOT a bare `dec-NNN` (dec-044). Retrieval unions this tier with the control tier and dedups
by (kind, id); a bare `dec-001` here would collide with the control tier's `dec-001` and one
would be silently dropped from planning. The repo-name prefix keeps repo-local ids unique.

The frontmatter is flat `key: value` only — parsed dependency-free (no PyYAML, GitHub #80).
Keep prose in the `##` body sections, never in the frontmatter.
-->
---
id: web-dec-XXX
date: YYYY-MM-DD
status: proposed
title: Short, descriptive title
tags: comma, separated, labels
related_plan:
---

# web-dec-XXX: <title>

<!--
Frontmatter fields:
  id       REQUIRED — <repo-name>-dec-<N>, unique within the tier union.
  date     REQUIRED — decision date.
  status   REQUIRED — proposed | ratified. Integrity gate: only `ratified` records feed
           planning retrieval (min_status filter in core/retrieve.py). New records start
           `proposed`; ratify with `prod-code-ratify`.
  title    REQUIRED — short, descriptive.
  tags     optional — free-form labels for retrieval (comma-separated).
  related_plan  optional — path to the originating plan folder.
-->

## Context
REQUIRED — what problem drove this decision.

## Decision
REQUIRED — what was decided, in plain terms.

## Alternatives considered
- what else could we have done, and why it was not chosen

## Consequences
**Positive**
- what improves because of this decision

**Negative**
- what we give up or make harder
