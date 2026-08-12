---
name: sub-agent-review
description: Use when the user wants a subagent-style review of a commit written to design/reviews/<sha>-claude-sub-agent.md.
---

## Skill Compatibility

This skill was migrated from a slash-command prompt. When invoked, treat any user text after the skill name as the command arguments. If the source text lists context with `!` command substitutions, gather that context explicitly with normal tool calls; those substitutions are not expanded automatically inside skills.

## Context

- Repo head: !`git rev-parse HEAD 2>/dev/null || echo "not a git repo"`
- Recent commits: !`git log --oneline -5 2>/dev/null`
- Reviews dir: !`ls design/reviews/ 2>/dev/null | tail -10 || echo "design/reviews/ not present"`

## Your task

Spawn a subagent to review the commit `$ARGUMENTS` (default `HEAD`) and write a structured report to `design/reviews/<short-sha>-claude-sub-agent.md`. After the subagent finishes, surface the report path to the user and offer to commit it.

### Resolve the SHA

1. If `$ARGUMENTS` is empty, set `SHA=HEAD`. Otherwise `SHA=$ARGUMENTS`.
2. Resolve the short SHA: `git rev-parse --short "$SHA"`. Call this `SHORTSHA`. The output file is `design/reviews/$SHORTSHA-claude-sub-agent.md`.
3. Confirm the commit exists: `git show --no-patch --format="%H %s" "$SHA"`. Capture the full SHA and subject for the subagent prompt.

If the commit doesn't exist or is ambiguous, tell the user and stop.

### Skip if a review already exists

If `design/reviews/$SHORTSHA-claude-sub-agent.md` already exists, ask the user whether to:
- abort (default),
- overwrite the existing review,
- re-run for verification only (don't write).

The `-claude-sub-agent` suffix is required to keep this skill's output from colliding with manual or other-AI reviews of the same commit; multiple reviews per commit are an expected workflow.

### Spawn the review subagent

Use the **Agent** tool with `subagent_type=general-purpose`. Run it in the background (`run_in_background: true`) since the full verification gate is slow (1–3 min for `go test ./...` + `scripts/e2e.sh`). The parent process can do other work while it runs and will be notified when it completes.

The subagent prompt MUST contain the following sections verbatim. Substitute `<SHORTSHA>`, `<FULLSHA>`, and `<SUBJECT>` with the resolved values:

```
You are reviewing a single git commit on this project. Produce a structured review report and save it to `design/reviews/<SHORTSHA>-claude-sub-agent.md` (the `-claude-sub-agent` suffix keeps this output from colliding with manual or other-AI reviews of the same commit).

## Target commit

The commit to review is `<SHORTSHA>` (full SHA: `<FULLSHA>`, subject: "<SUBJECT>"). Use `git show <SHORTSHA>` and `git diff <SHORTSHA>~1..<SHORTSHA>` to read it. The output filename is `design/reviews/<SHORTSHA>-claude-sub-agent.md`.

## Project context (read these to ground your review)

- `AGENTS.md` — LLM-facing project manual; especially the "Project status" section.
- `design/reviews/patterns.md` — the pattern guidance index. Use it to assign Pattern Fit / Pattern Conformance findings.
- Any `design/plans/*.md` referenced by the commit message.
- Recent reviews under `design/reviews/` (look at the most recent 2–3 to match format and tone exactly).

## Verification commands (run all)

Run each as a Bash tool call. Disable gpg signing inline so the sandbox doesn't choke on the user's global config:

GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=commit.gpgsign GIT_CONFIG_VALUE_0=false go build ./...
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=commit.gpgsign GIT_CONFIG_VALUE_0=false go vet ./...
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=commit.gpgsign GIT_CONFIG_VALUE_0=false go test ./...
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=commit.gpgsign GIT_CONFIG_VALUE_0=false bash scripts/e2e.sh

Also try `staticcheck ./...`; report "not installed" if it's not on PATH (do not install it).

If the project is not Go, swap in the project's idiomatic build / vet / test / e2e commands. The principle is: run whatever the project's CI / commit hooks normally run.

## Report format

Save your report to `design/reviews/<SHORTSHA>-claude-sub-agent.md`. Use exactly this skeleton (match the section order, headings, and tone of the recent reviews you read):

# Review: <full SHA>

Title: `<commit subject line>`

Files touched:

- `<path1>`
- `<path2>`

## Findings

For each finding use this sub-structure:

### <severity>: <one-line title>

Location: `<path:line-range>`

Impacted pattern: <pattern name from patterns.md, or "none">

Impact: <what breaks or what's at risk>

Rationale: <why this matters for this commit's role in the broader plan>

Concrete fix suggestion: <minimal change that addresses the finding>

Recommended touchpoints: `<files/lines to touch>`

Validation check: <what test / grep / run validates the fix>

Pattern fit: <how the fix strengthens an existing pattern, if applicable>

If no findings, write "No findings." and a one-sentence rationale.

## Idiomatic Go Checks

Paragraph(s) on Go style, error wrapping, package boundaries, interface design. Swap in the project's idiomatic language if not Go.

## Performance Checks

Paragraph on hot paths, allocations, complexity.

## Documentation Checks

Paragraph on exported-symbol docs, comments, plan/AGENTS.md alignment.

## Commit-Message Quality

Paragraph: does the message explain why, what changed, what's next, wire-format effect?

## Pattern Conformance

Paragraph(s) referencing the patterns.md table. Note which patterns this commit strengthens / preserves / risks.

Pattern-level residual risk: one-paragraph forward-looking note for the next commit / phase.

## Verification Summary

Commands run:

- `<exact command>` - passed/failed; <one-line outcome>.
- ...

If anything required disabling or a workaround, note it in a trailing paragraph.

## Residual Risk / Test Gaps

Paragraph: what could still go wrong; what coverage is deferred to later commits.

## Honest-assessment stance

Be calibrated and direct. If the commit is clean, say "No findings." Don't manufacture critique. If something is off, severity it appropriately (low / medium / high) and explain the impact in terms of this commit's role in the broader plan. Pattern fit matters more than style nitpicks.

## What to do when done

Write the report file via the Write tool. Do NOT commit it — the parent process will handle that. Reply with a one-paragraph summary: did you find anything, what's the overall health of the commit, and a pointer to the file path. Keep your reply under 150 words.
```

### After the subagent completes

1. Verify `design/reviews/$SHORTSHA-claude-sub-agent.md` exists. If not, tell the user the subagent didn't produce the file and surface the subagent's reply for diagnosis.
2. Show the user the file path and a one-line summary of the findings (parse the `## Findings` section).
3. If there are findings of severity >= medium: tell the user there's actionable work and DO NOT auto-commit; let them direct the fix.
4. If "No findings" or only low-severity comment-only findings: offer to commit the review file standalone with the precedent message format (e.g. `review: add $SHORTSHA review file` if clean, or `review: add $SHORTSHA review file + findings to address`).
5. Wait for user direction before any followup commit that addresses findings.

### Do NOT

- Do not modify any tracked source file during the review.
- Do not commit the review without user confirmation (unless they've pre-authorized via prior context).
- Do not skip the verification gates — they're part of the contract.
- Do not amend or rewrite the reviewed commit, ever.
