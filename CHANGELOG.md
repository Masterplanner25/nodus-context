# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [0.1.1] — 2026-12-06

A patch: two fixes (#3, #4), `py.typed`, and packaging metadata. The first release
with a git tag and a GitHub release; 0.1.0 was published to PyPI only.

### Added

- **`py.typed`**: the package's annotations are visible to type checkers. The
  wheel ships the marker, and CI checks that it does.

### Changed

- Packaging metadata: an SPDX `license = "MIT"` expression with `license-files`,
  keywords, classifiers (Python 3.11 to 3.13, which CI tests; `Typing :: Typed`),
  and Changelog and Issues links on PyPI. 0.1.0 declared no classifiers.

### Fixed

- **`ContextWindow.guard_tool_results(keep_last=0)` dropped nothing** (#3). The drop
  set was `result_indices[:-keep_last]`, which is empty at 0, so every tool block
  stayed and 0 tokens were freed. It now drops every `tool_result` and its matching
  `tool_use`, as `DropToolInternalsStrategy(keep_last_pairs=0)` already did. A
  negative `keep_last` now counts as 0, as it does for the strategy; it used to slice
  from the wrong end and drop only the oldest results.

- **`SummarizeStrategy`'s placeholder reported "approximately 0 tokens"** (#4) for
  messages whose `token_count` was never set: it summed `token_count or 0`, where
  the window estimates. Both now ask one helper (`token_count` if set, else
  `estimate_tokens(content)`), so three summarized 1,000-character messages report
  about 750 tokens instead of 0. The package and `estimate_tokens` docstrings called the
  estimate a word count; it divides characters by 4, and now says so.

---

## [0.1.0] — 2026-05-30

Initial release.

### Added

- **`ContextMessage`** — message record. Fields: `role`, `content`,
  `token_count`, `message_id`. Role constants: `ROLE_USER`, `ROLE_ASSISTANT`, `ROLE_SYSTEM`,
  `ROLE_TOOL_USE`, `ROLE_TOOL_RESULT`, `ROLE_THINKING`.

- **`ContextBudget`** — token budget with utilization and overflow tracking.
  `max_tokens`, `warning_threshold` (0.8), `current_usage`; `remaining`,
  `utilization`, `is_warning`, `is_full`; `would_overflow(n)`, `charge(n)`,
  `release(n)`, `reset()`.

- **`ContextWindow(budget)`** — message list with budget enforcement.
  `add(message)` (returns `False` rather than overflow), `add_force(message)`,
  `messages()`, `snapshot()`, `budget()`, `compact(strategy)`,
  `guard_tool_results(keep_last=3)`. Nothing compacts automatically.

- **`estimate_tokens(text)`** — ~4 characters per token estimate.
  No dependencies.

- **`count_tokens(text)`** — uses `tiktoken` if installed, falls back to
  `estimate_tokens`. Requires `nodus-context[tiktoken]` for accuracy.

- **`CompactionStrategy`** — protocol: `compact(messages) -> list[ContextMessage]`.

- **`DropToolInternalsStrategy(keep_last_pairs=1)`** — removes intermediate
  `tool_use` / `tool_result` pairs, keeping the last `keep_last_pairs` pairs.

- **`SummarizeStrategy(keep_first=2, keep_last=10, summary_fn=None)`** — keeps
  the first and last messages; replaces the middle with a single summary
  message produced by `summary_fn`, or a placeholder.

*(This entry was corrected on 2026-12-05 against the 0.1.0 code, which the
current modules still match. It had described `reserve_tokens`, `add(role,
content)`, `add_raw`, automatic compaction at a 0.85 `compaction_threshold`,
and `head_count` / `tail_count`, none of which existed.)*

- **29 tests** across three test files (budget, strategies, window).

- **No required dependencies** — pure stdlib. Optional `[tiktoken]` extra for
  accurate token counting.

[0.1.1]: https://github.com/Masterplanner25/nodus-context/releases/tag/v0.1.1
[0.1.0]: https://pypi.org/project/nodus-context/0.1.0/
