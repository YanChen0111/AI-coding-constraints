---
name: ai-coding-session
description: Use when starting, resuming, compacting, or handing off an AI coding session in a repository with AI constraint documents.
---

# AI Coding Session

Use this skill to keep implementation sessions focused, compact, and verifiable.

## Session Start

1. Read `START_HERE_FOR_AI.md`.
2. Read `NEXT_AI_TASK.md`.
3. Identify the current task, product value answer, `Must Read`, `Do Not Read Unless Needed`, `Expected Files`, verification command, acceptance, and next task.
4. Read only the current task file and task-specific contracts.
5. State the task goal, write boundary, non-goals, and verification command before editing.

## Context Budget

- First load only `START_HERE_FOR_AI.md`, `NEXT_AI_TASK.md`, and named task files.
- Expand context only to answer a concrete implementation question, resolve a failure, or settle a source-of-truth conflict.
- Treat `Expected Files` as the default write boundary. Reading supporting files is allowed for symbols or patterns; writing outside the boundary needs an explicit reason.

## Edit Loop

1. Inspect `git status --short`.
2. Add or update the focused test or smoke check when the task needs one.
3. Implement the smallest change that satisfies the current task.
4. Run the exact verification command from `NEXT_AI_TASK.md`.
5. Run `git diff --check` and `git diff --name-only`.
6. Commit only when verification and scope are clear, unless the user asks not to commit.

Stop after two or three focused repair attempts on the same failure and write a blocker summary instead of broadening the implementation.

## Compaction

When context gets long, compress with `prompts/ai_coding_context_compaction/v1.md`.

Keep current goal, files, decisions backed by evidence, exact verification commands, risks, blockers, and next action. Discard chat speculation, rejected approaches, stale plans, unrelated docs, and unverified claims phrased as facts.

## Handoff

Update `NEXT_AI_TASK.md` when the active task changes. Update `memory/AI_SESSION_HANDOFF.md` when task state, risk, blocker, verification failure, or user priority changes. Handoff text does not replace git commits or constraint updates.
