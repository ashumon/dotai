# AGENTS.md — dotai

This repo is the central store for personal agentic AI configuration: agent definitions, shared instruction files, prompts, and skills for OpenCode and GitHub Copilot.

## Structure

```
agents-config/opencode/   ← OpenCode agent files (symlinked from ~/.config/opencode/agents/)
agents-config/copilot/    ← Copilot agent files (symlinked from ~/.copilot/agents/)
instructions/             ← shared instruction markdown files; appended to agents via prompt_append
prompts/                  ← reusable prompt snippets (currently empty)
skills/                   ← reusable skills (currently empty)
```

`~/.config/opencode/agents` and `~/.copilot/agents` are both symlinks into this repo — edits here take effect immediately with no sync step required.

## OpenCode agent file format

Files in `agents-config/opencode/` use YAML frontmatter + markdown body:

```yaml
---
description: One-line summary shown in agent picker
mode: subagent
temperature: 0
prompt_append: "file:///Users/ashumon/ws/dotai/instructions/<file>.md"
permissions:
  bash: allow | ask | deny
  edit: allow | ask | deny
  webfetch: allow | ask | deny
  task: ask | deny
---
```

## Critical conventions

### prompt_append paths must be absolute
Use `file:///Users/ashumon/ws/dotai/instructions/<filename>` — not `~` or relative paths. OpenCode does not expand `~` in `prompt_append`.

### Always include a fallback read line
`prompt_append` can silently fail. Every agent that uses it must have this at the top of its body:

```
Read ~/ws/dotai/instructions/<file>.md with the Read tool before doing anything else, and follow it exactly.
```

Note: the fallback uses `~/ws/dotai/...` (tilde OK in body text; only forbidden in frontmatter YAML).

### Confirmation before external writes
Agents that write to Jira, Confluence, or GitHub must show full output and ask for explicit confirmation before submitting.

### Permission defaults
- `bash: ask` for agents that run shell commands but shouldn't do so freely
- `edit: deny` for read-only agents (review, cm-ticket, release-plan)
- `webfetch: deny` unless the agent explicitly needs to fetch URLs

### instruction file style
Files in `instructions/` are plain markdown. Use `##` for section headings. No horizontal dividers between sections.

## External integrations (hardcoded in agents)

- **Jira:** `ampliencedev.atlassian.net` — CM board project key: `CM`
- **Confluence:** OPS space — parent page for release plans: `2026 Release Plans` (page ID `5703270402`)
- **GitHub:** all PR operations use the `gh` CLI

## Adding a new agent

1. Create `agents-config/opencode/<name>.md` with frontmatter + body
2. If it needs shared instructions, add to `instructions/` and reference via `prompt_append`
3. Include the fallback read line in the body
4. Mirror to `agents-config/copilot/<name>.md` if Copilot support is needed (Copilot format differs — no YAML frontmatter support for `prompt_append`; embed instructions inline)
