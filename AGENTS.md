# AGENTS.md

> Briefing packet for AI coding agents (Claude Code, Antigravity, Codex, Cursor, Gemini CLI, etc.).
> Humans should read README.md instead.

## Rules of engagement

These rules are the agent's first read every session:

1. **Do** follow conventions documented in this file and the relevant `docs/` file. **Don't** invent new conventions silently.
2. **Do** check `docs/DECISIONS.md` before contradicting any documented pattern.
3. **Do** read `docs/SECURITY.md` Hard Rules before touching scripts, secret handling, or pattern matching logic.
4. **Do** ask before expanding scope beyond `docs/PRODUCT.md`.
5. **Don't** edit files in the do-not-touch zones below.
6. **Don't** introduce a new third-party dependency without a `docs/DECISIONS.md` entry.
7. **Do** enforce and conform to `.editorconfig` formatting rules (indentation, line endings, charset, whitespace) across all code and documentation.
8. **Do** ensure all `SKILL.md` files strictly begin with valid YAML frontmatter starting at byte 0 (`---`).
9. **Do** test shell scripts (`project-ninja/scripts/gitignore-ninja.sh audit`) before and after making changes to ignore logic or assets.

## Stack

- Language(s): Markdown (Skill definitions & documentation), Bash/Shell (Automation scripts)
- Framework(s): Agent Skills Framework (YAML Frontmatter + Markdown specifications)
- Backend: None (File-based local CLI & agent skills)
- Database: None (File-based Markdown logs at `~/.agents/`)
- Hosting / runtime: Local environment & coding agent runtimes (Claude Code, Antigravity, Cursor, etc.)
- Package/dependency manager: None
- Shell standard: POSIX / Bash (`bash >= 4.0`)

## Commands

```bash
# Audit repository .gitignore & .dockerignore health
./project-ninja/scripts/gitignore-ninja.sh audit

# Preview proposed ignore rules
./project-ninja/scripts/gitignore-ninja.sh render

# Check managed block statuses
./project-ninja/scripts/gitignore-ninja.sh blocks

# Apply proposed ignore rules (requires user approval in Gate A)
./project-ninja/scripts/gitignore-ninja.sh apply --yes
```

## Conventions

- **Code Style & Formatting (.editorconfig):** Strict adherence to `.editorconfig` is required across all project files. All generated and modified files must preserve uniform line endings (`lf`), UTF-8 charset, specified indentation style/size, and trailing whitespace settings.
- **Skill Definitions:** Every skill folder must contain a `SKILL.md` file with valid YAML frontmatter (`name`, `description`) starting at byte 0 with `---`.
- **Design Specifications:** All design files (including `docs/DESIGN.md`) must strictly adhere to the Google Labs `DESIGN.md` format specification (combining machine-readable YAML frontmatter with standard markdown sections).
- **Ignore Fragment Assets:** Fragment updates belong in `project-ninja/assets/gitignore/`, never ad-hoc into individual project managed blocks.

## Do-not-touch zones

- `.git/` and `.git/project-ninja/` backup files
- Existing historical entries in `CHANGELOG.md` (append to `[Unreleased]` instead)
- Existing entries in `docs/DECISIONS.md` (append-only)

## Where to look

- Architecture overview: `docs/ARCHITECTURE.md`
- Settled decisions: `docs/DECISIONS.md` (read before contradicting any pattern)
- Security rules: `docs/SECURITY.md` (Hard Rules at top)
- Product scope: `docs/PRODUCT.md`

## Pull request expectations

- Follow conventional commits (`feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`).
- Run `./project-ninja/scripts/gitignore-ninja.sh audit` to ensure no lint or ignore rule regressions.
- Update relevant skill references and documentation in `docs/` or `README.md`.
