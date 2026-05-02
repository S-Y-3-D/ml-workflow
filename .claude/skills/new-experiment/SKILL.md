---
name: new-experiment
description: Scaffolds a new ML experiment folder with config.yaml, train.py wired to W&B, and an exploration notebook
disable-model-invocation: true
argument-hint: <experiment-name>
---

Scaffold a new experiment folder named $ARGUMENTS.
/
Create the following three files inside a directory called `$ARGUMENTS/`:

**`$ARGUMENTS/config.yaml`**
```yaml
lr: 1e-3
epochs: 50
batch_size: 32
seed: 42
```

**`$ARGUMENTS/train.py`**
```python
import argparse
import random
from pathlib import Path

import numpy as np
import torch
import wandb
import yaml


def seed_everything(seed: int):
    random.seed(seed)
    np.random.seed(seed)
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)


def parse_args():
    parser = argparse.ArgumentParser()
    parser.add_argument("--config", type=Path, default=Path(__file__).parent / "config.yaml")
    parser.add_argument("--lr", type=float)
    parser.add_argument("--epochs", type=int)
    parser.add_argument("--batch_size", type=int)
    parser.add_argument("--seed", type=int)
    return parser.parse_args()


def main():
    args = parse_args()

    with open(args.config) as f:
        cfg = yaml.safe_load(f)

    # CLI args override config file
    for key in ("lr", "epochs", "batch_size", "seed"):
        if getattr(args, key) is not None:
            cfg[key] = getattr(args, key)

    seed_everything(cfg["seed"])

    wandb.init(
        project="$ARGUMENTS",
        config=cfg,
    )
    cfg = wandb.config

    # Training loop
    for epoch in range(cfg.epochs):
        train_loss = 0.0  # replace with real value
        val_loss = 0.0    # replace with real value
        val_acc = 0.0     # replace with real value

        wandb.log({
            "train/loss": train_loss,
            "val/loss": val_loss,
            "val/acc": val_acc,
        }, step=epoch)

    wandb.finish()


if __name__ == "__main__":
    main()
```

**`$ARGUMENTS/explore.ipynb`** — a minimal notebook with three cells:
1. A markdown cell: `# $ARGUMENTS — Exploration`
2. A code cell with standard imports: `import numpy as np`, `import matplotlib.pyplot as plt`, `import wandb`
3. An empty code cell for analysis

Use the Write tool to create all three files. After writing, print the paths created.
