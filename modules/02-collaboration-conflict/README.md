# 🟡 Module 02: Collaborative Git & Conflict Resolution

Learn how to work with diverging histories, remotes, and resolve merge conflicts cleanly.

## 🔑 Key Concepts to Practice
1. **Remotes**: Understanding `origin`, `git fetch`, `git pull`, and `git push`.
2. **Merge vs Rebase**:
   - `git merge`: Preserves true chronological history, creates a merge commit.
   - `git rebase`: Rewrites history by placing local commits on top of target branch commits. Produces linear history.
3. **Merge Conflicts**: Reading conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) and resolving them.
4. **Stashing**: Saving incomplete work temporarily with `git stash` and recovering it with `git stash pop`.
5. **Cherry-picking**: Selecting a single commit from another branch using `git cherry-pick`.

## 📝 Practice Exercises
- Create two branches from `main` that modify the same line in a file.
- Merge one branch into `main` (fast-forward).
- Try to merge the second branch, observe the merge conflict, and resolve it using your editor.
- Practice stashing changes while in the middle of editing, switching branches, returning, and popping the stash.

## 📔 My Practice Log & Commands
*(Use this space to document commands you ran and your notes)*
- `git remote -v` - Show remote repositories.
- `git fetch` - Download objects/refs from remote without merging.
- `git pull` - Fetch and immediately merge remote changes.
- `git stash` - Temporarily save changes.
- `git cherry-pick <commit-hash>` - Apply changes from an existing commit to current branch.
