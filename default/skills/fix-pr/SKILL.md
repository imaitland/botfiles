---
name: fix-pr
description: Use when the user wants to triage and fix honest assessment points from a pull request, one commit per accepted fix, with options to defer points as tech debt issues or dismiss them.
---

## Skill Compatibility

This skill was migrated from a slash-command prompt. When invoked, treat any user text after the skill name as the command arguments. If the source text lists context with `!` command substitutions, gather that context explicitly with normal tool calls; those substitutions are not expanded automatically inside skills.

## Context

- Current directory: !`pwd`
- Current branch: !`git branch --show-current`
- Git remote: !`git remote -v 2>/dev/null | head -1`
- Git status: !`git status --short`

## Your task

Retrieve the honest assessment section from the current branch's open pull request, then walk the user through each point in a planning session. For each point, the user decides: **fix it**, **dismiss it**, or **defer it as tech debt**. Then execute the fixes as individual commits.

### Phase 1: Find the PR and extract honest assessment points

1. **Determine the platform and repo** from `git remote -v`:
   - Extract `{owner}`, `{repo}`, and whether it's `codeberg.org` or `github.com`.

2. **Find the PR**:
   - If `$ARGUMENTS` is provided, use that as the PR number.
   - Otherwise, find the open PR for the current branch:

   **Codeberg:**
   ```bash
   curl -s -H "Authorization: token $CODEBERG_TOKEN" \
     "https://codeberg.org/api/v1/repos/{owner}/{repo}/pulls?state=open&head={owner}:{current-branch}" \
     | jq '.[0]'
   ```

   **GitHub:**
   ```bash
   gh pr view --json number,title,body,url
   ```

3. **Extract the PR body** and parse out the `## Honest assessment` section. Identify each numbered point, capturing:
   - The title/summary
   - The full details (What, Where, Why it's wrong, What "right" looks like, Severity)

4. **Store the PR's `html_url`** (or `url` for GitHub) — you will need it later for tech debt issues.

### Phase 2: Planning session

Enter plan mode. Present ALL honest assessment points to the user as a numbered list with their severity. For example:

```
## PR Honest Assessment Triage

PR: <PR title> (<PR url>)

| # | Point | Severity | Action |
|---|-------|----------|--------|
| 1 | Hardcoded avatar data bloats the HTML | Tech debt to track | ? |
| 2 | .env gitignore relies on global pattern | Tech debt to track | ? |
| 3 | HCLOUD_SERVER_NAME=listfold is misleading | Fix soon after | ? |
| ...| ... | ... | ? |
```

Then ask the user to decide on each point using AskUserQuestion. For each point, present three options:

- **Fix now** — Will be implemented and committed on this branch
- **Defer** — Create a tech debt issue on the remote, skip the fix
- **Dismiss** — Not worth tracking, skip entirely

You may ask about all points in a single AskUserQuestion call (use multiple questions, up to 4 at a time) or batch them as needed. After collecting all decisions, update the plan with the final triage table showing each point's disposition.

Exit plan mode once all decisions are collected.

### Phase 3: Execute fixes

For each point marked **Fix now**, in order:

1. Read the relevant files to understand the current state.
2. Implement the fix as described in the "What right looks like" section of the assessment point.
3. Stage only the files changed for this fix.
4. Commit with a message in the format:
   ```
   fix: <concise description of what was fixed>

   Addresses honest assessment point #N from PR #<pr-number>:
   <one-line summary of the issue>

   Co-Authored-By: Claude Opus 4.6 (1M context) <noreply@anthropic.com>
   ```
5. Move to the next fix. Do NOT batch multiple fixes into one commit.

### Phase 4: Create tech debt issues for deferred points

For each point marked **Defer**, create an issue on the remote:

**Codeberg (Gitea API):**
```bash
curl -s -X POST \
  -H "Authorization: token $CODEBERG_TOKEN" \
  -H "Content-Type: application/json" \
  -d "$(jq -n \
    --arg title "[DEBT] - <description>" \
    --arg body "$(cat /tmp/debt_issue.md)" \
    '{title: $title, body: $body}')" \
  https://codeberg.org/api/v1/repos/{owner}/{repo}/issues
```

**GitHub:**
```bash
gh issue create --title "[DEBT] - <description>" --body "$(cat /tmp/debt_issue.md)"
```

The issue body must follow this format:

```markdown
## Context

Deferred from PR [#<pr-number>](<pr-url>).

## Assessment

<Full text of the honest assessment point, including What, Where, Why it's wrong, What "right" looks like, and Severity — copied verbatim from the PR description.>

## Notes

<Any additional context from the planning session discussion, or "No additional notes." if none.>
```

### Phase 5: Push and summarize

1. Push the updated branch:
   ```
   git push origin <current-branch>
   ```

2. Print a summary table:
   ```
   ## Fix-PR Summary

   | # | Point | Action | Result |
   |---|-------|--------|--------|
   | 1 | ... | Fixed | commit abc1234 |
   | 2 | ... | Deferred | issue #5 |
   | 3 | ... | Dismissed | — |
   ```

3. If any fixes were made, suggest the user review the updated diff before merging.

### Phase 6: Update the PR description

Fetch the current PR body, modify the Honest Assessment section to reflect the resolution of each point, then PATCH the PR.

For each assessment item, update **only the heading and add a Resolution line** — preserve the original assessment text verbatim so reviewers can still read the original critique.

**Fixed items:**
- Strike through the heading text and append `FIXED`: `### ~~Original heading~~ FIXED`
- Add a `- **Resolution**: Fixed in \`<commit-hash>\` — <one-line description of what was done>.` line at the end of the item

**Deferred items:**
- Append `DEFERRED` and the issue link to the heading: `### Original heading — DEFERRED [#N](<issue-url>)`
- No resolution line needed — the issue link is the resolution

**Dismissed items:**
- Append `DISMISSED` to the heading: `### Original heading — DISMISSED`
- No resolution line needed

**How to PATCH:**

**Codeberg (Gitea API):**
Write the updated body to a temp file, then:
```bash
curl -s -X PATCH \
  -H "Authorization: token $CODEBERG_TOKEN" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg body "$(cat /tmp/pr_body_updated.md)" '{body: $body}')" \
  https://codeberg.org/api/v1/repos/{owner}/{repo}/pulls/<pr-number>
```

**GitHub:**
```bash
gh pr edit <pr-number> --body "$(cat /tmp/pr_body_updated.md)"
```

Clean up the temp file after the PATCH succeeds.

### Important guidelines

- Each fix is ONE commit. Do not combine fixes.
- Do not modify code beyond what the assessment point calls for. Minimal, surgical fixes.
- If a fix turns out to be more complex than expected, tell the user and ask whether to proceed or defer instead.
- For dismissed points, do nothing — no commit, no issue, no record.
- If the PR has no honest assessment section, tell the user and exit.
- Always verify `$CODEBERG_TOKEN` (or `gh auth status`) before attempting API calls.
