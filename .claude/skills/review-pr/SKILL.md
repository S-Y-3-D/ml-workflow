---
name: review-pr
description: Use when a PR is open and needs review before merging. Delegates to the pr-reviewer subagent and returns a structured, severity-rated report.
disable-model-invocation: true
---

Dispatch the `pr-reviewer` subagent to review the current PR.

```
Agent(pr-reviewer): Review the current open PR. Fetch the diff with gh CLI, read the changed files for context, and return a structured findings table with severity ratings (Critical / Major / Minor / Info) covering code quality, security, and ML-specific issues (hardcoded paths, missing seeds, missing W&B logging).
```

Return the subagent's full report to the user without summarizing or trimming it.
