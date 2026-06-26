# AI-coding-constraints

对个人进行 AI coding 前约束的一系列文件。

Reusable constraint documents for starting AI-assisted coding in a new project.

The goal is to give an AI coding agent enough durable context to work precisely without flooding the context window:

- project truth lives in files, not chat;
- each task has a narrow write boundary;
- verification is named before editing;
- long sessions compress into structured handoff;
- tools such as Codex, GitHub Copilot, Claude Code, and similar agents read the same project rules.

## Quick Start

Copy the template set into a new project:

```bash
cp -R templates/project-root/. /path/to/project/
```

Then fill these files before starting AI coding:

1. `AI_PROJECT_BRIEF.md`
2. `AI_CONSTRAINTS.md`
3. `START_HERE_FOR_AI.md`
4. `NEXT_AI_TASK.md`
5. `AGENTS.md`

Optional but recommended:

- `.github/copilot-instructions.md`
- `prompts/ai_coding_context_compaction/v1.md`
- `skills/ai-coding-session/SKILL.md`

## Required Pre-Coding Checklist

Before asking an AI agent to implement:

1. Define the product goal and non-goals in `AI_PROJECT_BRIEF.md`.
2. Define the tech stack, safety boundaries, and forbidden shortcuts in `AI_CONSTRAINTS.md`.
3. Write the smallest active task in `NEXT_AI_TASK.md`.
4. Name the expected files and exact verification command.
5. Put stable repository rules in `AGENTS.md`.
6. Keep chat-only decisions out of the critical path; write durable decisions into files.

## Document Roles

| File | Role |
|---|---|
| `AGENTS.md` | Durable repository rules for AI coding agents |
| `START_HERE_FOR_AI.md` | Short session entry point |
| `NEXT_AI_TASK.md` | Active task, write boundary, verification, handoff |
| `AI_PROJECT_BRIEF.md` | Product goal, users, workflows, non-goals |
| `AI_CONSTRAINTS.md` | Tech stack, quality gates, security, source-of-truth order |
| `memory/AI_SESSION_HANDOFF.md` | Continuity after long or interrupted sessions |
| `prompts/ai_coding_context_compaction/v1.md` | Long-context compression prompt |
| `skills/ai-coding-session/SKILL.md` | Reusable AI coding session workflow |
| `.github/copilot-instructions.md` | Thin GitHub Copilot entry point |

## Core Pattern

```text
START_HERE_FOR_AI
  -> NEXT_AI_TASK
  -> task-specific docs only
  -> focused edit set
  -> exact verification command
  -> small commit or clear blocker
  -> structured handoff when state changes
```

Do not turn the first AI session into broad architecture archaeology. The first session should prove the shortest useful loop.
