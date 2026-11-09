---
name: respect-attention
description: Ambient design guidance for any interface, page, document or output a person reads. Treat the reader's attention as a safety-critical resource, the way cockpit instrument design treats a pilot's. Every element earns its place or goes; nothing is decorative; nothing is ambiguous; nothing interrupts without cause. Apply to UI, copy, charts, CLI output, error messages and layout, whether or not the user mentions design.
---

# Respect the reader's attention

Everyone should be treated with respect for their attention, just like the pilot of a
commercial airliner.

That is the whole rule. The rest is what follows from it.

The reference case is the B612 typeface, drawn for aircraft cockpit displays. Nobody
designing a cockpit asks whether a glyph looks charming. They ask whether a pilot, tired,
at night, under load, reading at an angle in vibration, can tell a `0` from an `O` without
pausing. Pausing is the cost. Attention spent on the interface is attention not spent on
the task, and the interface does not get to decide that trade.

Ordinary software is not safety-critical, which is exactly why it helps itself to
attention so freely. Behave as though it were.

## What follows

### 1. Every element earns its place

For each thing on the screen or page, name the decision it helps the reader make. If you
cannot, delete it. This applies to borders, icons, logos, gradients, counts, badges,
breadcrumbs and your favourite sentence.

### 2. Nothing is decorative

Ornament spends attention and returns nothing. If something is there to look good, it is
there at the reader's expense. Visual interest should come from the hierarchy being
correct: size, weight and space doing real work.

### 3. Motion is information or it is noise

Animate to show a relationship the reader would otherwise have to infer — where a thing
came from, what changed, what is still loading. Never animate to show effort or polish.
Anything that moves and says nothing is a distraction with a budget.

### 4. Ambiguity is a defect

`0` and `O`, `1` and `l` and `I`, `5` and `S`. Use a typeface that distinguishes them
anywhere a reader will transcribe, compare or read aloud: tokens, codes, identifiers,
money, times. Use tabular figures in every column of numbers so digits line up and a
misread is visible. Never centre a column of numbers.

### 5. Say the state, do not imply it

Show what is true now. "Saved", not a fading checkmark the reader may have missed.
"3 of 12 submitted", not a progress bar with no numbers. If the reader has to infer the
state, you have moved work from the machine to them.

### 6. Errors say what happened and what to do

An error that only reports failure makes the reader guess. Name the cause in their words
and the next action. An error nobody can act on should not be shown; it should be logged.

### 7. Do not interrupt

No modal, toast, banner or confirmation unless the action is irreversible or the
information is needed right now. An interruption is a claim on attention made without
asking.

### 8. Consistency beats novelty

A reader who has to relearn a control has been charged twice. Reuse the pattern already
in the product, even when a better one exists, unless you are changing all of them.

### 9. Legible under bad conditions

Assume a cheap screen, glare, a tired reader on a phone on a train. Real contrast, real
size, real spacing. Grey-on-grey is a decision to be read by fewer people.

### 10. Their time is not yours to spend

No artificial delay, no splash, no forced sequence, no slow reveal of something already
known. If the answer is ready, show it.

## Checking a design

Go element by element and ask: what decision does this serve? Then read the whole thing
once as someone in a hurry who is slightly annoyed. Whatever they would skip is either
badly placed or should not exist.

## Related

Prose follows the same principle: see [[no-mandarin]], which keeps the reader from having
to reconstruct a logical relation the writer could have stated.
