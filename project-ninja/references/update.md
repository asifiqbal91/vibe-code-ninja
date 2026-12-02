# UPDATE Mode Procedure

Loaded after a non-trivial code change has been merged. Updates the docs that need updating; ignores the rest.

## The minimal-update principle

Most code changes do NOT require doc updates. Updating docs for trivial changes is a major source of token waste. Apply this filter first:

| Change type                                       | Update docs? |
|---------------------------------------------------|--------------|
| Bug fix, no behavior change                       | No           |
| Internal refactor, no API/UX change               | No           |
| Renamed variable, formatting, dependency bump     | No           |
| New API endpoint                                  | Yes — API.md |
| Schema change                                     | Yes — SCHEMA.md, maybe DATABASE.md |
| New feature visible to users                      | Yes — PRODUCT.md, possibly UX.md |
| New reusable component                            | Yes — COMPONENTS.md |
| Architectural decision (DB, framework, pattern)   | Yes — DECISIONS.md (append only) |
| New auth flow, permission, or threat model change | Yes — SECURITY.md |
| Brand or visual identity change                   | Yes — BRAND.md (identity) and/or DESIGN.md (tokens) |
| Test framework or strategy change                 | Yes — TESTING.md |
| Doc structure, contributing, support, or license  | Yes — README.md (surgical update to relevant section) |
| Code formatting or editor style change            | Yes — .editorconfig, AGENTS.md |
| Secrets, agent local state, or build artifacts    | Yes — .gitignore (surgical update to relevant section) |
| Env/config variable added, removed, or renamed    | Yes — env template (with classification comment), ARCHITECTURE.md (config notes, if present) |
| Check, hook, or CI job added/changed              | Yes — AGENTS.md#commands, TESTING.md#ci |
| Hosting or deployment setting changed             | Yes — ARCHITECTURE.md (intended vs observed; observed is `unverified` until seen) |
| Env/config variable added, removed, or renamed    | Yes — env template (with classification comment), plus ARCHITECTURE.md config notes if they exist |
| Check, hook, or CI job added or changed           | Yes — AGENTS.md#commands and TESTING.md#ci |
| Hosting or deployment setting changed             | Yes — ARCHITECTURE.md (intended vs observed; observed is `unverified` until seen) |
| Env/config variable added, removed, or renamed    | Yes — env template (classification comment), ARCHITECTURE.md (config notes, if present) |
| Check, hook, or CI job added/changed              | Yes — AGENTS.md#commands, TESTING.md#ci |
| Hosting or deployment setting changed             | Yes — ARCHITECTURE.md (intended vs observed; observed is `unverified` until seen) |

If none of the trigger rows apply, skip UPDATE entirely.

## Procedure

### Step 1 — Identify which docs need updating

For each trigger that applied, identify the specific doc and the specific section that needs the update.

### Step 2 — Load cross-references

Read `references/cross-references.md`. Find the topic row for the change. Note both the Owner column and the Cross-referenced by column. The Owner gets the primary update; the cross-referenced docs get a stale-reference check.

### Step 3 — Surgical edits

For each doc:

1. Read the current content of the relevant section only — not the whole file.
2. Identify the smallest change that captures the new reality.
3. Edit only that section. Don't rewrite surrounding content.
4. **30% rule:** if the change requires more than ~30% of the doc to be rewritten, STOP and surface: *"Updating <doc> for this change would touch ~N% of the file. That signals a structural shift — should I rewrite, or is the change actually broader than we discussed?"*
5. **Google spec for DESIGN.md:** If updating `docs/DESIGN.md` or its derived/override mirrors, ensure it strictly complies with the Google Labs `design.md` spec and run `npx @google/design.md lint <filepath>` to verify.
6. **README.md rules:** If updating `README.md`, follow the README rules (preserve tone and content, update existing sections instead of creating duplicates, maintain canonical section order `Documentation` → `Issues & Troubleshooting` → `Contributing` → `Support Us` → `License`, verify relative paths/casing, ensure license links to local `LICENSE` file rather than an external URL, resolve placeholders or omit optional items and report omission, never invent licenses/URLs).
7. **.gitignore rules:** If updating `.gitignore`, ensure additions/edits adhere to clean, noise-free formatting (`# Secrets & Environment`, `# Local AI Agents & IDE`, `# Dependencies & Package Managers`, `# Build & Output`, `# OS & Temporary Logs`, plus stack-specific headers). Tailor rules to newly introduced tools or build targets, consulting https://github.com/github/gitignore best practices with engineering judgment without blind copy-pasting or global rule bloat. Protect shared coding agent configs and lockfiles while ignoring local state. If unsure about whether a build output or artifact should be tracked, ask the user before writing.
8. **.editorconfig rules:** Ensure all newly generated or modified files conform strictly to the project's `.editorconfig` specifications (indentation style/size, `lf` line endings, `utf-8` charset, final newline, whitespace handling).

Surgical, defined: modify only the specific sentences, table rows, list items, or code-block contents whose facts changed. Do not adjust surrounding text for style, flow, or "while I'm here" cleanup. If a surrounding sentence is now factually wrong because of the change, that sentence is also a surgical edit — but unrelated style improvements are not.

### Step 4 — DECISIONS.md special handling

DECISIONS.md is append-only. Never edit or delete past entries.

Exception: when superseding a past entry, you may update **only** the `Status` field of the old entry to `Superseded by #NNNN`.

New entry format:
```
## NNNN — Title

**Date:** YYYY-MM-DD
**Status:** Accepted
**Context:** <why this came up>
**Decision:** <what we decided>
**Consequences:** <what changes>
**Supersedes:** #NNNN (if applicable)
```

### Step 5 — Cross-reference check

For the docs you updated, look up each in the `Cross-referenced by` column of cross-references.md. For each cross-referenced doc:
- Quick check: does it still describe the topic correctly given the change?
- If yes → no update needed (note this in your output)
- If no → make the surgical edit there too

List the cross-references you checked, even when none needed updating, so the user can verify nothing was missed.

## Baseline sync (existing projects)

Runs when the user asks to sync or adopt best practices, or to act on `[MISSING]` findings from an audit. INIT won't re-run while `AGENTS.md` exists, so this is the only path for existing projects.

1. Load `references/best-practices.md`, `docs/SECURITY.md` Hard Rules, and `docs/DECISIONS.md`. Find the rules that are neither adopted nor declined.
2. Present them **one at a time**: adopt, decline, or skip.
3. **Adopt:** surgically append the rule to `docs/SECURITY.md` Hard Rules with its `(BP-NN)` tag. If that file doesn't exist, ask before creating it; never create a stub. Report any existing violations as follow-ups and don't fix them here.
4. **Decline:** append a `DECISIONS.md` entry naming the `BP-NN` ID, the reason, and the consequences.
5. **Skip:** change nothing.

Baseline sync changes docs only. Fixes are coding work and go through CONSULT.

### Step 6 — PRODUCT.md scope guard

If the change implies a scope addition to PRODUCT.md, get explicit user confirmation before adding. Don't quietly expand scope in UPDATE mode any more than in CONSULT mode.

### Step 7 — Confirm to user

Show a one-line summary per doc:

```
Updated 2 docs:
- API.md — added POST /reports endpoint to "Report endpoints" section
- DECISIONS.md — appended #0007 (chose pgvector over Pinecone)

Cross-references checked (no updates needed):
- ARCHITECTURE.md
- SECURITY.md (rate limit rationale)
- README.md (documentation links verified)
```

## Baseline sync (existing projects)

Runs when the user asks to sync or adopt best practices, or to act on `[MISSING]` findings from an audit. INIT won't re-run while `AGENTS.md` exists, so this is the only path for existing projects.

1. Read `references/best-practices.md` and compare against `docs/SECURITY.md` Hard Rules and `docs/DECISIONS.md` to find rules that are neither adopted nor declined.
2. Present them **one at a time**: adopt, decline, or skip.
3. **Adopt:** surgically append the rule to `docs/SECURITY.md` Hard Rules with its `(BP-NN)` tag. If that file doesn't exist, ask before creating it; never create a stub. Report any existing violations as follow-ups and don't fix them here.
4. **Decline:** append a `DECISIONS.md` entry naming the `BP-NN` ID, the reason, and the consequences.
5. **Skip:** change nothing.

Baseline sync changes docs only. Fixes are coding work and go through CONSULT.

## Baseline sync (existing projects)

Run this when the user asks to sync or adopt best practices, or to act on `[MISSING]` findings from an audit. INIT won't re-run while `AGENTS.md` exists, so this is the only path for existing projects.

Load `references/best-practices.md` and run:

1. **Find gaps.** Identify the `BP-NN` rules that are neither adopted in `docs/SECURITY.md` Hard Rules nor declined in `docs/DECISIONS.md`.
2. **Present one at a time.** For each rule, ask the user to **adopt**, **decline**, or **skip**.
3. **Adopt:** surgically append the rule to `docs/SECURITY.md` Hard Rules with its `(BP-NN)` tag. If `docs/SECURITY.md` does not exist, ask before creating it; never create a stub. Report any existing violations as follow-ups and do not fix them here.
4. **Decline:** append a `docs/DECISIONS.md` entry naming the `BP-NN` ID, the reason, and the consequences.
5. **Skip:** change nothing.

Baseline sync changes docs only. Fixes are coding work and go through CONSULT.

## Token usage notes

A typical UPDATE session loads:
- This file (update.md): ~70 lines
- cross-references.md: ~75 lines (jump to matching topic row)
- 1–2 docs, only the relevant section
- Possibly DECISIONS.md if appending an entry

Total: usually 200–350 lines per session. Most UPDATE sessions touch 1 doc + 1 cross-reference check.

## What UPDATE does NOT do

- Does not regenerate docs from scratch
- Does not "improve" prose unrelated to the change
- Does not edit DECISIONS.md history (only appends, plus the one-field Status edit when superseding)
- Does not silently expand PRODUCT.md scope
- Does not rewrite CLAUDE.md or GEMINI.md beyond their pointer-line role
- Does not add duplicate sections to README.md
- Does not adopt baseline rules without per-rule user approval
- Does not adopt baseline rules without per-rule user approval
- Does not adopt baseline rules without per-rule user approval
