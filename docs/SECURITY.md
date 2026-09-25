# SECURITY.md

> Technical security architecture, threat model, and engineering hard rules. Cross-references `ARCHITECTURE.md` for structure. For public vulnerability disclosure and supported versions, see [SECURITY.md](../SECURITY.md).

## Hard Rules

These rules are **absolute**. Violating any of them requires a `DECISIONS.md` entry that explicitly supersedes the rule, with security review.

1. **Never** log PII, secrets, tokens, or credentials — even at debug level.
2. **Never** commit secrets, private keys, or API tokens to the repository.
3. **Never** use unvalidated or raw shell string concatenation in scripts; always quote arguments and use safe Bash patterns.
4. **Never** disable ignore checks or bypass Gate A / Gate B confirmation in `gitignore-ninja.sh`.
5. **Never** auto-graduate gap log entries tagged with `Sensitivity flag: contains-pii-or-secret` into public skills without manual review.
6. **Always** adhere to `.editorconfig` formatting rules across all generated documentation and scripts.

Hard rule violations stop the agent in CONSULT mode. They cannot be "worked around" without a formal decision.

## Threat Model — Top Concerns

- **Secret Leakage in Ignore Patterns / Tests:** Risk of accidentally committing credentials or test tokens into repository tracking.
  - *Mitigation:* `gitignore-ninja.sh audit` checks for known secret/credential patterns and prevents untracked secret ingestion.
- **Arbitrary Command Execution:** Risk of shell injection in automation scripts.
  - *Mitigation:* Explicit parameter handling and strict quoting in all Bash scripts.
- **Sensitive Data in Gap Logs:** User logging sensitive tokens or proprietary code in `~/.agents/skill-gaps.md`.
  - *Mitigation:* `skill-ninja-logger` and `skill-ninja-review` enforce sensitivity flags and quarantine barriers.

## Incident Response

1. **Detect** — What triggered the alert (git audit alert, secret scanner, user report).
2. **Contain** — Rotate/revoke exposed credentials immediately; update ignore rules.
3. **Notify** — Inform affected team members and repository maintainers.
4. **Investigate** — Root cause analysis and blast radius determination.
5. **Postmortem** — Document lessons learned and append decision to `DECISIONS.md`.

## Reporting Vulnerabilities

Public vulnerability disclosure instructions and supported versions are maintained in root [SECURITY.md](../SECURITY.md). Never direct security vulnerability reports to public issue trackers.
