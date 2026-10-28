---
name: lrb-review
description: Use when the user wants copy edited or reviewed "as an LRB editor would" — any text a person reads (UI labels, messages, hints, help text, README, PR descriptions, report notes) made short, plain and clear.
---

# Edit copy as an LRB editor would

Read the copy as an editor at the London Review of Books would: someone who cuts, prefers the plain
word, and won't let a sentence through that a reader has to read twice. Quick, easy and clear come
first, even if the copy is no longer logically complete or exhaustive.

## Rules

- **Short sentences, common words.** One point per sentence; one point per hint.
- **No jargon** the reader wouldn't use themselves: a program's internal words (path, null, item,
  entry, commit, manifest, payload) become the reader's words, or go.
- **Stay true.** Drop detail rather than add hedges. Never make a sentence simpler by making it wrong;
  check each claim against its source (the code, the data) before and after editing.
- **One plain sentence beats a list of cases** when it covers the usual case.
- **Examples where they help**: a concrete instance ("for `age < 18`, ages 17, 18 and 19") often
  replaces a paragraph of definition.
- **Say what it is, not that it's good.** No "simply", "easily", "powerful", "seamless".
- **Emphasis where the reader needs it**, not where the writer worked hardest. ("From any source"
  stressed the wrong thing in a sentence about decoupling.)
- **Match the house style** already in the text: spelling, contractions, capitalisation, terms.

## How to work

1. Read the copy and, where it makes claims, the source it describes.
2. For each sentence: cut, simplify, or keep. Flag any claim you can't verify.
3. Give the edited copy, then a short list of what changed and why, and anything you couldn't check.
   When reviewing someone else's copy, suggest replacements rather than only naming problems.

## Before and after

> Before: A path is one outcome for each condition met, kept only if some answers lead there.
>
> After: A path is one way through the instrument: which way each condition goes, for answers that
> could take it.

> Before: Turns any DDI-Lifecycle 4.0 document into a codebook page, whoever made it.
>
> After: Turns a DDI-Lifecycle 4.0 document into an HTML codebook.

> Before: Branches that change only what is said, and not which questions are asked, still count as
> paths.
>
> After: A condition still splits the path when its branches ask the same questions and differ only in
> what is read out.
