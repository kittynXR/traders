# Phase 1c — Feature Engine, Quote Engine, and Signal Consumption Path

**Active agents:** Architect (review), Strategy Engineer (build)
**Duration target:** Days 45–60 (overlaps Phase 1b)
**Depends on:** Phase 1a market data normalization complete; Architect's interface contracts for features, fair value, and quote intents finalized
**Gate:** Quote intents being generated from live market data and advisory signals, ready for the order manager to execute

---

## Objective

Build the intelligence layer of the execution plane: compute features from market data, estimate fair value, and generate quote intents. Integrate with the control plane interface so advisory signals flow into quoting decisions through the production code path.

## Deliverables

### A. Feature Engine

Compute the following from the normalized market event stream:

- Top-of-book state (best bid, best ask, sizes)
- Spread (absolute and relative)
- Mid price and microprice (size-weighted mid)
- Depth imbalance (bid-side vs. ask-side depth)
- Signed trade imbalance (buy vs. sell aggression over configurable windows)
- Local realized volatility / EWMA volatility
- Quote age (time since last quote update)
- Fill-quality signals (post-fill price movement)
- Short-horizon toxicity metrics (adverse selection indicators)

All outputs in the types and units specified by the Architect's interface contracts. Feature computation latency must be acceptable for the quoting loop (measured and reported).

### B. Fair Value Engine

- Compute local fair value estimate in logit-space internally
- Consume advisory bundle signals via the control plane interface (built in Phase 1a)
- When advisory signals are available and fresh: incorporate them into fair value
- When advisory signals are stale or missing: produce valid fair value from local features only
- Output is bounded and sensible at probability extremes (near 0 and 1)
- Initial implementation should be simple and stable — complexity comes from research iteration

### C. Quote Engine

- Derive reservation price from fair value + inventory skew
- Apply volatility widening (from local vol estimate)
- Apply toxicity widening (from toxicity metrics)
- Apply event-driven widening (from advisory signals, market lifecycle state)
- Generate quote intents: price levels, sizes, direction (bid/ask/both)
- Clip to tick-size and size/risk constraints
- Every quote intent includes a rationale code / reason enum explaining the decision
- Output conforms to the `QuoteIntent` type in the Architect's interface contract

### D. Signal → Quote Integration

- The quote engine reads advisory signals through the control plane interface (not directly from any external source)
- The control plane interface validates bundles and exposes the current applied version
- If the current bundle expires (TTL), the quote engine detects this and triggers widening or pause
- The full path is testable: publish a local bundle → control plane validates → fair value engine consumes → quote engine generates intents

### E. Strategy Configuration

- All strategy parameters (inventory skew sensitivity, widening factors, size limits, quoting levels) are externalized as configuration
- Configuration is versioned and logged
- Parameter changes are hot-swappable via the control plane or operator console (with validation)
- Default parameter set documented with justification for each value

---

## Phase Exit Criteria

1. Feature engine computes all specified features from live market data with acceptable latency.
2. Fair value engine produces bounded, sensible estimates in logit-space with and without advisory signals.
3. Quote engine generates valid quote intents that the order manager can execute.
4. The full signal path works: bundle published → validated → consumed → reflected in quoting.
5. Bundle expiry triggers appropriate degradation (widening or pause), not stale quoting.
6. Every quote intent includes a rationale code and all inputs are logged.
7. Strategy parameters are externalized, versioned, and hot-swappable.
8. All implementation passes Architect review for interface contract compliance.
