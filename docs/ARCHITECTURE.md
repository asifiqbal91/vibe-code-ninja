# ARCHITECTURE.md

> Technical structure. How the pieces fit together. Not how to use the project (see AGENTS.md).

## High-level diagram

```
  ┌────────────────────────────────────────────────────────┐
  │                   AI Coding Agent                      │
  │     (Antigravity / Claude Code / Cursor / Codex)       │
  └──────────────────────────┬─────────────────────────────┘
                             │ invokes
                             ▼
  ┌────────────────────────────────────────────────────────┐
  │                 vibe-code-ninja Skills                 │
  ├──────────────────────┬─────────────────────────────────┤
  │ project-ninja        │ • Pre-flight mode picker        │
  │                      │ • Canonical doc synchronizer    │
  │                      │ • gitignore-ninja.sh engine     │
  ├──────────────────────┼─────────────────────────────────┤
  │ skill-ninja-logger   │ • Friction / pattern detection  │
  │                      │ • ~/.agents/skill-gaps.md       │
  ├──────────────────────┼─────────────────────────────────┤
  │ skill-ninja-review   │ • Graduation threshold engine   │
  │                      │ • 3-signal routing              │
  │                      │ • 7-day quarantine promotion    │
  └────────────────────────────────────────────────────────┘
```

## Layers

### Skill Layer (`project-ninja/`, `skill-ninja-logger/`, `skill-ninja-review/`)
- Each skill is encapsulated in its own folder with a `SKILL.md` entry point.
- Valid YAML frontmatter starts at byte 0.
- Reference materials (`references/`), templates (`templates/`), and assets (`assets/`) are co-located within the respective skill directories.

### Script & Automation Layer (`project-ninja/scripts/`)
- Pure Bash scripts (`gitignore-ninja.sh`) requiring `bash >= 4.0`.
- Read-only operations for auditing and rendering; explicit interactive confirmation (`apply --yes`) required before modifying `.gitignore`.

### Documentation Layer (`docs/` & Root Canonical Files)
- Managed by `project-ninja`.
- Follows single-ownership rules defined in `cross-references.md`.
- `AGENTS.md` acts as the root briefing packet; `CLAUDE.md` and `GEMINI.md` act as pointers.

## Request lifecycle

### Skill Invocation Flow
1. Agent detects user request matching skill frontmatter triggers or slash commands (e.g., `/project-ninja init`).
2. Agent reads `SKILL.md` pre-flight instructions.
3. Appropriate mode reference is loaded (`init.md`, `consult.md`, `update.md`, `audit.md`).
4. Action executed surgically with zero token waste.

## Cross-cutting concerns

- **Ignore Hygiene:** Managed by `gitignore-ninja.sh` through modular fragments in `project-ninja/assets/gitignore/`.
- **Code Style:** Enforced by `.editorconfig` at repository root.
- **Skill Promotion:** Governed by `skill-ninja-review` via 7-day quarantine in `_quarantine/` folders before promotion to permanent skill roots.

## Patterns we use

- Single Source of Truth: Every topic has exactly one owner doc (see `references/cross-references.md`).
- Read-Then-Ask: Never guess on partial or conflicting evidence; ask the user first.
- Surgical Edits: Never regenerate documentation from scratch when a targeted update is sufficient.

## Patterns we avoid

- Greedy Globs: Avoiding patterns like `.env*` or `id_*` that lead to false positives.
- Global Rule Bloat: Keeping OS and editor noise in `~/.gitignore_global`, not in repository `.gitignore`.
