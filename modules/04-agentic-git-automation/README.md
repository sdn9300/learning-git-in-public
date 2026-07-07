# 🟣 Module 04: Agentic Git & Automation

Practice Git from a programmatic/automation perspective. How AI agents write commits, pre-commit hooks, and CI quality gates.

## 🔑 Key Concepts to Practice
1. **Pre-commit Hooks**: Using the `pre-commit` framework to automatically format code, check lints, and scan for API keys before commits are recorded.
2. **Conventional Commits**: Structuring commit messages as `feat(agent): add prompt template` or `fix(data): fix pipeline load script` to enable auto-generation of changelogs.
3. **Programmatic Git**: How scripts and AI agents run git commands behind the scenes (e.g., using `subprocess` in Python or `simple-git` in Node.js).

## 📝 Practice Exercises
- Create a fake API key inside a file (e.g. `sk-proj-12345...`) and configure a pre-commit check (like `detect-secrets`) to verify if it blocks the commit.
- Practice writing a commit message conforming to the Conventional Commits specification.

## 📔 My Practice Log & Commands
*(Use this space to document automation setups)*
