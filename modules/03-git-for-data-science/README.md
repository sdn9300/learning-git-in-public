# 🔵 Module 03: Git for Data Science & MLOps

This module focuses on applying Git to ML workflows, managing notebooks, and avoiding committing huge binary files.

## 🔑 Key Concepts to Practice
1. **Jupyter Notebook Diffing**: Configuring `nbdime` to view clean notebook diffs without JSON metadata noise.
2. **Ignoring Large Files**: Properly setting up `.gitignore` for data (`.csv`, `.parquet`) and weights (`.h5`, `.pt`).
3. **Data & Model Versioning Concept**: Understanding how Git LFS (Large File Storage) and DVC (Data Version Control) integrate with Git.

## 📝 Practice Exercises
- Install `nbdime` in your local python environment: `pip install nbdime`.
- Configure git integration: `nbdime config-git --enable`.
- Check `.gitattributes` to verify `*.ipynb` is bound to the `ipynb` diff driver.
- Create a test python environment, initialize a `.gitignore`, and try adding a `.csv` file. Verify Git ignores it.

## 📔 My Practice Log & Commands
*(Use this space to document your notes and tool setups)*
