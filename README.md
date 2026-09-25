# Vibe Code Ninja

A curated suite of agent skills and shell utilities designed to keep AI coding workflows structured, documented, and friction-free.

---

## 🥷 Included Skills

- **`project-ninja`**: Keeps project documentation (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `docs/*`, `.editorconfig`, `.gitignore`) in sync with code without burning tokens.
- **`skill-ninja-logger`**: Captures friction observations and manual coding patterns into a structured gap log at `~/.agents/skill-gaps.md`.
- **`skill-ninja-review`**: Weekly review system that identifies recurring gap log patterns, manages the review queue, and graduates eligible patterns into autonomous skills with quarantine guardrails.

---

## 🚀 Quickstart

### Inspecting & Auditing Ignore Hygiene
Run the Project Ninja gitignore engine from the repository root:

```bash
# Run a non-destructive audit of repository ignore rules
./project-ninja/scripts/gitignore-ninja.sh audit

# Preview proposed ignore rules
./project-ninja/scripts/gitignore-ninja.sh render
```

---

## 📁 Repository Structure

```
vibe-code-ninja/
├── .editorconfig          # Code style & formatting standards
├── .gitignore             # Tailored repository ignore rules
├── AGENTS.md              # AI coding agent briefing packet & commands
├── CHANGELOG.md           # Project release history & versioning
├── CLAUDE.md              # Pointer to AGENTS.md
├── GEMINI.md              # Pointer to AGENTS.md
├── LICENSE                # MIT License
├── README.md              # Human-facing project overview
├── SECURITY.md            # Security policy & vulnerability reporting
├── CONTRIBUTING.md        # Contribution guidelines & workflow
├── REPORTING.md           # Issue & feature request reporting guide
├── CODE_OF_CONDUCT.md     # Community code of conduct
├── docs/                  # Canonical documentation suite
│   ├── ARCHITECTURE.md    # Multi-skill structure & architecture
│   ├── DECISIONS.md       # Architecture Decision Records (ADR log)
│   ├── PRODUCT.md         # Product scope, personas, and non-goals
│   └── SECURITY.md        # Technical security architecture & hard rules
├── project-ninja/         # Project documentation & ignore manager skill
├── skill-ninja-logger/    # Friction capture & skill gap logging skill
└── skill-ninja-review/    # Autonomous skill graduation & review skill
```

---

## 📚 Documentation

For technical details, project guidelines, and development context:

- 🤖 **For AI Coding Agents:** Refer to [AGENTS.md](AGENTS.md) for development commands, project conventions, and agent instructions.
- 🏗️ **Architecture:** See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the system structure, major components, and data flows.
- ⚖️ **Decision Log:** See [docs/DECISIONS.md](docs/DECISIONS.md) for architectural decisions, rationale, and established conventions.
- 🎯 **Product Scope:** See [docs/PRODUCT.md](docs/PRODUCT.md) for product goals, supported features, and planned work.
- 🛡️ **Security Guidelines:** See [docs/SECURITY.md](docs/SECURITY.md) for security practices and configuration guidance.

---

## 🐛 Issues & Troubleshooting

Found a bug or have a feature request?

- Read the [Issue Reporting Guide](REPORTING.md) before submitting an issue.
- Please report issues via our [GitHub Issues](https://github.com/asifiqbal91/vibe-code-ninja/issues).

---

## 🤝 Contributing

Contributions are welcome! Read the [Contribution Guide](CONTRIBUTING.md) for development setup, contribution conventions, and the pull request process.

---

## ⭐ Support Us

If Vibe Code Ninja is useful to you:

- ⭐ **Star this repository** to help others discover the project.
- 📣 **Spread the word** by sharing it with your network.
- ☕ **Support Our Work** — [Donate](https://asifiqbal.rocks/donation?utm_source=vibe_code_ninja&utm_medium=github_readme&utm_campaign=readme&ref=vibe-code-ninja-readme) to help us maintain and grow our open-source projects.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
