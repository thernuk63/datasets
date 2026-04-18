# Agent Teams — Claude Instructions

## Project Overview
Multi-agent pipeline for automated data collection, analysis, and reporting.

## Architecture
```
.claude/agents/     — Agent definitions (coordinator, scraper, analyst, reporter)
.claude/worktrees/  — Isolated git worktrees for parallel agent tasks
agent-runtime/      — Runtime modules and agent execution logic
agents/             — Deployed agent instances and shared utilities
claude/             — Claude-specific prompts and conversation templates
thoughts/           — Intermediate reasoning and state files written by agents
```

## Pipeline
```
coordinator → scraper → analyst → reporter
```

## Running the Pipeline
See `PIPELINE.md` for full execution instructions.
