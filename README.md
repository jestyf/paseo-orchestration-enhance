# paseo-orchestration-enhance

[中文说明](README.zh-CN.md) | English

Three skills that make Paseo orchestration faster to use: name an agent once and call it by name, hand small tasks over without ceremony, and run a settled task split across parallel subagents with controlled context.

## Skills

| Skill            | What it does                                                                                          |
| ----------------- | ----------------------------------------------------------------------------------------------------- |
| `paseo-agents`   | List providers, models and profiles; save profiles; recommend a model for a kind of work              |
| `paseo-dispatch` | Send one small task to a subagent with an inline briefing. No documents, no confirmation               |
| `paseo-delegate` | Send a settled split of development tasks to parallel subagents. Documents first, confirm, then launch |

Typical order: set up profiles with `paseo-agents`, then call them by name from `paseo-dispatch` or `paseo-delegate`.

See [SKILLS.md](SKILLS.md) for a side-by-side comparison and which to pick.

## Install

Clone the repository and copy or symlink each skill directory into a skills directory your agent reads.

```bash
git clone https://github.com/jestyf/paseo-orchestration-enhance.git paseo-orchestration-enhance
cd paseo-orchestration-enhance
```

Copy:

```bash
mkdir -p ~/.agents/skills
cp -R skills/paseo-agents skills/paseo-dispatch skills/paseo-delegate ~/.agents/skills/
```

Or symlink, so `git pull` updates the skills in place:

```bash
mkdir -p ~/.agents/skills
for s in paseo-agents paseo-dispatch paseo-delegate; do
  ln -s "$PWD/skills/$s" ~/.agents/skills/$s
done
```

For an agent that reads `~/.claude/skills/`, repeat with that path. Each skill is one directory with a `SKILL.md`; the two README files are optional and only for humans.

To verify, ask the agent to list its skills, or run:

```
/paseo-agents list
```

## Quick start

```
/paseo-agents recommend project analysis
```

Proposes 3–4 provider/model combinations with a thinking level and a mode. You pick one; it is saved as a profile.

```
/paseo-dispatch use reviewer agent for: check the src/auth changes for problems
```

Sends one small task to the `reviewer` profile with a short briefing.

```
/paseo-delegate --worktree use codex-worker for login module, use reviewer for signup module
```

Writes shared context, design and one document per task, shows a dispatch table, then launches both on confirmation. Plain words work too: "give the login module to codex-worker and the signup module to reviewer, each in its own worktree".

The skills accept Chinese and English syntax alike; see each skill's SKILL.md for both spellings.

## Requirements

- A running Paseo daemon with the Paseo MCP tools available to the agent
- The `paseo` CLI on `PATH` for `paseo-agents`, which reloads the daemon after a profile change
- Write access to the Paseo config file for `paseo-agents`

## Layout

```
skills/
  paseo-agents/     SKILL.md, README.md, README.zh-CN.md
  paseo-dispatch/   SKILL.md, README.md, README.zh-CN.md
  paseo-delegate/   SKILL.md, README.md, README.zh-CN.md
SKILLS.md           When to use which skill
SKILLS.zh-CN.md
```

## License

MIT
