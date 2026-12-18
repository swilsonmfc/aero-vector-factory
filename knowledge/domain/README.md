# domain/

Project-specific facts the planner should read when drafting specs.

Add files here that describe **what this project is about** — things the
LLM cannot infer from source code alone:

- Aircraft performance envelopes, FAA regs, ATC phraseology (for a sim).
- Canonical data schemas, PII handling rules, warehouse table semantics
  (for a data chatbot).
- Physics conventions, unit systems, coordinate frames.
- Business rules, compliance constraints, stakeholder vocabulary.

Format is free — markdown, YAML, or plain text. The FTS5 indexer reads
YAML files structurally and falls back to raw text for everything else.
Keep each file focused on one topic; retrieval works better with many
small files than a handful of huge ones.

Delete this README once you have real content here.
