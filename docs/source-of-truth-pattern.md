# Source Of Truth Pattern

AI coding needs a deterministic order for conflicting information.

## Recommended Order

1. Product brief
2. Project constraints
3. Domain contracts
4. Current task file
5. Fixtures or examples
6. Architecture notes
7. Session handoff memory
8. Chat history

## Why This Order

Product brief says what the system is for. Constraints say what engineering boundaries exist. Contracts define implementation truth. Current task narrows work. Fixtures prove behavior. Architecture explains choices. Memory helps continuity. Chat is useful but temporary.

## Rule

Memory and chat can point to truth, but they do not replace truth. If behavior is not covered by contracts or constraints, update the durable file before treating it as a stable project fact.
