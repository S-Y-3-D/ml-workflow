---
name: commit-run
description: Stages all changes, writes a descriptive git commit message based on what changed, and pushes
disable-model-invocation: true
---

Stage all changes and commit with a descriptive message based on what actually changed.

Follow these steps:

1. Run `git diff --stat HEAD` and `git status` to see what files changed.
2. Read any changed config files (e.g. `config.yaml`, `*.yaml`, `*.json`) to identify hyperparameter changes.
3. Look for any results files, logs, or W&B run notes if present (e.g. `results/`, `outputs/`, `*.log`, `notes.md`).
4. Run `git add -A` to stage everything.
5. Write a commit message using this format:
   - Subject line (≤72 chars): name what changed — e.g. `increase lr 1e-3→3e-3, add cosine schedule`
   - Optional body (if there are metrics or notes worth recording): bullet points with what the numbers showed or what was observed.
6. Commit with that message, then run `git push`.

The message should be factual and specific. Avoid vague subjects like "update experiment" or "training changes". If there are metric improvements, include the delta (e.g. `val/loss 0.42→0.38`). If the changes are purely exploratory with no results yet, say so briefly.
