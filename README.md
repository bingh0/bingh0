**[treecontext](https://github.com/bingh0/treecontext-mcp)** — a searchable
local journal of your AI coding agent's sessions: recall instead of compaction.
It stands on its own; nothing below is needed to use it.

### Agentic Behavior-Driven Development (aBDD)

When an agent writes the code, typing it is no longer the hard part. The hard
part is getting the agent to build what you meant, and knowing when its "done"
isn't. Intent stated in a chat fades across sessions, and tests written by the
agent that wrote the code can pass without checking anything you cared about.
And every fix or new feature risks quietly breaking something that used to work.

Behavior-driven development (BDD) is a twenty-year-old answer to the same gap
between people: agree on behavior as concrete examples, called scenarios,
written in Gherkin, a plain-language grammar of *Given… When… Then…* steps.
Each scenario runs as a test, with a small piece of code (a step definition)
behind each line. Many teams found it high-friction: someone has to hold the
discovery conversations, write and maintain the scenarios, and keep the step
definitions from rotting as the code changes.

aBDD hands that work to the agent. The agent conducts an interactive scoping
interview and records what was decided and who decided it. It writes the
scenarios, writes the step definitions behind them, and writes the code. Test
runners turn each scenario into a test, and when scenarios and step definitions
fall out of step (a line with no code behind it, code that no line uses), the
run fails loudly and says what is wrong and where, so the agent can fix it.
Because every scenario runs on every change, a fix or a new feature that breaks
agreed behavior turns a scenario red, and its name says which behavior broke.
You stay in the conversation about what you want throughout
the development process.

- **[/scope](https://github.com/bingh0/gherkin-node-test/tree/main/plugins/scope)**
  — the discovery conversation, run by an agent: a structured scoping
  interview, one question at a time, behavior only, that turns a project idea
  into reviewable Gherkin feature files.
- **[docketry](https://github.com/bingh0/docketry)** — defines how that
  interview record is written so it stays traceable: one dated entry per
  ruling, tagged with who supplied it, so changes over time stay on the
  record. It reports which statements nobody ratified, which behavior has no
  failure case, and which need nothing serves, and it enforces the record's
  structure by linting it.
- **[gherkin-node-test](https://github.com/bingh0/gherkin-node-test) ·
  [gherkin-cargo-test](https://github.com/bingh0/gherkin-cargo-test)** — run
  the scenarios the agent wrote from that interview as acceptance tests, on
  your runtime's own test runner (`node --test`, `bun test`, `deno test`,
  `cargo test`), and treat every silence as a bug. They cover code built in
  JavaScript or TypeScript (gherkin-node-test) and Rust (gherkin-cargo-test);
  for another language, use a Gherkin runner for that language.
- **[The failure ladder](https://github.com/bingh0/gherkin-node-test/blob/main/docs/failure-ladder.md)**
  — the playbook for the reviewing agents: the ways we have seen an
  agent-built suite go green while wrong, each with its tell, the catch that
  exposes it, and a real specimen. A failure that fits no row becomes the next
  row.
- **[gherkin-trace](https://github.com/bingh0/gherkin-trace)** — reads the
  feature files, their run history and the agent's journal to show where
  reviewed scenarios were weakened, and where human attention is needed.
