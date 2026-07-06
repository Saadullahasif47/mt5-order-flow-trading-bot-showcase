# Project Overview

## What This Is

An automated trading system built on MetaTrader 5 (MT5) for a private client, executing a structural market-analysis strategy under a fixed, contractual risk framework. The system connects to a live broker terminal, evaluates market conditions on a fixed cycle, sizes and places orders under strict pre-flight checks, and monitors open positions to close without ever modifying a stop loss once set.

It was built by two engineers working in parallel against a shared specification, with independent ownership of the market-analysis layer and the execution/infrastructure layer, and delivered with a full automated test suite plus a continuous multi-day live validation run on a real broker demo account.

## Who It's For

A client who wanted:

- A disciplined, rules-based execution system rather than a discretionary manual trading process.
- Risk limits enforced in code, not in a trader's judgment under pressure.
- A system that behaves identically and predictably whether run for one hour or one month, and that survives a crash without losing track of an open position.

## What It Is Not

- Not a backtesting framework or a signal-research notebook — this is a live execution system.
- Not a "black box" — every risk rule, every order-placement decision, and every broker response is logged and independently testable.
- Not marketed or delivered as a guaranteed-profit system. The engineering guarantee is discipline and reliability; market outcomes are never promised.

## How It Was Delivered

1. **Specification first.** Both engineers worked from one shared document defining module boundaries, the inter-module data contract, and the non-negotiable risk rules, before any code was written.
2. **Parallel, independently-owned modules.** One engineer owned market analysis (signal detection, order-flow processing); the other owned connection handling, execution, monitoring, and state persistence. Each side could be developed and tested without depending on the other's implementation being finished.
3. **Test-first verification.** Every module has a dedicated automated test suite exercising both the expected path and documented failure modes (broker API returning unexpected or null values, connection loss, corrupted state, etc.).
4. **Live validation before any live-capital discussion.** Before the system was considered ready, it was run continuously against a live broker demo account for multiple days, with every risk rule and every reliability claim checked against real logged evidence rather than assumption.
5. **Disclosed, not hidden, real-world constraints.** When live validation revealed that the deployed broker's market data did not support every component of the original specification, that finding was measured, documented, and disclosed for client sign-off rather than silently worked around.

## Current Status

The system has been validated through a continuous multi-day live run with zero unhandled exceptions, zero process restarts, and correct enforcement of every risk rule under real market conditions, including a genuine stop-loss fill and a weekend price freeze. See `TRADING_WORKFLOW.md`, `RISK_MANAGEMENT.md`, and `CRASH_RECOVERY.md` for the mechanics, and `DESIGN_DECISIONS.md` for the engineering trade-offs made along the way.
