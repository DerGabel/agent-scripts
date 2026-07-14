# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**`AGENTS.MD` is the canonical rules file for this repo.** Read it first; it holds the hard behavioral rules (work style, git/PR/CI workflow, runtime safety). This file only adds repo orientation and commands — when the two disagree, `AGENTS.MD` wins. "Make a note" requests go into `AGENTS.MD`, not here.

## What This Repo Is

Canonical home for shared agent instructions, skills, and dependency-light helper scripts used across Peter's (steipete's) local workspaces. Machines symlink into it globally (`~/.claude/skills` and `~/.codex/skills` → `skills/`; `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` → `AGENTS.MD`), so edits here take effect everywhere. Downstream repos carry a one-line pointer `AGENTS.MD` ("READ ~/Projects/agent-scripts/AGENTS.MD BEFORE ANYTHING") with repo-local rules below it — never copy the shared blocks into them.

## Commands

```bash
scripts/validate-skills          # validate all skills/*/SKILL.md front matter (Ruby); run after any skill edit
                                 # in containers without a UTF-8 locale, prefix with LANG=C.UTF-8 or Ruby
                                 # reads files as US-ASCII and fails on emoji in skill bodies
git config core.hooksPath hooks  # enable the pre-commit hook that runs validate-skills
scripts/committer "msg" file...  # commit helper: stages exactly the listed files (no "."), runs skill validation
```

CI (`.github/workflows/ci.yml`) is a smoke check only: `bash -n` on `skills/codex-review/scripts/codex-review`, then `npm ci` + a transcript-fetch smoke in `skills/video-transcript-downloader/` (the only skill with npm dependencies). There is no build, lint, or test suite beyond this.

## Layout

- `AGENTS.MD` — shared hard rules (canonical; symlinked as global CLAUDE.md/AGENTS.md)
- `skills/<name>/SKILL.md` — one skill per folder; optional `scripts/`, `references/`, and `agents/openai.yaml` (display metadata: `display_name`, `short_description`, `default_prompt`) alongside
- `scripts/` — portable helpers (`committer`, `validate-skills`, `docs-list.ts`, `browser-tools.ts`, etc.); keep dependency-free, no repo-specific imports
- `hooks/pre-commit` — runs `validate-skills`
- `docs/` — reference docs; front matter needs `summary` and `read_when` (enforced by `scripts/docs-list.ts` in repos that wire it in)
- `tools.md` — catalog of CLI tools available on Peter's machines; read when the tool catalog matters
- `CHANGELOG.md` — dated `## YYYY-MM-DD — Title` sections, one bullet per entry on one line

Some `skills/` entries are tracked relative symlinks into sibling repos (e.g. `skills/discrawl -> ../../discrawl/.agents/skills/discrawl`); those skills are canonical in their own repo — edit them there, not here.

## Skill Conventions

- Front matter: `name` + `description`, both non-empty strings; `description` must be quoted; names unique across the repo (all enforced by `validate-skills`).
- Descriptions are short generic trigger phrases for routing, not summaries — no personal names, long paths, or workflow narration.
- Bodies are terse and operational; put repeatable command sequences in `skills/<name>/scripts/` helper scripts.
- After editing SKILL.md front matter, YAML-parse it (or run `scripts/validate-skills`) before committing.

## Style

- Writing here and in skills is token-efficient: telegraph style, noun phrases, relaxed grammar.
- Commits follow Conventional Commits (`feat|fix|refactor|build|ci|chore|docs|style|perf|test`); prefer `scripts/committer` over raw `git commit`.
- Changelog bullets stay on one line; don't hard-wrap long prose.
