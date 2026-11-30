---
name: paseo-dispatch
description: >-
  Send one small, self-contained task to a Paseo subagent with a short inline
  briefing. No documents, no confirmation, no retry. Use when the user says
  "dispatch", "直接交给 subagent", "派给 agent", or asks to hand a simple task
  to an agent right away.
user-invocable: true
argument-hint: "[--worktree] <agent spec> <task>"
---

# Dispatch

Send one small, independent task to a fresh Paseo subagent. The briefing goes inline in the launch prompt. No documents, no confirmation step.

Use this for a task that one sentence can describe, one agent can finish alone, and nobody depends on as an input to other work. If the task is bigger or part of a settled split, use **paseo-delegate** instead.

Use the user's request and current conversation as input, including any arguments supplied with the skill invocation.

## Prerequisites

Read the **paseo** skill. Call `list_profiles` before choosing the agent. Do not create the agent until you have read the configured profiles and their `notes`.

## Parse arguments

| Argument            | Meaning                                                                                                   |
| ------------------- | --------------------------------------------------------------------------------------------------------- |
| `--worktree`        | Run in a new worktree workspace instead of the current one. Use it only when parallel edits may collide.    |
| `使用 X agent 完成 T` / `use X agent for T` | Task T runs on the profile named X. Materialize it into `create_agent` as described by the paseo skill. |
| `使用 X 的 M 模型 完成 T` / `use X model M for T` | Task T runs on `provider: "X/M"`. Confirm the model and mode with `inspect_provider` before launch. |
| `完成任务 T` / `do task T`       | No agent named. Pick the profile whose `notes` fit the task. There is no default profile. If none fits, use provider discovery and tell the user. |

Both spellings, Chinese and English, are the same syntax.

Profiles come from `list_profiles`. Create one with the **paseo-agents** skill when none fits the work.

The arguments are shorthand. The same request in plain words works too, in Chinese or English: "把这个小修直接派给 codex，不用确认" or "dispatch this small fix to codex" means profile `codex`, no confirmation. When a wording is ambiguous, ask; do not guess. Dispatch never confirms by default, so "不用确认" or "no confirmation" changes nothing.

## Briefing

Write the briefing inline as the launch prompt. Keep it under 20 lines. Do not write a document.

```text
## Task
[One imperative sentence.]

## Files
- `path/to/file.ts` — what it is and why it matters
- `AGENTS.md` — project conventions; read first

## Scope
- In: [what may change]
- Out: [what must not change]

## Done when
- [Verifiable completion criterion]

## Report back
Files changed (paths) / how it was verified (command and result) / anything that behaved differently than described. Under 10 lines.
```

Rules:

- Paths over pasting. Name a file and why it matters; let the subagent read it.
- Decisions in, discussion out. Give the conclusion, not the conversation that reached it.
- Do not drop a constraint that affects correctness just to stay short.
- If the briefing cannot fit in 20 lines, the task is not small. Stop and suggest **paseo-delegate** to the user.

## Launch

Create the agent with a `[Dispatch] <task>` title and the briefing as `initialPrompt`. Default placement is the current workspace; pass the worktree `workspaceId` only with `--worktree`. `notifyOnFinish` stays at its default. Finish the turn and wait for the notification. Do not poll.

## Verify and report

Verify the result yourself: read the diff and rerun the relevant build or tests. Do not report a result as verified on the subagent's word.

One attempt only. If the result falls short, take the task back and finish it yourself. No retry round.

Then `archive_agent` the subagent and report briefly: passed or taken back, what changed, and any problem met during execution, whether or not the task passed in the end.
