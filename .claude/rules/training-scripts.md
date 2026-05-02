---
globs: ["train*.py", "**/train*.py"]
---

# Training Script Conventions

- **Seed everything.** Set seeds for `random`, `numpy`, and `torch` (and `torch.cuda` if using GPU) at the top of the script, before any data loading or model initialization.
- **Hyperparameters via argparse or config file.** No magic numbers in the training loop. Every tunable value — learning rate, batch size, epochs, model dims — must come from CLI args or a config dict/file.
- **Log all hyperparameters to W&B at run start.** Call `wandb.init(config=vars(args))` (or equivalent) so every run's config is captured. Never log hyperparameters only to stdout.
- **Step-namespaced metric keys.** Use `train/` and `val/` prefixes: `wandb.log({"train/loss": ..., "val/loss": ..., "val/acc": ...}, step=step)`. Keeps the W&B dashboard charts cleanly separated.
- **Relative paths only.** Derive all file paths from `Path(__file__).parent` or relative to the working directory. No hardcoded absolute paths.
