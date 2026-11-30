# paseo-dispatch

[中文说明](README.zh-CN.md) | English

Send one small, self-contained task to a Paseo subagent with a short inline briefing. No documents, no confirmation, no retry. The parent agent verifies the result and reports.

For a side-by-side comparison with the other two skills and guidance on which to pick, see [SKILLS.md](../../SKILLS.md).

## When to use

Use it for a task that one sentence can describe, one agent can finish alone, and nobody depends on as an input to other work: a small fix, a mechanical cleanup, a single well-specified function.

For a task that is bigger, or part of a split settled in the main conversation, use `paseo-delegate` instead.

|                    | `paseo-delegate`               | `paseo-dispatch`          |
| ------------------ | ------------------------------ | ------------------------- |
| Task source        | A split settled in conversation | Said on the spot          |
| Context carrier    | Shared and per-task documents  | Inline briefing           |
| Confirmation       | Yes by default                 | None                      |
| Retry              | One round                      | None; parent takes it back |
| Parallel tasks     | Many                           | One                       |

## Usage

```
/paseo-dispatch [--worktree] <agent spec> <task>
```

| Argument                | Meaning                                                   |
| ----------------------- | --------------------------------------------------------- |
| `--worktree`            | Run in a new worktree workspace; only when edits may collide |
| `use X agent for T`     | Task T runs on the profile named X                        |
| `use X model M for T`   | Task T runs on provider X, model M                        |
| `do task T`             | No agent named; pick the profile whose notes fit the task |

Example:

```
/paseo-dispatch use codex agent for: add unit tests for the date formatter in utils/format.ts
```

### Natural language

Plain words work the same way:

> Dispatch this small fix to codex.

Dispatch never confirms, so "no confirmation needed" changes nothing. Ambiguous wording still makes the skill ask first.

See the repository [README.md](../../README.md) for installation.

## How it works

1. **Parse.** Read the paseo skill, call `list_profiles`, resolve the agent and the task.
2. **Brief.** Write a briefing under 20 lines inline: Task, Files, Scope, Done when, Report back. If it does not fit, the task is not small and the skill suggests `paseo-delegate`.
3. **Launch.** One subagent, titled `[Dispatch] <task>`, in the current workspace. The parent waits for the notification; no polling.
4. **Verify and report.** The parent reads the diff and reruns the relevant build or tests. One attempt only; on failure the parent takes the task back. Then it archives the subagent and reports the result and any problem met.

## Requirements

- A running Paseo daemon with the paseo MCP tools available
- At least one agent profile configured, or a reachable provider

## License

MIT
