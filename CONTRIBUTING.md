# Contributing to nodus-context

## Setup

```bash
git clone https://github.com/Masterplanner25/nodus-context.git
cd nodus-context
pip install -e ".[dev]" ruff==0.17.6
```

Without the `[tiktoken]` extra, `count_tokens` uses the ~4-characters-per-token
estimate. To test the tiktoken path too, install `".[dev,tiktoken]"`.

## Running tests and lint

```bash
pytest tests/ -q
ruff check .
```

## Code style

- Python 3.11+
- No required external dependencies (stdlib only; tiktoken is optional)
- Type hints on all public functions (the package ships `py.typed`)
- `CompactionStrategy` is a protocol: new strategies satisfy it by
  structure, not inheritance

## Behaviour to keep

- **`ContextWindow.add()` refuses rather than compacts.** It returns `False` and adds
  nothing when the message would overflow the budget; compaction happens only when the
  caller runs `compact(strategy)`. `add_force()` charges past the budget.
- **`estimate_tokens` is an estimate**: `chars // 4`, at least 1 for non-empty content
  and 0 for empty. Do not describe a budget built on it as exact.
- **Run an example before documenting it.** The 0.1.0 README described methods and
  parameters that never existed.

## Submitting changes

`main` is protected. Every change goes through a pull request, including the
maintainer's.

1. Fork the repo, or create a branch from `main`.
2. Add tests for any new behaviour, and run a new negative test against the unfixed
   code to see it fail.
3. Add an entry under `## [Unreleased]` in `CHANGELOG.md`, in the same PR.
4. Open a pull request saying what changes and why.
5. CI (`.github/workflows/ci.yml`) runs the `test` job. It runs ruff and pytest on
   Python 3.11, pytest on 3.12 and 3.13, and pytest again with `[tiktoken]`. It then
   builds the wheel and sdist, checks them with `twine check`, and imports the installed
   wheel without extras. The PR can merge only when `test` passes and the branch is up
   to date with `main`. Use "Update branch" on the PR if it falls behind.
