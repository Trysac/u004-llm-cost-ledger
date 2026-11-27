# llm-cost-ledger

[![PyPI version](https://img.shields.io/pypi/v/trysac-llm-cost-ledger)](https://pypi.org/project/trysac-llm-cost-ledger/)
[![License: MIT](https://img.shields.io/pypi/l/trysac-llm-cost-ledger)](LICENSE)
[![CI](https://github.com/Trysac/u004-llm-cost-ledger/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u004-llm-cost-ledger/actions/workflows/ci.yml)

In-process ledger of tokens and cost per LLM call with daily and monthly caps in a chosen time zone, one-time warnings and a pre-call budget check

## Problem

## Problem

An application that calls hosted LLMs can overspend quickly, and the provider's billing dashboard
reports the damage hours later. Teams usually add ad hoc counters around each call or check the
invoice at the end of the month. This package keeps an in-process ledger of tokens and cost per
call, aggregated per local day and month, emits a warning event when a configurable share of a
daily or monthly cap is reached, and offers a pre-call `check` that raises `BudgetExceededError`
when a projected cost would pass a cap. Entries live in memory or in an append-only JSON Lines
file, and prompts are stored only as a SHA-256 (or HMAC) correlation hash. It does not compute
costs itself, and check-then-record is not atomic across processes.

## Install

```sh
pip install trysac-llm-cost-ledger
# or
uv add trysac-llm-cost-ledger
```

Requires Python 3.10 or newer. No runtime dependencies.

## Usage

## Usage

```python
from datetime import datetime, timezone
from decimal import Decimal

from llm_cost_ledger import BudgetExceededError, CostLedger, MemoryLedgerStore

events = []
ledger = CostLedger(
    MemoryLedgerStore(),
    daily_cap=Decimal("1.00"),
    warn_ratio=Decimal("0.8"),  # warn once 0.80 of the daily cap is spent
    clock=lambda: datetime(2026, 11, 20, 12, 0, tzinfo=timezone.utc),
    on_event=events.append,
)

ledger.record(
    provider="example",
    model="model-a",
    input_tokens=1200,
    output_tokens=300,
    cost=Decimal("0.50"),
    tags=("summarize",),
)
ledger.record(
    provider="example",
    model="model-b",
    input_tokens=800,
    output_tokens=200,
    cost=Decimal("0.35"),
    prompt="the prompt is hashed, never stored",
)
print(ledger.spent_today())  # 0.85
print(ledger.summary("model")["model-a"])  # 0.50

try:
    ledger.check(Decimal("0.20"))  # 0.85 + 0.20 would pass the 1.00 cap
except BudgetExceededError as exc:
    print(exc.code)  # budget_exceeded
    print(exc.period)  # daily

print(",".join(event["type"] for event in events))  # recorded,recorded,warning,blocked
```

For a ledger that survives restarts, pass `JsonlLedgerStore(path)` instead of
`MemoryLedgerStore()`; it is replayed once when the ledger is created.

## Documentation

- [Architecture](docs/ARCHITECTURE.md) and [decisions](docs/decisions/)
- [Testing](docs/TESTING.md) and [security](docs/SECURITY.md)
- [Project record](docs/PROJECT.md) and [stack](docs/STACK.md)
- [Changelog](CHANGELOG.md) and [contributing guide](CONTRIBUTING.md)

## License

[MIT](LICENSE) (c) 2026 Miguel Gomez
