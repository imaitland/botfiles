# Vendored copy

These six skills — `ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`,
`ponytail-help`, `ponytail-review` — are a verbatim copy of the skills from the
Ponytail plugin, taken at version 5.1.0.

- Upstream: https://github.com/DietrichGebert/ponytail
- Author: Dietrich Gebert
- Licence: MIT, see `LICENSE` beside this file. The notice covers all six copies.
- Copied: 2026-11-09, from the Claude Code plugin cache.

Only the skills are vendored. The plugin's hooks, commands and scripts are not,
because botfile manages skills, instructions and commands — not hooks.

To update: copy the newer `skills/*/SKILL.md` over these and change the version above.
There is no automatic upgrade; that is the cost of pinning.
