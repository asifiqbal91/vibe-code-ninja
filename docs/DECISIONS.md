# DECISIONS.md

> Settled architectural decisions. **Append-only.** Never edit or delete past entries (one exception: `Status` field of a superseded entry).
> If a decision is reversed, append a new entry with `Supersedes: #NNNN`.

## How to use this file

- Read before contradicting any documented pattern.
- New decisions are added with the next sequential number.
- Each entry has: number, title, date, status, context, decision, consequences, optional `Supersedes`.

## Status values

- `Proposed` — under discussion
- `Accepted` — current
- `Superseded by #NNNN` — replaced by a later decision (only the Status field can be edited on a superseded entry)
- `Deprecated` — no longer applies but no replacement

---

## 0001 — Project initialized

**Date:** 2026-09-23
**Status:** Accepted
**Context:** Project scaffolded with the `project-ninja` skill.
**Decision:** Establish `AGENTS.md` and `docs/` as the canonical source of truth for AI agent context. Cross-references owned per `project-ninja/references/cross-references.md`.
**Consequences:** All AI tools (Antigravity, Claude Code, Cursor, Codex) read `AGENTS.md`. Decisions affecting the codebase land here.

## 0002 — Project Ninja best practices

**Date:** 2026-12-02
**Status:** Accepted
**Context:** Project Ninja needed to enforce engineering and security best practices in addition to keeping docs aligned with code. Stack-specific rules (e.g., Next.js, Supabase, PostHog, Vercel, RLS) came up during design and were excluded to preserve Project Ninja's strictly stack-agnostic scope.
**Decision:** Add a stack-agnostic baseline catalog (`project-ninja/references/best-practices.md`, `BP-01`…`BP-13`) as proposals that bind a project only when adopted in `docs/SECURITY.md` Hard Rules `(BP-NN)` or declined in `docs/DECISIONS.md`, loaded only in CONSULT check F, AUDIT baseline pass, INIT security rules, and UPDATE baseline sync.
**Consequences:** Stack-level enforcement lives in each project's own `docs/SECURITY.md`, `docs/DECISIONS.md`, and checks; existing projects receive new baseline rules via UPDATE baseline sync.
