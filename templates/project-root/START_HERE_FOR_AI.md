# Start Here For AI

Use this file as the shortest safe entry point for an AI coding session.

## Project

- Name: `[PROJECT_NAME]`
- One-sentence purpose: `[WHAT_THIS_PROJECT_DOES]`
- Primary user: `[WHO_USES_IT]`

## Required Reading

Read these before development work:

1. `AI_PROJECT_BRIEF.md`
2. `AI_CONSTRAINTS.md`
3. `NEXT_AI_TASK.md`

Then read only task-specific files named by `NEXT_AI_TASK.md`.

## First Command

```bash
git status --short
```

If the workspace is dirty, inspect the diff before editing. Do not overwrite user changes.

## Current Development Path

1. Follow `NEXT_AI_TASK.md`.
2. Keep the change small and testable.
3. Run the named verification command.
4. Update handoff only when task state, risk, blocker, or priority changes.

## Forbidden Shortcuts

- Do not start broad refactors before the active task is verified.
- Do not introduce new infrastructure without a task-level reason.
- Do not treat chat context as source of truth.
- Do not claim completion without fresh verification evidence.
- Do not edit outside `Expected Files` without explaining why.
