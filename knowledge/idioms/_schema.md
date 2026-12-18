<!--
Idiom schema — reusable pattern template.

Every idiom file under knowledge/idioms/ is markdown: a flat `---` frontmatter block plus
prose sections. Idioms are promoted from successful specs — they encode proven patterns.
Copy this file to idiom-<slug>.md and fill in the blanks.

The frontmatter is flat `key: value` only — parsed dependency-free (no PyYAML, GitHub #80).
Keep prose in the `##` body sections, never in the frontmatter.
-->
---
id: idiom-XXX
title: Short, descriptive name
tags: comma, separated, labels
---

# <title>

<!--
Frontmatter fields:
  id     REQUIRED — unique identifier (idiom-<slug>).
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
