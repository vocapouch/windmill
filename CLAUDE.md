# windmill — Windmill Workflow Definitions

This submodule is a stub. It will be filled out by a dedicated subtask.

## Purpose

Windmill workflow definitions that orchestrate Claude Code runs:

- `workflows/claude-start.ts` — triggered when a Linear issue is assigned to Sonnet or Opus; SSHes into the executor droplet and starts a named tmux session running Claude Code
- `workflows/claude-cleanup.ts` — triggered when a Linear issue is moved to Done; kills the tmux session and archives the log

See the root `CLAUDE.md` for full project context and cross-cutting rules.
