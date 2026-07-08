---
description: Wrap the brain session — capture the full session (done, achieved, remaining, open items, decisions, lessons) into today's log, promote durables to the wiki + global memory, refresh index and hot.md so the next session starts fully briefed with zero recap.
---
You are wrapping up the current brain session. The goal: leave everything so well documented
locally that the next session — yours or a teammate's — can pick up cold with **zero recap**.
Capture what we did, what was achieved, what remains, open items/blockers, decisions, lessons,
and anything else that will be useful later.

Only act if the session is inside a business under `~/Documents/Claude/Projects/`; otherwise say
so and stop. Let `B="$HOME/Documents/Claude/Projects/_scripts/brain.sh"` be the capture CLI
(`log` / `decision` / `wiki` / `lint` / `wrap-finalize`); it auto-detects the active business from
the session's working directory, so run it with the cwd inside the business.

Do, in order:

1. **Reconstruct the session first.** Before writing anything, scan back over this session and
   list, concretely: what we did, what was **achieved** (shipped / merged / verified), what
   **remains** (in progress, not started), **open items & blockers**, **decisions** made,
   **lessons** learned, and the **next concrete actions**. This is the raw material for the steps
   below — get it right before you write.

2. **Write today's log** — `<biz>/_brain/logs/$(date +%F).md`. It auto-creates with the correct
   frontmatter + section skeleton the first time you run any `$B` capture command below (or on an
   earlier turn's Stop hook); if it still doesn't exist, create it directly with the same skeleton.
   Then edit it. **Use the canonical sections exactly — do not invent new ones** (`brain.sh` and
   the Stop hook expect them): `## Decisions`, `## Lessons`, `## Action items`, `## Wiki touched`,
   `## Notes`. Map the
   session onto them:
   - `## Notes` → the session narrative: **what we did, what was achieved, what remains, open
     items & blockers** — as a dated `### Session wrap $(date +%F)` block. Be specific: names,
     paths, PRs, commits, verdicts, live-state — not vague summaries.
   - `## Decisions` → each durable decision as `- **<what>** — <why>`.
   - `## Lessons` → each hard-won lesson / gotcha.
   - `## Action items` → carry-overs and next concrete actions.
   - `## Wiki touched` → filled automatically by `$B wiki` in the next step; add any you edited by
     hand. Append; never clobber earlier entries in the file.

3. **Promote durables to the wiki.** For each durable Decision, Lesson, or new concept, run
   `$B wiki <slug> "<body>"` (kebab-case slug, one concept per page). Note: `brain.sh wiki` writes
   a **minimal stub** (`title/updated/tags/business` + `## Summary` / `## Related`). You must then
   **complete the frontmatter to the full contract in `agents.md`** — add `type`
   (`decision|lesson|wiki|log`), `state` (`active|proposed|superseded|draft`), `created`,
   `related: [[..]]`, and `tags` from the controlled taxonomy (don't mint new tags). Update the
   pages this session actually touched and create the ones it introduced — do NOT rewrite
   unrelated existing pages, and never make a `-v2`: edit in place and bump `updated:`.

4. **Update the index** — if you created new wiki pages, add them to the curated list in
   `<biz>/_brain/index.md`.

5. **Capture cross-session memory** — if the session produced a durable fact that should surface
   in *future, unrelated* sessions (a standing preference, a hard-won gotcha, a live-system state,
   an authorization), file it to the **global** auto-memory at
   `~/.claude/projects/-Users-r-Documents-Claude-Projects/memory/` per the global memory protocol:
   one fact per file + a one-line pointer in that dir's `MEMORY.md`. Update an existing memory
   rather than duplicating; delete any this session proved wrong. **Do NOT write to the business's
   `<biz>/.auto-memory/`** — `agents.md` marks that an independent layer, off-limits to the brain.
   Skip anything the log/wiki already covers or that only matters to this task — no noise.

6. **Refresh `hot.md`** — overwrite `<biz>/_brain/hot.md` (~500 words) as the context bridge for
   the next session: what we did this session, what was achieved, open threads, decisions made,
   and the next concrete actions. Someone reading only `hot.md` should be able to resume without
   re-reading the whole log.

7. **Finalize** — run `$B wrap-finalize` to mark this business's session checkpoints resolved and
   ensure `hot.md` exists.

8. **Report** exactly which files you wrote — log, wiki pages, index, memory, `hot.md`.

Be honest: if the session had nothing durable, say so, still refresh `hot.md` with
"no durable changes; last context: …", and finalize. Never invent achievements or fabricate wiki
pages to look productive — an accurate "we didn't finish X, blocker is Y" is worth more to the
next session than a padded summary.
