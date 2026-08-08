# 3D-printed parts store

<!-- Read when: orienting, or before running anything. Changes: when structure or setup changes. -->

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vak-sah/test_template/blob/main/command_center.ipynb)

A Colab notebook that scrapes public 3D-model sources into a clean parts catalog, and a static
storefront that sells from it — free hosting, no server, no domain.

## Running it

`command_center.ipynb` is the workspace: features get built there, in as many cells as it takes
to see them working, and move into `src/` once they've settled. Click the badge and run top to
bottom on a fresh runtime.

The **config cell** runs first and holds every knob, each with the alternatives weighed and the
reason the current value won. It is the only thing you edit — setup below it just acts on those
values, mounting Drive, cloning the repo so `src/` imports, installing deps.

To keep notebook edits, use Colab's **Save in GitHub** button; that click is the commit, no PR
step. Run output is stripped automatically on push, so it never reaches git. Save before handing
back to the agent, so it works from your current notebook.

First save asks you to **Authorize googlecolab** — OAuth, nothing to store, and it may re-prompt
later. If the notebook looks stale after the agent changed it, reopen the link or append
`?flush_cache=true`. Tests are `pytest -q` from the repo root — no Drive, no network, no GPU, so
the same command works in CI, a terminal, or a cell.

## Layout

```
command_center.ipynb   the workspace — setup, config cell, features being built, output
src/pipeline/          the archive: settled logic, one module per feature, docstring at the top
tests/                 all tests. never in a notebook cell
pyproject.toml         pytest config only — makes src/ importable. not packaging
.github/workflows/     CI: runs the tests, and strips notebook output, on every push
.gitignore             keeps data, weights, caches, outputs and credentials out of git
LICENSE                Apache 2.0
README.md              this file: what, how to run, what's where, how it flows
STATE.md               what's done, what's in progress, what's next
PLAYBOOK.md            environment quirks, manual setup, solved problems, dead ends
AGENTS.md              how agents and the user work in this repo
CLAUDE.md              points Claude Code at AGENTS.md
```

Data, weights, outputs and credentials are **not** in this repo — they live under the Drive
root set in the notebook's config cell, which is the only place that path appears.

## Pipeline

<!-- input → each stage → output. one line per stage, naming the module that owns it. -->

Nothing real yet — `src/pipeline/stub.py` is a passthrough that proves the wiring works. The
first stage replaces it.
