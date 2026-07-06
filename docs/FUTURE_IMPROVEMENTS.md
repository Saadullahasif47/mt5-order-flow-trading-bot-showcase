# Future Improvements

These are the known next steps for the system, identified through the engineering and live-validation process rather than speculative feature ideas. Each reflects a specific gap between what has been proven so far and what a fully mature production deployment would eventually need.

## 1. Market Data Source With Full Trade-Level Depth

The current deployment's broker feed does not provide every input the original strategy specification called for (see `DESIGN_DECISIONS.md` for how this was handled). The highest-value next step is validating the full, unabridged strategy against a market data source that provides genuine trade-execution data and real order-book depth, so the system's complete originally-specified analytical approach can run without adaptation.

## 2. Larger Live Sample Size for Signal-Quality Statistics

The initial live validation run proved the system's *reliability* — uptime, correct risk enforcement, clean crash recovery — conclusively. It did not, and could not, produce a statistically meaningful measure of signal quality (win rate, false-signal rate) from a small number of trades. A longer live run, generating a substantially larger trade sample across varied market conditions (trending, ranging, and volatile periods), is the next step before treating any performance figure as meaningful rather than anecdotal.

## 3. Deliberate Connection-Resilience Testing

The initial validation run happened to experience zero connection drops over its duration — which is good evidence of stability, but means the reconnection-with-backoff logic, while unit-tested, has not yet been observed recovering from a real live disconnection. A deliberate live test — intentionally interrupting the connection mid-run and confirming the bot reconnects and resumes correctly — would close this specific gap in live-evidence coverage.

## 4. Cross-Execution-Model Slippage Review

Order execution includes a configured slippage tolerance, but different broker account and execution models handle this parameter differently — some honor it directly, others rely on a pre-trade spread check as the effective control instead. A formal review of behavior across the different execution models the system might be deployed against would tighten this from "documented and handled reasonably" to "verified per execution model."

## 5. Extended Weekend / Gap-Risk Handling Review

Positions can remain open across a weekend market closure, protected by a broker-side stop loss. That stop loss executes correctly under normal conditions, but a stop loss cannot guarantee its exact price during a market gap (for example, a large move between Friday's close and Sunday's reopen) — execution in that scenario happens at the next available price, not necessarily the specified stop price. This is a known characteristic of how brokers handle price gaps generally, not a defect in this system, but it is a risk dimension worth a dedicated review and an explicit client conversation as live deployment scales.

## 6. Formal Log Rotation Confirmation Under Extended Runtime

Log rotation is implemented and designed to be safe under the platform's file-locking behavior, but the initial validation window did not run long enough to observe a rotation event occur naturally. Confirming this specific mechanism under an extended live deployment — rather than relying on its unit tests alone — remains an open item before treating long-term unattended operation as fully proven end to end.
