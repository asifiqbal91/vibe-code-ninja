# Contributing to Vibe Code Ninja

Thank you for your interest in contributing! We welcome and appreciate all forms of contributions—whether you are writing code, fixing typos, refining documentation, or proposing new features.

This guide outlines the standard workflow and guidelines for submitting contributions.

---

## 🗺️ Ways to Contribute

You can help improve this project in several ways:

1. **Bug Reports & Feature Requests**: If you find an issue or have an idea, let us know! (See [REPORTING.md](REPORTING.md) for details).
2. **Code Implementation**: Fix open bugs, refine skill definitions, or optimize shell scripts.
3. **Documentation**: Improve readability, fix grammatical errors, or add clear examples.
4. **Community Support**: Help other users by answering questions and participating in discussions.

---

## 🛠️ Contribution Workflow

We follow a standard fork-and-pull model:

### 1. Set Up Your Environment
1. **Fork** the repository to your own GitHub account.
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/vibe-code-ninja.git
   cd vibe-code-ninja
   ```
3. Set up the upstream remote to stay synchronized with the main repository:
   ```bash
   git remote add upstream https://github.com/asifiqbal91/vibe-code-ninja.git
   ```

### 2. Branching Strategy
Always create a descriptive branch name from the main branch:
- Features: `feature/descriptive-name`
- Bugfixes: `bugfix/descriptive-name`
- Documentation: `docs/descriptive-name`
- Refactoring: `refactor/descriptive-name`

```bash
git checkout -b feature/descriptive-branch-name
```

### 3. Writing Code & Documentation
- Maintain consistent coding style with the existing codebase and `.editorconfig`.
- Ensure all `SKILL.md` files start with valid YAML frontmatter at byte 0 (`---`).
- Test ignore changes with `./project-ninja/scripts/gitignore-ninja.sh audit`.
- Keep changes concise, focused, and minimal. Avoid bundling unrelated fixes together.

### 4. Commit Messages
Commit messages should be descriptive and conventional:
- `feat:` (New feature or skill capability)
- `fix:` (Bug fix)
- `docs:` (Documentation changes)
- `style:` (Formatting, indentation, no code change)
- `refactor:` (Refactoring code or scripts)
- `test:` (Adding or correcting tests)

---

## 🔍 Pull Request Checklist

Before submitting your pull request, verify that:
- [ ] Your code and scripts run without errors.
- [ ] You have run `./project-ninja/scripts/gitignore-ninja.sh audit` to verify ignore hygiene.
- [ ] Documentation has been updated to reflect your changes.
- [ ] Your branch is rebased on the latest `upstream/master` (or `main`) to avoid merge conflicts.

Once ready, open your PR with a clear title and description detailing:
- The problem you are solving (reference issue numbers if any).
- Your implementation approach.
- Any critical testing steps you took.

---

## 🤝 Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.
