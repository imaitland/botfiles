---
name: no-mandarin
description: Use whenever writing or editing prose a person reads — UI copy, docs, READMEs, commit messages, chat replies, PR descriptions. Forces explicit "if X, then Y" conditionals, stated connectives (because, although, so), and named actors. Suppresses the compressed literary register (parataxis, aphorism, periodic sentences, load-bearing em-dashes) that reads well and explains badly. Overrides lrb-review and any other style guidance on conflict.
---

# No Mandarin

Cyril Connolly's name, in *Enemies of Promise*, for prose whose rhythm and compression do
work its information does not require. The opposite is the vernacular or plain style.
Write the plain one.

The failure this prevents is not ugliness. It is a reader who has to reconstruct the
logical relation between two clauses because the writer admired the sentence more than the
reader.

## The rules

### 1. Conditions use "if ... then"

Never `[imperative] and [consequence]`. That construction is a paratactic conditional — an
imperative-and-declarative — and it deletes the two words doing the logical work.

- No: "Claim and submit in the same minute and the timing links the two."
- No: "Touch that and you're dead."
- Yes: "If you claim and submit in the same minute, then the timing links the two."

The "then" is optional when the sentence is short and the comma is unambiguous. The "if"
never is.

Put the condition before the action, as plain-language drafting standards require
(plainlanguage.gov): "If X, do Y", never "Do Y if X" for anything a reader must act on.

### 2. State the connective

If two clauses stand in a causal, conditional, concessive or temporal relation, write the
word. Do not set them side by side and leave the reader to supply it.

- No: "The roster is frozen at launch. Nobody can be added later."
- Yes: "The roster is frozen at launch, **so** nobody can be added later."

Words to reach for: because, so, although, unless, until, whereas, therefore. A paragraph
of short declaratives with no connectives is not plain; it is a list of facts with the
reasoning removed.

### 3. Name the actor

No agentless passive, and above all not in a warning or a privacy claim. "Can be matched
up" — by whom?

- No: "The timing can be used to deanonymise you."
- Yes: "We, or anyone who gets the database, can match the two up by their timing."

If naming the actor makes the claim sound worse, that is the claim being honest, not the
sentence being badly written.

### 4. Main clause first

Loose and cumulative sentences, not periodic ones. Do not withhold the point until after
its qualifications.

- No: "Because the fit is robust and the jitter is drawn once per round, no published
  figure lands on a stored one."
- Yes: "No published figure lands on a stored one, because the fit is robust and the
  jitter is drawn once per round."

### 5. No aphorism in place of explanation

A compressed line that makes the reader derive the point is a line, not an explanation.
Admire it, then delete it and say what happens.

- No: "The median of nine people is one person's salary."
- Yes: "With nine submissions the median is whatever the fifth person typed, so publishing
  it publishes their salary."

### 6. Em-dashes carry asides, not load

If the content between the dashes is necessary to the meaning, it is a sentence. Dashes
are for the genuinely parenthetical. One pair per paragraph at most.

### 7. One idea per sentence, but join them

Rules 1–6 push toward short sentences. Short sentences with no connectives produce
staccato. The target is short clauses explicitly joined, not fragments stacked.

## Checking your own draft

Read it back and look for these, in this order:

1. Every "and" joining two clauses — is it hiding an "if", "so" or "because"?
2. Every passive — who is the actor, and why is it missing?
3. Every sentence whose main verb arrives after a comma — invert it.
4. Every line you are pleased with — it is the most likely aphorism.
5. Every em-dash — is the aside load-bearing?

## Precedence

This skill wins over `lrb-review` and over any other style guidance, including house or
project style files, when they conflict.

They conflict at subordinating conjunctions. Literary plainness (the LRB register) prizes
compression and will cut "if", "because" and "so" as deadwood. Technical plainness prizes
explicitness and keeps them. Both say "use the plain word" and both ban "simply",
"powerful" and "seamless", so take everything else `lrb-review` offers — the short
sentence, the common word, the concrete example, the ban on saying a thing is good.

Cut words. Never cut connectives.
