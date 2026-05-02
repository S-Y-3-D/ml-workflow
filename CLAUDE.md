# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment

Solo ML researcher. Windows 11 machine running Claude Code. Python with `pip` or `uv` for package management. Weights & Biases (W&B) for experiment tracking. Training runs locally (CPU/GPU) and on remote GPU servers over SSH.

## Commands

- Run a script: `python <script>.py`
- Run a notebook non-interactively: `jupyter nbconvert --to notebook --execute <notebook>.ipynb`
- Install deps: `pip install -r requirements.txt` (or `uv pip install -r requirements.txt` if uv is present)
- Sync to remote GPU server: `rsync -avz --exclude '.git' . <user>@<host>:<remote_path>/`
- Run on remote: `ssh <user>@<host> "cd <remote_path> && python train.py"`
- W&B login: `wandb login` (uses `WANDB_API_KEY` env var if set)

## Workflow Preferences

The user finds experiment setup, git commits, and report writing tedious. Proactively handle these:

**Experiments:** When writing or modifying training scripts, wire up W&B logging automatically — `wandb.init(project=..., config=...)`, log metrics each step, and log final summary metrics. Use `argparse` or a config dict so hyperparameters are captured in the W&B run config, not hardcoded.

**Git:** After completing a meaningful unit of work (new experiment, bug fix, refactor), offer to stage and commit with a descriptive message. Don't wait to be asked. Commit messages should name what changed and why (e.g. `add cosine LR schedule, improves val loss ~0.3`).

**Reports:** When asked to summarize results, write in a direct, results-first style: what was tried, what the numbers showed, what to do next. Pull W&B run data from `wandb.Api()` if needed rather than asking the user to copy-paste metrics.

## Architecture

This is a solo ML research workspace. Code lives in a mix of Python scripts (training, preprocessing, evaluation) and Jupyter notebooks (exploration, visualization, result analysis).

**Typical experiment structure:**
- `train.py` — main training loop, accepts CLI args or a config file
- `data.py` / `dataset.py` — dataset loading and transforms
- `model.py` — model definition
- `eval.py` — standalone evaluation script
- `notebooks/` — exploratory and result notebooks
- `configs/` — YAML/JSON experiment configs (if present)

**Remote training:** Scripts run unchanged on remote GPU servers via SSH/rsync. Avoid hardcoded local paths — use relative paths or a `ROOT` variable derived from `Path(__file__).parent`.

**Experiment tracking:** W&B is the single source of truth for metrics. When adding logging, prefer `wandb.log({"train/loss": ..., "val/acc": ...})` with step-namespaced keys. Tag runs meaningfully (`wandb.init(tags=[...])`).

**Notebooks:** Keep notebooks focused on analysis, not training logic. Heavy computation belongs in scripts; notebooks call scripts or load their outputs.
