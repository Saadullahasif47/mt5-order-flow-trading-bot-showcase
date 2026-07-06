# Crash Recovery Strategy

## The Problem This Solves

A trading bot that can lose track of an open position — because of a power loss, a forced process termination, an operating system crash, or even a deliberate but poorly-timed shutdown — is not production-safe, no matter how good its trading logic is. This system is designed so that no failure mode, sudden or graceful, can result in a duplicated order, a lost stop loss, or an inaccurate account of what happened.

## Core Guarantees

### Atomic State Writes

Every time the bot's operating state is saved to disk, it is first written to a temporary file and only then atomically renamed over the real state file. This means a crash occurring mid-write can never leave a half-written, corrupted state file behind — the state file on disk is always either the previous complete version or the new complete version, never something in between.

### Recovery Precedes Trading

On every startup, before the main trading loop is ever entered, the bot reads its persisted state and checks whether it recorded an open position from a previous session. This check happens unconditionally, every single time the bot starts — there is no "cold start" path that skips it.

### Entry Price From Broker Truth, Not Local Memory

If an open position is found, the bot does not trust its own locally stored record of the entry price. Instead, it retrieves the position's true fill price directly from the broker's own trade history. The local state file only ever needs to remember *that* a position is open and which one — never a price value that could theoretically have drifted from what the broker actually recorded.

### No Duplicate Orders

Recovering an open position means resuming *monitoring* of it — polling until it closes and reconciling its outcome. It never means re-running the entry logic. A recovered position is never re-entered, re-signaled, or re-sized. This is enforced by the shape of the recovery code path itself: it calls directly into position monitoring and has no route into order placement.

### Graceful Shutdown Is Explicit and Safe Even Mid-Trade

An interrupt signal (for example, an operator stopping the bot deliberately) sets a stop flag rather than terminating the process immediately. The current operation is allowed to reach a safe stopping point before the process exits — including, critically, while a position is actively being monitored.

If a shutdown is requested while a position is open, the monitoring loop exits cleanly without misreporting the position as closed. The position remains live with the broker — its stop loss is enforced broker-side, entirely independently of whether the bot process is running — and the bot's persisted state is left showing that ticket as still open. On the next startup, recovery finds it and resumes watching it automatically, with no operator action required and no risk of a duplicate entry.

## Failure Scenarios Covered

| Scenario | Outcome |
|---|---|
| Power loss or forced kill with no open position | State file remains intact from the last atomic write; next startup finds no open position and proceeds normally. |
| Power loss or forced kill with an open position | Next startup's recovery detects the open ticket, retrieves its true entry price from broker history, and resumes monitoring — no duplicate order is placed. |
| Operator-requested shutdown (e.g. Ctrl+C) with no open position | Bot completes its current cycle and exits cleanly within seconds. |
| Operator-requested shutdown with an open position | Monitoring exits without treating the position as closed; the position stays protected by its broker-side stop loss; the next startup resumes watching it automatically. |
| Corrupted or unreadable state file | The persistence layer is designed to never raise on read — it falls back to safe defaults rather than crashing the bot on startup. |

## Why This Matters More Than It Might Seem

A single missed edge case here — for example, treating an interrupted shutdown as equivalent to a normal close, or trusting a locally cached entry price instead of the broker's own record — could silently cause the wrong profit-or-loss figure to be recorded, or a real, still-open, at-risk position to be forgotten by the system that was supposed to be watching it. This is why crash recovery was treated as a first-class engineering requirement from the start rather than an afterthought, and why it was specifically exercised — not just unit-tested — during live validation before the system was considered ready.
