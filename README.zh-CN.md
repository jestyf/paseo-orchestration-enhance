# paseo-orchestration-enhance

[English](README.md) | 中文说明
三个让 Paseo 编排更好用的 skill：agent 配置一次按名字调用，小任务不用仪式直接派出去，已拆分的任务用受控上下文并行交给多个 subagent。

## 三个 skill

| Skill            | 做什么                                                                 |
| ----------------- | ---------------------------------------------------------------------- |
| `paseo-agents`   | 列出 provider、模型和 profile；保存 profile；为某类工作推荐模型          |
| `paseo-dispatch` | 把一件小任务用内联 briefing 派给 subagent。不写文档，不用确认            |
| `paseo-delegate` | 把已拆分的开发任务并行派给 subagent。先写文档，确认后启动                |

典型顺序：先用 `paseo-agents` 配好 profile，再在 `paseo-dispatch` 或 `paseo-delegate` 里按名字调用。

详细对比和选择方法见 [SKILLS.zh-CN.md](SKILLS.zh-CN.md)。

## 安装

克隆仓库，把每个 skill 目录复制或软链接到你的 agent 会读取的 skills 目录。

```bash
git clone https://github.com/jestyf/paseo-orchestration-enhance.git paseo-orchestration-enhance
cd paseo-orchestration-enhance
```

复制：

```bash
mkdir -p ~/.agents/skills
cp -R skills/paseo-agents skills/paseo-dispatch skills/paseo-delegate ~/.agents/skills/
```

或者软链接，这样 `git pull` 之后 skill 直接生效：

```bash
mkdir -p ~/.agents/skills
for s in paseo-agents paseo-dispatch paseo-delegate; do
  ln -s "$PWD/skills/$s" ~/.agents/skills/$s
done
```

如果 agent 读取的是 `~/.claude/skills/`，换那个路径再执行一遍。每个 skill 就是一个目录加一个 `SKILL.md`；两个 README 是可选的，只给人看。

验证：让 agent 列出它的 skills，或者直接运行：

```
/paseo-agents list
```

## 快速开始

```
/paseo-agents recommend 项目分析
```

给出 3–4 个 provider/model 组合，附 thinking 等级和 mode。你选一个，它保存为 profile。

```
/paseo-dispatch 使用 reviewer agent 检查 src/auth 的改动有没有问题
```

把一件小任务连同简短 briefing 派给 `reviewer` 这个 profile。

```
/paseo-delegate --worktree 使用 codex-worker 完成登录模块，使用 reviewer 完成注册模块
```

写共享上下文、设计文档和每任务一份的文档，展示调度表，确认后两个任务同时启动。自然语言也可以："登录模块交给 codex-worker，注册模块用 reviewer，各自开 worktree"。

## 环境要求

- 运行中的 Paseo daemon，且 agent 能使用 Paseo 的 MCP 工具
- `paseo-agents` 需要 `paseo` CLI 在 `PATH` 上，改完 profile 后 reload daemon
- `paseo-agents` 需要 Paseo 配置文件的写权限

## 目录结构

```
skills/
  paseo-agents/     SKILL.md, README.md, README.zh-CN.md
  paseo-dispatch/   SKILL.md, README.md, README.zh-CN.md
  paseo-delegate/   SKILL.md, README.md, README.zh-CN.md
SKILLS.md           什么时候用哪个 skill
SKILLS.zh-CN.md
```

## 许可证

MIT
