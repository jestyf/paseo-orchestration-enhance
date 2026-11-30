# paseo-dispatch

[English](README.md) | 中文说明
把一个小的、自包含的任务直接派给 Paseo subagent，只带一段简短的内联 briefing。不写文档、不用确认、不重试。父 agent 验收结果并汇报。

## 什么时候用

适合一句话说得清、一个 agent 能独立完成、且没有其它工作依赖其产出的任务：一个小修复、一次机械清理、一个规格明确的小函数。

如果任务更大，或者属于主对话里已经拆分好的方案，改用 `paseo-delegate`。

|                    | `paseo-delegate`           | `paseo-dispatch`            |
| ------------------ | -------------------------- | --------------------------- |
| 任务来源           | 主对话里定好的拆分方案     | 当场说的一件事              |
| 上下文载体         | 共享文档 + 每任务文档      | 内联 briefing               |
| 确认               | 默认需要                   | 无                          |
| 重试               | 一轮                       | 无，父 agent 收回自己做      |
| 并行任务数         | 多个                       | 一个                        |

与另外两个 skill 的详细对比和选择方法见 [SKILLS.zh-CN.md](../../SKILLS.zh-CN.md)。

## 用法

```
/paseo-dispatch [--worktree] <agent 说明> <任务>
```

| 参数                       | 作用                                       |
| -------------------------- | ------------------------------------------ |
| `--worktree`               | 在新 worktree 里跑，仅在改动可能冲突时用   |
| `使用 X agent 完成 T` / `use X agent for T` | 任务 T 用名为 X 的 agent profile           |
| `使用 X 的 M 模型 完成 T` / `use X model M for T` | 任务 T 用 X provider 的 M 模型             |
| `完成任务 T` / `do task T` | 不指定 agent，按任务性质挑最合适的 profile |

示例：

```
/paseo-dispatch 使用 codex agent 把 utils/format.ts 里的日期格式化补上单测
```

### 自然语言

中文和英文写法是同一套语法。自然语言同样可以：

> 把这个小修直接派给 codex

dispatch 本来就不确认，所以"不用确认"没有额外效果。有歧义时 skill 仍会先问。

## 工作流程

1. **解析。** 读 paseo skill，调 `list_profiles`，确定 agent 和任务。
2. **Briefing。** 内联写一段 20 行以内的 briefing：Task、Files、Scope、Done when、Report back。写不下说明任务不小，skill 会建议改用 `paseo-delegate`。
3. **启动。** 一个 subagent，标题 `[Dispatch] <任务>`，在当前 workspace。父 agent 等通知，不轮询。
4. **验收和汇报。** 父 agent 读 diff、复跑相关的构建或测试。只试一次，失败就收回自己做。然后归档 subagent，汇报结果和执行中遇到的问题。

安装方式见仓库根目录的 [README.zh-CN.md](../../README.zh-CN.md)。

## 环境要求

- 运行中的 Paseo daemon，且 paseo MCP 工具可用
- 至少配置了一个 agent profile，或有可用的 provider

## 许可证

MIT
