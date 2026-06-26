# AI Coding Rules

This file contains durable repository rules for AI coding agents.

## Start Here

Before development work, read:

1. `START_HERE_FOR_AI.md`
2. `NEXT_AI_TASK.md`

Then read only the task-specific files named by `NEXT_AI_TASK.md`.

## Current Task Boundary

- Work only on the current task in `NEXT_AI_TASK.md`.
- `Must Read` files are required.
- `Do Not Read Unless Needed` files stay out of context unless needed to resolve a failure, conflict, or missing definition.
- `Expected Files` is the default write boundary. Reading nearby files is allowed for symbols and local patterns; writing outside the boundary requires an explicit reason.
- Prefer the exact `Verification Command` from `NEXT_AI_TASK.md`.

## Source Of Truth

When files, code, memory, and chat disagree, use this order:

1. `AI_PROJECT_BRIEF.md`
2. `AI_CONSTRAINTS.md`
3. domain contracts under `docs/contracts/` when present
4. current task file named by `NEXT_AI_TASK.md`
5. fixtures or examples under `docs/fixtures/` when present
6. architecture notes under `docs/architecture/` when present
7. `memory/AI_SESSION_HANDOFF.md`
8. chat history

Chat history never overrides committed project constraints or contracts.

## Engineering Loop

Every task should be:

- small enough to explain in one sentence;
- tied to one user or product value;
- verified with one focused command;
- self-reviewed with `git diff --check` and `git diff --name-only`;
- committed only after scope and verification are clear, unless the user asks not to commit;
- handed off only when task state, risk, blocker, or priority changes.

Git records code history. Memory records session continuity. Contracts record implementation truth.

## Do Not Expand Scope

Do not add broad features, infrastructure, runtime dependencies, rewrites, or unrequested refactors unless the active task explicitly asks for them.
