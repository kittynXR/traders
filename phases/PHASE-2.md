# Phase 2 — Integration, Paper Trading, and Adversarial Review

**Active agents:** Architect (review + coordination), Adversary (testing), Research Engineer (replay + analysis), all domain engineers (fixes and integration support)
**Duration target:** Days 60–90
**Depends on:** Phases 1a, 1b, 1c all complete
**Gate:** Paper trading stable for at least 2 weeks with clean logs, PnL attribution, and all adversarial findings resolved or accepted

---

## Objective

Integrate all components into a complete paper-trading system. Run it against live market data. Build the replay and analysis stack. Subject the system to adversarial review. Build confidence that the system is correct, observable, and safe before real capital is deployed.

## Deliverables

### A. Full Integration

- All components connected: market data → features → fair value → quotes → order manager → exchange (paper mode)
- Advisory signals flowing through control plane interface into quoting decisions
- Risk engine monitoring all execution-path state
- Operator console showing complete system state in real time
- Logging standard enforced end-to-end: every decision reconstructable from logs

### B. Paper Trading

Run the complete system against live Polymarket market data with simulated order execution:

- Quote intents generated and logged as if they were real orders
- Simulated fills based on market activity (conservative fill assumptions)
- Inventory tracked as if real
- Risk controls active and enforced
- PnL computed and attributed
- Run continuously for a minimum of 2 weeks

### C. Operator Console — Full Build

Complete the UI beyond the Phase 1b skeleton:

- **Historical drill-down:** Select a time range or event, see the full decision chain (features → fair value → risk modifiers → quote intent → order → fill)
- **PnL visualization:** Realized and unrealized, decomposed by source
- **Signal health panel:** Bundle version timeline, staleness events, validation failures
- **Exchange latency panel:** Round-trip latency distributions over time
- All data exportable for offline analysis

### D. Replay Engine (Research Engineer)

- Deterministic event replay with virtual clock
- Feature recomputation from recorded data (verified to match live computation)
- Simulated quoting with approximate queue/fill modeling
- PnL decomposition from replay
- Strategy comparison capability (run two parameter sets against the same data)
- Documentation of simulation fidelity: what's faithful, what's approximated, and where the gaps are

### E. Post-Trade Analysis Workflow (Research Engineer)

- Fill quality measurement: time-to-adverse-move, realized spread vs. quoted spread
- Adverse selection measurement: fill-and-move patterns
- Inventory holding cost measurement: time-to-flatten, carrying cost near resolution
- Regime detection: periods of high/low toxicity, volatility shifts
- Parameter sensitivity analysis: which parameters is the strategy fragile to

### F. Adversarial Review (Adversary)

Systematic testing of:

- Cross-component state consistency under failure scenarios
- Race conditions between fill processing, quote generation, and risk checks
- Kill-switch reliability under all conditions (including degraded UI, degraded network)
- Credential security: no keys in logs, metrics, or error messages
- Advisory bundle protocol: spoofing, replay, schema violation handling
- Exchange failure modes: disconnects, rate limits, reorgs, duplicate fills, partial responses
- Simultaneous failure combinations

All findings filed with severity, reproducibility, and suggested fix. Critical findings must be resolved before Phase 3.

### G. Incident Response Foundation

- Operator runbooks: what to do when common alerts fire
- Escalation path: which alerts wake someone up
- Post-mortem template for production incidents
- Capital allocation and sizing framework: how much capital at risk in Phase 3, max position, who sets these

---

## Phase Exit Criteria (v1 Definition of Done)

All of the following must be true before proceeding to Phase 3:

1. The system can paper-trade one market with bounded risk for 2+ weeks without intervention.
2. The VPS remains safe under advisory-plane loss (tested by killing the signal producer).
3. Order state and inventory are trustworthy (internal state matches exchange-reported state within tolerance).
4. Logs and metrics are sufficient to reconstruct all decisions for any time period.
5. Drawdown controls and emergency stops are proven (tested by the Adversary).
6. Replay can approximately reproduce live behavior (verified by Research Engineer).
7. PnL can be decomposed into meaningful buckets (spread capture, inventory cost, adverse selection, signal alpha).
8. The codebase is structured to admit multi-market expansion without rewrite.
9. All critical adversarial findings are resolved.
10. Operator runbooks exist for common failure scenarios.
11. Capital allocation for Phase 3 is agreed with the board.
