# Best-Practice Baseline

Stack-agnostic engineering and security baseline (`BP-01`…`BP-13`).

**When this file loads (never pre-load "to be safe"):**
- **CONSULT** check F — only when the task touches config/env vars, secrets, auth or permissions, data writes, a new endpoint, deployment or indexing, or local setup/seed data. Read only the matching rows.
- **AUDIT** Step 2b — best-practice baseline pass.
- **INIT** Step 4 — when scaffolding `docs/SECURITY.md` Hard Rules.
- **UPDATE** `## Baseline sync (existing projects)` — when syncing or adopting baseline rules.

## How rules reach a project

Rules in this catalog are **proposals**, not automatic mandates. A rule binds a project only once adopted:

- **Adopt:** list the rule in the project's `docs/SECURITY.md` under `## Hard Rules`, tagged `(BP-NN)`.
- **Decline:** record a `docs/DECISIONS.md` entry naming the `BP-NN` ID and the reason. Declined rules are never applied or flagged as `[MISSING]`.
- **Neither:** treated as advisory in CONSULT (surfaced with options) and reported as `[MISSING]` in AUDIT.

## Baseline rules

| ID | Rule | CONSULT signal (stop and surface) | AUDIT sample |
|---|---|---|---|
| BP-01 | No secrets in version control. Only templates (e.g. `.env.example`) are tracked. | About to commit, hardcode, or track an actual secret, token, key, or non-template `.env` file. | Check `git ls-files` for `.env` (non-template) or key files; grep tracked files for common secret patterns (report `file:line — pattern name` only). |
| BP-02 | No secrets or privileged credentials in anything delivered to a client: browser storage, client bundles, mobile apps, client-exposed (public-prefixed) env vars. Intentionally public identifiers are fine. | About to place a secret, admin key, or private token in client storage, a client bundle, or a public-prefixed env var. | Grep client-side code and public-prefixed env vars for secret/service/admin key names. |
| BP-03 | No hardcoded environment-specific values or fallbacks (URLs, domains, IDs, credentials, `value \|\| "default"`). Required config fails fast; optional features disable cleanly. Product constants and route names may stay in code. | About to hardcode an environment URL, domain, tenant/project ID, credential, or `value \|\| "default"` fallback for config. | Grep config/env reads for `\|\|`, `??`, or default-value fallbacks and hardcoded non-local URLs/domains. |
| BP-04 | Config parity. Every consumed variable is declared in the env template with a comment (purpose, required/optional, public/secret). No declared-but-unused variables; no dynamic key lookups. | About to read an env/config var not declared in the env template, leave a var undocumented, or use dynamic `env[key]` lookup. | Compare env var names referenced in code against the env template; check that template entries have classification comments. |
| BP-05 | Privileges come only from server-controlled sources, never from user-editable data (profile fields, user-writable metadata, client-sent claims). | About to read roles, permissions, or ownership from request body, query params, client claims, or user-editable profile/metadata fields. | Inspect auth/role checks for reads from user-editable profile fields, request payloads, or unverified client claims. |
| BP-06 | Authorization is enforced server-side or at the data layer, and documented architecture boundaries (e.g. "writes go through the API") are not bypassed. | About to add a state-changing handler without server/data-layer auth, or bypass a documented write boundary. | Spot-check 2–3 mutating endpoints/handlers for server/data-layer authorization and adherence to documented write boundaries. |
| BP-07 | Exposed endpoints are rate-limited in proportion to their cost and sensitivity, keyed on a trusted client identity (respecting proxy boundaries). | About to add or expose a public, auth, or expensive endpoint without rate limiting or with untrusted client-IP keying. | Check exposed/auth/expensive routes for rate-limiting middleware and trusted proxy/client-identity configuration. |
| BP-08 | Non-production deployments are not indexable. Private and admin surfaces are never indexable. | About to configure deployment/routing for preview, staging, private, or admin surfaces without blocking search indexing. | Check robots/noindex headers or rules for non-production environments and private/admin routes. |
| BP-09 | Security boundaries have behaviour tests (authorized allowed, unauthorized denied). Every security fix adds a regression test. | About to add/modify an auth/permission boundary or fix a security bug without both allow and deny behaviour tests. | Check test suite for at least one allow + deny test per security boundary and regression tests for recent security fixes. |
| BP-10 | Checks are enforced outside the agent: a secret scan before commit, and CI running the same entry point. Checks fail closed (a missing tool, or zero checks executed, means failure). No general skip switch. | About to add a CI/hook check that fails open, skips on missing tools, adds a general bypass flag, or diverges from the local entry point. | Inspect pre-commit hooks and CI config for secret scanning, matching entry points, fail-closed behaviour, and absence of skip switches. |
| BP-11 | One documented, idempotent command starts local development. Demo/seed credentials are local-only: never in migrations or production builds. | About to add setup steps outside the single dev command, make setup non-idempotent, or put demo/seed credentials in migrations or prod builds. | Check `AGENTS.md#commands` / `README.md` for one idempotent dev command; grep migrations and prod configs for seed/demo credentials. |
| BP-12 | Applied migrations are never edited; corrections are new migrations (cross-reference AGENTS.md rule 6). | About to modify an existing/applied migration file instead of creating a new migration. | Check recent git history for edits to existing migration files. |
| BP-13 | UI projects run automated accessibility checks on representative pages. | About to add or ship UI pages/components without automated accessibility check coverage. | Check CI/test config for automated accessibility checks on representative pages (for UI projects). |

## Evidence rules

- Never print, quote, or log a secret value. Report findings strictly as `file:line — pattern name`.
- Read developer env files by variable name only (never `cat` or print their contents).
- Use only scanner-documented synthetic tokens in tests (never real or realistic-looking secrets).
- Hosted settings (dashboards, CI runs, branch protection) are `unverified` until directly observed.
- Grep-level checks are heuristics: state that they are heuristics and provide `file:line` evidence.

## What this file must never contain

- Framework-, database-, hosting-, or vendor-specific rules, examples, or commands.
- Project-specific rules (those belong in each project's `docs/SECURITY.md` and `docs/DECISIONS.md`).
- Secret values, real tokens, or unredacted environment file contents.
