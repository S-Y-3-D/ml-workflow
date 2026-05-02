---
globs: ["notebooks/*.ipynb", "**/*.ipynb"]
---

# Notebook Conventions

- **One idea per cell.** Keep cells short and focused. Split a cell if it does more than one thing.
- **No training logic.** Notebooks are for analysis and visualization only. Training loops, model definitions, and data loading belong in Python scripts; notebooks call those scripts or load their saved outputs.
- **Relative paths only.** Never hardcode absolute paths. Use `Path("../data/...")` or paths relative to the notebook's location.
- **Before committing:** restart the kernel and run all cells top-to-bottom to confirm the notebook executes cleanly, then clear all outputs (`Cell → All Output → Clear`) so diffs stay readable and no large arrays are stored in version control.