---
id: 2026-12-23-1321-install-into-agents-skills-with-claude-symlink
date: 2026-12-23T13:21+01:00
project: -Users-marcello.barile-src-mine-ai-tools-skillkit
status: active
git_sha: 23c1242
tags: [installer, layout]
---

# Install skills into ~/.agents/skills, symlinked into ~/.claude/skills

## Context
Skill files are read by several agent tools: Claude Code reads `~/.claude/skills/`, while OpenCode, Codex, Gemini CLI and Cursor read the shared `~/.agents/skills/`. Installing only into `~/.claude/skills/` (the previous behaviour) meant every tool needed its own copy of every skill, with the drift that creates. Claude Code does not scan `~/.agents/` (official docs), but it does follow a symlink entry under `~/.claude/skills/` and reads `SKILL.md` from its target.

## Decision
- The real copy of an installed skill lives in `~/.agents/skills/<name>/`; installer and uninstaller use that as their target directory.
- After installing, when `~/.claude` exists the installer symlinks each skill into `~/.claude/skills/<name>/` — after one `[y/N]` confirmation, or `--yes`. Off a TTY without `--yes` the step is skipped with a warning. `~/.claude` is detected before anything is written, since wiring a skill would create it.
- Edge cases at a link path: a correct existing link is untouched; a real folder there is the layout this tool replaces, so it is removed and replaced by the link after one confirmation; a link pointing elsewhere or a broken link is reported and left untouched, never replaced.
- Uninstall removes the link only when it points at the skill's installed folder. Order per skill: teardown → remove folder → remove link.
- Skill content keeps its internal `~/.claude/skills/<name>` paths: they resolve through the symlink, and `debug-decisions` setup/teardown permissions name the path the commands actually invoke.
- Setup/teardown wiring stays Claude-specific (`~/.claude/commands`, `~/.claude/settings.json`); only the skill copy target moved.

## Alternatives considered
- **Copy into both directories** — dropped: two real copies drift apart; one copy plus a symlink keeps a single source of truth.
- **Install into `~/.agents/skills` only, no symlink step** — dropped: Claude Code would never see the skills, and every Claude user would have to wire it by hand.
- **Never replace a real folder at a link path (warn only)** — dropped for folders, kept for foreign links: a folder there is the old install layout, which the installer already replaces for the skill folder itself; a foreign link is someone else's deliberate state and stays.

## Rationale
- One copy, every tool: matches the shared layout already adopted on the owner's machines (the `agent-setup` bootstrap).
- Claude Code documented behaviour: a symlinked entry under `~/.claude/skills` is read from its target. Known issue [anthropics/claude-code#14836](https://github.com/anthropics/claude-code/issues/14836): the `/skills` listing may miss symlinked skills; they still load and execute.
- Confirmation keeps the installer's never-surprise rule; `--yes` keeps it scriptable.

## Scope / Impact
- Files: `bin/install.mjs`, `bin/uninstall.mjs`, `lib/skills.mjs`, `lib/cli.mjs`, `skills/debug-decisions/setup.mjs`, `skills/debug-decisions/teardown.mjs`, `test/cli.test.mjs`, `README.md`
- Areas: install/uninstall layout, Claude Code skill discovery
- Downstream dependencies: skills' internal `~/.claude/skills/<name>` paths keep working through the symlink; `sync-skills` still writes real copies into `~/.claude/skills/` by design — it manages skills skillkit does not ship.

## Revert plan
1. Point `TARGET_DIR` back at `~/.claude/skills` in both binaries and drop the link steps from `bin/install.mjs` / `bin/uninstall.mjs`.
2. Remove `linkState`/`createLink`/`removeLinkTo` from `lib/skills.mjs` and revert the debug-decisions permission paths.
3. Risks: skills already in `~/.agents/skills` would stop being found by the uninstaller; leftover symlinks in `~/.claude/skills` would point at stale paths.

## Follow-ups
- [ ] Mirror the change in the `claude-skills` repo installer.
- [ ] Watch upstream claude-code #14836 (symlinked skills missing from the `/skills` listing).