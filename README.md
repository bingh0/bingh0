### Agentic BDD

You already believe in BDD. The open question is what survives of it when an
agent writes the code — and, more and more, the scenarios.

My answer: the human stays where BDD always put them, in the conversation about
behaviour. The agent records that intent as needs and rulings, then writes
everything beneath it: scenarios, step definitions, code, tests. Every change to
a scenario cites a ruling.

- **/scope** — the discovery conversation, run by an agent: one question at a
  time, options not defaults, behaviour only. Every ruling is recorded with who
  said it.
- **[docketry](https://github.com/bingh0/docketry)** — lints that record: which
  statements nobody ratified, which behaviour has no failure case, which need
  nothing serves.
- **[gherkin-node-test](https://github.com/bingh0/gherkin-node-test) ·
  [gherkin-cargo-test](https://github.com/bingh0/gherkin-cargo-test)** — the
  smallest honest Gherkin runners. Every silence is a failure: an unbound step,
  a committed `@only`, a filter that runs nothing, a step definition no
  scenario uses.
- **[gherkin-trace](https://github.com/bingh0/gherkin-trace)** — reads the
  feature files, their run history and the agent's journal to show where
  reviewed scenarios were weakened, and where human attention is needed.
- **[treecontext](https://github.com/bingh0/treecontext-mcp)** — the agent's
  searchable journal across sessions, so a rejected option stays rejected.
- **[The failure ladder](https://github.com/bingh0/gherkin-node-test/blob/main/docs/failure-ladder.md)**
  — the playbook for the reviewing agents: every way we have seen an
  agent-built suite go green while wrong, each with its tell, the catch that
  exposes it, and a real specimen. A failure that fits no row becomes the next
  row.

In the last treecontext release, the human signed a scope of 187 scenarios
after reading 20 decisions in plain language: 16 chosen by two independent
reviewer agents, 4 flagged by the interviewer as its least sure. The signature
records that the scenario text itself went unread.
