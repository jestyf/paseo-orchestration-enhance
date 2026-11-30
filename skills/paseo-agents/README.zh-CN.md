# paseo-agents

[English](README.md) | 中文说明
列出 Paseo 里接入的 provider、模型和 agent profile，从命令行保存 profile，并能针对某类工作推荐合适的 provider、模型、thinking 等级和 mode。

profile 存在 `~/.paseo/config.json` 的 `daemon.agentProfiles` 下。Paseo 没有提供写 profile 的 CLI 或 MCP 工具，这个 skill 直接编辑该文件并 reload daemon。

与另外两个 skill 的详细对比和选择方法见 [SKILLS.zh-CN.md](../../SKILLS.zh-CN.md)。

## 什么时候用

- "有哪些 agent 和模型能用" → `list`
- "codex 有哪些模型" → `models codex`
- "我需要一个用于项目分析的 profile，帮我分析并配置" → `recommend`
- "加一个 profile 用 codex 的 luna" → `add`
- "reviewer 改成 max thinking" → `update`
- "删掉 test-tmp" → `remove`
- "reviewer 展开成 create_agent 参数" → `show`

## 用法

```
/paseo-agents list
/paseo-agents models <provider> [filter]
/paseo-agents recommend <need> [--dry]
/paseo-agents add <name> <provider> <model> [--mode <id>] [--thinking <id>] [--option <key>=<value>] [--notes "<text>"]
/paseo-agents update <name> [--mode <id>] [--thinking <id>] [--option <key>=<value>] [--notes "<text>"]
/paseo-agents remove <name>
/paseo-agents show <name>
```

自然语言同样可以。

## recommend 的工作方式

1. **需求画像。** 从描述里提取：能力档位（strong / balanced / fast）、读写权限（只读 / 可写）、约束（成本、provider 偏好）。
2. **收集目录。** `list_providers`，只留可用的，对每个调 `list_models`。
3. **给出 3–4 个候选**，按匹配度排序，尽量覆盖不同 provider 家族。每个候选标注依据：`list_models` 有描述的标 `provider description`，没有的标 `model knowledge`。
4. **选择 mode**，按任务性质：分析、review、排障用只读 mode（`plan`）；实现类用默认权限 mode。
5. **展示建议并停下。**

```text
Need: 项目分析  →  strong reasoning, read-only

  A. antigravity / gemini-4-carbon    thinking high   mode plan    source: model knowledge
     Strong reasoning tier.
  B. codex / gpt-6.2-astra            thinking xhigh  mode plan    source: provider description
     "Our most capable model for complex coding and professional work."
  ...

Reply A–D, or name any provider/model. You can adjust thinking or mode.
```

6. **写入选中的 profile。** 用户选好后，skill 展示完整条目（含派生的 `name` 和 `notes`），然后写入。

`recommend` 必须等用户确认，没有跳过选项。`--dry` 在建议后停下，用户要求时才写入。

## profile 条目

```json
{
  "id": "agent_profile_<10 random>_<13 random>",
  "name": "reviewer",
  "provider": "codex",
  "model": "gpt-6.2-sol",
  "modeId": "plan",
  "thinkingOptionId": "high",
  "options": {},
  "notes": "Use for review work: analyze a project or a change for problems."
}
```

`notes` 告诉 paseo-delegate 和 paseo-dispatch 这个 profile 适合什么工作。它们在没指定 agent 时读取它。没有默认 profile；skill 按 notes 匹配任务。

## 写入流程

1. 用 `inspect_provider` 校验 model、mode、thinking 和 option 的 ID。
2. 备份 `~/.paseo/config.json`。
3. 用一小段 Python 脚本只修改 `daemon.agentProfiles`。
4. `paseo reload --json`，检查 `appliedPaths` 含 `daemon.agentProfiles`。不需要重启。
5. 用 `list_profiles` 确认，删除备份。失败时恢复备份。

安装方式见仓库根目录的 [README.zh-CN.md](../../README.zh-CN.md)。

## 环境要求

- 运行中的 Paseo daemon，且 `paseo` CLI 在 `PATH` 上
- 对 `~/.paseo/config.json` 有写权限

## 许可证

MIT
