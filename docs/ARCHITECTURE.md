# System Architecture

## Guiding Principle: Independence by Design

The system is deliberately split so that no single module can, by itself, cause an unauthorized trade or an unsafe risk outcome. This is not a convention observed in code review — it is a structural rule: the modules that analyze the market have no access to account information or order-submission capability, and the module that watches an open position has no code path capable of modifying it.

## Layers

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

## Module Responsibilities

| Layer | Responsibility | Explicitly forbidden |
|---|---|---|
| **Market Analysis** | Detects structural price patterns and confluence conditions; classifies market microstructure data where the broker feed supports it. | Never reads account balance or equity. Never places, modifies, or cancels an order. |
| **Risk Management** | Gates whether trading is currently permitted (daily drawdown rule); calculates position size from account state and stop-distance; derives the stop-loss price from market structure. | Never places an order itself — it only computes numbers and permissions that the execution layer consumes. |
| **Execution** | Runs a fixed pre-flight checklist, submits the order, and classifies the broker's response code into a defined outcome. | Never re-evaluates market structure — it trusts the signal it was given and focuses purely on safe, correct order placement. |
| **Monitoring** | Polls an open position until it closes and reconciles the final profit/loss from the broker's own trade history. | Architecturally read-only: it has no code path that calls an order-modification or order-placement function. This is enforced as a design invariant, not just a convention. |
| **State Persistence** | Records the bot's operating state (daily P&L, session identity, any open position) to disk with crash-safe atomic writes. | Never holds trading logic — it is a pure storage layer. |
| **Connection Lifecycle** | Establishes and monitors the link to the broker terminal, with automatic reconnection using exponential backoff. | Never bypasses this layer — every other module assumes the connection has already been verified before it runs. |

## The Orchestration Loop

A single main loop ties the layers together on a fixed cadence. Every cycle follows the same ordered sequence — described in full in `TRADING_WORKFLOW.md` — so that a risk block, a lost connection, or a market condition that should pause trading always takes effect before any later step can run. There is no code path that skips ahead.

## Why This Shape

- **Auditability.** Because each layer has one job, a reviewer (or a client) can verify a specific guarantee — "the monitor can never touch an order" — by reading one small module, not by tracing logic scattered across the whole codebase.
- **Independent testability.** Each layer's automated tests run in complete isolation from the others by substituting a controlled stand-in for the broker connection, so a test of the risk-gating logic is not dependent on order-execution code being correct, and vice versa.
- **Safe degradation.** When part of the market-analysis input is unavailable (see `DESIGN_DECISIONS.md` for the specific real-world case this was built for), the loop's ordering means the missing data causes the system to *not trade* rather than to behave unpredictably.
- **Parallel development.** Because the layers only communicate through a small, fixed data contract, the two engineers who built this system could develop and test their halves independently and integrate them with confidence.
