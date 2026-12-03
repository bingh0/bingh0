**[treecontext](https://github.com/bingh0/treecontext-mcp)** — a searchable
local journal of your AI coding agent's sessions: recall instead of compaction.
It stands on its own; nothing below is needed to use it.

### Agentic Behavior-Driven Development (aBDD)

When an agent writes the code, typing it is no longer the hard part. The hard
part is getting the agent to build what you meant, and knowing when its "done"
isn't. Intent stated in a chat fades across sessions, and tests written by the
agent that wrote the code can pass without checking anything you cared about.

Behavior-driven development (BDD) is a twenty-year-old answer to the same gap
between people: agree on behavior as concrete examples in plain language
(*Given… When… Then…*) and run those examples as tests, with a small piece of
code (a step definition) behind each line. Many teams found it
high-friction: someone has to hold the discovery conversations, write and
maintain the scenarios, and keep the step definitions from rotting as the code
changes.

aBDD hands that work to the agent. The agent runs the scoping interview and
records what was decided and who decided it; it writes the scenarios, binds
them and builds the code; and the runners fail loudly on the silent gaps that
let a suite stop checking: an unbound step, a dead step definition, a filter
that runs nothing. You stay in the conversation about behavior, not in the
Gherkin.

- **/scope** — the discovery conversation, run by an agent: a structured scoping
  interview, one question at a time, behavior only, that turns a project idea
  into reviewable Gherkin feature files. Every ruling is recorded with who said
  it.
- **[docketry](https://github.com/bingh0/docketry)** — lints that record: which
  statements nobody ratified, which behavior has no failure case, which need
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
