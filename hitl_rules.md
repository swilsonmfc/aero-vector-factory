# HITL rules

Plain-language rules the **hitl-classifier** reads to resolve a `human/agent`
review gate (dec-010 / dec-011). For a gate whose mode is `human/agent`, the
classifier reads these rules plus the story (ticket intent/title/labels) and the
diff (changed files), and decides `human` (route the gate to a human) or `agent`
(let the agent decide). It matches by **intent, not keywords**, and fails safe
toward `human` when a rule plausibly applies.

Edit this list freely — it is the one observable place HITL policy lives. One rule
per line or paragraph. Delete the examples that don't fit your project. A rule may name
a gate ("at the merge", "at review"); one that names none applies at every gate.

- A database schema or migration change requires HITL, at every gate, PR open and merge included.
- Any change to authentication, authorization, cryptography, or secret handling requires HITL.
- A public API or wire-protocol contract change requires HITL.
- A change that deletes or rewrites more than ~10 files requires HITL.
- A change to billing, payments, or anything that moves money requires HITL.
- A security suppression the agent added in this change (a handler finding that says "suppressed by the agent") requires HITL at the merge.
- Judgment items (acceptance items flagged `(judgment)`) about wording, naming, tone, or docs: agent. Judgment items about behavior a user or customer relies on, or anything touching money, auth, or data: human.
- At the agent action gate (a long-running agent's request, dec-102): a comment on a ticket that a customer or another team can see requires HITL.
- At the agent action gate: a ticket that changes what a decision, a convention or a `CLAUDE.md` rule requires people or agents to do requires HITL. One that only corrects a fact, a path or a link, marks a decision as replaced, or merges two copies that say the same doesn't.

If none of the rules apply to the story, the gate resolves to `agent`.

At PR open and merge, an `agent` verdict also needs a small change: under
`gate_agent_max_lines` changed lines in `skill-config.yaml` (default 200). That limit is
checked in code, not by the classifier, and a merge waits for CI to pass either way.

<!--
Who may answer (optional). The rules above say WHICH changes route to a person; an
Authority section says WHO may answer each gate's parks. The inbox refuses, and records,
an answer from someone outside the gate's roles. Without one, anyone the inbox accepts
may answer. Gates: acceptance, review, open, merge, credential, or * for every gate
without a line. Members go in skill-config.yaml: person.<name or tracker id>.roles.
Two more lines limit the web app's other writes (dec-088): workset (start, pause and cap
a workset), factory_control (pause the factory) and tickets (create and edit a store
ticket, tracker_backend: store). * never covers them; without a line,
anyone signed in may. A handlers line says who may grant a handler can-block, required or a
core override (prod-code-handlers promote); without one it takes factory_control's roles.
An agents line says who may make, edit, run, pause, reset and delete long-running agents;
without one it takes factory_control's roles.
Ticket actions that change something (dec-094: pc hold, release, retry, rework and distill
in a tracker comment) each take a line of their own; without one, factory_control's roles,
and with neither, anyone who may answer a park.
Copy the section below this comment to use it.

## Authority

- merge: maintainers
- *: maintainers, reviewers
- workset: maintainers
- factory_control: maintainers
- handlers: maintainers
- agents: maintainers
- retry: maintainers
-->

<!--
What an agent may answer (optional, dec-074). Every park waits on a person. A Delegate
section lets the factory's delegate (an agent) answer a gate's parks instead, when the
condition you write holds; it abstains, leaving the park to a person, when unsure. Without
a section it answers nothing. It never answers a proposal or an exception, never a
credential park, and never ratifies. Gates: acceptance, review, open, merge, or * for every
gate without a line. Its answers show as "by agent, via delegate" wherever answers show.
Copy the section below this comment to use it.

## Delegate

- merge: the change is docs, tests or comments only, and CI is green
- acceptance: judgment items about wording, naming or docs
-->
