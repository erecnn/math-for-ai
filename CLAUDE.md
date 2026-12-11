# CLAUDE.md

This repo is a learning journal: the owner is learning the mathematics of AI by writing code.

## Roles
- **The owner writes the solutions.** Do not write exercise solutions unless explicitly asked. Explain concepts, give hints, point to the relevant math.
- **Claude writes verification tests** that check the math (e.g. compare a hand-written autograd against PyTorch, a hand-written SVD/PCA against NumPy) and **reviews pull requests** for both code and math errors.

## Conventions
- Notes (`notlar.md`) and README are in Turkish; code, comments, commit messages and PR titles are in English.
- One folder per study step (`00-ortam` … `06-mini-gpt`); tests live in `tests/` inside each step folder and run with `pytest` from the repo root.
- Data sets go in `data/` (git-ignored). Never commit data sets or model weights.
- When a task is finished, update its row in the README progress table.
