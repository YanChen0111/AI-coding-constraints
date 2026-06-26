# AI Coding Constraints

This file defines project constraints that AI coding agents must respect.

## Tech Stack

- Language/runtime: `[language and version]`
- Backend: `[framework]`
- Frontend: `[framework]`
- Database/storage: `[database/storage]`
- Queue/worker: `[queue/worker or none]`
- Test tools: `[test tools]`
- Package manager: `[npm/pnpm/uv/poetry/maven/etc]`

## Source Of Truth Order

When facts conflict, use this order:

1. `AI_PROJECT_BRIEF.md`
2. `AI_CONSTRAINTS.md`
3. domain contracts under `docs/contracts/` when present
4. current task file named by `NEXT_AI_TASK.md`
5. fixtures or examples under `docs/fixtures/` when present
6. architecture notes under `docs/architecture/` when present
7. `memory/AI_SESSION_HANDOFF.md`
8. chat history

## Safety Boundaries

- Do not edit secrets, credentials, production configuration, or generated lockfiles unless the task explicitly requires it.
- Do not execute destructive commands without explicit user approval.
- Do not add network calls, external services, or runtime dependencies without a task-level reason.
- Do not broaden permissions, authentication, or data retention without a written constraint update.

## Code Quality Rules

- Follow existing project patterns before introducing abstractions.
- Prefer focused tests over broad rewrites.
- Keep commits single-purpose and reversible.
- Do not mix unrelated formatting with behavior changes.
- Update contracts before implementing behavior that contracts do not cover.

## Verification Rules

Every task must name one primary verification command before editing.

Minimum checks before commit:

```bash
git status --short
git diff --check
git diff --name-only
```

Then run the task-specific verification command from `NEXT_AI_TASK.md`.

If verification cannot run, record:

```text
Unverified reason:
Risk:
Next verification command:
```

## Handoff Rules

Update `memory/AI_SESSION_HANDOFF.md` when:

- a task is interrupted;
- verification fails after focused repair attempts;
- project scope, constraints, or priorities change;
- a future session needs non-obvious context to continue safely.
