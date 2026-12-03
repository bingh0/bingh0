**[treecontext](https://github.com/bingh0/treecontext-mcp)** — a searchable
local journal of your AI coding agent's sessions: recall instead of compaction.
It stands on its own; nothing below is needed to use it.

### Agentic BDD

You already believe in BDD. The open question is what survives of it when an
agent writes the code — and, more and more, the scenarios.

My answer: the human stays where BDD always put them, in the conversation about
behaviour. The agent records that intent as needs and rulings, then writes
everything beneath it: scenarios, step definitions, code, tests. Every change to
a scenario cites a ruling.

- **/scope** — the discovery conversation, run by an agent: a structured scoping
  interview, one question at a time, behaviour only, that turns a project idea
  into reviewable Gherkin feature files. Every ruling is recorded with who said
  it.
- **[docketry](https://github.com/bingh0/docketry)** — lints that record: which
  statements nobody ratified, which behaviour has no failure case, which need
  nothing serves.
- **[gherkin-node-test](https://github.com/bingh0/gherkin-node-test) ·
  [gherkin-cargo-test](https://github.com/bingh0/gherkin-cargo-test)** — run
  the scenarios the agent wrote from that interview as acceptance tests, on
  your runtime's own test runner (`node --test`, `bun test`, `deno test`,
  `cargo test`), and treat every silence as a bug.
- **[The failure ladder](https://github.com/bingh0/gherkin-node-test/blob/main/docs/failure-ladder.md)**
  — the playbook for the reviewing agents: the ways we have seen an
  agent-built suite go green while wrong, each with its tell, the catch that
  exposes it, and a real specimen. A failure that fits no row becomes the next
  row.
- **[gherkin-trace](https://github.com/bingh0/gherkin-trace)** — reads the
  feature files, their run history and the agent's journal to show where
  reviewed scenarios were weakened, and where human attention is needed.
