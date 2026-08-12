---
name: save-memory
description: Use when the user wants to save a project memory such as a preference, feedback, project context, or reference.
---

## Skill Compatibility

This skill was migrated from a slash-command prompt. When invoked, treat any user text after the skill name as the command arguments. If the source text lists context with `!` command substitutions, gather that context explicitly with normal tool calls; those substitutions are not expanded automatically inside skills.

## Context

- Working directory: !`pwd`
- Memory directory: derive from working directory as `~/.claude/projects/-{pwd with / replaced by -}/memory/`

## Your task

Save a memory based on `$ARGUMENTS`. Follow these steps exactly:

### 1. Determine the memory directory

Convert the working directory to the memory path. For example, `/Users/iainland/Projects/pareto` becomes `~/.claude/projects/-Users-iainland-Projects-pareto/memory/`.

### 2. Read the memory index

Read `MEMORY.md` in the memory directory to check for duplicates or existing memories to update.

### 3. Classify the memory

Determine the type based on content:

- **user** — User's role, goals, preferences, knowledge
- **feedback** — Guidance on how to approach work (corrections or confirmed approaches)
- **project** — Ongoing work context, decisions, constraints, deadlines
- **reference** — Pointers to external resources (URLs, tools, dashboards, channels)

### 4. Check for duplicates

If an existing memory covers the same topic, update that file instead of creating a new one.

### 5. Write the memory file

Choose a descriptive filename like `{type}_{topic}.md`. Write to the memory directory:

```markdown
---
name: {{concise name}}
description: {{one-line description — specific enough to judge relevance in future conversations}}
type: {{user|feedback|project|reference}}
---

{{memory content}}
```

For **feedback** and **project** types, structure the content as:
- The rule or fact
- **Why:** the motivation or reason
- **How to apply:** when and where this should shape behavior

### 6. Update the index

Add a one-line entry to `MEMORY.md` in the memory directory:
```
- [filename.md](filename.md) — one-line hook (under 150 chars)
```

### What NOT to save

- Code patterns or architecture derivable from reading the codebase
- Git history or recent changes (`git log` is authoritative)
- Debugging solutions (the fix is in the code)
- Anything already in CLAUDE.md files
- Ephemeral task details only useful in the current conversation

If `$ARGUMENTS` is one of these, explain why it's not worth saving and suggest what *would* be worth remembering instead.
