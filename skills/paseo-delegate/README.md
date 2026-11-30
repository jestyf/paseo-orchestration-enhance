# paseo-delegate

[中文说明](README.zh-CN.md) | English

Delegate already-split independent development tasks to Paseo subagents. Writes shared context, design and per-task documents first, then launches one subagent per task in parallel with controlled context. The parent agent keeps ownership of the overall task and verifies and integrates the results.

For a side-by-side comparison with the other two skills and guidance on which to pick, see [SKILLS.md](../../SKILLS.md).

## When to use

Use it after the design discussion and the task split are settled in the main conversation. This skill does not design or split. It starts from the split: write documents, delegate, verify, integrate.

It differs from the other paseo skills:

| Skill             | Purpose                                                      |
| ----------------- | ------------------------------------------------------------ |
| `paseo-delegate`  | Hand independent development tasks to subagents; the parent verifies and integrates |
| `paseo-handoff`   | Hand off the whole task and give up ownership                 |
| `paseo-advisor`  | Get a second opinion from one agent; no edits               |
| `paseo-committee` | Two agents analyze in parallel and produce a plan            |

## Usage

```
/paseo-delegate [--yes] [--worktree] <agent spec> <task>[, <agent spec> <task>…]
```

Separate multiple assignments with a comma, a semicolon or a newline.

| Argument                  | Meaning                                                       |
| ------------------------- | ------------------------------------------------------------- |
| `--yes`                   | Skip confirmation and launch once the documents are written   |
| `--worktree`              | One worktree workspace per task instead of the current one    |
| `use X agent for T`       | Task T runs on the profile named X                            |
| `use X model M for T`     | Task T runs on provider X, model M                            |
| `do task T`               | No agent named; pick the profile whose notes fit the task     |

Example:

```
/paseo-delegate --worktree use codex agent for login module, use claude opus model for signup module
```

### Natural language

The arguments are shorthand. The same request in plain words works too:

> Give the login module to codex and the signup module to claude's opus, each in its own worktree, and start without confirmation.

Ambiguous wording makes the skill ask first. Natural language does not change the default: the dispatch table is still shown and waits for confirmation unless the user clearly said to skip it.

See the repository [README.md](../../README.md) for installation.

## How it works

1. **Parse.** Read the paseo skill, call `list_profiles`, parse the request into a dispatch table: task, agent, placement, dependencies.
2. **Write documents** under `<tmp>/<project>/delegate-task/`: `shared/context.md`, `shared/design.md` and one `tasks/NN-<slug>.md` per task. Decisions in, discussion out. Paths over pasting.
3. **Confirm.** Show the dispatch table and wait. `--yes` skips this step.
4. **Launch.** One subagent per task, titled `[Delegate] <task>`, with a thin prompt that points at the documents. Independent tasks launch in parallel; a dependent task waits for its upstream task to pass verification.
5. **Coordinate.** No polling. Forward permission requests to the user. Send only the missing context when a subagent needs more.
6. **Verify.** The parent reads the diff and reruns build and tests itself. One retry on failure, then it takes the task back.
7. **Integrate and report.** Merge worktree branches, run full verification, archive subagents, and report every task status together with every problem met during execution.

## Documents

```text
<tmp>/<project>/delegate-task/
  shared/
    context.md      Project background, conventions, build and test commands
    design.md       Overall design, frozen interfaces between tasks, dependency graph
  tasks/
    01-<slug>.md    One document per task
    02-<slug>.md
```

Each task document contains: Objective, Background, Design, Interfaces (frozen), References, Scope (In / Out), Workflow, Deliverables, Acceptance and Report back.

A subagent reads `shared/` plus its own task document and nothing else.

## Requirements

- A running Paseo daemon with the paseo MCP tools available
- At least one agent profile configured, or a reachable provider

## License

MIT
