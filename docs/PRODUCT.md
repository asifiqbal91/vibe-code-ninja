# PRODUCT.md

> What we're building, for whom, and what is explicitly NOT in scope.
> This is the canonical scope document. Agents must check here before adding features.

## Product

A curated collection of agent skills and shell tools for AI coding assistants (Antigravity, Claude Code, Cursor, Codex) to eliminate friction, maintain documentation alignment, and autonomously evolve custom skills.

## Target user

Software engineers, architects, and technical creators who use AI coding assistants in day-to-day development and want consistent documentation hygiene, zero token waste, and automated skill gap discovery.

## Anti-persona

- Developers looking for an all-in-one GUI IDE or SaaS platform.
- Users looking for language-specific code generation models rather than modular workflow skills.

## Core value

Maintains absolute synchronization between codebase reality, repository ignore rules, and canonical documentation without burning tokens or guessing requirements.

## In scope (current phase)

- **`project-ninja`**: Documentation maintenance, mode-based routing (INIT, CONSULT, UPDATE, AUDIT), ignore hygiene engine (`gitignore-ninja.sh`), Google Labs `DESIGN.md` support.
- **`skill-ninja-logger`**: Lightweight friction logger capturing recurring manual workflows at `~/.agents/skill-gaps.md`.
- **`skill-ninja-review`**: Weekly review system evaluating gap patterns, enforcing 3-signal routing (global vs project), 7-day quarantine, and autonomous skill graduation.

## Explicitly out of scope

- **Monolithic IDE replacements:** We do not build text editors or IDE shells; we build skills that plug into existing agent runtimes.
- **Heavy runtime dependencies:** No heavy daemon processes or background databases; everything operates via file-based Markdown and shell scripts.
- **Auto-committing secrets or destructive git history rewrites:** Project Ninja will never automatically rewrite git history or commit files without explicit user approval.

## Non-goals

- Not a replacement for version control (git).
- Not a replacement for language linters / formatters (we integrate with and enforce `.editorconfig` instead).

## Success criteria

- Zero token bloat: Agents load only relevant documentation sections during coding sessions.
- Clean ignore hygiene: Repository ignore files stay tailored without global rule cruft or leaked credentials.
- Continuous skill evolution: Repeated friction points are seamlessly identified and graduated into reliable agent skills.
