# nodus-context

**LLM context window management: token budget, compaction strategies, and
tool result guards for AI systems.**

Keeps agent conversations within finite LLM context windows without manual
message pruning. No required external dependencies — token counting uses a
~4-characters-per-token estimate by default; install `tiktoken` for accurate counts.

> **Status:** v0.1.1 — published on [PyPI](https://pypi.org/project/nodus-context/).

---

## Install

```bash
pip install nodus-context

# With accurate tiktoken-based token counting:
pip install "nodus-context[tiktoken]"
```

---

## What it provides

| Component | Purpose |
|---|---|
| `ContextBudget` | Token budget with utilization tracking and overflow detection |
| `ContextMessage` | Message record (`role`, `content`, `token_count`, `message_id`) |
| `ContextWindow` | Message list that refuses to overflow its budget; compacts on request |
| `DropToolInternalsStrategy` | Remove intermediate tool calls, keep final pairs |
| `SummarizeStrategy` | Keep head + tail, replace middle with a summary message |
| `estimate_tokens` / `count_tokens` | ~4 chars/token estimate, or tiktoken-accurate counting |

---

## Quick start

```python
from nodus_context import (
    ContextBudget, ContextMessage, ContextWindow,
    ROLE_ASSISTANT, ROLE_SYSTEM, ROLE_USER,
)

budget = ContextBudget(max_tokens=8192)
window = ContextWindow(budget)

window.add_force(ContextMessage(ROLE_SYSTEM, "You are a helpful assistant."))
window.add(ContextMessage(ROLE_USER, "What is the capital of France?"))       # True
window.add(ContextMessage(ROLE_ASSISTANT, "The capital of France is Paris."))  # True

messages = window.messages()   # list of ContextMessage
print(f"Using {budget.current_usage}/{budget.max_tokens} tokens")
# Using 21/8192 tokens
```

---

## ContextBudget

```python
from nodus_context import ContextBudget

budget = ContextBudget(max_tokens=4096, warning_threshold=0.8)  # current_usage=0
budget.charge(3500)            # record token usage
budget.remaining               # 596
budget.utilization             # 0.854... (can exceed 1.0)
budget.is_warning              # True: utilization >= warning_threshold
budget.is_full                 # False: current_usage >= max_tokens
budget.would_overflow(600)     # True: 3500 + 600 > 4096
budget.release(500)            # current_usage -> 3000 (clamped at 0)
budget.reset()                 # current_usage -> 0
```

---

## ContextWindow

`ContextWindow(budget)` holds `ContextMessage` objects and charges each one's
tokens to the budget. A message without a `token_count` gets one from
`estimate_tokens`.

```python
from nodus_context import ContextWindow, ContextBudget, ContextMessage, ROLE_USER

window = ContextWindow(ContextBudget(max_tokens=50))

window.add(ContextMessage(ROLE_USER, "x" * 400))    # False: would overflow, not added
window.add_force(ContextMessage(ROLE_USER, "x" * 400))  # added anyway, charged 100
window.budget().is_full                             # True
len(window)                                         # 1
window.messages()                                   # live list (do not mutate)
window.snapshot()                                   # shallow copy
```

**Nothing compacts automatically.** `add()` refuses a message that would overflow
the budget (returns `False`) and leaves compaction to you:

```python
from nodus_context import (
    ContextBudget, ContextMessage, ContextWindow, DropToolInternalsStrategy,
    ROLE_ASSISTANT, ROLE_TOOL_RESULT, ROLE_TOOL_USE, ROLE_USER,
)

window = ContextWindow(ContextBudget(max_tokens=1000))
window.add(ContextMessage(ROLE_USER, "q"))
for i in range(3):
    window.add(ContextMessage(ROLE_TOOL_USE, "call", message_id=f"t{i}"))
    window.add(ContextMessage(ROLE_TOOL_RESULT, "r" * 40, message_id=f"t{i}"))
window.add(ContextMessage(ROLE_ASSISTANT, "done"))

freed = window.compact(DropToolInternalsStrategy(keep_last_pairs=1))
print(freed, [m.role for m in window.messages()])
# 22 ['user', 'tool_use', 'tool_result', 'assistant']
```

`compact(strategy)` returns the tokens freed and recomputes the budget's
`current_usage` from the surviving messages. `guard_tool_results(keep_last=3)`
drops all but the newest `keep_last` `tool_result` messages, plus each dropped
result's `tool_use` when their `message_id`s match, and returns the tokens freed.

---

## Compaction strategies

### DropToolInternalsStrategy

Removes `tool_use` / `tool_result` messages except the final
`keep_last_pairs` pairs (default 1). Every other role is kept. No LLM call.

```python
from nodus_context import DropToolInternalsStrategy
strategy = DropToolInternalsStrategy(keep_last_pairs=1)
```

### SummarizeStrategy

Keeps the first `keep_first` (default 2) and last `keep_last` (default 10)
messages and replaces everything in between with a single `assistant` message.

```python
from nodus_context import SummarizeStrategy
strategy = SummarizeStrategy(
    keep_first=1,
    keep_last=3,
    summary_fn=lambda msgs: f"Summary of {len(msgs)} messages.",
)
```

`summary_fn` can call an LLM: any callable that takes a list of
`ContextMessage` and returns a string. Without one, the middle is replaced by a
placeholder, `[N earlier messages summarized — approximately T tokens]`, where `T`
sums the dropped messages' `token_count` (messages that never went through a
`ContextWindow` have none, and count as 0).

---

## Token counting

```python
from nodus_context import estimate_tokens, count_tokens

estimate_tokens("Hello, world!")   # 3: ~4 characters per token, no dependency
count_tokens("Hello, world!")      # tiktoken if installed, else the estimate
count_tokens("Hello", model="gpt-4o")  # unknown model names fall back to cl100k_base
```

Install `nodus-context[tiktoken]` for accurate counts.

---

## Role constants

```python
from nodus_context import (
    ROLE_USER, ROLE_ASSISTANT, ROLE_SYSTEM,
    ROLE_TOOL_USE, ROLE_TOOL_RESULT, ROLE_THINKING,
)
```

---

## Design

- **No required dependencies.** Token estimation uses `~4 chars per token`
  heuristic. Accurate counting requires `tiktoken` (optional extra).
- **Protocol-based strategies.** Any object with a
  `compact(messages) -> list[ContextMessage]` method satisfies
  `CompactionStrategy` — no inheritance needed.

---

## Development

```bash
pip install -e ".[dev]"
pytest tests/ -q
```

---

## License

MIT — see [LICENSE](LICENSE).
