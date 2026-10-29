---
name: review-gate
description: Use for every discrete change (each commit, however small, UI polish and quick fixes included) — a reviewer subagent designs its own version before any code is written, then reviews what was built.
---

# Review gate: before and after every commit

The unit is the commit. Every commit gets a before-pass and an after-pass by **the same** reviewer
subagent, so it can revisit its own advice. Don't skip it for "quick" fixes: those are where it gets
forgotten.

## Before

Launch a fresh reviewer (Agent tool) with the project's instructions file (AGENTS.md or similar) and a
written description of the change: the goal, what you've ruled out, the files involved. Not your
draft. Ask it to:

1. read the description;
2. design its own implementation before looking at any draft;
3. simplify that design;
4. check it against the project's architecture (for example, a pure core and an effectful shell);
5. reply with its design and the risks it sees.

Reconcile its design with yours, prefer the simpler, then implement.

## After

Send the diff back to the same agent (SendMessage, not a new agent). Ask it to say which of its advice
held up, which was wrong, and what it didn't foresee, and to skip checklist advice it has already given.
The point is for the two of you to surprise each other, not to re-run a checklist.

Fold in what survives, run the project's checks, then commit. Record any disagreement that changes a
decision where the project records decisions.

## Report

Mention both passes when reporting the change: what the reviewer caught, and what you declined and why.
Save the reviews to the scratchpad if the work spans several commits.
