---
name: principled-refactor
description: Use when the user wants to evaluate and apply principled architecture patterns to code, including Elm-style, functional, ECS, or similar clean patterns.
---

## Skill Compatibility

This skill was migrated from a slash-command prompt. When invoked, treat any user text after the skill name as the command arguments. If the source text lists context with `!` command substitutions, gather that context explicitly with normal tool calls; those substitutions are not expanded automatically inside skills.

## Principled Refactor

Evaluate the current codebase for architectural improvements using well-understood, functional, and easy-to-reason-about patterns. Apply the most appropriate pattern(s) to the code.

### Patterns to evaluate

**Elm Architecture (preferred for stateful CLIs and applications)**
- Immutable state object representing the world
- Actions/Messages as data (dataclasses/enums) describing what happened
- Pure reducer: `update(state, action) → (new_state, [Effect])`
- Effects as data describing side effects, executed at an impure boundary
- Pure view: `view(state) → output`
- Key principle: all logic lives in the pure reducer. Side effects are data, not function calls.

**Functional core, imperative shell**
- Pure functions for all logic and transformations
- Side effects pushed to the outermost boundary
- No hidden state, no mutation in core logic
- Functions compose naturally
- Prefer `map`/`filter`/`reduce` over loops where clearer

**Entity Component System (for data-heavy domains)**
- Entities are IDs (not objects)
- Components are plain data (dataclasses)
- Systems are functions that operate on sets of components
- Decouples data from behavior

**General principles**
- Prefer immutable data structures
- Separate "what to do" (data) from "how to do it" (execution)
- Make illegal states unrepresentable
- Pure functions are easier to test, compose, and reason about
- Side effects should be visible in the type signature or pushed to boundaries

### Process

1. **Audit**: Read the current code and identify where logic and side effects are mixed, where state is implicit, and where mutation happens
2. **Evaluate**: For each module, determine which pattern fits best. Not everything needs Elm — sometimes a pure function is enough.
3. **Propose**: Describe the refactored architecture before writing code
4. **Refactor**: Apply the pattern. Preserve all existing behavior. Tests should still pass.
5. **Verify**: Run tests and lint after refactoring

### What NOT to do
- Don't over-abstract. Three similar lines are better than a premature abstraction.
- Don't force a pattern where it doesn't fit. A simple script doesn't need Elm architecture.
- Don't add complexity for patterns' sake. The code should be easier to understand after, not harder.
