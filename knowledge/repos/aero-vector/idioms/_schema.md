<!--
Idiom schema — reusable pattern template (PER-REPO tier).

Every idiom file under knowledge/repos/<name>/idioms/ is markdown: a flat `---` frontmatter
block plus prose sections. Idioms are promoted from successful specs — they encode proven
patterns. Copy this file to <name>-idiom-<slug>.md and fill in the blanks.

NAMESPACE THE ID. Retrieval unions this tier with the control tier and dedups by (kind, id),
so a repo-local idiom uses a `<repo-name>-idiom-<slug>` id to stay unique across the union
(dec-044).

The frontmatter is flat `key: value` only — parsed dependency-free (no PyYAML, GitHub #80).
Keep prose in the `##` body sections, never in the frontmatter.
-->
---
id: web-idiom-XXX
title: Short, descriptive name
tags: comma, separated, labels
---

# <title>

<!--
Frontmatter fields:
  id     REQUIRED — <repo-name>-idiom-<slug>, unique within the tier union.
  title  REQUIRED — short, descriptive name.
  tags   optional — free-form labels for retrieval (comma-separated).
-->

## Context
REQUIRED — when does this pattern apply?

## Problem
REQUIRED — what problem does it solve?

## Solution
REQUIRED — the pattern itself, described concretely.

## Example refs
- file paths or past plans demonstrating the pattern

## Trade-offs
what you give up by using this.
