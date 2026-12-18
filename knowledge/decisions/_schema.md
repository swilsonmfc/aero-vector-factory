<!--
Decision schema — ADR-lite template.

Every decision file under knowledge/decisions/ is markdown: a flat `---` frontmatter
block plus prose sections. Copy this file to dec-<N>-<slug>.md and fill in the blanks.
Fields marked REQUIRED must be filled before committing.

The frontmatter is flat `key: value` only — parsed dependency-free (no PyYAML, GitHub #80).
Keep prose in the `##` body sections, never in the frontmatter.
-->
---
id: dec-XXX
date: YYYY-MM-DD
status: proposed
title: Short, descriptive title
tags: comma, separated, labels
related_plan:
---

# dec-XXX: <title>

<!--
Frontmatter fields:
  id       REQUIRED — unique identifier, sequential (dec-XXX).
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
