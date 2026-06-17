---
name: botfile
description: Use when managing, syncing, or sharing AI-agent skills, instructions, and commands across machines or agents with the botfile CLI — e.g. "sync my skills", "add this skill to all my agents", "adopt this command into my dotfiles", or when botfile status/plan/sync/adopt is requested. botfile manages these as symlinks from source repos you control.
---

# botfile

botfile manages AI-agent **skills, instructions, and commands** as symlinks from
source repositories you control. It operates at **user scope only** (paths under
the home directory) — never inside a project checkout. Symlinks, not copies, so
an edit to the source is live through every agent at once.

## Model

- **source** — a local directory (usually a git checkout) holding curated components. botfile reads it in place; git does any fetching.
- **plugin** — a named bundle inside a source. Even a single-bundle source has an explicit plugin dir: `<source>/<plugin>/`.
- **component** — a typed artifact under a plugin. Kinds: a **skill** (a directory with a `SKILL.md`), an **instruction** (a `.md` file), a **command** (a `.md` file exposed as a slash command).
- **selection** — a config rule mapping a source (and optionally one plugin or component) to the agents that should receive it.

Source layout → after sync:

```
~/botfiles/personal/default/skills/review/SKILL.md   -> ~/.claude/skills/review/
~/botfiles/personal/default/instructions/style.md    -> ~/.claude/rules/style.md
~/botfiles/personal/default/commands/changelog.md     -> ~/.claude/commands/changelog.md
```

## Config

One file: `~/.config/botfile/config.toml`. A source's `location` is the leaf repo
directory, not a parent folder. An omitted plugin/component is a wildcard; an
unknown key is rejected (a typo can't silently widen a selection).

```toml
[[sources]]
name = "personal"
location = "~/botfiles/personal"

[[selections]]
source = "personal"
agents = ["claude-code", "codex-cli"]
```

A selection can target any depth: omit plugin+component for the whole source, set
`plugin` for one bundle, or set `component = "<kind>/<name>"` (e.g. `skill/review`)
for a single component.

## Workflow — never sync without confirming first

Run in this order. `status` and `plan` are read-only; only run `sync` **after the
user agrees**.

1. `botfile status` — what is managed, out of sync, and adoptable. Safe anytime.
2. `botfile plan` — preview the exact symlinks a sync would create/remove. Changes nothing.
3. **Confirm with the user** — show the plan, get agreement before touching disk.
4. `botfile sync` — apply the plan: create/remove symlinks to match config.
5. `botfile adopt <path> --into <source>/<plugin>` — if sync reports a conflict (a real file where a link should go), adopt it into a source instead of overwriting. **botfile never clobbers.**

Prefer `--format json` on every command and parse the envelope (`schemaVersion`,
`command`, `phase`, `outcome`, `exitCode`, `ops`, `notes`, `issues`, summary
counts). `exitCode` is authoritative: `0` ok, `1` blocked (conflict/broken config
refused the change), `2` usage/effect error.

## Adding a component

Drop it into the source under the right kind, then sync:

- skill → `<source>/<plugin>/skills/<name>/SKILL.md` (a directory)
- instruction → `<source>/<plugin>/instructions/<name>.md`
- command → `<source>/<plugin>/commands/<name>.md`

Then `botfile plan` to preview the new links and `botfile sync` to apply.

## Sharing across machines / teammates

Plain git — botfile never fetches. `git init` and push the source to a remote
they can reach; clone it there; add the same `[[sources]]` + selections on that
machine; `botfile sync`. Conventionally `~/botfiles/personal` (private remote,
follows you across devices) and `~/botfiles/team` (somewhere the team can reach).

## Agent install locations

| Agent | Skills | Instructions | Commands |
|---|---|---|---|
| `claude-code` | `~/.claude/skills/<name>/` | `~/.claude/rules/<name>.md` | `~/.claude/commands/<name>.md` |
| `codex-cli` | `~/.agents/skills/<name>/` | `~/.codex/AGENTS.md` | `~/.codex/prompts/<name>.md` |
| `copilot-cli` | `~/.agents/skills/<name>/` | `~/.copilot/copilot-instructions.md` | — |
| `copilot-vscode` | `~/.agents/skills/<name>/` | `~/.copilot/instructions/<name>.instructions.md` | — |
| `crush` | `~/.agents/skills/<name>/` | `~/.config/crush/CRUSH.md` | — |
| `opencode` | `~/.agents/skills/<name>/` | `~/.config/opencode/AGENTS.md` | `~/.config/opencode/commands/<name>.md` |
| `pi.dev` | `~/.agents/skills/<name>/` | `~/.pi/agent/AGENTS.md` | `~/.pi/agent/prompts/<name>.md` |

Agents sharing the `~/.agents/skills` pool are served by a single link. A dash
means the agent has no native surface for that kind.

## Commands

| Command | Does |
|---|---|
| `botfile status` | show what is managed, out of sync, and adoptable |
| `botfile plan` | show what a sync would change |
| `botfile sync` | reconcile agents to match config |
| `botfile adopt <path> --into <source>/<plugin>` | bring an agent-created component under management |
| `botfile guide [--format text\|markdown\|json]` | print the canonical guide |
| `botfile version` | print the version |
| `botfile upgrade [--check]` | replace the binary with the latest release, checksum-verified |

The canonical guide lives at <https://botfile.org/agents.html> and ships in the
CLI (`botfile guide`). When in doubt, prefer the CLI's own guide — it matches the
installed version.
