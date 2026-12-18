# Changes — initiative records

The **change log of initiatives** for this project — one dated record per effort/workset, the durable
"what changed in this codebase and why" over time. Per-*ticket* history already lives in commit
`Refs <TICKET>` trailers, `work/<TICKET>/`, and the lineage event log; these records are the coarser
narrative above the ticket.

**Adding a record:** at initiative close the `workset-wrap` step writes a new `YYYY-MM-<slug>.md` here
(or run it on demand) and adds a row to the index below. Records are append-only history — supersede,
don't rewrite. They're FTS5-indexed (`kind: change`) and feed planning retrieval.

Standardized header:

```
# <Initiative title>
**Date:** YYYY-MM · **Status:** complete | superseded | pending · **Kind:** rebuild | review | port | feature | plan
> one-line summary
```

## Index

| Record | Kind | Status |
|---|---|---|
| _(none yet — your first initiative record lands here)_ | | |
