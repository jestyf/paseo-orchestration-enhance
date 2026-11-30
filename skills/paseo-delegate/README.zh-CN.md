# paseo-delegate

[English](README.md) | 中文说明
把已经拆分好的独立开发任务委派给 Paseo subagent。先写共享上下文、设计文档和每任务一份的独立文档，再为每个任务并行启动一个 subagent，并控制传给它的上下文。父 agent 保留对整体任务的所有权，负责验收和整合。

## 什么时候用

在主对话里的设计讨论和任务拆分定案之后使用。这个 skill 不负责设计和拆分，它从拆分方案开始：写文档、委派、验收、整合。

和其它 paseo skill 的区别：

| Skill             | 用途                                         |
| ----------------- | -------------------------------------------- |
| `paseo-delegate`  | 把独立开发任务交给 subagent，父 agent 验收整合 |
| `paseo-handoff`   | 移交整个任务，放弃所有权                       |
| `paseo-advisor`  | 找一个 agent 给第二意见，不动手               |
| `paseo-committee` | 两个 agent 并行分析，产出计划                 |

与另外两个 skill 的详细对比和选择方法见 [SKILLS.zh-CN.md](../../SKILLS.zh-CN.md)。

## 用法

```
/paseo-delegate [--yes] [--worktree] <agent 说明> <任务>[，<agent 说明> <任务>…]
```

多个任务用 `，`、`,`、`;`、`；` 或换行分隔。中文和英文写法是同一套语法。

| 参数                       | 作用                                   |
| -------------------------- | -------------------------------------- |
| `--yes`                    | 跳过确认，写完文档直接启动             |
| `--worktree`               | 每个任务一个独立 worktree              |
| `使用 X agent 完成 T` / `use X agent for T` | 任务 T 用名为 X 的 agent profile       |
| `使用 X 的 M 模型 完成 T` / `use X model M for T` | 任务 T 用 X provider 的 M 模型         |
| `完成任务 T` / `do task T` | 不指定 agent，按任务性质挑最合适的 profile |

示例：

```
/paseo-delegate --worktree 使用 codex agent 完成登录模块，使用 claude 的 opus 模型 完成注册模块
```

### 自然语言

参数只是速记法，同样的意思用自然语言说也可以：

> 把登录模块交给 codex，注册模块用 claude 的 opus，各自开 worktree，不用确认直接开始。

有歧义时 skill 会先问。自然语言不改变默认行为：除非明确说了不用确认，否则仍会展示调度表等你确认。

## 工作流程

1. **解析。** 读 paseo skill，调 `list_profiles`，把请求解析成调度表：任务、agent、落点、依赖。
2. **写文档**到 `<tmp>/<项目名>/delegate-task/`：`shared/context.md`、`shared/design.md`，以及每个任务一份 `tasks/NN-<slug>.md`。决策进、讨论不进；路径优于粘贴。
3. **确认。** 展示调度表并等待。`--yes` 跳过这一步。
4. **启动。** 每个任务一个 subagent，标题 `[Delegate] <任务>`，启动 prompt 很薄，只指向文档。互相独立的任务并行启动；有依赖的任务等上游任务验收通过后再启动。
5. **协调。** 不轮询。权限请求转给用户。subagent 缺上下文时只补缺的那一块。
6. **验收。** 父 agent 自己读 diff、复跑构建和测试。失败只重试一轮，再失败就把任务收回来自己做。
7. **整合和汇报。** 合并 worktree 分支，跑整体验证，归档 subagent，汇报每个任务的状态以及执行过程中遇到的全部问题。

## 文档

```text
<tmp>/<项目名>/delegate-task/
  shared/
    context.md      项目背景、约定、构建和测试命令
    design.md       总体设计、任务间冻结接口、依赖图
  tasks/
    01-<slug>.md    每个任务一份
    02-<slug>.md
```

每份任务文档包含：Objective、Background、Design、Interfaces (frozen)、References、Scope (In / Out)、Workflow、Deliverables、Acceptance、Report back。

subagent 只读 `shared/` 和自己那一份任务文档，不读其它任务的文档。

安装方式见仓库根目录的 [README.zh-CN.md](../../README.zh-CN.md)。

## 环境要求

- 运行中的 Paseo daemon，且 paseo MCP 工具可用
- 至少配置了一个 agent profile，或有可用的 provider

## 许可证

MIT
