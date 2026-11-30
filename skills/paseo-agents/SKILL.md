---
name: paseo-agents
description: >-
  List Paseo providers, models and agent profiles; add, update and remove
  profiles in ~/.paseo/config.json; and recommend a provider, model, thinking
  level and mode for a described kind of work. Use when the user asks which
  agents or models are available, wants to name or configure an agent profile,
  or says "recommend a profile for X".
user-invocable: true
argument-hint: "list | models <provider> [filter] | recommend <need> | add | update | remove | show"
---

# Agent profiles

Agent profiles are saved in `~/.paseo/config.json` under `daemon.agentProfiles`. This skill reads and writes that array. Paseo exposes no CLI or MCP tool for writing profiles, so the file is the only entry point.

A profile entry:

```json
{
  "id": "agent_profile_<10 random><_><13 random>",
  "name": "reviewer",
  "provider": "codex",
  "model": "gpt-6.2-sol",
  "modeId": "plan",
  "thinkingOptionId": "high",
  "options": {},
  "notes": "Use for review work: analyze a project or a change for problems."
}
```

`model` is the model ID without the provider prefix. Some providers keep a namespace segment of their own, such as `<vendor>/<model>` under `opencode`; copy it exactly as `list_models` returns it, minus the provider prefix. `options` holds provider-specific feature values; `list_profiles` returns them as `featureValues`, and they go to `create_agent` as `settings.features`.

`notes` is selection guidance for other skills. paseo-delegate and paseo-dispatch read it when no agent is named. Write it as the kind of work the profile is for, not as a description of the model.

There is no default profile. When no agent is named, a skill picks the profile whose notes fit the task.

Use the user's request and current conversation as input, including any arguments supplied with the skill invocation.

## Prerequisites

Read the **paseo** skill. Call `list_providers` and `list_profiles` before any command. Do not guess a model, mode or thinking ID; take every ID from `list_models` or `inspect_provider`.

## Commands

| Command                                       | Action                                                              |
| --------------------------------------------- | ------------------------------------------------------------------- |
| `list`                                        | Providers with availability and model counts, plus saved profiles   |
| `models <provider> [filter]`                  | Models of one provider; keep only those matching the filter words   |
| `recommend <need>`                            | Propose 3–4 profiles for a described need; wait for the user to pick |
| `add <name> <provider> <model> [options]`     | Append a profile                                                     |
| `update <name> [options]`                     | Change a saved profile                                               |
| `remove <name>`                               | Delete a profile                                                     |
| `show <name>`                                 | Expand a profile into `create_agent` arguments                       |

Options for `add` and `update`: `--mode <id>`, `--thinking <id>`, `--option <key>=<value>`, `--notes "<text>"`.

Plain words map to the same commands, in Chinese or English. "有哪些模型" or "which models are available" → `list`. "codex 有哪些模型" or "show codex models" → `models codex`. "我需要一个用于项目分析的 profile，帮我分析并配置" or "I need a profile for project analysis, recommend and configure one" → `recommend 项目分析`. "加一个 profile 用 codex 的 luna" or "add a profile on codex luna" → `add`. When the request is ambiguous, ask.

## list

From `list_providers`: every provider with `●` for available and `○` for unavailable, its model count when available, and its mode IDs.

From `list_profiles`: `name`, `provider/model`, `modeId`, `thinkingOptionId`, `notes`. Mark a profile whose provider is unavailable.

Do not print full model lists here. Point to `models <provider>`.

## models

Call `list_models` for the provider. Print `id`, `label`, the thinking option IDs, `isDefault`, and `description` when present. Apply the filter words to `id`, `label` and `description`; a model matches when every word matches somewhere.

## recommend

`recommend` always ends with the user's confirmation. There is no flag to skip it. With `--dry`, stop after the proposal and offer to write it when the user says so.

### 1. Profile the need

From the description, extract and state:

- reasoning tier: strong, balanced or fast
- access: read-only for analysis, review and troubleshooting; write for implementation and fixes
- constraints: cost, provider preference

### 2. Collect the catalog

`list_providers`, keep the available ones, then `list_models` for each. Do not recommend a model from an unavailable provider. Mention the unavailable providers in one line at the end.

### 3. Propose 3–4 candidates

Rank by fit for the need. Cover different provider families when possible. Every candidate carries its source:

- **provider description**: `list_models` returned a `description` for the model
- **model knowledge**: no description; the judgment comes from what is known about the model

Both are judgments. Label them, do not drop either class. Include the model's description as the reason when there is one, and a one-line reason from model knowledge when there is not.

### 4. Choose the mode

By the nature of the task:

| Task                        | Mode                                                      |
| --------------------------- | --------------------------------------------------------- |
| analysis, review, debugging | read-only: `plan` on codex, opencode, antigravity, codebuddy-code |
| implementation, fixes       | the provider's default-permissions mode                   |
| unattended batch work       | `full-access`; say so in the proposal                     |

When a provider has no read-only mode, use its default mode and mark the candidate "not strictly read-only".

### 5. Show the proposal and stop

Example shape. Replace every row with candidates from the current catalog.

```text
Need: project analysis  →  strong reasoning, read-only

  A. antigravity / gemini-4-carbon    thinking high   mode plan    source: model knowledge
     Strong reasoning tier.
  B. codex / gpt-6.2-astra            thinking xhigh  mode plan    source: provider description
     "Our most capable model for complex coding and professional work."
  C. antigravity / claude-opus-5-5    thinking high   mode plan    source: model knowledge
     Strong at code analysis.
  D. codex / gpt-6.2-sol              thinking high   mode plan    source: provider description
     "Fast, go-to model for coding and everyday work."

Unavailable providers: claude (disabled), copilot, pi, muse.

Reply A–D, or name any provider/model. You can adjust thinking or mode.
```

End the turn. Do not write anything yet.

### 6. Write the chosen profile

The user replies with a letter, another provider/model, or an adjustment such as "B but thinking max". Then show the full entry to be written and the derived `name` and `notes`, and write only after the user agrees.

- `name`: derive from the need, such as `analyzer`, `reviewer`, `coder`. On a collision, ask for another name.
- `notes`: the kind of work this profile is for, plus its reasoning tier and access. Example: `Use for project analysis, architecture review, and root-cause investigation. Strong reasoning, read-only.`

Then run the write procedure.

## add and update

Validate every ID with `inspect_provider` for the `provider/model` pair: `modeId` must be one of its modes, `thinkingOptionId` one of the model's thinking options, and every `--option` key one of its feature IDs. Reject the command when one does not match and say which.

`add` refuses an existing name and points to `update`. `update` refuses a missing name and points to `add`. When `add` gets no `--notes`, ask for one before writing; other skills select by notes.

Then run the write procedure.

## Write procedure

1. Back up: `cp ~/.paseo/config.json ~/.paseo/config.json.bak`.
2. Edit the file with a small Python script: load the JSON, change only `daemon.agentProfiles` (append, replace by `name`, or remove by `name`), write it back with two-space indentation. Keep every other field as it is. Generate `id` as `agent_profile_` plus 10 random lowercase letters and digits, `_`, and 13 more.
3. Run `paseo reload --json`. Check that `appliedPaths` contains `daemon.agentProfiles`. No restart is needed.
4. Call `list_profiles` and confirm the change is there.
5. Remove the backup.

When the reload does not apply the path or `list_profiles` does not show the change, restore the backup, run `paseo reload --json` again, and report what went wrong.

## remove

Run the write procedure with a removal. Say which `id` was removed.

## show

Print the profile entry, then its `create_agent` form:

```json
{ "provider": "<provider>/<model>", "settings": { "modeId": "...", "thinkingOptionId": "...", "features": { } } }
```

Omit `modeId`, `thinkingOptionId` and `features` when the profile does not set them.
