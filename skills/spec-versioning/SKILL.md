---
name: spec-versioning
description: Convention for where design specs and implementation plans live in a repo (docs/specs and docs/plans), with /spec-new and /plan-new scaffolding commands. Use when creating a spec or plan, or organizing project design docs.
---

# spec-versioning

Keep design specs and implementation plans as versioned, repo-scoped Markdown.

## Layouts

The standard layout puts specs and plans under `docs/`:

| Layout | Specs | Plans |
|---|---|---|
| **standard** | `docs/specs/YYYY-MM-DD-<topic>-design.md` | `docs/plans/YYYY-MM-DD-<feature>.md` |
| legacy (compat) | `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` | `docs/superpowers/plans/YYYY-MM-DD-<feature>.md` |

Use **standard** for new work. The `docs/superpowers/` paths are kept only for backward
compatibility with repos that already use them (from the former superpowers plugin) — the commands
still read and write there when a repo does, so nothing breaks. Both layouts are repo-scoped on
purpose: they version with the code and travel in PRs.

## Commands

- `/spec-new <topic>` — scaffold a dated spec into `docs/specs/`.
- `/plan-new <feature>` — scaffold a dated plan into `docs/plans/`.
- Legacy: `docs/superpowers/{specs,plans}/` is still supported — detected automatically in repos
  that already use it, and selectable explicitly with `--superpowers`.

## Reading specs and plans

When searching for an existing spec or plan, always check **both** locations:

1. `docs/specs/` and `docs/plans/` (standard)
2. `docs/superpowers/specs/` and `docs/superpowers/plans/` (legacy)

A repo may mix layouts — older repos often keep plans under `docs/superpowers/plans/` (written when
the superpowers plugin was in use) alongside hand-authored specs in `docs/specs/`. Never assume a
single root.

## Writing quality

See `references/spec-writing-rules.md` for optional content rules (delivery-slice naming,
PoC-vs-delivered status terms, acronym expansion, "what is this file" header).
