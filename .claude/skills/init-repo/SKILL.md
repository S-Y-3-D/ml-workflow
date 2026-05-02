---
name: init-repo
description: Use when a local git repo needs to be published to GitHub for the first time — creates the remote repo, sets origin, and pushes.
disable-model-invocation: true
---

Publish the local repo to GitHub using `gh repo create`.

The repo name comes from `$ARGUMENTS`. If `$ARGUMENTS` is empty, derive it from the current folder name:

```bash
basename "$(pwd)"
```

Then run:

```bash
gh repo create <name> --public --source=. --remote=origin --push
```

**Rules:**
- If `gh` is not authenticated, tell the user to run `gh auth login` and stop.
- If a remote named `origin` already exists, stop and tell the user — do not overwrite it.
- If the command succeeds, report the new repo URL from `gh`'s output.
- Do not create a private repo unless the user explicitly requests it.
