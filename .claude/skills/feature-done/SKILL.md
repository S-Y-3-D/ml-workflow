---
name: feature-done
description: Use when a feature is complete and ready to ship — creates a branch, commits all staged changes with a descriptive message, pushes, and opens a PR on GitHub.
disable-model-invocation: true
---

Wrap up a completed feature by branching, committing, pushing, and opening a PR.

The feature name comes from `$ARGUMENTS` (e.g. `/feature-done add-cosine-schedule`).

Follow these steps in order:

1. **Inspect changes** — run these in parallel:
   - `git diff --stat HEAD` to see which files changed and how much
   - `git status` to catch untracked files
   - `git log --oneline -5` to understand the recent commit style used in this repo

2. **Create and switch to the feature branch:**
   ```
   git checkout -b feature/$ARGUMENTS
   ```

3. **Stage all changes:**
   ```
   git add -A
   ```

4. **Write a descriptive commit message** based on what you saw in step 1:
   - Subject line (≤72 chars): describe the *what and why*, not "add files" — e.g. `add cosine LR schedule to reduce val loss oscillation`
   - Optional body: bullet points with key details (metric deltas, config changes, known limitations)
   - Match the tense and style seen in `git log`

5. **Commit:**
   ```
   git commit -m "<subject>" -m "<body if any>"
   ```

6. **Push the branch:**
   ```
   git push -u origin feature/$ARGUMENTS
   ```

7. **Open a PR** using the `gh` CLI:
   ```
   gh pr create \
     --title "<concise title matching commit subject>" \
     --body "$(cat <<'EOF'
   ## Summary
   - <bullet 1>
   - <bullet 2>

   ## Changes
   - <changed files / modules and what they do>

   ## Test plan
   - [ ] <manual or automated check>
   EOF
   )"
   ```
   - Keep the PR title under 70 characters
   - The body Summary should restate *why* this change exists
   - The Changes section lists the key files touched
   - The Test plan should list concrete steps to verify correctness

8. **Report back** with the PR URL so the user can review it.

**Rules:**
- Never force-push or use `--no-verify`
- If `gh` is not authenticated, tell the user to run `gh auth login` and stop
- If the branch already exists, stop and ask the user whether to reuse or rename it
- Never push directly to `main` or `master`
