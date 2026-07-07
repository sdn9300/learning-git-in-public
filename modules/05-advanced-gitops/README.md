# 🔴 Module 05: Advanced GitOps & Troubleshooting

This module focuses on the "black magic" of Git: rewriting history, rescuing lost commits, and debugging regressions.

## 🔑 Key Concepts to Practice
1. **Interactive Rebase**: Running `git rebase -i HEAD~N` to squash multiple commits into one clean commit, edit messages, or drop unnecessary steps.
2. **The Git Safety Net (Reflog)**: Using `git reflog` to see a history of all actions (even checkouts and rebases) and recover deleted commits.
3. **Git Bisect**: Running binary search on your commit history to find which specific commit introduced a bug (or model performance regression).

## 📝 Practice Exercises
- Create 3 small commits on a branch, then use `git rebase -i HEAD~3` to `squash` them into a single commit with a clean description.
- Delete a local branch that hasn't been merged, use `git reflog` to find its last commit hash, and recreate the branch.
- Simulate a bug regression in a python script and use `git bisect start`, `git bisect bad`, `git bisect good` to isolate the faulty commit.

## 📔 My Practice Log & Commands
*(Use this space to document advanced commands and solutions)*
- `git rebase -i` - Interactive rebase.
- `git reflog` - List all pointer updates.
- `git bisect` - Find the commit that introduced a bug.
