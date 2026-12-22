---
id: 2026-12-22-1447-spec-versioning-demotes-superpowers-to-legacy-compat
date: 2026-12-22T14:47+01:00
project: -Users-marcello.barile-src-mine-ai-tools-skillkit
status: active
git_sha: ab902d8
tags: [spec-versioning]
---

# Demote the superpowers docs layout to legacy compatibility

## Context
The superpowers plugin has been removed from every harness (Claude Code plugin uninstalled, OpenCode plugin link deleted; never installed on Codex or agy): benchmarks showed no quality benefit at 2–3× the cost, and the upstream workflows are covered natively. Five repos still carry `docs/superpowers/{specs,plans}/` folders. The 2026-06-14 decision (`2026-06-14-1006-spec-versioning-uses-explicit-superpowers`) still treats `docs/superpowers/` as a first-class layout, flag-only, with filesystem auto-detection explicitly rejected. Meanwhile the installed `/spec-new` and `/plan-new` had drifted from the skill source: they re-introduced auto-detection while the source stayed flag-only.

## Decision
- `docs/specs/` + `docs/plans/` become the standard layout; `docs/superpowers/{specs,plans}/` is documented only as a legacy compatibility path.
- Commands support both mechanisms: auto-detection of `docs/superpowers/` in repos that already use it, plus the explicit `--superpowers` flag. This supersedes the 2026-06-14 rejection of auto-detection — backward compatibility for existing repos outranks routing purity.
- Skill source and installed command copies are kept byte-identical, so re-running `setup.mjs` is a behavioral no-op.

## Alternatives considered
- **Remove `docs/superpowers/` support entirely** — rejected: the five repos with those folders would silently start writing to `docs/specs/`, splitting each repo's docs across two roots.
- **Migrate the five repos' folders now** — deferred: per-repo edits the owner wants to review individually; legacy support stays until then.
- **Flag-only (the 2026-06-14 decision)** — rejected: legacy repos would need the flag remembered at every call; auto-detection keeps them working with zero friction.

## Rationale
- The convention's reason for existing (the superpowers plugin) is gone; nothing new should land under `docs/superpowers/`.
- Auto-detection is safe for writes because it fires only where the legacy folder already exists; mixed-layout repos are covered by the read rule (scan both roots), kept unchanged.
- Identical source/installed copies remove the drift that made the June decision only partially deployed.

## Scope / Impact
- Files: `skills/spec-versioning/SKILL.md`, `skills/spec-versioning/README.md`, `skills/spec-versioning/commands/spec-new.md`, `skills/spec-versioning/commands/plan-new.md` (and the installed copies in `~/.claude/commands/`)
- Areas: spec-versioning skill, /spec-new and /plan-new commands
- Downstream dependencies: the read rule is unchanged — scan both `docs/specs/` and `docs/superpowers/specs/` (and the plans equivalents) regardless of write layout.

## Revert plan
1. Restore the first-class framing in `SKILL.md`/`README.md` (layout table back to "default"/"superpowers", section back to opt-in).
2. Revert the command copies to flag-only routing if auto-detection misroutes again.
3. Risks: re-promoting a layout whose tooling is gone; flag-only routing breaks legacy repos that don't pass the flag.

## Follow-ups
- [ ] (carried from 2026-06-14) Verify other skills that consume specs/plans implement the dual-path read rule.
- [ ] Migrate the five repos' `docs/superpowers/` folders to `docs/specs/` + `docs/plans/` (owner review per repo), then consider retiring auto-detection.