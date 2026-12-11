# math-for-ai

A learning journal: studying the mathematics of AI from scratch by writing code.
Every topic is tied to a concrete application, and every application is checked by tests that verify the math.

**Goal:** Build a small GPT from scratch and understand the math behind every line of it.

## Progress

| Step | Topic | Task | Issue | Status |
|---|---|---|---|---|
| 00 | Setup | Matrix multiplication: hand-written loop vs. NumPy | [#1](https://github.com/erecnn/math-for-ai/issues/1) | ⏳ |
| 01 | Linear algebra | Image compression with SVD | [#2](https://github.com/erecnn/math-for-ai/issues/2) | ⏳ |
| 01 | Linear algebra | PCA on MNIST, 2D visualization | [#3](https://github.com/erecnn/math-for-ai/issues/3) | ⏳ |
| 02 | Multivariable calculus | Autograd engine from scratch (micrograd), checked against PyTorch | [#4](https://github.com/erecnn/math-for-ai/issues/4) | ⏳ |
| 03 | Probability and statistics | Logistic regression derived from MLE | [#5](https://github.com/erecnn/math-for-ai/issues/5) | ⏳ |
| 03 | Probability and statistics | Softmax and sampling with temperature | [#6](https://github.com/erecnn/math-for-ai/issues/6) | ⏳ |
| 04 | Optimization | My own SGD, momentum and Adam, trained on MNIST | [#7](https://github.com/erecnn/math-for-ai/issues/7) | ⏳ |
| 05 | Information theory | Character-level language model and perplexity | [#8](https://github.com/erecnn/math-for-ai/issues/8) | ⏳ |
| 06 | Capstone | A small GPT from scratch | [#9](https://github.com/erecnn/math-for-ai/issues/9) | ⏳ |

Status: ⏳ not started · 🚧 in progress · ✅ done

## Workflow

1. Each task is a GitHub issue.
2. I write the solution.
3. Tests that verify the math are added (e.g. do my gradients match PyTorch's?).
4. A pull request is opened, reviewed and fixed.
5. It gets merged and marked ✅ in the table above.

## Use of AI in this repo

I write all the solutions myself. Claude (Anthropic) writes the tests that verify the math, reviews my code, and handles the repo scaffolding and README updates. Commits where Claude appears as a co-author (`Co-Authored-By`) are its work; solution commits are mine.

## Repository layout

Each step folder contains:
- `notes.md`: a summary of the topic in my own words
- `*.ipynb` / `*.py`: the implementations
- `tests/`: tests that verify the math

The `data/` folder holds data sets and is not pushed to GitHub.

## Setup

```bash
pip install -r requirements.txt
pytest
```

## Resources

- *Mathematics for Machine Learning*, Deisenroth, Faisal, Ong (free)
- 3Blue1Brown: Essence of Linear Algebra, Essence of Calculus, Neural Networks
- Andrej Karpathy: Neural Networks: Zero to Hero
- Gilbert Strang, MIT 18.06 Linear Algebra
