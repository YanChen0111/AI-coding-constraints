# New Project AI Coding Preflight

Use this checklist before starting AI coding in any new project.

## 1. Define Product Truth

Fill `AI_PROJECT_BRIEF.md`:

- product goal;
- primary users;
- core workflows;
- in-scope and out-of-scope boundaries;
- first evidence loop;
- success signals.

Keep this file short. It should answer what the project is and what it is not.

## 2. Define Engineering Constraints

Fill `AI_CONSTRAINTS.md`:

- tech stack;
- source-of-truth order;
- safety boundaries;
- code quality rules;
- verification rules;
- handoff rules.

This file protects the project from AI drift.

## 3. Define The First Task

Fill `NEXT_AI_TASK.md`:

- one-sentence task;
- product value answer;
- must-read files;
- files not to read unless needed;
- expected files;
- exact verification command;
- acceptance;
- commit message;
- next task.

If a task cannot name a verification command, the first task is to create a smoke check or test harness.

## 4. Add Agent Entrypoints

Add:

- `AGENTS.md` for durable repository rules;
- `.github/copilot-instructions.md` when GitHub Copilot is used;
- `skills/ai-coding-session/SKILL.md` when the environment supports skills;
- `prompts/ai_coding_context_compaction/v1.md` for long sessions.

Do not duplicate the full rule set across every file. `AGENTS.md` owns durable rules; other files should point back to it or provide workflow-specific detail.

## 5. First AI Prompt

Use this when starting a fresh session:

```text
Read START_HERE_FOR_AI.md and NEXT_AI_TASK.md first.
Follow AGENTS.md.
Work only on the current task.
Treat Expected Files as the default write boundary.
Use the exact Verification Command before claiming completion.
If context gets long, compress with prompts/ai_coding_context_compaction/v1.md.
```

## 6. Stop Conditions

Stop and update handoff when:

- verification cannot run;
- the same failure persists after two or three focused repair attempts;
- contracts and implementation disagree;
- the task needs files outside the expected write boundary;
- the user changes product scope or priority.
