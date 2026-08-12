---
name: commit-w-context
description: Use when committing to a repo that is a stage-by-stage port of another codebase (e.g. diffBloch, ported from ../diffbloch_private) and each commit must record its provenance. Enforces the house commit-message discipline — Conventional Commits subject, structured body, a Tests: line, and a mandatory "diffBloch_private analog:" trailer stating the source-codebase counterpart (or "none (reason)").
---

## When to use

Use this skill to write a commit message in a repo that follows the diffBloch commit discipline: a
Conventional-Commits subject, a technically-detailed structured body, a `Tests:` line, and a
**mandatory provenance trailer** naming the counterpart in the codebase being ported from. If the
repo is *not* such a port, still apply everything except the analog trailer (or write
`<source> analog: none (reason)`).

Treat any user text after the skill name as scope hints or the intended subject.

## Context to gather first

Run these before writing anything:

- `git status --short` — what is staged/unstaged/untracked.
- `git diff --staged` (and `git diff` for unstaged) — understand every change, not just the hunks.
- `git log -15 --format='----- %h %s%n%b'` — match the *current* repo's house style, types, and
  trailer wording. The discipline below is the diffBloch baseline; the live log is the source of
  truth if it has drifted.
- Identify the ported-from repo (for diffBloch: `../diffbloch_private`, referenced in messages as
  `diffBloch_private`). Confirm it exists; you will search it to state the analog.

## Scope discipline

- **Only stage files relevant to this one logical change.** If other in-progress work is present in
  the tree (unrelated modified/untracked files), do **not** stage it — `git add` explicit paths,
  never `git add -A`. Pre-commit may stash/restore unstaged files; that is expected.
- One commit = one coherent change. Split unrelated changes into separate commits.
- Never commit secrets, `.env`, credentials, or generated artifacts that are gitignored.

## The message format

### 1. Subject — Conventional Commits

`type(scope): imperative, lowercase subject`

- **types seen in diffBloch:** `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`,
  `chore`, `style`, `revert`. Pick by intent: `feat` new capability, `fix` bug, `refactor`
  behaviour-preserving restructure/removal of dead code, `perf` measured speedup, `docs`
  docs/docsite/references, `build` deps/packaging, `ci` workflows, `test`/`chore`/`style` as named.
- **scope** is optional and may be multi-part: `refactor(specs,config):`, `refactor(params,config):`.
- lowercase, imperative, **no trailing period**. Backticks for code are fine (`` feat(app): default-on preprocess checkpoint/resume in `run infer` ``).
- the subject may carry a substantive clause after an em-dash when it earns it:
  `feat(config): PreprocessLock + config_digest + code_version — the checkpoint's four-axis identity`.

### 2. Body — a technical document, not a changelog

- Open with **one sentence stating the intent/why** (the thesis of the change).
- Then **structured bullets grouped by concern.** For a larger change, use bold section headers
  ending in a colon (e.g. `Provenance (the recipe as data):`, `Fit performance + progress:`) with
  bullets under each.
- Say **what + why + how**, referencing concrete symbols/files (`OrientationPlan.build`,
  `preprocess/experiment.py`). Explain design choices and tradeoffs inline where non-obvious.
- Wrap at a sane width (~92 cols to match the repo). Hard-wrap; don't rely on the viewer.

### 3. `Tests:` line (or `Test:` / `Tests (file, +N):`)

Describe what the tests cover and the green status, e.g.
`Tests: driver reuse / tail-resume / changed-middle / refresh (spy steps); 373 unit green; e2e green; ruff/mypy/docs clean.`
Run the relevant checks first and report the real result — do not invent counts. Include
`Measured (...)` before/after numbers for `perf`, and a `Fixture:` line (with provenance) when
fixtures are added.

### 4. `diffBloch_private analog:` trailer — MANDATORY, last line

Because the repo is a stage-by-stage port, every substantive commit records its provenance relative
to the source codebase. **Search the ported-from repo** (`../diffbloch_private`, excluding
`.venv`/site-packages) to state it accurately:

- **When there is a counterpart**, name the private function/path and what it does:
  `diffBloch_private analog: BlochNet.forward's per-segment union solves + curve reassembly`
  `diffBloch_private analog: programs/preprocess.py::objective_function / palatinus_modified_simplex — ...`
  `diffBloch_private analog: the gather reuse is the private's 6bb3031 optimization (F-gather cached ...)`
- **When there is none**, say so *with a reason in parens*:
  `diffBloch_private analog: none (the private re-runs preprocess every run).`
  `diffBloch_private analog: none (CI infrastructure).`
  `diffBloch_private analog: none (2.0-native; the private has no composable step vocabulary).`

Reasons cluster into: *infrastructure/tooling/CI/docsite* (no analog), *2.0-native architecture*
(the port's new design), or a *named private symbol/commit* it ports or mirrors.

Note: diffBloch does **not** use `Co-Authored-By`/"Generated with" trailers. Do not add them unless
the live log shows them.

## Procedure

1. Gather context (above). Read the diff fully.
2. Choose `type(scope)` and draft the subject.
3. Write the body: thesis sentence → grouped bullets.
4. Run the checks the repo expects (lint/type/tests as applicable) and write the honest `Tests:`
   line.
5. Search the ported-from repo and write the `diffBloch_private analog:` trailer (counterpart or
   `none (reason)`).
6. Stage only the relevant paths and commit. Prefer a heredoc for the message to preserve wrapping:
   ```bash
   git add <explicit paths>
   git commit -F - <<'MSG'
   type(scope): subject

   Thesis sentence.

   - bullet ...
   - bullet ...

   Tests: ... ; N unit green; ruff/mypy clean.

   diffBloch_private analog: ...
   MSG
   ```
7. If amending to fix discipline on the HEAD commit, `git commit --amend -F -` with the corrected
   message. Only amend commits that are not yet pushed (or that you know are safe to force-update).

## Worked example (from history)

```
refactor(params,config): remove vestigial beam-damage plumbing (unimplemented)

Beam damage was config + a params leaf + a positivity constraint + tests with
no forward-model implementation and no preprocess step (the activate() surface
it hung off is itself deferred). Removes BeamDamageConfig, the b_dose params/
constraint plumbing, and the now-empty ObservationConfig + observation config
key. Reintroduce with its own config when the observation model actually lands.

Tests: test_config / test_load_config / test_core_constraints updated; 30
affected unit green; ruff + mypy (56 files) clean.

diffBloch_private analog: none (the private has no observation model / beam-
damage term; it was a 2.0 speculative config surface, never wired).
```
