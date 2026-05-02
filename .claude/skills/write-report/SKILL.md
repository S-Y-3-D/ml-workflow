---
name: write-report
description: Reads experiment configs and results, writes a markdown summary in results-first style
disable-model-invocation: true
---

Write a markdown experiment report for $ARGUMENTS (experiment name or path). If no argument is given, report on the current directory or the most recently modified experiment folder.

Follow these steps:

1. Locate the experiment folder. Read `config.yaml` (or equivalent config file) to extract hyperparameters.
2. Look for results: check `results/`, `outputs/`, `*.log`, `notes.md`, any CSV/JSON results files, and W&B run summaries if available (`wandb/` directory or via `wandb.Api()` if a run ID is present).
3. Write a markdown report to `report.md` inside the experiment folder using this structure:

```markdown
# <Experiment Name> — Report

## Results

<Lead with the numbers. State the best val metric achieved, at what epoch, and how it compares to baseline or previous run if known.>

| Metric | Value |
|--------|-------|
| val/loss | ... |
| val/acc  | ... |

## What Was Tried

<Describe the setup concisely: model, dataset, key hyperparameters. One short paragraph.>

| Hyperparameter | Value |
|----------------|-------|
| lr | ... |
| epochs | ... |
| batch_size | ... |
| seed | ... |

## What the Numbers Show

<Interpret the results. Did it improve? Where did it plateau or fail? Any surprising behaviour?>

## Next Steps

<Concrete, prioritised list of what to try next based on the results.>
- 
- 
```

4. Print the path to the written report.

Write in direct, factual prose. No hedging language. If data is missing, say "not available" in the relevant cell rather than omitting the section.
