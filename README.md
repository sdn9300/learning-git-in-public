# 🌌 The Git Blueprint for Data Scientists & Agentic AI Engineers

[![Git Version](https://img.shields.io/badge/Git-Practitioner-blueviolet?style=for-the-badge&logo=git)](https://git-scm.com/)
[![Focus](https://img.shields.io/badge/Domain-MLOps%20%7C%20LLMOps%20%7C%20Agentic--Git-success?style=for-the-badge)](https://github.com/)
[![Status](https://img.shields.io/badge/Progress-Tracking%20Active-brightgreen?style=for-the-badge)](./practice/)

Welcome to my learning-in-public repository. This codebase serves as a living laboratory for mastering Git and version control, designed specifically through the lens of modern **DevOps**, **Data Science (MLOps)**, and **Agentic AI Engineering**.

---

## 💡 The Philosophy

In modern software engineering, Git is the source of truth. But in Data Science and Agentic AI, code is only part of the story. A complete version control system must govern the interaction between:
1. **Source Code**: Training scripts, agent orchestrations, pipeline definitions.
2. **Data & Weights**: Large datasets, embeddings, model checkpoints (using Git LFS & DVC).
3. **Agentic Assets**: System prompt templates, system instructions, memory snapshots, and execution graphs.
4. **CI/CD Quality Gates**: Automating evaluations, model validation, and deployment pipelines.

This repository tracks my journey from Git fundamentals to advanced, automated GitOps workflows.

---

## 🗺️ Learning Roadmap

This repository is structured into five sequential modules designed to build production-level mastery.

```mermaid
graph TD
    M1[01. Fundamentals] --> M2[02. Collaboration & Conflicts]
    M2 --> M3[03. Git for Data Science]
    M3 --> M4[04. Agentic Git Automation]
    M4 --> M5[05. Advanced GitOps & Troubleshooting]
```

### [Module 01: Core Fundamentals](./modules/01-fundamentals/README.md)
*Focus: The local Git lifecycle, understanding the index (staging), commit graphs, and local branch topology.*
- Understanding the three areas: Working Directory, Staging Area (`Index`), and Local Repository (`.git`).
- Anatomy of a commit (Trees, Blobs, Parent hashes, and Committer metadata).
- Branch creation, HEAD pointer navigation, and basic fast-forward merges.

### [Module 02: Collaborative Git & Conflict Resolution](./modules/02-collaboration-conflict/README.md)
*Focus: Working with remotes, diverging histories, and mastering clean commit graphs.*
- Divergent branch merges vs. Interactive Rebasing (`merge` vs. `rebase`).
- Identifying, analyzing, and resolving merge conflicts cleanly.
- Stashing transient changes, Cherry-picking hotfixes, and working with pull requests.

### [Module 03: Git for Data Science & MLOps](./modules/03-git-for-data-science/README.md)
*Focus: Managing Jupyter Notebooks, large binaries, datasets, and model versioning.*
- Configuring clean notebook diffs using `nbdime` and stripping metadata with `nbstripout`.
- Tracking large datasets and binary weights via **Git LFS** and **DVC (Data Version Control)**.
- Crafting custom `.gitignore` architectures for ML pipelines.

### [Module 04: Agentic Git & Automation](./modules/04-agentic-git-automation/README.md)
*Focus: Programmatic Git for AI agents, pre-commit hooks, and semantic versioning.*
- Setting up pre-commit hooks (`husky` / Python `pre-commit`) for code quality and secret detection.
- Writing Git interfaces for AI agents (programmatic staging, semantic commits, auto-pushing summaries).
- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`) to automate semantic version releases.

### [Module 05: Advanced GitOps & Troubleshooting](./modules/05-advanced-gitops/README.md)
*Focus: Rescuing broken states, debugging model regressions, and cleaning history.*
- Navigating the Git safety net: `git reflog` (recovering "deleted" commits and branches).
- Interactive rebasing (`squash`, `reword`, `drop`) to clean commit history prior to production merge.
- Debugging model regressions or code bugs using `git bisect`.

---

## 📊 Portfolio & Learning Progress

Below is the live tracker of my learning logs. Every milestone represents a set of hands-on exercises saved in the `/practice` directory.

| Module | Focus Area | Status | Skills Demonstrated | Practice Log |
| :--- | :--- | :---: | :--- | :---: |
| **01** | Core Fundamentals | 🔄 In Progress | Branching, Commit architecture, Diffs | [Practice Notes](./modules/01-fundamentals/README.md) |
| **02** | Collaborative Git | 📅 Scheduled | Rebase vs Merge, Stashing, Cherry-pick | - |
| **03** | Git for Data Science | 📅 Scheduled | Notebook diffs, Git LFS, MLOps structure | - |
| **04** | Agentic AI Git | 📅 Scheduled | Git hooks, Programmatic Git, Conventions | - |
| **05** | Advanced GitOps | 📅 Scheduled | Git Reflog, Bisecting, History cleanup | - |

---

## 🛠️ Repository Configuration

To enable seamless practice, this repository includes optimized configuration settings:
- **[.gitignore](./.gitignore)**: Structured to shield training outputs, API keys, credentials, and virtual environments from accidentally leaking to GitHub.
- **[.gitattributes](./.gitattributes)**: Preconfigured with custom diff markers for Jupyter notebooks and binary configurations.
- **[Resources & Bookmarks](./resources/README.md)**: Curated index of documentation, books, and interactive environments.
- **[Personal Practice Notes](./notes/)**: Scratchpad for daily commands, diagnostics, and debugging cheat sheets.

---
> *"Show me your Git history, and I will tell you how you collaborate. In Data Science and AI, version control is the bridge between experimental chaos and reproducible intelligence."*
