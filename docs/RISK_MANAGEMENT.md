# Risk Management

## Philosophy

Every risk rule in this system is treated as a contractual constraint specified by the client, not a tunable parameter left to the bot's or the engineers' discretion. The rules are enforced in code at multiple points in the pipeline — not just checked once and trusted for the rest of the cycle — so that a bug in one location cannot silently disable the protection.

## The Three Core Rules

### Rule 1 — Daily Drawdown Ceiling

Trading halts automatically once the day's realized loss reaches a fixed fraction of the balance the account started the session with. This is a hard block: no further trades are permitted until the next daily session boundary resets the counter. The block is checked both before market analysis runs each cycle and again immediately before an order is submitted, so there is no window in which a signal generated moments before the threshold was crossed can still result in a trade after it.

The rollover spread-widening window (see `TRADING_WORKFLOW.md`) is explicitly excluded from this check, because a broker's temporary spread spike at the daily session boundary is not a real market loss and must never trigger a false block.

### Rule 2 — Fixed Fractional Position Sizing

Every position is sized as a fixed fraction of the account's *current* balance, divided by the distance to the intended stop loss. Critically, this calculation is performed fresh immediately before every trade — it always uses the balance as it stands right now, including the result of any prior trade that day, never a cached or stale figure from earlier in the session.

### Rule 3 — Static, Structural Stop Loss

The stop loss for a position is calculated once, at entry, from the current market structure plus a fixed offset, and placed with the broker as part of the order itself. After that point, the position-monitoring layer that watches the trade to its close is architecturally incapable of modifying it — there is no order-modification call anywhere in that module's code. This is the single most important safety guarantee in the system: however a trade performs, its maximum loss is capped by a stop loss that cannot be widened, removed, or "given more room" by any automated process once it is set.

## Supporting Safeguards

- **Single-position discipline.** Only one position is ever open at a time. The execution layer checks for an existing open position before allowing a new order, so a signal cannot stack risk on top of an already-open trade.
- **Instrument-aware pip sizing.** The conversion between a raw price movement and a "pip" is derived from each instrument's actual tick specification at the moment of use, rather than assumed to be the same fixed value across every instrument. Different instrument classes (for example, a 5-decimal currency pair versus a 2-decimal metal) use meaningfully different tick conventions, and treating them identically is a common, quiet source of risk-sizing errors — sizing or stop-placement math can be off by a full order of magnitude if this is assumed rather than calculated.
- **Spread guard.** An order is skipped entirely if the current spread is abnormally wide at the moment of execution, rather than being placed at a price that no longer reflects the intended risk.
- **Broker-response awareness.** Every possible response the broker's trade server can return is explicitly classified, so an ambiguous or unexpected response cannot be silently treated as "trade succeeded" or "trade failed" incorrectly.

## Why Risk Values Are Not Published Here

The specific numeric thresholds for the daily drawdown ceiling, the per-trade risk fraction, and the stop-loss offset are client-specified contractual values, not implementation detail. They are treated as sensitive configuration rather than public documentation, in the same way the underlying signal logic in `TRADING_WORKFLOW.md` is described at the level of process rather than formula. What is documented here — and what is fully verifiable in the private codebase's test suite — is that these values are enforced consistently, recalculated correctly, and never bypassed.

## How This Was Verified

Every risk rule above has a dedicated automated test covering its boundary condition (the exact threshold, just under it, and just over it) and its interaction with adjacent rules (for example, the rollover guard correctly suppressing the drawdown check during the broker's spread-widening window). Beyond automated testing, every rule was independently confirmed against real account state during a continuous multi-day live validation run — including a live position sizing recalculation after a realized loss, and a genuine stop-loss fill confirmed at the exact specified price with no deviation.
