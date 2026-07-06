# MT5 Order Flow Trading Bot

**An automated, risk-governed execution system for MetaTrader 5 — engineered around a strict client risk mandate and validated with live market evidence, not simulation.**

> The production source code is maintained privately. This repository showcases the architecture, engineering decisions, and system design.

---

## 1. Project Overview

This project is a Python-based automated trading system built on the MetaTrader 5 (MT5) platform for a private client. It executes a structural order-flow trading strategy against a live broker connection, governed end-to-end by a fixed, non-negotiable risk framework: a hard daily drawdown ceiling, fixed per-trade position sizing, and a static, broker-enforced stop loss that the bot itself is architecturally forbidden from touching once set.

The system was built by two engineers working in parallel against a shared specification and data contract, with independent ownership of the market-analysis layer and the execution/infrastructure layer. It was delivered with a full automated test suite, a live 48-hour continuous validation run on a real MT5 demo account, and a signed disclosure process for a real-world broker data limitation discovered during validation.

## 2. Problem Statement

Retail algorithmic trading systems typically fail in production for reasons that have nothing to do with the trading idea itself:

- **Silent API failures.** MT5's Python API returns `None` on transient errors in the same way it returns an empty result on "no data" — treating these identically is how bots end up trading blind or duplicating orders.
- **Unenforced risk discipline.** A strategy with a sound edge is worthless if a losing streak, a connection drop, or a crash mid-trade can blow past the client's stated risk tolerance.
- **Undetected broker/data mismatches.** A strategy specified against one data model (e.g. exchange trade tape + order book depth) can be silently degraded when deployed against a broker whose feed doesn't provide that data — with no warning, no disclosure, and a false sense that "it's working."
- **State loss on crash.** A process restart while a position is open must resume exactly where it left off — not double up, not lose track of P&L, and not report the wrong entry price.

This project treats each of these as a first-class engineering problem, not an edge case to patch later.

## 3. Solution Overview

The system is built as a small set of independently testable modules connected by a strict, ordered execution pipeline. Every module has a single owner and a single responsibility: signal generation never touches the account, order execution never reads market structure, and position monitoring never modifies a stop loss. This separation is enforced by design and verified by tests, not left to convention.

Before any live capital consideration, the system was validated against the actual constraints of its deployed broker — not assumed constraints — using read-only diagnostic probes against a live account, followed by a continuous 48-hour run under real market conditions including a weekend price freeze, a real stop-loss fill with confirmed zero slippage, and a UTC midnight session rollover.

## 4. Core Features

- **Structural signal detection** — confirmed swing-high/swing-low pattern recognition with lookahead-bias prevention (the current, unclosed bar is never used in analysis).
- **Volume Profile & Point of Control (POC)** analysis as a confluence filter for entries.
- **Order-flow analysis layer** — tick-level buy/sell pressure classification and cumulative delta, built to run wherever the underlying market data supports it.
- **Depth-of-market (DOM) analysis** — background-threaded, lock-protected order book polling with graceful degradation when unavailable.
- **10-step pre-execution checklist** before any order reaches the broker: connection health, permissions, spread, existing-position guard, lot validation/normalization, and a stop-distance safety check.
- **Broker return-code handling** — every MT5 trade server response is explicitly classified and handled: clean fills, partial fills, retryable rejections (with corrected retry logic), and hard-stop failures that halt trading and alert.
- **Atomic state persistence** — the bot's operating state is never left in a half-written condition, even on power loss.
- **Crash recovery** — on restart, an open position is detected, its true entry price is recovered from broker deal history (not from local state), and monitoring resumes automatically with zero duplicate orders.
- **Adaptive execution mode** — a config-driven fallback strategy for brokers whose market data does not support the full order-flow model, with the full strategy remaining the default and always available.

## 5. Trading Workflow

Each cycle of the main loop follows a fixed, auditable order — later steps can never run if an earlier step blocks:

1. **Connection health check** — verify the terminal link; reconnect with exponential backoff if lost.
2. **Session/rollover guard** — detect the daily UTC session boundary and the broker's midnight spread-widening window, deferring risk checks during it to avoid false blocks.
3. **Risk gate** — evaluate the daily drawdown rule before any market analysis is attempted.
4. **Signal generation** — evaluate structural price action and confluence conditions; produce a directional signal or nothing.
5. **Position sizing** — calculate the exact lot size from the client's fixed risk-per-trade rule and the stop-loss distance.
6. **Order execution** — run the full pre-flight checklist, submit the order, and classify the broker's response.
7. **Position monitoring** — poll the open position until it closes, reconciling final profit/loss from broker deal history. This stage never sends a trade instruction of any kind.

## 6. Risk Management

Risk rules are treated as contractual constraints, not tunable parameters:

| Rule | Behavior |
|---|---|
| **Daily drawdown ceiling** | Trading halts automatically once realized daily loss reaches a fixed fraction of the session's starting balance. The block clears only on the next UTC session boundary. |
| **Fixed per-trade risk** | Every position is sized from the *current* account balance and the stop-loss distance — recalculated fresh before every trade, never reused from a stale value. |
| **Static, structural stop loss** | The stop loss is derived once from market structure at entry and placed with the broker. The monitoring module is architecturally read-only — it has no code path capable of modifying an order once placed. |
| **Instrument-aware pip sizing** | Pip/point conversion is derived from each instrument's actual tick specification at runtime rather than a hardcoded assumption — a common source of silent risk-sizing errors across different instrument classes. |
| **Spread and single-position guards** | Orders are skipped during abnormal spread conditions, and only one position is ever open at a time by design. |

## 7. Crash Recovery Strategy

The bot is designed to survive an ungraceful termination — a power loss, a forced process kill, an OS crash — without data loss or duplicate trading:

- **Atomic state writes.** Every state update is written to a temporary file and only then atomically renamed over the live state file, so a crash mid-write can never corrupt the persisted state.
- **Recovery precedes trading.** On startup, before the main loop is ever entered, the bot checks its persisted state for an open position.
- **Entry price from broker truth, not local memory.** If an open position is found, its actual fill price is retrieved from the broker's own deal history — the local state file is never trusted as the source of truth for a price.
- **No duplicate orders.** Recovery resumes *monitoring* an existing position; it never re-executes entry logic for a position that already exists.
- **Graceful shutdown is explicit.** An interrupt signal sets a stop flag and lets the current cycle complete cleanly — including while a position is actively being monitored — rather than terminating mid-operation.

## 8. System Architecture Overview

The system is organized as a set of single-responsibility modules connected through one orchestration loop, with a strict independence rule enforced between them: the modules that generate trading signals have no access to account information or order-submission capability, and the module that monitors open positions has no capability to modify them.

```
                 ┌─────────────────────┐
                 │   Main Orchestrator │
                 │   (execution loop)  │
                 └──────────┬──────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼───────┐  ┌────────▼────────┐  ┌───────▼────────┐
│   Market       │  │     Risk        │  │  Execution &   │
│   Analysis     │  │   Management    │  │  Monitoring    │
│ (signal-only,  │  │ (sizing, daily  │  │ (order submit, │
│  no account    │  │  drawdown gate, │  │  read-only     │
│  access)       │  │  static SL calc)│  │ position watch)│
└────────────────┘  └─────────────────┘  └────────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
                 ┌──────────▼──────────┐
                 │  State Persistence  │
                 │ (atomic, crash-safe)│
                 └──────────┬──────────┘
                            │
                 ┌──────────▼──────────┐
                 │  MT5 Broker Terminal│
                 └─────────────────────┘
```

Connection lifecycle, structured logging, and alerting run underneath all three layers as shared infrastructure.

## 9. Technology Stack

- **Language:** Python 3.11 (64-bit)
- **Trading platform:** MetaTrader 5, via its official Python API
- **Numerical/data processing:** NumPy, pandas, SciPy (signal-processing routines for structural swing detection)
- **Testing:** pytest, with a fully mocked broker layer enabling the entire test suite to run without a live MT5 terminal or Windows-specific dependency
- **Concurrency:** background-threaded market-data polling with explicit locking
- **Logging:** structured, UTC-timestamped, time-rotated file logging

## 10. Engineering Highlights

- **Independent-module discipline.** Signal generation, risk management, and execution are hard-separated — enforced by unit tests, not just code review — so a bug in one layer cannot silently cause unauthorized trading behavior in another.
- **Broker reality over broker documentation.** Every data-availability assumption (tick data granularity, order book access, instrument tick sizing) was verified against a live account with read-only diagnostic scripts before being relied on in trading logic — one such check caught a real broker feed limitation that a spec-literal implementation would have missed entirely.
- **A real bug caught by a live run, not a test.** A supervised live run surfaced a defect a mocked test suite could not: a failed startup path was silently overwriting the crash-recovery state file with an empty one. The fix and its regression test were both driven directly by the live evidence.
- **Full retcode-level broker error handling.** Every MetaTrader trade-server response code is explicitly classified and handled — including a live-discovered broker-specific bitmask misinterpretation that caused real order rejections, found and fixed by testing against the live account rather than assuming API documentation was correct.
- **Disclosure over silent degradation.** When the deployed broker's data feed could not support the specified full strategy, the system did not silently trade a degraded version — it shipped an explicit, config-flagged adaptation mode, backed by measured live evidence, with a formal client sign-off process before any live capital would be at risk.
- **Test suite grown from real incidents.** Every defect found during live validation — a broker bitmask assumption, a crash-recovery data-loss path, a lookahead bug in delta calculation — was converted into a permanent regression test, growing the suite substantially over the course of validation.
- **48-hour continuous live validation**, not a backtest — including a genuine stop-loss fill with confirmed zero slippage, a full weekend price-freeze cycle, and a UTC session rollover, with zero unhandled exceptions and zero process restarts.

## 11. Project Structure (Showcase Repository)

This public repository mirrors the shape of the private production codebase without exposing implementation detail:

```
mt5-trading-bot/
├── README.md                    ← this file
├── docs/                        ← delivery & validation documentation
│   ├── product-overview
│   ├── operator-manual
│   ├── order-flow-limitation-disclosure
│   ├── requirements-traceability
│   └── final-run-report-48h
├── modules/                     ← core system modules (private)
│   ├── connection      — broker session lifecycle & reconnection
│   ├── risk_manager    — sizing, drawdown gate, stop-loss calculation
│   ├── order_flow      — tick-level flow & delta analysis
│   ├── dom_analyzer    — order book depth polling
│   ├── signal_engine   — structural pattern & confluence detection
│   ├── executor        — pre-flight checklist & order submission
│   ├── monitor         — read-only position tracking & reconciliation
│   └── state_store     — atomic, crash-safe persistence
├── utils/                        ← logging & alerting infrastructure
├── tests/                        ← full automated test suite
├── scripts/                      ← operational verification tooling
└── main.py                       ← orchestration entry point
```

## 12. Documentation

The private delivery package includes:

- **Product Overview** — client-facing summary of what was built and why.
- **Operator Manual** — startup/shutdown procedure, configuration reference, and troubleshooting guide for the deployed system.
- **Order Flow Limitation Disclosure** — the measured broker data-feed constraint discovered in validation, its root cause, the shipped adaptation, and the formal client acknowledgement process.
- **Requirements Traceability Matrix** — every specification requirement mapped to its implementation and its verification evidence (test, live measurement, or both).
- **48-Hour Final Run Report** — the full account of the live continuous validation run, including trade-by-trade risk-rule verification and system reliability metrics.

## 13. Future Improvements

- Extend validation to a market data source that provides a genuine trade tape and order book depth, enabling the full order-flow strategy to run without adaptation.
- Expand the live sample size well beyond the initial validation run to build statistically meaningful signal-quality metrics (win rate, false-signal rate) before scaling capital.
- Add a dedicated live connection-resilience drill (deliberate mid-session disconnect) to complement the passive 48-hour uptime evidence already collected.
- Formal review of slippage-control behavior across different broker execution models.

## 14. Contributors

- **Saadullah Asif**
- **Saad Hassan Faisal**

## 15. License

This repository is provided for portfolio and architectural showcase purposes only. The production source code, trading logic, and configuration are proprietary and are not included in this repository. See `LICENSE` for details.
