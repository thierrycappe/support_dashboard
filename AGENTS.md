# Agents

## Worktrees

When you create a git worktree yourself, put it in `.worktrees/<short-name>` inside this repo, never as a sibling folder and never in /tmp. Remove it once its branch is merged. Do not clone this repo a second time to work in parallel; use a worktree. Worktrees created by Claude Code (`.claude/worktrees/`) or Codex (`~/.codex/worktrees/`) stay where the tool puts them.
