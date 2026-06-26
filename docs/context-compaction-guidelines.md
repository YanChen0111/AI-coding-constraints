# Context Compaction Guidelines

Good compaction prevents long-window AI coding from drifting.

## Keep

- current task and acceptance;
- source files already read;
- exact decisions and their evidence;
- files touched;
- exact verification commands and results;
- blockers, risks, and next action.

## Drop

- long chat excerpts;
- speculation;
- rejected approaches;
- stale plans;
- broad docs that are not needed for the current task;
- unverified claims phrased as facts.

## Required Sections

Use `templates/project-root/prompts/ai_coding_context_compaction/v1.md`.

The most important section is:

```text
Out Of Scope / Do Not Carry Forward
```

Long context often fails because old assumptions survive compression. Explicitly discard rejected approaches and unrelated areas.

## Verification Language

Use exact evidence:

```text
Required command: pytest tests/test_example.py -q
Commands run: pytest tests/test_example.py -q
Result: passed, 3 passed in 0.42s
```

If not run:

```text
Result: not run
If not run, reason: dependency install blocked by network access
```

Never write "should pass" in a handoff.
