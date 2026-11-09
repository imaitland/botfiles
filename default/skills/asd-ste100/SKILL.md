---
name: asd-ste100
description: Use when writing or editing technical documentation in ASD-STE100 Simplified Technical English — procedures, maintenance or safety instructions, specifications, and plans or status reports that must carry no ambiguity for readers whose first language is not English. Also use whenever the user asks for "STE", "ASD-STE100" or "simplified technical english". Constrains sentence length, voice, tense, vocabulary and one-instruction-per-step, and holds the terminology constant. Overrides lrb-review while it applies.
---

# Write in ASD-STE100 Simplified Technical English

A controlled language from the AeroSpace and Defence Industries Association of Europe (ASD).
Part 1 holds the writing rules. Part 2 is a dictionary of approved words, each with one
approved meaning and one approved part of speech.

It was made for maintenance documentation that is read by people whose first language is not
English, and to remove ambiguity from procedures where a wrong reading injures someone. It is
deliberately plainer and **more verbose** than good literary prose. That is the trade: the
reader never reconstructs the writer's meaning.

## When to use it

Use it when:

- the user asks for STE by any of its names;
- the text is a procedure, an instruction, a warning or a specification;
- the reader may not be a native speaker of English;
- a misreading is expensive, and completeness beats elegance.

Do not use it for UI microcopy, chat replies, commit messages or anything that wants idiom.
Use `lrb-review` there. If the user asks for STE for text it does not suit, say so in one
sentence, then write the STE they asked for.

## The rules that do the work

### 1. Keep sentences short

- A procedural sentence has 20 words or fewer.
- A descriptive sentence has 25 words or fewer.

Count them. Do not guess.

### 2. One instruction in one sentence

Two actions are two sentences, and usually two numbered steps.

- No: "Remove the cover and disconnect the battery."
- Yes: "1. Remove the cover. 2. Disconnect the battery."

### 3. Use the active voice, and name the actor

- No: "The file is then written."
- Yes: "The tool writes the file."

The passive is permitted in descriptive text when the actor is unknown or does not matter.
In a procedure it is not permitted.

### 4. Use simple tenses only

Simple present, simple past, simple future. No perfect tenses. No progressive tenses.

- No: "The command has written the map, and will be checking the columns."
- Yes: "The command writes the map. It then checks the columns."

### 5. Avoid the -ing form

Do not use a participle or a gerund as a noun or as a verb. Use the plain verb, or a
technical name.

- No: "Mapping the columns prevents losing the provenance."
- Yes: "The column map keeps the provenance. Write the map before you read the data."

### 6. Keep the articles

Do not delete "the" or "a" to make a sentence shorter. Telegraphic text is not STE.

- No: "Open file, check column name."
- Yes: "Open the file. Check the name of the column."

### 7. One word, one meaning

Choose one term for one thing, and then never vary it. A synonym for variety is an error,
because the reader must ask whether you mean something new.

- No: "the response file ... the data dump ... the export"
- Yes: "the response file" every time.

The same holds for a word with two senses. If "check" means both "inspect" and "restrain",
use "check" for one of them only.

### 8. Three words in a noun cluster

- No: "survey response column map check failure"
- Yes: "a failure in the check of the column map"

### 9. One topic in a paragraph

A descriptive paragraph has 6 sentences or fewer. A procedure has one step in each item.

### 10. Use a vertical list

Use a list when the text has conditions, or more than three items. A list removes the
ambiguity that "and" and "or" carry in a long sentence.

### 11. Put the warning before the step

Start a warning or a caution with a command. Put it before the step it protects, never after.

- No: "Disconnect the battery. A shock can injure you."
- Yes: "**Warning: disconnect the battery first. A live circuit can injure you.** Then remove the cover."

### 12. Write the full form

Use "do not", "cannot", "it is". Contractions are harder for a non-native reader, and some
screen readers speak them poorly.

Note the conflict: a product's own glossary may require contractions in its UI copy. STE
governs the documentation. It does not govern that product's buttons and messages.

### 13. No slang, idiom, metaphor or humour

Also no rhetorical questions, and no words that carry a second sense in another register.

## Vocabulary: the honest limit

Part 2 of the specification is copyrighted. ASD gives it out on request. **Never paste the
dictionary, or any part of it, into a skill, a repository or a prompt.** Prior art is for
study, never for reuse.

So work this way:

1. Prefer the short, common word.
2. Keep the Technical Names and Technical Verbs the project already uses. The specification
   permits them beyond the dictionary, and inventing a plainer synonym for a real technical
   name makes the text worse.
3. If you are not sure that a word is approved, choose a simpler word, or keep the project's
   own technical name.
4. Say in your reply that the vocabulary is not checked against Part 2, when it is not.

Safe simplifications you will reach for often. These are ordinary plain-English swaps, not
the dictionary:

| Instead of | Write |
|---|---|
| utilise, employ | use |
| prior to | before |
| subsequently | then |
| in order to | to |
| in the event that | if |
| commence, initiate | start |
| terminate | stop |
| ensure | make sure |
| obtain | get |
| sufficient | enough |
| approximately | about |
| assist | help |
| attempt | try |
| additional | more |
| require | need, or must |

## Before you hand the text over

Check each item:

1. The longest sentence is within 20 or 25 words.
2. Each step holds one instruction.
3. No sentence uses the passive voice in a procedure.
4. No perfect tense and no progressive tense appear.
5. No -ing form stands as a noun or a verb.
6. Every article is present.
7. One term names each thing, through the whole document.
8. No noun cluster has more than three words.
9. Each warning comes before its step, and starts with a command.
10. You said what you did not verify.

## Precedence against the other style skills

- While STE applies, it **overrides `lrb-review`**. That skill cuts words and accepts
  incomplete sentences. STE forbids both.
- `no-mandarin` agrees with STE, so keep it. Both demand "if X, then Y", a stated
  connective, and a named actor.
- After you write STE, do not improve it with idiom. The plainness is the product.
