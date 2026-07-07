# 🟢 Module 01: Core Fundamentals

This module covers the base mechanics of Git: the staging area, commit anatomy, and basic branching.

## 🔑 Key Concepts to Practice
1. **The Three Trees**: Working Directory ➔ Staging Area (Index) ➔ Commit History (HEAD).
2. **Making Commits**: Using `git add` and `git commit -m`.
3. **Inspecting State**: Running `git status`, `git diff`, and `git log --oneline --graph`.
4. **Basic Branching**: Creating branches, switching with `git switch` or `git checkout`, and fast-forward merging.

## 📝 Practice Exercises
- Create a practice text file in `practice/` directory.
- Stage and commit it.
- Modify the file, check the differences using `git diff`, stage the change, and check `git diff --staged`.
- Create a feature branch, make a commit, switch back to `main`, and merge the feature branch.

## 📔 My Practice Log & Commands
*(Use this space to document commands you ran, problems you solved, and lessons learned!)*
- `git init` - Initialize a repository.
- `git status` - Check what changes are currently staged or untracked.
- `git add <file>` - Move changes to the Staging area.
- `git commit -m "message"` - Record staging area snapshot into commit history.
