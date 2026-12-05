# nodus-context — Claude instructions

## What this is, and where it sits

LLM context-window management: `ContextBudget` (token budget and utilization),
`ContextWindow` (`add`, `compact`, `guard_tool_results`), and two compaction
strategies, `DropToolInternalsStrategy` and `SummarizeStrategy`. Pure stdlib; the
`[tiktoken]` extra makes `count_tokens` exact. Published to **PyPI** as `nodus-context`.

It is a standalone package in the Nodus ecosystem (OpenClaw-derived group, see
`docs/ecosystem/README.md` in `C:\dev\Coding Language`). It does **not** depend on
`nodus-lang` and is **not** a registered dependent (absent from
`tools/nodus_lang_dependents.json` there). No other first-party package declares or
imports it as of 2026-12-05.

## Running and testing

```powershell
cd C:\dev\nodus-context
& "C:/dev/Coding Language/.venv/Scripts/python.exe" -m pytest -q
```

The language repo's `.venv` has this package installed editable. **There is no CI in
this repo**: a local run is the only check before merge. Ruff is not configured here and
`ruff check .` reports unused imports (`message.py`, `strategies.py`, a test).

**`tiktoken` is not installed in that `.venv`,** so a local run only exercises the
estimate path. `tests/test_budget.py::test_count_tokens_falls_back_to_estimate` is the
only test of `count_tokens`, and nothing tests the tiktoken branch. To check it, install
the extra into a separate venv rather than into the language's `.venv`.

## Rules

- **`estimate_tokens` is ~4 characters per token** (`max(1, chars // 4)`), not a word
  count, whatever the README's opening paragraph and the CHANGELOG call it. Budgets
  built on it are approximate; do not describe them as exact.
- `count_tokens` falls back to the estimate only on `ImportError`. An unknown `model`
  falls back to `cl100k_base`, silently.
- **`ContextWindow.add()` refuses rather than compacts.** It returns `False` and drops
  nothing in when the message would overflow; compaction happens only when the caller
  runs `compact(strategy)`. `add_force()` charges past the budget.
- **The README and the 0.1.0 CHANGELOG describe an API the code does not have**
  (checked 2026-12-05 by running the README's blocks; five of seven fail). The code has
  `ContextWindow(budget)` and `add(message: ContextMessage)`, not `add(role, content)`
  or a `compaction_strategy=` argument; `ContextBudget(max_tokens, warning_threshold=0.8,
  current_usage=0)`, not `reserve_tokens`; `DropToolInternalsStrategy(keep_last_pairs)`;
  `SummarizeStrategy(keep_first, keep_last, summary_fn)`, not `head_count` /
  `tail_count`. There is no automatic compaction at a 0.85 threshold. Code against
  `nodus_context/`, and run an example before documenting it.

## Version: one place

`pyproject.toml` (`version =`). There is no `__version__` in the package. The README's
**Status** line and `llms.txt` repeat it in prose.

`llms.txt` still says "v0.1.0 — prepared, not yet published"; 0.1.0 has been on PyPI
since 2026-06-03.

## Release

Published on PyPI (0.1.0). There is **no git tag and no GitHub release** for 0.1.0,
although `CHANGELOG.md` links to `releases/tag/v0.1.0`.

1. `CHANGELOG.md` `[Unreleased]` → `[X.Y.Z] - date`; bump `pyproject.toml`, the README
   Status line and `llms.txt`.
2. Run the suite. PR to `main` and merge it (`main` requires a PR).
3. Clear `dist/` (it holds the 0.1.0 build), then `python -m build` from a clean tree and
   `python -m twine check dist/*`.
4. `python -m twine upload dist/*` (account-scoped token in `~/.pypirc`).
   **Never write a token into any file in any repo.**
5. Tag `vX.Y.Z` and create the GitHub release **only after** the upload succeeds.
6. `pip install nodus-context==X.Y.Z` in a fresh venv to confirm. PyPI's JSON API and
   simple index lag for minutes after an upload; that is not a failed upload.

## Repo mechanics

- **Default branch is `main`.** Branch, PR, the user merges. Commit with the
  `Co-Authored-By: Claude <model you are running> <noreply@anthropic.com>` trailer.
- A commit or PR body with `fix`/`close`/`resolve` before `#N` closes issue N on merge,
  even after "not". Only use them for issues the change resolves.
- `CHANGELOG.md` entries go in `[Unreleased]` in the same PR as the change.
- `Session Handoff Summary.md` at the root is gitignored: local notes on where work
  stopped, replaced each session, never committed.
- Write files containing backslashes with the editor tools, not shell heredocs.
