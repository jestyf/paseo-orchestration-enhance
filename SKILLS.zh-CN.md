# 三个 skill 的使用场景

[English](SKILLS.md) | 中文说明
本仓库提供三个 Paseo skill。paseo-delegate 和 paseo-dispatch 把工作交给 subagent，都由父 agent 保留所有权、验收结果并汇报，区别在于任务的规模和委派前的准备方式。paseo-agents 管理 agent profile，为前两者提供可按名字调用的 agent。

## 一句话区分

- **paseo-dispatch**：一件小事，当场说，直接派。
- **paseo-delegate**：一组已经设计好、拆分好的开发任务，先写文档再派。
- **paseo-agents**：查看和配置 agent profile，或描述一类工作让它推荐该用哪个模型。

## 对照表

|                | paseo-dispatch                 | paseo-delegate                        |
| -------------- | ------------------------------ | ------------------------------------- |
| 任务来源       | 当场说的一件事                 | 主对话里已定案的拆分方案              |
| 任务规模       | 一句话说得清、一个 agent 独立完成 | 一个或多个独立开发任务，有详细设计    |
| 前置讨论       | 不需要                         | 需要几轮设计讨论                      |
| 上下文载体     | 内联 briefing（≤ 20 行）       | `shared/` + 每任务一份文档            |
| 确认           | 无                             | 默认有，`--yes` 跳过                  |
| 并行任务       | 一个                           | 多个                                  |
| 依赖处理       | 不涉及                         | 上游验收通过后再启动下游              |
| 失败后         | 父 agent 收回自己做             | 重试一轮，再失败收回自己做            |
| 子 agent 标题  | `[Dispatch] <task>`            | `[Delegate] <task>`                   |

## 用 paseo-dispatch 的场景

同时满足三个条件：一句话能说清、一个 agent 能独立完成、没有其它工作依赖它的产出。

- 给一个函数补单元测试
- 修一个明确的小 bug，原因和改法已经清楚
- 机械性的重命名、import 整理、格式化
- 给一个模块补类型标注
- 写一个规格明确的小工具函数
- 按已有模式再生成一个类似的文件

示例：

```
/paseo-dispatch 使用 codex agent 把 utils/format.ts 里的日期格式化补上单测
```

自然语言：把 format.ts 的日期格式化补上单测，直接派给 codex。

## 用 paseo-delegate 的场景

主对话里经过几轮设计讨论，已经确定了总体设计、任务拆分、任务间接口和每任务验收项，现在要把这些任务交给 subagent 去实现。

- 一个功能拆成几个模块并行开发
- 需要先把任务间接口冻结，再分头实现
- 多个任务之间有依赖，需要按顺序启动
- 任务需要详细的开发流程、停止条件和验收项
- 需要多个 agent 用不同模型分别承担不同任务

示例：

```
/paseo-delegate --worktree 使用 codex agent 完成登录模块，使用 claude 的 opus 模型 完成注册模块
```

自然语言：登录模块交给 codex，注册模块用 claude 的 opus，各自开 worktree，不用确认。

## 用 paseo-agents 的场景

在委派之前，先准备好可按名字调用的 agent。

- 想知道当前接入了哪些 provider、哪些模型能用
- 想给某个 provider/model 组合起个名字，之后 `使用 xxx agent 完成任务` 直接引用
- 描述一类工作（如"项目分析"、"机械任务"），让 skill 推荐合适的模型并确认后写入
- 修改已有 profile 的 thinking、mode 或 notes
- delegate/dispatch 在没指定 agent 时靠 notes 匹配，所以每个 profile 都该有清楚的 notes

示例：

```
/paseo-agents list
/paseo-agents recommend 项目分析
/paseo-agents add fast codex gpt-6-luna --thinking medium --notes "机械任务，便宜快"
```

自然语言：我需要一个用于项目分析的 profile，帮我分析并配置。

## 怎么选

1. **任务还没设计、没拆分？** 先在主对话里讨论，定案后用 delegate。dispatch 不负责拆分。
2. **需要多个 subagent 并行？** delegate。dispatch 一次只派一个。
3. **需要文档承载详细设计和接口？** delegate。dispatch 只有一段 briefing。
4. **其它工作依赖这个任务的产出？** delegate，它会处理依赖顺序。
5. **以上都不是，就是一件小事？** dispatch。
6. **还没有合适的 agent，或不知道该用哪个模型？** 先用 paseo-agents 配好，再委派。

## 边界情况

- **dispatch 写不下 briefing**：20 行装不下，说明任务不小，skill 会建议改用 delegate。
- **delegate 只有一个任务**：可以用 delegate，只是文档和确认的开销显得多余；如果任务本身够简单，dispatch 更合适。
- **想用 dispatch 但要确认**：dispatch 不支持确认。需要确认就用 delegate。
- **要把整个任务移交、自己不再管**：两个都不合适，用 paseo-handoff。
- **只想听意见、不动代码**：用 paseo-advisor 或 paseo-committee。
- **想改 profile 但不想走推荐流程**：用 `paseo-agents add` 或 `update` 直接指定。
