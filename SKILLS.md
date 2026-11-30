# When to use which skill

[中文说明](SKILLS.zh-CN.md) | English

This repository provides three Paseo skills. paseo-delegate and paseo-dispatch hand work to subagents; in both, the parent agent keeps ownership, verifies the result and reports, and they differ in task size and in how much preparation precedes the handoff. paseo-agents manages agent profiles, which the other two call by name.

## In one sentence

- **paseo-dispatch**: one small task, said on the spot, sent right away.
- **paseo-delegate**: a set of designed and split development tasks, documented first, then sent.
- **paseo-agents**: inspect and configure agent profiles, or describe a kind of work and get a model recommendation.

## Comparison

|                 | paseo-dispatch                        | paseo-delegate                               |
| --------------- | ------------------------------------- | -------------------------------------------- |
| Task source     | Said on the spot                      | A split settled in the main conversation     |
| Task size       | One sentence, finished by one agent   | One or more development tasks with a design  |
| Prior discussion| None                                  | A few rounds of design discussion            |
| Context carrier | Inline briefing (under 20 lines)      | `shared/` plus one document per task         |
| Confirmation    | None                                  | Yes by default, `--yes` skips it             |
| Parallel tasks  | One                                   | Many                                         |
| Dependencies    | Not applicable                        | A dependent task starts after upstream passes |
| On failure      | Parent takes it back                  | One retry, then the parent takes it back     |
| Subagent title  | `[Dispatch] <task>`                   | `[Delegate] <task>`                          |

## Use paseo-dispatch when

All three hold: one sentence describes it, one agent can finish it alone, and no other work depends on its output.

- Add unit tests to one function
- Fix a small, well-understood bug where cause and fix are clear
- Mechanical renaming, import cleanup, formatting
- Add type annotations to one module
- Write one small, well-specified utility function
- Generate one more file following an existing pattern

Example:

```
/paseo-dispatch use codex agent for: add unit tests for the date formatter in utils/format.ts
```

## Use paseo-delegate when

The main conversation has settled the overall design, the task split, the interfaces between tasks and the acceptance criteria for each task, and these tasks now go to subagents.

- One feature split into several modules developed in parallel
- Interfaces between tasks must be frozen before work proceeds separately
- Tasks depend on each other and must start in order
- A task needs a detailed workflow, stop conditions and acceptance criteria
- Several agents on different models take different tasks

Example:

```
/paseo-delegate --worktree use codex agent for login module, use claude opus model for signup module
```

## Use paseo-agents when

Prepare a callable agent before delegating.

- See which providers are connected and which models are available
- Name a provider/model pair so later commands can refer to it by name
- Describe a kind of work, such as "project analysis" or "mechanical tasks", and let the skill recommend a model, then write it after confirmation
- Change the thinking level, mode or notes of a saved profile
- Give every profile clear notes, because delegate and dispatch select by notes when no agent is named

Example:

```
/paseo-agents list
/paseo-agents recommend project analysis
/paseo-agents add fast codex gpt-6-luna --thinking medium --notes "Mechanical tasks, cheap and fast"
```

## How to choose

1. **Not designed or split yet?** Discuss it in the main conversation first, then use delegate. Dispatch does not split.
2. **Several subagents in parallel?** Delegate. Dispatch sends one at a time.
3. **Need documents for a detailed design and interfaces?** Delegate. Dispatch has only a briefing.
4. **Other work depends on this task's output?** Delegate; it handles dependency order.
5. **None of the above, just a small task?** Dispatch.
6. **No fitting agent yet, or unsure which model?** Set one up with paseo-agents first, then delegate.

## Edge cases

- **The dispatch briefing does not fit**: 20 lines are not enough, so the task is not small. The skill suggests delegate.
- **Delegate with a single task**: it works, but the documents and confirmation add overhead. If the task is simple enough, dispatch fits better.
- **Want dispatch but with confirmation**: dispatch has no confirmation step. Use delegate.
- **Want to hand off the whole task and step away**: neither. Use paseo-handoff.
- **Want an opinion only, no code changes**: use paseo-advisor or paseo-committee.
- **Want to change a profile without the recommendation flow**: use `paseo-agents add` or `update` directly.
