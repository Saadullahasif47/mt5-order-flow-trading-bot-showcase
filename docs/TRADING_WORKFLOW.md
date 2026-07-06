# Trading Workflow

## Overview

The bot runs a fixed-cadence loop. Each cycle evaluates a strict, ordered sequence of checks — every step is a gate that the previous step must clear before it runs. This ordering is a deliberate safety property: a risk block or a lost connection always takes effect before market analysis, sizing, or order placement can happen, never after.

## The Cycle, Step by Step

### 1. Connection Health Check

Before anything else, the bot verifies its link to the broker terminal is alive. If the connection has dropped, the bot attempts to reconnect using an exponential backoff schedule rather than hammering the broker with reconnect attempts. If reconnection is exhausted after a bounded number of attempts, the bot stops itself and raises an alert rather than continuing to run blind.

### 2. Session / Rollover Guard

Financial markets have a daily session boundary, and most brokers widen spreads briefly around that boundary as liquidity thins. The bot detects both: it tracks the daily session rollover (for resetting the daily risk budget — see `RISK_MANAGEMENT.md`) and detects the broker's rollover spread-widening window, deferring the risk check during that window so a temporary, non-representative price spike can never trigger a false drawdown block.

### 3. Risk Gate

Before any market analysis is even attempted, the bot checks whether trading is currently permitted under the daily drawdown rule. If the rule has fired, the cycle ends here — no signal is evaluated, no order is considered. This ordering is intentional: the risk gate is authoritative and must be checked first, not as an afterthought once a signal has already been generated.

### 4. Signal Generation

The market-analysis layer evaluates current structural price conditions and confluence factors and returns either a directional trade signal or nothing. This is the only step in the cycle that can produce a decision to trade; every other step either permits or blocks that decision, or acts on it once made. (The specific analytical conditions used are intentionally not detailed in this public documentation — see `README.md` for the general approach.)

### 5. Position Sizing

If a signal was produced, the bot calculates the exact position size from the account's current balance and the distance to the intended stop loss — never from a stale or cached balance figure. This calculation happens fresh, every time, immediately before the trade is placed.

### 6. Order Execution

The execution layer runs a fixed pre-flight checklist — connection health, trading permissions, spread conditions, an existing-position guard (only one position is ever open at a time by design), lot-size validation, and a stop-distance safety check — before submitting the order. Once submitted, the broker's response code is explicitly classified: a clean fill, a partial fill, a retryable rejection, or a hard failure that halts trading and raises an alert. See `RISK_MANAGEMENT.md` for what happens to the stop loss once the order fills.

### 7. Position Monitoring

Once a position is open, the bot polls it until it closes, reconciling the final profit or loss directly from the broker's own trade history rather than trusting any locally cached number. This stage is architecturally read-only: it has no code path capable of modifying the order it is watching. If the bot is asked to shut down gracefully while a position is still open, monitoring exits without misreporting the position as closed — the position remains live with the broker, protected by its own stop loss, and the next startup automatically resumes watching it (see `CRASH_RECOVERY.md`).

## What Cannot Happen, By Construction

- A trade cannot be placed while the daily drawdown rule is active — the risk gate runs before signal generation, not after.
- More than one position cannot be open at once — the execution layer checks for an existing position before submitting a new order.
- A stop loss cannot silently widen or be removed — the monitoring stage that watches an open position has no order-modification capability at all.
- The bot cannot misreport an open position as "closed" on shutdown — a distinct, unambiguous outcome is returned for an interrupted-while-open shutdown, and it is never treated as a close.
