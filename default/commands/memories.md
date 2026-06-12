---
allowed-tools: Read, Glob, Bash(pwd)
description: View all saved project memories
argument-hint: (optional) filter by type or keyword
---

## Context

- Working directory: !`pwd`

## Your task

Display the project memories for the current working directory.

### 1. Determine the memory directory

Convert the working directory to the memory path. For example, `/Users/iainland/Projects/pareto` becomes `~/.claude/projects/-Users-iainland-Projects-pareto/memory/`.

### 2. Read the index

Read `MEMORY.md` in the memory directory and display it.

### 3. Read memory files

Use Glob to find all `.md` files in the memory directory (excluding `MEMORY.md`), then read each one.

### 4. Filter (if requested)

If `$ARGUMENTS` is provided, only show memories matching that keyword or type (user/feedback/project/reference).

### 5. Display

Present each memory in a compact format:

```
## [type] name
description
---
content (abbreviated if long)
```

If there are no memories or the memory directory doesn't exist, say so.
