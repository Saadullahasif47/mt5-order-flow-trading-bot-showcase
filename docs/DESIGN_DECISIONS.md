# Design Decisions

This document explains *why* the system is built the way it is — the trade-offs considered and the reasoning behind choices that might otherwise look like unnecessary complexity or overcaution.

## 1. Hard Module Independence, Not Just Layered Code

**Decision:** Market-analysis modules have no access to account information or order-submission functions. The position-monitoring module has no order-modification capability at all, enforced structurally rather than by convention.

**Why:** A layered architecture on paper is only as safe as the discipline of everyone who ever touches it. By making certain capabilities structurally absent from certain modules — not merely "not called," but not even importable or reachable — a future change to signal logic cannot accidentally introduce unauthorized trading, and a future change to monitoring logic cannot accidentally introduce stop-loss tampering. This trades a small amount of flexibility for a guarantee that survives code changes made under time pressure.

## 2. Verify Broker Behavior Live, Never Assume It From Documentation

**Decision:** Every assumption about what data the broker's feed actually provides — tick-level trade data, order-book depth, instrument tick conventions — was checked against a live account with a dedicated, read-only diagnostic script before being relied on anywhere in trading logic.

**Why:** Broker API documentation describes the platform's general capability, not what a specific broker, account type, or instrument actually delivers in practice. This project's own validation run surfaced a real case where the deployed broker's live data did not match what the original specification assumed was available — a mismatch that would have gone completely undetected by code review or by unit tests alone, because a mocked test environment reflects the assumption, not the reality. This principle — "verify against the live account, not the docs" — also caught a broker-specific quirk in how one configuration value needed to be interpreted before it could be used safely in an order request, which a spec-literal implementation would have gotten wrong.

## 3. Disclose Data Limitations Rather Than Silently Degrade

**Decision:** When live validation confirmed that the deployed broker's feed could not support every input the original strategy specification called for, the system did not quietly fall back to a simplified strategy and present it as the full one. It shipped an explicit, separately-flagged adaptation mode — using only the components of the original specification that the available data actually supports — accompanied by measured evidence and a formal disclosure document requiring client acknowledgement before being relied on for live trading decisions.

**Why:** A trading system that silently trades a different strategy than the one it was specified and priced to run is a serious integrity problem, independent of whether the substitute strategy is reasonable. The engineering answer to "the data we need isn't available" is to make that fact loud, evidenced, and explicitly acknowledged — not to paper over it in code where only a future engineer reading closely would ever notice.

## 4. Explicit Classification of Every Broker Response, No Silent Defaults

**Decision:** Every possible outcome code the broker's trade server can return after an order attempt is explicitly enumerated and handled — successes, partial fills, a defined set of retryable conditions with corrected retry logic, and a defined set of hard failures that halt trading and raise an alert. There is no catch-all "assume success" or "assume failure" path.

**Why:** Treating an unrecognized or edge-case broker response optimistically ("probably fine, keep going") or pessimistically ("probably failed, retry") without checking is how bots end up duplicating orders or missing real fills. Explicit classification means an unexpected response is impossible to misinterpret silently — it is either handled by a known rule or it surfaces loudly as unhandled, never guessed at.

## 5. A Fixed, Auditable Execution Order

**Decision:** The main trading cycle runs through the same fixed sequence of gates every time — connection health, then session/rollover handling, then the risk gate, then signal generation, then sizing, then execution, then monitoring — with no code path that can skip ahead. See `TRADING_WORKFLOW.md` for the detail.

**Why:** A risk block or a lost connection must be able to prevent every downstream action, every single cycle, without exception. Ordering the pipeline this way — rather than, for example, evaluating a signal first and checking risk permissions only afterward — makes "can a blocked account still place a trade?" a question answerable by reading five lines of orchestration code, instead of a question that depends on the correctness of every module beneath it.

## 6. Crash Safety Is a Design Requirement, Not a Bonus Feature

**Decision:** Atomic state writes, broker-truth entry price recovery, and a distinct non-close outcome for a shutdown that happens while a position is open (see `CRASH_RECOVERY.md`) were all built and tested before the system was considered feature-complete, not added afterward.

**Why:** A trading bot's failure modes are asymmetric: a missed trade opportunity costs nothing structurally, but a lost or duplicated position record can cost real money and real trust. Crash safety was treated with the same priority as the trading logic itself, and — notably — a real defect in this area (a failed startup path that could overwrite good crash-recovery data with an empty state) was found not by a unit test, but by a supervised live run, which is exactly the kind of gap that motivated running one before declaring the system ready.

## 7. Live Validation as a Gate, Not a Formality

**Decision:** The system was run continuously against a real broker demo account for a multi-day period before any discussion of live capital, with every reliability and risk-rule claim checked against logged, timestamped, real evidence rather than a passing test suite alone.

**Why:** A test suite proves that code does what its author believed it should do under the conditions the author thought to simulate. It cannot, by construction, catch a wrong assumption about the world the code runs in. Two real defects in this project were found only through live observation, not through testing — which is precisely the argument for treating a live validation run as a hard gate rather than a nice-to-have final step.
