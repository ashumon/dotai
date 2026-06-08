# dotai — Copilot Instructions

This repo is the central hub for all personal agentic AI setup: agent configs, global instruction files, prompts, and skills — shared across opencode and Copilot.

## Structure

```
agents-config/
  opencode/   ← opencode agent files; symlinked from ~/.config/opencode/agents/
  copilot/    ← copilot agent files; symlinked from ~/.copilot/agents/
instructions/ ← global instruction files referenced by agents via prompt_append
prompts/      ← reusable prompts
skills/       ← reusable skills
```

The directories under `agents-config/` are live symlink targets — editing files here is the same as editing them in their tool's config dir.

## Opencode Agent File Format

Files in `agents-config/opencode/` use YAML frontmatter followed by a markdown body:

```md
---
name: optional-name            # used as the agent's display name; omit to use filename
description: One-line summary  # shown in the agent picker
mode: subagent                 # always subagent for isolated execution
temperature: 0                 # 0 for deterministic; 0.1 for light creativity
prompt_append: "file:///Users/ashumon/ws/dotai/instructions/<file>.md"
permissions:
  bash: allow | ask | deny
  edit: allow | ask | deny
  webfetch: allow | ask | deny
  task: ask | deny
---

Agent body instructions here...
```

## Key Conventions

### prompt_append paths must be absolute
Always use `file:///Users/ashumon/ws/dotai/instructions/<filename>` — not `~` or relative paths. Opencode does not expand `~` in `prompt_append` values.

### Fallback read in agent body
Because `prompt_append` can silently fail to load, every agent that uses it should include a fallback at the top of its body:

```
Read ~/ws/dotai/instructions/<file>.md with the Read tool before doing anything else, and follow it exactly.
```

### Instruction file structure
Files in `instructions/` are plain markdown. Use H2 (`##`) for section headings. No divider lines between sections. These files are appended verbatim to the agent's system prompt.

### Confirmation before external actions
All agents that write to external systems (Jira, Confluence, GitHub PR comments) must show the full output to the user and ask for explicit confirmation before submitting.

### Permissions principle
- Use `bash: ask` (not `allow`) for agents that run shell commands but shouldn't do so freely
- Use `edit: deny` for read-only agents (review, CM ticket creation, release plan creation)
- Use `webfetch: deny` unless the agent explicitly needs to fetch URLs

## External Integrations

- **Jira:** `ampliencedev.atlassian.net` — CM board project key: `CM`
- **Confluence:** OPS space — parent page: `2026 Release Plans` (`/pages/5703270402`)
- **GitHub:** all PR operations use the `gh` CLI

## Adding a New Agent

1. Create `agents-config/opencode/<name>.md` with frontmatter + body
2. If it needs shared instructions, add them to `instructions/` and reference via `prompt_append`
3. Include the fallback read line in the body
4. For Copilot agents, add to `agents-config/copilot/`
