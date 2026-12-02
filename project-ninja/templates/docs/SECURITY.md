# SECURITY.md

> Technical security architecture, threat model, and engineering hard rules. Cross-references `DATABASE.md` for access policies and `API.md` for auth shape. For public vulnerability disclosure and supported versions, see [SECURITY.md](../SECURITY.md).

## Hard Rules

These rules are **absolute**. Violating any of them requires a `DECISIONS.md` entry that explicitly supersedes the rule, with security review. The rules listed here are not the project's complete security posture — they are the floor below which behavior is considered a defect.

1. **Never** log PII, secrets, tokens, or credentials — even at debug level.
2. **Never** trust client-side validation as a security control. Always re-validate at the trust boundary.
3. **Never** string-concatenate SQL or shell commands. Always use parameterized queries / safe APIs.
4. **Always** validate every input at the API boundary, before any business logic runs.
5. **Always** enforce authorization server-side or at the data layer (access policies / RBAC), and never bypass documented architecture boundaries. (BP-06)
6. **Never** disable security middleware, CSP, or HTTPS for "local convenience" in any path that ships.
7. **Never** commit secrets to the repo. Use `.env.example` as the template and a secrets manager for real values. (BP-01)
8. **Never** ship secrets or privileged credentials in anything delivered to a client (browser storage, client bundles, mobile apps, or public-prefixed env vars). (BP-02)
9. **Never** hardcode environment-specific values or fallbacks (URLs, domains, IDs, credentials, `value || "default"`); fail fast on missing required config and disable optional features cleanly. (BP-03)
10. **Always** maintain config parity: declare every consumed variable in the env template with a comment (purpose, required/optional, public/secret), with no unused variables or dynamic key lookups. (BP-04)
11. **Always** derive privileges from server-controlled sources only — never from user-editable data or client-sent claims. (BP-05)
12. **Always** rate-limit exposed endpoints in proportion to their cost and sensitivity, keyed on a trusted client identity that respects proxy boundaries. (BP-07)
13. **Always** write behaviour tests for security boundaries (authorized allowed, unauthorized denied) and add a regression test for every security fix. (BP-09)
14. TODO(<owner>): add project-specific hard rules. Remove any `BP-NN` rule above that does not apply and record why in `DECISIONS.md` with its ID.

Hard rule violations stop the agent in CONSULT mode. They cannot be "worked around" without a formal decision.

## Authentication

- Method: TODO(<owner>): e.g., JWT-based, session-based, third-party (Auth.js, Clerk, Supabase Auth)
- Session lifetime: TODO(<owner>)
- Refresh strategy: TODO(<owner>)
- Where session is checked: TODO(<owner>): middleware path / server-side guard

## Authorization

- Model: TODO(<owner>): Access-policy-based / role-based / both
- Roles: TODO(<owner>): list and what each can do
- Where checks happen: TODO(<owner>): data layer / API layer / both
- Why: TODO(<owner>): the threat model rationale (cross-link `DATABASE.md` for the policy mechanics)

## Secrets management

- Local: `.env` (never commit)
- Production: TODO(<owner>): e.g., platform env vars, secrets manager
- Rotation policy: TODO(<owner>)

## Sensitive data inventory

PII, financial, or health data fields. Cross-references `SCHEMA.md` (which marks the columns).

| Table.column          | Type of sensitivity | Encryption at rest | Notes                  |
|-----------------------|---------------------|--------------------|------------------------|
| TODO(<owner>)         |                     |                    |                        |

## Encryption

- At rest: TODO(<owner>): default DB encryption + any application-layer encryption
- In transit: HTTPS-only, HSTS

## Input validation

- Server: TODO(<owner>): e.g., schema validation at API boundary, no exceptions
- Client: validation is UX, not security — never trust client-side checks

## Rate limiting

TODO(<owner>): Threat-model rationale for current limits. Concrete values live in `API.md`.

## CORS

TODO(<owner>): Allowed origins, exceptions

## Content Security Policy

TODO(<owner>): If set

## Threat model — top concerns

TODO(<owner>): The 3–5 attack vectors most relevant to this product. Examples for a multi-tenant SaaS:
- Cross-tenant data leakage — mitigation: every tenant table has access policies, tested in CI
- Token theft — mitigation: short-lived tokens, secure cookies
- Prompt injection in user-uploaded content — mitigation: TODO

## Incident response

Short checklist for when something goes wrong:

1. **Detect** — what triggered the alert (log, user report, monitoring)
2. **Contain** — stop the bleeding (revoke token, disable endpoint, scale down)
3. **Notify** — affected users / teammates / authorities per applicable policy
4. **Investigate** — root cause analysis
5. **Postmortem** — append decision to `DECISIONS.md` with what changed

## Data retention

TODO(<owner>): What we keep, for how long, how it's deleted, and how we handle deletion requests (GDPR / CCPA / etc.).

## Reporting vulnerabilities

Public vulnerability disclosure instructions and supported versions are maintained in root [SECURITY.md](../SECURITY.md). Never direct security vulnerability reports to public issue trackers.

## Audit log

TODO(<owner>): What's logged, where, retention
