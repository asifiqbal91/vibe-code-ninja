# TESTING.md

> Testing strategy and verification workflows for vibe-code-ninja skills and scripts.

## Stack

- Shell Scripts: Bash automated health checks (`gitignore-ninja.sh audit`)
- Skill Specifications: YAML frontmatter & markdown structure validation

## Verification Commands

```bash
# Audit ignore rule integrity and health
./project-ninja/scripts/gitignore-ninja.sh audit

# Preview proposed ignore rules
./project-ninja/scripts/gitignore-ninja.sh render

# Check managed block statuses
./project-ninja/scripts/gitignore-ninja.sh blocks
```

## What to Test

**Do test:**
- Ignore rule generation and rendering across different project structures.
- Secret pattern detection and safety net filters in `gitignore-ninja.sh`.
- YAML frontmatter format starting at byte 0 (`---`) on all `SKILL.md` files.
- `.editorconfig` adherence (line endings, UTF-8 charset, whitespace).

**Don't test:**
- Third-party agent platform internals (Claude Code, Antigravity).

## Conventions

- Run `./project-ninja/scripts/gitignore-ninja.sh audit` before and after modifying ignore rules or assets.
- Verify that no credentials, tokens, or untracked sensitive files are accidentally captured.
