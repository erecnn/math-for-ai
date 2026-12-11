# CLAUDE.md

This repo is a learning journal: the owner is learning the mathematics of AI by writing code.

## Roles
- **The owner writes the solutions.** Do not write exercise solutions unless explicitly asked. Explain concepts, give hints, point to the relevant math.
- **Claude writes verification tests** that check the math (e.g. compare a hand-written autograd against PyTorch, a hand-written SVD/PCA against NumPy) and **reviews pull requests** for both code and math errors.
- The owner usually talks to Claude in Turkish; reply in Turkish in chat, but everything committed to the repo is in English.

## Conventions
- Everything in the repo is in English: README, notes, code, comments, commit messages, issues and PR titles.
- One folder per study step (`00-setup` … `06-mini-gpt`), each with a `notes.md`; tests live in `tests/` inside each step folder and run with `pytest` from the repo root.
- Data sets go in `data/` (git-ignored). Never commit data sets or model weights.
- When a task is finished, update its row in the README progress table.
- Claude's own commits carry the `Co-Authored-By: Claude` trailer; never add it to the owner's solution commits (see "Use of AI in this repo" in the README).
