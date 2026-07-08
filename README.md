# `/wrap` — a Claude Code session-wrap command

A custom [Claude Code](https://claude.com/claude-code) slash command that cleanly closes out a
working session against an Obsidian-style **"second brain"** vault. It reconstructs everything that
happened, files it where it belongs, and leaves a context bridge — so the *next* session (yours or
a teammate's) starts with **zero recap**.

## What it does

When you run `/wrap`, the agent works through eight steps, in order:

1. **Reconstruct the session** — what you did, what was achieved, what remains, open items/blockers,
   decisions, lessons, next actions.
2. **Write today's log** (`_brain/logs/YYYY-MM-DD.md`) under fixed canonical sections
   (`Decisions` / `Lessons` / `Action items` / `Wiki touched` / `Notes`) — specific, not vague.
3. **Promote durables to the wiki** — atomic one-concept-per-page notes, with a full frontmatter
   contract (`type` / `state` / `tags` / `created` / `updated` / `related`).
4. **Update the index** if new wiki pages were created.
5. **Capture cross-session memory** — durable facts that should surface in *future, unrelated*
   sessions go to the global memory store (not the vault).
6. **Refresh `hot.md`** — a ~500-word context bridge for the next session.
7. **Finalize** — mark session checkpoints resolved, ensure `hot.md` exists.
8. **Report** exactly which files were written.

It's honest by design: if a session produced nothing durable, it says so and still refreshes
`hot.md` — it never fabricates decisions or wiki pages to look productive.

## Install

Copy the command into your Claude Code user commands directory:

```bash
mkdir -p ~/.claude/commands
curl -fsSL https://raw.githubusercontent.com/ceoguy/claude-wrap-command/main/commands/wrap.md \
  -o ~/.claude/commands/wrap.md
```

Then, at the end of any session inside your vault, just run `/wrap`.

## Assumptions (adjust these for your setup)

This command is written for one specific brain layout. Two paths inside `commands/wrap.md` are
machine-specific — edit them to match yours:

| What | Default in the command |
|---|---|
| Vault root | `~/Documents/Claude/Projects/` |
| Global memory store | `~/.claude/projects/<vault-slug>/memory/` |

It also expects each "business"/project folder to look like:

```
<business>/
└── _brain/
    ├── index.md      # curated TOC
    ├── hot.md        # ~500-word context bridge, overwritten each wrap
    ├── logs/         # YYYY-MM-DD.md session logs
    └── wiki/         # one concept per file
```

## The `brain.sh` contract

`/wrap` drives a small companion CLI at `<vault-root>/_scripts/brain.sh` that auto-detects the
active business from the working directory. You supply your own; it needs these subcommands:

| Command | Effect |
|---|---|
| `brain.sh log "<text>"` | Append a note under `## Notes` in today's log (auto-creates the log with frontmatter + the five canonical sections). |
| `brain.sh decision "<what>" "<why>"` | Append under `## Decisions`. |
| `brain.sh wiki <slug> "<body>"` | Create/update `wiki/<slug>.md` (minimal stub: `title/updated/tags/business`), and record `[[slug]]` under `## Wiki touched`. |
| `brain.sh wrap-finalize` | Mark session checkpoints resolved and ensure `hot.md` exists. |

`/wrap` completes the wiki stub's frontmatter to the fuller contract after `brain.sh wiki` runs.

## Why

A brain only compounds if you write to it. The failure mode is finishing a session with the
knowledge still in your head (or the model's context) and losing it at exit. `/wrap` makes the
capture a single deterministic ritual so nothing durable rots.

## License

MIT
