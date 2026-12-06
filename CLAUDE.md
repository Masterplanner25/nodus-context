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

The language repo's `.venv` has this package installed editable. Run the whole suite and
ruff before pushing.

**CI** (`.github/workflows/ci.yml`, since 2026-12-06) runs one job, `test`, on every push
and PR. It installs `.[dev]` on Python 3.11 (the floor), runs ruff (pinned in CI; its
rules are stated in `pyproject.toml`, so a newer ruff cannot change the verdict) and
pytest, and runs pytest again on 3.12 and 3.13. It then installs `[tiktoken]` and runs
the suite again, checking that `count_tokens` matches tiktoken's own count. It builds
the wheel and sdist, runs `twine check`, and installs the wheel with no extras outside
the checkout, where it must work without tiktoken and fall back to the estimate.
`test` is the required status check on `main`, and the branch must be up to date with
`main`. The protection applies to admins too. Renaming the job means changing the
protection rule in the same change.

**`tiktoken` is not installed in that `.venv`,** so a local run only exercises the
estimate path. `tests/test_budget.py::test_count_tokens_falls_back_to_estimate` is the
only test of `count_tokens`; CI's `[tiktoken]` step is what checks the tiktoken
branch. To check it locally, install the extra into a separate venv rather than into
the language's `.venv`.

## Rules

- **`estimate_tokens` is ~4 characters per token** (`max(1, chars // 4)`), not a word
  count (the module docstring in `__init__.py` still calls it one). Budgets
  built on it are approximate; do not describe them as exact.
- `count_tokens` falls back to the estimate only on `ImportError`. An unknown `model`
  falls back to `cl100k_base`, silently.
- **`ContextWindow.add()` refuses rather than compacts.** It returns `False` and drops
  nothing in when the message would overflow; compaction happens only when the caller
  runs `compact(strategy)`. `add_force()` charges past the budget.
- **Code against `nodus_context/`, and run an example before documenting it.** Until
  2026-12-05 the README and the 0.1.0 CHANGELOG described `add(role, content)`,
  `reserve_tokens`, `compaction_strategy=`, `head_count` / `tail_count` and automatic
  compaction at 0.85, none of which ever existed; five of seven README blocks failed.

## Version: one place

`pyproject.toml` (`version =`). There is no `__version__` in the package. The README's
**Status** line and `llms.txt` repeat it in prose.

## Release

Published on PyPI. 0.1.1 is the first release with a git tag and a GitHub release;
0.1.0 was PyPI-only, and `CHANGELOG.md` links it to its PyPI page.

1. `CHANGELOG.md` `[Unreleased]` → `[X.Y.Z] - date`; bump `pyproject.toml`, the README
   Status line and `llms.txt`.
2. Run the suite. PR to `main` and merge it (`main` requires a PR).
3. Clear `dist/` (it holds older builds), then `python -m build` from a clean tree and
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
