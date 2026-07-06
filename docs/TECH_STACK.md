# Technology Stack

## Language & Runtime

- **Python 3.11 (64-bit).** The trading platform's official Python integration requires a 64-bit interpreter; this pins the runtime version the system is built and tested against.

## Trading Platform

- **MetaTrader 5**, accessed through its official Python API. This is the sole integration point between the bot and the broker — connection lifecycle, market data retrieval, order submission, position queries, and trade history all flow through this one interface, which keeps the broker-facing surface area of the codebase small and auditable.

## Numerical & Data Processing

- **NumPy** — structured array handling for market data (price bars, tick data) in the format the trading platform's API returns it.
- **pandas** — tabular data handling and time-series operations where structured analysis is more naturally expressed that way.
- **SciPy** — signal-processing routines used in structural price-pattern detection (specifically, local extrema detection over a rolling window).

## Testing

- **pytest** — the entire automated test suite runs on pytest, with parametrized boundary-condition tests for risk rules and explicit failure-mode tests for every module.
- **Fully mocked broker layer.** The trading platform's Python API is a Windows-only binary extension that cannot be installed in most CI or cross-platform environments. The test suite substitutes a complete mock of this API at the module-loading level, so the entire test suite — including logic that would normally require a live MT5 terminal connection — runs anywhere Python runs, without the platform installed and without any live account.

## Concurrency

- **Threading with explicit locking.** Market-depth data (where available) is polled on a background thread on a fixed interval, with all shared state between that thread and the main trading loop protected by an explicit lock. The background thread is a daemon thread by design, so it cannot prevent the process from exiting cleanly.

## Logging & Observability

- **Structured, UTC-timestamped logging** with a dedicated log level policy: the console surfaces only warnings and above (so normal operation output isn't noisy), while the full detail — every cycle, every decision, every broker response — is recorded to a rotating log file for complete after-the-fact auditability.
- **Time-based log rotation** with a bounded retention window, so long-running deployments do not accumulate logs indefinitely.
- **A dedicated alerting path** for conditions that require immediate operator attention (critical failures, hard trading blocks), separate from routine informational logging.

## Persistence

- **Plain-file, atomic-write state persistence.** The bot's operating state is stored in a single file on disk, written using a write-to-temporary-file-then-atomic-rename pattern rather than any database, keeping the crash-safety guarantee (see `CRASH_RECOVERY.md`) simple to reason about and free of any external service dependency.

## Deliberately Not Used

- **No database.** The bot's state is small, single-writer, and needs only atomicity — a database would add an operational dependency without adding a safety guarantee this system doesn't already have.
- **No message queue or external orchestration service.** The system runs as a single long-lived process with one internal loop; there is no distributed component that would justify the added operational surface area.
- **No machine-learning framework.** The market-analysis approach used here is rules-based and deterministic by design, which keeps every trading decision traceable to an explicit, human-auditable condition rather than a model's internal weights.
