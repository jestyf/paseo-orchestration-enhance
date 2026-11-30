---
name: paseo-delegate
description: >-
  Delegate already-split independent development tasks to Paseo subagents.
  Writes shared context, design and per-task documents first, then launches
  one subagent per task in parallel with controlled context. Use when the
  user says "delegate", "hand these tasks to subagents", or invokes
  /paseo-delegate after settling a task split.
user-invocable: true
argument-hint: "[--yes] [--worktree] <agent spec> <task>[，,;； <agent spec> <task>…]"
---

# Task Delegation

The design is settled and the split is decided in the main conversation. This skill starts there: write documents, delegate, verify, integrate.

The parent agent keeps ownership of the overall task. Subagents do the work; the parent writes the brief, verifies, integrates.

Do not re-split or re-design. If the split or an interface looks wrong, ask the user before writing docs.

Use the user's request and current conversation as input, including any arguments supplied with the skill invocation.

## Prerequisites

Read the **paseo** skill. Call `list_profiles` before choosing any agent. Do not create agents until you have read the configured profiles and their `notes`.

## Parse arguments

| Argument            | Meaning                                                                                             |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| `--yes`             | Skip the confirmation step. Launch immediately after the documents are written.                      |
| `--worktree`        | Give every task its own worktree workspace instead of sharing the current one.                       |
| `使用 X agent 完成 T` / `use X agent for T` | Task T runs on the profile named X. Materialize it into `create_agent` as described by the paseo skill. |
| `使用 X 的 M 模型 完成 T` / `use X model M for T` | Task T runs on `provider: "X/M"`. Confirm the model and mode with `inspect_provider` before launch. |
| `完成任务 T` / `do task T`       | No agent named. Pick the profile whose `notes` fit the task. There is no default profile. If none fits, use provider discovery and tell the user. |

Both spellings, Chinese and English, are the same syntax.

Profiles come from `list_profiles`. Create one with the **paseo-agents** skill when none fits the work.

Split multiple assignments on `，` `,` `;` `；` or a newline. Each assignment pairs one agent spec with one task.

Task names refer to the split already settled in the main conversation. Map each one to a decided task. If a name matches nothing or matches two tasks, ask; do not guess.

Then build the dispatch table: task, agent, placement (shared workspace or worktree), dependencies.

### Natural language

The table above is shorthand. The user may say the same thing in plain words. Parse the request into the same table:

| The user says                                  | Parse as                                     |
| ---------------------------------------------- | -------------------------------------------- |
| "不用确认" / "直接开始" / "skip confirmation"      | `--yes`                                      |
| "各自开 worktree" / "separate worktrees"        | `--worktree`                                 |
| "登录模块用 codex" / "use codex for login"      | profile by name                              |
| "注册模块用 claude 的 opus" / "use claude's opus" | `provider: "claude/opus"`                    |
| Lists several tasks in one sentence            | One assignment per task                      |

The request may come in Chinese or English. Parse either the same way.

When a wording is ambiguous, such as "用快的模型" with several profiles that could fit, ask instead of guessing. A request in natural language does not change the default: still show the dispatch table and wait, unless the user clearly said to skip confirmation.

## Documents

Write the documents before any agent is created.

```text
<tmp>/<project>/delegate-task/
  shared/
    context.md      Project background, conventions, build and test commands. One copy for every task.
    design.md       Overall design conclusions, frozen interfaces between tasks, dependency graph.
  tasks/
    01-<slug>.md    One document per task.
    02-<slug>.md
```

`<tmp>` is the system temporary directory. `<project>` is the name of the current directory. One directory per project; on a later invocation, read the highest existing number in `tasks/` and continue from there. Rewrite `shared/` to reflect the current design.

Keep the directory outside the repository. Files that are not committed on the base branch are invisible inside a worktree.

Writing rules:

- Decisions in, discussion out. State what was decided and why in one line. Leave out the conversation that reached it.
- Prefer paths over pasting. Name a file and why it matters; let the subagent read it.
- Write `shared/` first. The interfaces between tasks are frozen there.
- Each task document stands alone. A subagent reads `shared/` plus its own task document and nothing else.

### Task document

```markdown
## Objective
[Imperative sentence. What "done" looks like.]

## Background
[Only the part of the design this task depends on. Do not mention other tasks.]

## Design
[Detailed design for this task: data flow, components, decisions already made.]

## Interfaces (frozen)
[Signatures, types, protocols that other tasks rely on. Changing one requires reporting to the parent first.]

## References
- `path/to/file.ts` — what it is and why it matters
- `AGENTS.md` — project conventions; read first

## Scope
- In: [files and modules this task may change]
- Out: [explicitly excluded; owned by other tasks or off-limits]

## Workflow
1. Read the references and project conventions.
2. [Implementation order, following the project's habits: tests first or implementation first.]
3. Build, typecheck and test commands: `...`

Stop and report instead of deciding alone when:
- a frozen interface does not hold,
- a file in Out must change,
- an acceptance criterion cannot be met.

## Deliverables
[Code, tests, documents.]

## Acceptance
- [ ] [Verifiable criterion]

## Report back
- Files changed (paths)
- How it was verified (command and result)
- Decisions made beyond this document
- Anything that behaved differently than described
- Blockers
Keep the report under 30 lines.
```

## Confirm before launch

Default: after writing, show the dispatch table and the document paths to the user, then end the turn. Do not create agents until the user confirms.

With `--yes`, skip the confirmation and launch immediately after the documents are written.

## Placement

- **Shared workspace (default).** Tasks run in the current workspace when they are sequential or do not overlap.
- **`--worktree`.** Create one worktree workspace per task before launching, with an explicit `baseBranch` and a short branch name derived from the task. Pass its `workspaceId` to `create_agent`.

## Launch

The launch prompt is thin. The content lives in the documents.

```text
Read these first, in order:
1. <docs-root>/shared/context.md — project background and conventions
2. <docs-root>/shared/design.md — overall design and interfaces between tasks
3. <docs-root>/tasks/01-<slug>.md — your task

Execute the task document. Rules:
- Scope Out and Interfaces are hard limits. To cross one, stop and report first.
- Do not edit the documents.
- When done, report as the task document's Report back section asks. Keep it under 30 lines.
```

Create agents with a `[Delegate] <task>` title and the launch prompt as `initialPrompt`. Launch independent tasks in one batch, in parallel. A task that depends on another starts only after the upstream task passes verification; its document then points at landed code instead of an expected interface.

## Coordinate

- Do not poll. `notifyOnFinish` reports completion, errors and permission requests. Finish the turn and wait.
- When a subagent needs more context, send only that piece with `send_agent_prompt`.
- Forward permission requests to the user. Do not approve them on the subagent's behalf.
- Use `steer` or `interrupt` only for a message that cannot wait.

## Verify

Verify the result yourself. Read the diff. Rerun the build and the tests outside the subagent. Do not report a result as verified on the subagent's word.

When a result falls short, send one round of targeted feedback to the same agent with `send_agent_prompt`, naming the failed acceptance criteria. If it still falls short, take the task back and finish it yourself. One retry only.

## Integrate and report

Merge worktree branches, run the full verification, then `archive_agent` each finished subagent.

Report to the user:

- status of every task (passed, retried, taken back, blocked),
- every problem met during execution, whether or not the task passed in the end: what the subagent raised and what verification found,
- the document paths.
