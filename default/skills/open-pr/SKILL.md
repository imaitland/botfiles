---
name: open-pr
description: Use when the user wants to commit outstanding changes, generate a comprehensive pull request summary, and open a pull request.
---

## Skill Compatibility

This skill was migrated from a slash-command prompt. When invoked, treat any user text after the skill name as the command arguments. If the source text lists context with `!` command substitutions, gather that context explicitly with normal tool calls; those substitutions are not expanded automatically inside skills.

## Context

- Current directory: !`pwd`
- Current branch: !`git branch --show-current`
- Git status: !`git status --short`
- Base branch: !`git log --oneline -3 main 2>/dev/null || echo "no main branch"`

## Your task

Commit any outstanding changes on the current branch, then open a pull request against the base branch with a comprehensive, technically detailed description.

The base branch is "$ARGUMENTS" if provided, otherwise `main`.

### Phase 1: Commit outstanding changes

1. Run `git status` to check for uncommitted changes (staged, unstaged, and untracked).
2. If there are changes:
   - Review all changes carefully to understand what they do.
   - Stage all relevant files (avoid committing secrets, `.env` files, credentials, etc.).
   - Create a commit with a clear, descriptive message summarizing the changes.
3. If there are no changes, proceed to Phase 2.

### Phase 2: Analyze the full branch diff

This is the most important phase. You must deeply understand every change in the branch.

1. Get the full diff between the base branch and HEAD:
   ```
   git diff <base-branch>...HEAD
   ```
2. Get the full commit log for the branch:
   ```
   git log --oneline <base-branch>..HEAD
   ```
3. List all files changed:
   ```
   git diff --stat <base-branch>...HEAD
   ```
4. For each significantly changed file, read the full file to understand the broader context around the changes — not just the diff lines.
5. Use the Agent tool to explore interconnected parts of the codebase if needed to understand how the changes fit into the larger system.

### Phase 3: Write the PR description

Write a comprehensive, technically detailed PR description. This is not a changelog — it is a technical document for reviewers. It must include ALL of the following sections:

```markdown
## Summary

A concise 2-3 sentence overview of what this PR accomplishes and why.

## What changed

A detailed walkthrough of every significant change, organized by area/module. For each:
- What was added, modified, or removed
- Why this approach was chosen
- How it works technically

## Architecture & data flow

Mermaid diagrams showing how data and logic flow through the changed code. Include at least one of:

- **Data flow diagram**: How data moves through the system (inputs -> processing -> outputs)
- **Sequence diagram**: Key interactions between components/modules/functions
- **Component diagram**: How new/changed modules relate to each other and existing code

Use ```mermaid fenced code blocks. Choose the diagram types that best illustrate the changes. For small PRs, one diagram may suffice. For larger PRs, include multiple.

## Design decisions & tradeoffs

For each non-trivial decision made in this PR:
- **Decision**: What was decided
- **Alternatives considered**: What else could have been done
- **Tradeoff**: What was gained and what was sacrificed
- **Rationale**: Why this choice was made

## Honest assessment

**This section is mandatory and must not be empty.** Adopt the mindset of an adversarial, exacting senior engineer reviewing this PR. Do not be diplomatic — be direct.

Call out everything that is:

- **Shortcuts taken**: Places where the fastest path was chosen over the correct one. "It works" is not the same as "it's right." Name the shortcut and what the proper approach would be.
- **Norm violations**: Anything that breaks widely-held conventions even if the code functions. Examples: assets not in canonical directories (`/dist`, `/public`, `/assets`), non-standard config file locations, naming that doesn't match the ecosystem's conventions, hand-rolled solutions where a well-known library/pattern exists.
- **Lazy defaults**: Hardcoded values that should be configurable. Magic strings/numbers. Permissions that are too broad. Error handling that swallows context. `any` types. Catch-all routes. Overly permissive CORS. Things that "work in dev" but are wrong in principle.
- **Things you'd flag in someone else's PR**: If you would leave a "nit" or "suggestion" comment on this code during review, write it here instead. Be specific — file and line, what's wrong, what the fix is.
- **Structural smells**: Business logic in handlers/controllers. Missing separation of concerns. Tight coupling that will make future changes painful. Shared mutable state. Circular dependencies.
- **Missing things**: Validation that should exist but doesn't. Edge cases not handled. Logging/observability gaps. Error messages that won't help anyone debug at 3am.

For each item, state:
1. **What**: The specific thing that's dubious
2. **Where**: File and location
3. **Why it's wrong**: What norm, convention, or best practice it violates
4. **What "right" looks like**: The proper fix (even if it's more work)
5. **Severity**: Is this "fix before merge", "fix soon after", or "tech debt to track"?

If this section is suspiciously empty or only contains soft non-issues, you haven't looked hard enough. Every PR has something. The goal is to surface problems *before* a reviewer does, not to pretend they don't exist.

## File-by-file changes

A table or list of every changed file with a one-line description of what changed and why.

## Testing

How the changes were tested or should be tested. If tests were added, describe what they cover. If no tests, explain why and what manual testing was done or should be done.

## Migration & compatibility

Only include if relevant:
- Breaking changes
- Database migrations
- API changes
- Configuration changes
- Deployment considerations
```

### Phase 4: Push and create the PR

1. **Determine the remote hosting platform** by inspecting `git remote -v`:
   - If the remote contains `codeberg.org`: use the **Codeberg (Gitea/Forgejo) API** path below.
   - If the remote contains `github.com`: use `gh pr create` instead.
   - Extract the `{owner}` and `{repo}` from the remote URL (e.g., `git@codeberg.org:maitland/pareto.git` → owner=`maitland`, repo=`pareto`).

2. **Push the current branch** to the remote:
   ```
   git push -u origin <current-branch>
   ```

3. **Create the PR**:

   **For Codeberg (Gitea API):**

   Requires `$CODEBERG_TOKEN` in the environment. If not set, tell the user to set it (they can create one at https://codeberg.org/user/settings/applications).

   Write the PR body to a temp file to avoid shell escaping issues with large markdown, then POST:
   ```bash
   # Write body to temp file
   cat > /tmp/pr_body.md <<'BODY_EOF'
   <full PR description here>
   BODY_EOF

   # Create PR via Gitea API
   curl -s -X POST \
     -H "Authorization: token $CODEBERG_TOKEN" \
     -H "Content-Type: application/json" \
     -d "$(jq -n \
       --arg title "PR title" \
       --arg body "$(cat /tmp/pr_body.md)" \
       --arg head "<current-branch>" \
       --arg base "<base-branch>" \
       '{title: $title, body: $body, head: $head, base: $base}')" \
     https://codeberg.org/api/v1/repos/{owner}/{repo}/pulls
   ```

   Parse the response JSON: extract `html_url` for the PR link and `number` for the PR number. Check for errors — if the response contains `"message"`, something went wrong.

   **For GitHub:**
   ```
   gh pr create --title "title" --body "$(cat /tmp/pr_body.md)"
   ```

4. **Clean up** the temp file and output the PR URL.

### Important guidelines

- Be thorough. Read every changed file. Understand every change.
- Do NOT skip the Mermaid diagrams — they are required.
- Do NOT skip the Honest Assessment — it is required and must contain real substance.
- Do NOT write vague descriptions like "various improvements" or "code cleanup". Be specific.
- If the diff is large, use the Agent tool to parallelize analysis of different files/modules.
- If a section is not applicable (e.g., no migration concerns), omit it rather than writing "N/A".
- The PR description should be useful to a reviewer who has never seen the code before.
