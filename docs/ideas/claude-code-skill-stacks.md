# Claude Code skill stacks: notes for later

Source: Instagram reels by Jens Heitmann.
- Video editing: https://www.instagram.com/reel/Dg6L_6wx5ud/
- "Four horsemen" engineering stack: https://www.instagram.com/reel/Dgvvi5Txj8U/

Last updated: 2026-12-17. Star counts and review claims below are secondary sources and drift fast; re-check before deciding.

## Status at a glance

| Item | What it is | Status |
|---|---|---|
| hyperframes (heygen-com) | HTML to video, Claude writes it, CLI renders locally | In repo (`.claude/skills/`, merged, PR #2) |
| reanimate (NiazMorshed2007) | Rebuilds an animation or edit from a reference and checks it frame by frame | In repo (merged, PR #2) |
| mattpocock/skills | Small engineering and productivity skills (`/grill-me`, `/tdd`, ...) | In repo, PR #3 (code-review left out: shadows built-in) |
| gstack (garrytan) | Structured "engineering team" workflow: plan review, QA, ship | Not in repo, cannot be (see below). Installed per machine |
| pstack (cursor/plugins) | 60 skills, built around Cursor | Not installed. Plugin route only |
| Karpathy LLM Wiki | A pattern (a gist), not software | Nothing to install. Idea only |

## gstack

Verdict so far: plausible but unproven. Critics call it "a bunch of prompts in a text file". Evidence it works is anecdotal (one comparison caught two extra edge cases on a feature spec). Stars partly reflect the author's fame. Worth a one-week trial on a real project before keeping it.

Why it is not committed to the repo: it needs compiled binaries and hard-codes `~/.claude/skills/gstack`, so it must be installed per machine.

Install on the Mac (needs Git and Bun):

    git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup

Or inside Claude Code: say "Install gstack from https://github.com/garrytan/gstack". Default install is 10 core skills (`/office-hours`, `/autoplan`, `/plan-ceo-review`, `/plan-eng-review`, `/review`, `/qa`, `/gstack-ship`, `/careful`, `/freeze`, `/unfreeze`) plus `/gstack-upgrade`.

Things setup does that are worth knowing:
- Registers hooks in `~/.claude/settings.json` (destructive-command guard on by default; backups are written).
- Downloads Chromium for the browser skills (`/qa`, `/browse`, ...) unless you pass `--no-browser`.
- Update check is on by default (`gstack-config set update_check false` to stop it).
- Second-model reviews send code to Codex under your own login, only if Codex is installed. Off: `gstack-config set codex_reviews off`.
- Telemetry is off by default.
- Uninstall: see `docs/uninstall.md` in the gstack repo.

Open questions:
- Does it beat plain Claude Code plus the mattpocock skills on our real work, or does it just add ceremony?
- Keep the Core-10 only, or add the `design` and `release` packs?

## pstack

Built for Cursor. In Claude Code, steps that need Cursor-only features are skipped, and its default review panel uses other vendors' models. Claude Code route (run inside Claude Code):

    /plugin marketplace add cursor/plugins
    /plugin install pstack@cursor-plugins

Then `/pstack:setup-pstack` and `/pstack:poteto-mode`. Only worth it if we use Cursor too.

## Karpathy LLM Wiki

A pattern, published as a gist (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): the LLM builds and maintains a linked markdown wiki between you and your raw sources, with three operations (ingest, query, lint), a schema file (CLAUDE.md or AGENTS.md) and an index plus log. Obsidian is the suggested viewer. Close to what the `icm-architect` skill already does. If we want it, the work is writing the schema file and the first ingest, not installing anything.

## Video editing stack (already installed)

Unproven by us. The reel's claims are the authors' own. The real test is one edit on our own footage: ask Claude to use `/hyperframes` on a raw take and see what comes out. HeyGen itself says rendering on macOS and Windows is less exact than on Linux.

## Decisions to make

1. Trial gstack on one real project for a week, then keep or remove.
2. Merge PR #3 (mattpocock skills) and run `/setup-matt-pocock-skills` once.
3. Decide whether the LLM Wiki pattern is worth setting up for any repo.
