# When to use which skill

This repository provides two skills that hand work to Paseo subagents. In both, the parent agent keeps ownership, verifies the result and reports. They differ in task size and in how much preparation precedes the handoff.

## In one sentence

- **paseo-dispatch**: one small task, said on the spot, sent right away.
- **paseo-delegate**: a set of designed and split development tasks, documented first, then sent.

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
/paseo-dispatch 使用 codex agent 把 utils/format.ts 里的日期格式化补上单测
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
/paseo-delegate --worktree 使用 codex agent 完成登录模块，使用 claude 的 opus 模型 完成注册模块
```

## How to choose

1. **Not designed or split yet?** Discuss it in the main conversation first, then use delegate. Dispatch does not split.
2. **Several subagents in parallel?** Delegate. Dispatch sends one at a time.
3. **Need documents for a detailed design and interfaces?** Delegate. Dispatch has only a briefing.
4. **Other work depends on this task's output?** Delegate; it handles dependency order.
5. **None of the above, just a small task?** Dispatch.

## Edge cases

- **The dispatch briefing does not fit**: 20 lines are not enough, so the task is not small. The skill suggests delegate.
- **Delegate with a single task**: it works, but the documents and confirmation add overhead. If the task is simple enough, dispatch fits better.
- **Want dispatch but with confirmation**: dispatch has no confirmation step. Use delegate.
- **Want to hand off the whole task and step away**: neither. Use paseo-handoff.
- **Want an opinion only, no code changes**: use paseo-advisor or paseo-committee.
