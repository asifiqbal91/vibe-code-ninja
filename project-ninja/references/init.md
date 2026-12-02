# INIT Mode Procedure

Loaded only when the user is scaffolding a new project's doc set.

## Pre-flight check (mandatory)

Before any other step, verify INIT is the right mode:

- Does `AGENTS.md` already exist at repo root? → STOP. INIT is a one-time scaffold. The user likely wants UPDATE (after a change) or AUDIT (drift check), or wants to add a single missing doc (which is a manual step, not a re-INIT).
- Surface: *"AGENTS.md already exists. INIT is a one-time scaffold. What do you actually want to do?"*

Only proceed if the user explicitly confirms they want to scaffold (e.g., `AGENTS.md` was deleted, or this is genuinely a new project).

## The read-then-ask rule (governs every field)

For each field in a template, classify what evidence the codebase provides, then act accordingly:

| Evidence            | Action                                                                                  |
|---------------------|-----------------------------------------------------------------------------------------|
| Unambiguous         | Fill the field. Example: `package.json` has `"packageManager": "pnpm@9.0"` → fill `pnpm`. |
| Partial/conflicting | Ask one targeted question. Example: both `pnpm-lock.yaml` and `package-lock.json` exist → "I see both lockfiles — which is canonical?" |
| Absent              | Leave `TODO(<owner>): <specific question>` and add to the post-scaffold TODO list.      |

**Never pick the most-likely answer for the partial/conflicting case.** The cost of asking is one user message. The cost of a confident wrong guess is misaligned docs that propagate for weeks. This is the central rule of INIT mode.

## Procedure

### Step 1 — Inventory the codebase

Run `ls` at repo root. Read manifest files (`package.json`, `pyproject.toml`, `Gemfile`, `go.mod`, `Cargo.toml`, `composer.json`, `Dockerfile`, `compose.yaml`, etc.). Inspect any existing `AGENTS.md`/`README.md`. Skim top-level directory structure. Check git remote (`git remote -v`) to detect hosting platform (e.g., GitHub, GitLab) and repo visibility. Note what you found.

Also check for **lint/formatter configs** (`eslint.config.*`, `.eslintrc*`, `.prettierrc*`, `prettier.config.*`, `biome.json`, `.stylelintrc*`, `ruff.toml`, `pyproject.toml [tool.ruff]`, `.flake8`, `.rubocop.yml`, `.golangci.yml`, `clippy.toml`, etc.) and **manifest scripts** (`scripts` in `package.json`, `Makefile` targets, `Taskfile.yml`). These do not become Project Ninja files — they inform the `AGENTS.md` Commands, Rules of Engagement, and Conventions sections so coding agents and human developers adhere to the exact same formatting and linting standard.

Do NOT start filling templates until this pass is complete.

### Step 2 — Read the cross-references table

Read `references/cross-references.md` once. This tells you which doc owns which topic, so you don't accidentally put color hex values in BRAND.md or test commands in TESTING.md.

### Step 3 — Create Tier 1 files (the spine)

In order, applying the read-then-ask rule per field:

1. `.editorconfig` — standard formatting rules baseline (defining UTF-8 charset, LF line endings, indentation style/size, trailing whitespace trimming, and final newlines).
2. `.gitignore` & `.dockerignore` (if Docker is used) — clean, tailored, noise-free ignore rules matching project stack and agent conventions without global rule bloat, consulting github/gitignore standards with engineering judgment (see .gitignore & .dockerignore Generation & Clean Formatting Rules below).
3. `LICENSE` — determine license from existing files (package.json `license`, existing `LICENSE`, README mentions). If found, create `LICENSE` at repo root with the full license text and filled-in copyright year and holder. For the copyright holder, consider the repository name (or project name from package manifest/root directory) in the first place (e.g. `Copyright (c) <YEAR> <repo-name>`). Do not default to personal names from `git log` or maintainer donation links ahead of the repository name. If an existing `LICENSE` already contains a defined copyright holder, preserve it. If copyright holder or year needs user confirmation or customization, ask the user: *"What name should appear as the copyright holder, and what year? (Default: <repo-name>, <YEAR>)"* Never create a LICENSE with unfilled placeholders like `<YEAR>` or `<COPYRIGHT HOLDER>`. If no license can be determined, ask: *"What license should this project use? (MIT, Apache-2.0, GPL-3.0, etc.)"*
4. `CHANGELOG.md` — standard changelog file scaffolded from `templates/CHANGELOG.md` adhering to Keep a Changelog and Semantic Versioning.
5. `AGENTS.md` — populate from manifest scripts, observed framework versions, detected linters/formatters (enforcing code style parity for both human developers and AI coding agents under Commands, Conventions, and Rules of Engagement), and one user interview question: "What's your one-line stack summary?"
6. `CLAUDE.md` — single line pointing at AGENTS.md
7. `GEMINI.md` — single line pointing at AGENTS.md
8. `README.md` — human quickstart, following the README Generation Rules below.
9. `SECURITY.md` (root) — if the repository is public or hosted on GitHub: scaffold root `SECURITY.md` from `templates/SECURITY.md`. It provides the GitHub Security Policy tab, supported versions table, and responsible disclosure instructions, directly linking with `docs/SECURITY.md` for technical threat modeling and architectural rules.
10. `docs/PRODUCT.md` — interview the user: "What does this product do, for whom, and what is explicitly NOT in scope?" Capture answers verbatim.
11. `docs/ARCHITECTURE.md` — diagram the layers: frontend, backend, DB, hosting. ASCII diagram is fine.
12. `docs/DECISIONS.md` — start with one entry: "0001 — Project initialized" — date, context, no actual decision yet, just the anchor.

### Step 4 — Ask before each Tier 2/3 file

Don't batch-create. For each, ask one at a time:

*"Should I scaffold `<file>` now? (yes if you have <criterion>)"*

- docs/API.md — ask if backend exists
- docs/DATABASE.md, docs/SCHEMA.md — ask if DB exists
- docs/COMPONENTS.md — ask if there's a component library
- docs/SECURITY.md — strongly recommended for any production app (technical threat model and hard rules; links with root `SECURITY.md`). The template's Hard Rules carry `BP-NN` tags; keep only the rules that apply, ask about any whose relevance is unclear, and never add stack-specific rules from the skill.
  - **Enforcement question (ask once after `docs/SECURITY.md`):** *"Install a pre-commit secret scan and a matching CI check? (BP-01, BP-10)"*
    - If **yes:** use a pinned scanner with redacted output added through the project's own tooling; chain existing hooks and never overwrite them; document activation in `AGENTS.md#commands`; prove it works with a scanner-documented synthetic token then remove it (never commit the fixture); only add CI if the project already has CI or the user approves creating it.
    - If **no:** record nothing; AUDIT will report `BP-10` as `[MISSING]` later.. The template's Hard Rules carry `(BP-NN)` tags from `references/best-practices.md`. Keep only the rules that apply, ask about any whose relevance is unclear, and never add stack-specific rules from the skill.
  - **Enforcement question** (ask once after `docs/SECURITY.md`): *"Install a pre-commit secret scan and a matching CI check? (BP-01, BP-10)"* If yes:
    - use a pinned scanner with redacted output, added through the project's own tooling;
    - chain existing hooks, never overwrite them;
    - document activation in `AGENTS.md#commands`;
    - prove it works with a scanner-documented synthetic token, then remove it; never commit the fixture;
    - only add CI if the project already has CI or the user approves creating it.
    If no, record nothing; AUDIT will report `BP-10` as `[MISSING]` later.. The template's Hard Rules carry `BP-NN` tags: keep only the rules that apply, ask about any whose relevance is unclear, and never add stack-specific rules from the skill.
  - After `docs/SECURITY.md`, ask once: *"Install a pre-commit secret scan and a matching CI check? (BP-01, BP-10)"*
    - If **yes**: use a pinned scanner with redacted output added through the project's own tooling; chain existing hooks and never overwrite them; document activation in `AGENTS.md#commands`; prove it works with a scanner-documented synthetic token and then remove it (never commit the fixture); only add CI if the project already has CI or the user approves creating it; and append `BP-10` to `docs/SECURITY.md` Hard Rules.
    - If **no**: record nothing; AUDIT will report `BP-10` as `[MISSING]` later.
- docs/TESTING.md — ask if non-default test strategy
- docs/DESIGN.md, docs/BRAND.md, docs/UX.md — only on explicit user request or when artifacts exist to capture
- CONTRIBUTING.md — ask if public/open-source and accepting contributions. Scaffold from `templates/CONTRIBUTING.md`, resolving `%project_name%`, `%repo_name%`, and `%upstream_url%` placeholders. If `REPORTING.md` will also be created, include the cross-link. If lint/format commands were detected in Step 1, add a note in the "Writing Code" section referencing those commands.
- REPORTING.md — ask if there is a public issue tracker or the project accepts public bug/feature reports. Scaffold from `templates/REPORTING.md`. No placeholders to resolve.
- CODE_OF_CONDUCT.md — ask if public/open-source repo. Scaffold from `templates/CODE_OF_CONDUCT.md`, resolving `%contact_email%`.
- .github/ (Issue & PR templates) — ask if repo is hosted on GitHub (`.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md`). Scaffold from `templates/.github/`, resolving `%repo_full_name%`.

Empty templates are noise. Batched questions get half-answered.

### Step 5 — Output the TODO list

After scaffolding, output the TODO list as a single block:

```
Created N files. M TODOs to fill in:
- AGENTS.md:23 — confirm Node version
- PRODUCT.md:8 — define out-of-scope items
- ARCHITECTURE.md:14 — confirm hosting target
- DECISIONS.md:11 — list any pre-existing decisions
```

The user can resolve them in one pass.

## .editorconfig Generation & Enforcement Rules

Whenever initializing or scaffolding a repository:
1. **Check first:** If `.editorconfig` already exists at repo root, read it and respect its values — do not overwrite without explicit user confirmation.
2. **Scaffold at root:** If missing, place `.editorconfig` at the project root using the standard template (`templates/.editorconfig`).
3. **Adapt to existing codebase:** Before writing, inspect actual files to detect the dominant indent style and size (e.g. tabs vs spaces, 2 vs 4). If the codebase already uses tabs with indent_size 4, adapt the template — do not force 2-space indentation onto a tab-indented project. When ambiguous or mixed, ask the user: *"I see both tabs and 2-space indentation in this repo. Which should `.editorconfig` enforce?"*
4. **Core properties:** Enforce `root = true`, `charset = utf-8`, `end_of_line = lf`, detected or confirmed `indent_style` and `indent_size`, `insert_final_newline = true`, and `trim_trailing_whitespace = true` (with `trim_trailing_whitespace = false` for Markdown files). Add language-specific overrides as needed (e.g. 4 for Python, tab for Makefile).
5. **Agent compliance:** All files generated or edited during INIT, CONSULT, and UPDATE passes must strictly adhere to the properties defined in `.editorconfig`.

## .gitignore & .dockerignore Generation & Clean Formatting Rules

Whenever creating, generating, or updating a project `.gitignore` or `.dockerignore` (in INIT, UPDATE, or during doc maintenance):

### 1. Structure & Compact Categories
Managed blocks (`agents`, `baseline`, stacks) are dynamically tailored to the repository — only detected tools, agents, and relevant rules are generated. Irrelevant tools (e.g. Aider when not used, .env when not used) are omitted. All comments are short, single-line headers grouping rules into clear, readable categories:

```gitignore
# (managed baseline block — secrets safety net only)
# Secrets & environment
.env
.env.*
!.env.example
!.env.sample
!.env.template
*.pem
*.key

# Logs & temp
*.log
*.tmp
# (No OS/editor rules — those belong in ~/.gitignore_global)

# (managed agents block — core AI agent local state)
# Claude Code
.claude/settings.local.json
CLAUDE.local.md
.claude/agent-memory-local/

# Gemini
.gemini/.env

# (added by the agent based on actual repo inspection)

# Dependencies (adapt to stack)
# node_modules/, .venv/, vendor/, etc.

# Build & Output (adapt to stack)
# dist/, build/, target/, .next/, etc.

# Contextual project rules (adapt to repo with specific single-line headers)
# Inventory
/hosts

# Vault password
/vault.txt

# Host vault variables
host_vars/*/vault.yml
```

### 2. Core Rules for `.gitignore` and `.dockerignore`
- **Strict category comments (never raw/uncommented blocks):** Every group of ignore rules in `.gitignore` and `.dockerignore` must be organized under a concise, descriptive single-line comment header (e.g. `# Git`, `# Secrets & environment`, `# Volume mounts`, `# Agent state`, `# Documentation`, `# Build & output`, `# Dependencies`). Never leave raw uncommented blocks or lump disparate files into generic bucket comments like `# Project secrets`.
- **Project-specific rules only — zero global rules:** OS noise (`.DS_Store`, `Thumbs.db`), editor state (`.idea/`, `.vscode/`, `*.swp`), and personal dev artifacts belong in `~/.gitignore_global`, never in the repo. The managed fragments provide ~30 lines (secrets safety net + agent local state). The agent detects the project's actual tools and stack, then adds only the rules that fit to the project-specific section, referencing `github/gitignore` templates with judgment.
- **Never blindly copy-paste:** Include only patterns relevant to the project's tools and outputs. Prune obsolete ecosystem bloat.
- **Zero global rules in repo:** OS, editor, and personal dev noise belongs exclusively in `~/.gitignore_global` via `core.excludesFile`. The repo `.gitignore` must contain only rules for tools and outputs the project actually uses.
- **Ask on ambiguity:** If unsure whether an output or generated folder is meant to be committed (e.g., compiled assets in a library vs web app, committed vendor directories, custom SQLite files), ask the user before writing.
- **Root-anchored project secrets with contextual comments:** Anchor paths (`/vault.txt`, `/hosts`, `/host_vars/*/vault.yml`) when intent is repository-root specific. Never lump all files into a generic `# Project secrets` bucket; provide context-specific single-line comments for each (e.g. `# Inventory`, `# Vault password`, `# Host vault variables`).
- **No tool banners or marker comments:** Never use `# Managed by Project Ninja...`, `# >>> project-ninja:...`, or `# <<< project-ninja:...`. All comments must be standard, context-specific headers.
- **Selective coding agent ignore:** NEVER blanket-ignore shared coding agent folders (`.claude/`, `.cursor/rules/`, `CLAUDE.md`, `GEMINI.md`, `AGENTS.md`). Selectively ignore local execution state, permission overrides, and chat history (`.claude/settings.local.json`, `CLAUDE.local.md`, `GEMINI.local.md`, `.gemini/`, `.cursor/`, `.codegraph/`, `.aider*`, `.specstory/`).
- **Preserve templates and lockfiles:** Always keep template configurations tracked (`!.env.example`, `!.env.sample`, `!.env.template`, `hosts.example`) and never ignore package lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `Cargo.lock`, `go.sum`, `poetry.lock`, etc.).
- **Precise globs:** Avoid greedy globs (`.env*`, `id_*`). Use precise globs (`.env`, `.env.*`, `*.env`, explicit key names).
- **Docker build context protection (.dockerignore):** When `Dockerfile` or `compose.yaml` is present, always maintain a `.dockerignore` file categorized with single-line comments (`# Git`, `# Secrets & environment`, `# Volume mounts`, `# Local AI agent state`, `# Documentation`) to prevent leaking secrets, git history, and runtime volumes into build images.

## README Generation & Update Rules

Whenever creating, generating, or updating a project `README.md` (in INIT, UPDATE, or during doc maintenance):

### 1. General README Principles
- **Preserve existing content and tone:** Do not discard established project context or stylistic voice.
- **Canonical section order:** Include the conditional sections in this relative order, normally placed toward the end of the README:
  1. `## 📚 Documentation`
  2. `## 🐛 Issues & Troubleshooting`
  3. `## 🤝 Contributing`
  4. `## ⭐ Support Us`
  5. `## 📄 License`
- **Update equivalent existing sections:** Update or merge into existing sections instead of creating duplicate blocks.
- **Evidence-backed inclusion:** Include a section or bullet only when it is relevant and supported by actual project information. Omit unsupported sections.
- **Path & casing verification:** Verify that linked files exist on disk and use correct relative paths (e.g. relative to the README file) with exact filename casing.
- **Established doc locations:** Use the project's actual documentation paths (e.g., root `SECURITY.md` vs `docs/SECURITY.md`, shared context repositories). Do not assume everything is under `docs/`.
- **No empty filler docs:** Do not create empty documentation or license files merely to satisfy template links.
- **Accurate descriptions:** Adapt item descriptions to the actual contents of the linked document; do not claim it covers topics it does not.
- **Resolve placeholders:** Resolve all placeholders (e.g. `%product_name%`, `%donation_link%`) before writing. If optional info is unavailable, omit the affected item and report the omission.
- **Never invent details:** Never invent URLs, policies, features, support commitments, or license terms.

### 2. Conditional Section Specifications

#### 📚 Documentation
- **Suggested introduction:**
  `For technical details, project guidelines, and development context:`
- **Relevant entries (adapt paths and descriptions based on existing files):**
  - 🤖 **For AI Coding Agents:** Refer to [AGENTS.md](AGENTS.md) for development commands, project conventions, and agent instructions.
  - 🏗️ **Architecture:** See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the system structure, major components, and data flows.
  - ⚖️ **Decision Log:** See [docs/DECISIONS.md](docs/DECISIONS.md) for architectural decisions, rationale, and established conventions.
  - 🎯 **Product Scope:** See [docs/PRODUCT.md](docs/PRODUCT.md) for product goals, supported features, and planned work.
  - 🛡️ **Security Guidelines:** See [docs/SECURITY.md](docs/SECURITY.md) for security practices and configuration guidance. *(Use actual location, e.g. root `SECURITY.md`)*
  - 🧪 **Testing Strategy:** See [docs/TESTING.md](docs/TESTING.md) for test coverage, commands, and verification procedures.
- Add other useful existing project doc links as appropriate.
- **Omission:** Omit this section entirely if no verified, useful documentation links exist.

#### 🐛 Issues & Troubleshooting
- **Suggested opening:**
  `Found a bug or have a feature request?`
- Link to an existing troubleshooting guide, FAQ, or known-issues document when available.
- If `REPORTING.md` or an equivalent guide exists, include:
  `Read the [Issue Reporting Guide](REPORTING.md) before submitting an issue.`
- Link to the verified issue tracker when available and appropriate.
- Follow any existing private vulnerability-reporting policy; never direct security reports to public issue trackers.
- Do not present `AGENTS.md` as user-facing troubleshooting guidance unless it actually contains relevant troubleshooting instructions.
- **Omission:** Omit unsupported bullets and omit the section entirely if no verified reporting or troubleshooting information is available.

#### 🤝 Contributing
- Include when the project welcomes contributions or has a documented contribution workflow.
- **Preferred copy when a guide exists:**
  `Contributions are welcome! Read the [Contribution Guide](CONTRIBUTING.md) for development setup, contribution conventions, and the pull request process.`
- Adapt text to the actual guide name/location. Do not imply private or closed-source projects accept public contributions.
- **Omission:** Omit if private/closed-source or no public contribution workflow exists.

#### ⭐ Support Us
- Include for public projects where community support is appropriate, or when explicitly requested.
- **Preferred copy:**
  ```markdown
  If %product_name% is useful to you:
  - ⭐ **Star this repository** to help others discover the project.
  - 📣 **Spread the word** by sharing it with your network.
  - ☕ **Support Our Work** — [Donate](%donation_link%) to help us maintain and grow our open-source projects.
  ```
- **Rules:**
  - Replace `%product_name%` with the verified project name.
  - Use a donation URL only when provided by the user or found in trusted project/owner configuration (preserving any tracking parameters such as UTM tags).
  - Omit the donation bullet if no verified donation URL is available.
  - Use open-source funding wording only for an actual open-source project.
  - Do not reuse product-specific claims across unrelated projects.
  - Respect existing sponsorship preferences and avoid duplicate funding sections.

#### 📄 License
- Determine licensing strictly from the repository's `LICENSE` file, package manifest, or explicit project configuration.
- Always link to the local `LICENSE` file: `[MIT License](LICENSE)`.
- **Preferred copy for verified MIT:**
  `This project is licensed under the [MIT License](LICENSE).`
- Adapt wording for other licenses (e.g. `[Apache License 2.0](LICENSE)`, `[GPL-3.0 License](LICENSE)`).
- If a `LICENSE` file does not exist yet, create it during INIT (see Step 3). Never link to an external URL as the primary license reference — external URLs like `https://opensource.org/licenses/MIT` contain unfilled copyright placeholders and are not valid license grants.
- When determining the copyright holder for `LICENSE`, consider the repository name in the first place (e.g. `Copyright (c) <YEAR> <repo-name>`). Do not prioritize individual commit author names from `git log` or maintainer donation links ahead of the repository name.
- Never add or change a license as part of README generation alone.
- If licensing is missing or conflicting, do not assert a license. Report the unresolved status in the completion summary.

## Token usage notes

INIT is the most expensive mode in this skill. It's also one-time. The cost is justified because:
- The codebase inventory pass is done once and produces the spine
- Every subsequent CONSULT/UPDATE benefits from accurate scaffolding
- Wrong scaffolding compounds; right scaffolding compounds more

Do not optimize for token count during INIT at the expense of accuracy. Use the read-then-ask rule rigorously. A confident wrong guess at INIT time costs more in future sessions than the question you avoided.

## What INIT does NOT do

- Does not generate doc content from imagination — use TODO markers when evidence is absent
- Does not pad templates with assumptions about the framework
- Does not create Tier 2/3 docs the user didn't agree to
- Does not run AUDIT or CONSULT checks during scaffolding
- Does not install hooks or CI without that question being answered yes
- Does not install hooks or CI without that question being answered yes
- Does not install hooks or CI without that question being answered yes
