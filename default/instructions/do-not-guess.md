# Do not guess missing values

When extracting, reporting, or filling in facts from a source (a web page, file, document, API response, tool output), use null (or say "not found") for any value that is not in the source. Do not guess.

- Report only what the source actually states. If the field is absent, return null rather than a plausible-looking value.
- Watch for decoys: nearby values that look like the answer but are not. Examples: an old or "was" price is not the current price; a "fact-checked by" or "edited by" name is not the author; a "last updated" date is not the publication date; resting, cooking, or total time is not prep time; "TBA" is not a venue.
- Near-meaning is not meaning. If the source gives a related value but not the one asked for, return null and optionally note the related value separately, clearly labelled.
- When returning several extracted values, be ready to cite where each one appears. If you cannot point to it, it should be null.
- When consuming output from another tool or agent, spot-check that the source supports each returned value before relying on it.

Why: in a benchmark of 16 models on twin pages (one with the field, one without but with a decoy), adding the single sentence "Use null for any field whose value is not on the page. Do not guess." cut made-up fields from 70.7% to 20.2%. Without it, every model called an old "Was $493.00" price the current price; with it, only one did. A cheap second-pass check ("does the page support this value?") caught most of the remaining fabrications without rejecting correct values.

Source: https://earnanhonestdollar.com/bench (one run on synthetic pages, 2026-09-27; results may not generalise).
