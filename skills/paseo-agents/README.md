# paseo-agents

[中文说明](README.zh-CN.md) | English

List the providers, models and agent profiles Paseo has, save profiles from the command line, and get a recommendation for which provider, model, thinking level and mode fits a kind of work.

Profiles live in the Paseo config file under `daemon.agentProfiles`. Paseo offers no CLI or MCP tool for writing them; this skill edits that file and reloads the daemon.

For a side-by-side comparison with the other two skills and guidance on which to pick, see [SKILLS.md](../../SKILLS.md).

## When to use

- "Which agents and models are available?" → `list`
- "Show codex models" → `models codex`
- "I need a profile for project analysis, recommend and configure one" → `recommend`
- "Add a profile on codex luna" → `add`
- "Change reviewer to max thinking" → `update`
- "Remove test-tmp" → `remove`
- "Show reviewer as create_agent arguments" → `show`

## Usage

```
/paseo-agents list
/paseo-agents models <provider> [filter]
/paseo-agents recommend <need> [--dry]
/paseo-agents add <name> <provider> <model> [--mode <id>] [--thinking <id>] [--option <key>=<value>] [--notes "<text>"]
/paseo-agents update <name> [--mode <id>] [--thinking <id>] [--option <key>=<value>] [--notes "<text>"]
/paseo-agents remove <name>
/paseo-agents show <name>
```

Plain words work the same way.

See the repository [README.md](../../README.md) for installation.

## How recommend works

1. **Profile the need.** From the description: reasoning tier (strong, balanced, fast), access (read-only or write), and constraints such as cost or provider preference.
2. **Collect the catalog.** `list_providers`, keep the available ones, `list_models` for each.
3. **Propose 3–4 candidates**, ranked by fit, across provider families. Each carries its source: `provider description` when `list_models` returned one, `model knowledge` when it did not.
4. **Choose the mode** by the nature of the task: read-only (`plan`) for analysis, review and debugging; the default-permissions mode for implementation.
5. **Show the proposal and stop.**

```text
Need: project analysis  →  strong reasoning, read-only

  A. antigravity / gemini-4-carbon    thinking high   mode plan    source: model knowledge
     Strong reasoning tier.
  B. codex / gpt-6.2-astra            thinking xhigh  mode plan    source: provider description
     "Our most capable model for complex coding and professional work."
  ...

Reply A–D, or name any provider/model. You can adjust thinking or mode.
```

6. **Write the chosen profile** after the user picks. The skill shows the full entry with a derived `name` and `notes`, then writes it.

`recommend` always waits for the user. There is no flag to skip it. `--dry` stops after the proposal and writes only when the user asks.

## Profile entry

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

`notes` tells paseo-delegate and paseo-dispatch which work the profile is for. They read it when no agent is named. There is no default profile; a skill picks the profile whose notes fit the task.

## How a write works

1. Validate model, mode, thinking and option IDs with `inspect_provider`.
2. Back up the Paseo config file.
3. Edit `daemon.agentProfiles` only, with a small Python script.
4. `paseo reload --json` and check `appliedPaths` for `daemon.agentProfiles`. No restart.
5. Confirm with `list_profiles`, remove the backup. On failure, restore the backup.

## Requirements

- A running Paseo daemon and the `paseo` CLI on `PATH`
- Write access to the Paseo config file

## License

MIT
