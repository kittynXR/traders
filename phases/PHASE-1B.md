# Phase 1b — Order Manager, Inventory, Risk Engine, and UI Skeleton

**Active agents:** Architect (review), Execution Engineer (build), Exchange Engineer (support for order submission interface)
**Duration target:** Days 40–60 (overlaps late Phase 1a)
**Depends on:** Phase 1a exchange integration skeleton complete (at minimum, the order submission interface contract is finalized)
**Gate:** Paper-trade capable order management with risk controls and a live operator console showing market data

---

## Objective

Build the execution-path state machines: order manager, inventory/position manager, and risk engine. Build the operator console skeleton that displays real-time system state. By the end of this phase, the system can manage orders (on paper), track inventory, enforce risk limits, and display everything in a live UI.

## Deliverables

### A. Order Manager

- Place, cancel, replace orders through the Exchange Engineer's submission interface
- Track acknowledgements, rejects, fills (full and partial), and cancellations
- Deterministic order state machine with explicit transitions and logging
- Stale-order detection (working orders without ack beyond timeout)
- Fill-to-position reconciliation with the inventory manager
- Exchange-reported position reconciliation (where available), with discrepancy alerting
- Idempotency guarantees across retries and reconnects

### B. Inventory / Position Manager

- Single canonical source of truth for current position per market
- Updated on every fill event from the order manager
- Persisted and recoverable after restart
- Reconciliation against exchange-reported position within configurable tolerance
- Discrepancies trigger alerts, not silent corrections
- Multi-market-ready data model (`MarketId`-keyed) even though only one market is active

### C. Risk Engine

- Independent of strategy logic (observes and vetoes, does not participate in quoting)
- Position limits per market
- Outstanding order exposure limits
- Drawdown monitoring with configurable thresholds and breach behavior
- Stale-feed detection (triggers widen / reduce / pause)
- Parameter staleness detection (triggers widen / reduce / pause)
- API desynchronization detection
- Abnormal fill or cancel behavior detection
- Kill-switch implementation: automatic (on threshold breach) and manual (operator-triggered)
- Every veto and halt logged with timestamp, rationale, and system state snapshot

### D. State Snapshot and Recovery

- On halt (manual or automatic): persist full snapshot of order state, inventory, risk state, and in-flight operations
- Restart path: load snapshot, reconcile against exchange, verify consistency before resuming
- Tested: halt → restart → verify state correctness

### E. Operator Console — Skeleton

A real-time web application (lightweight React + WebSocket) displaying:

- **Live view:** Market data (from Phase 1a), working orders, recent fills, inventory, PnL (realized + unrealized), risk state (limit utilization, drawdown, staleness), signal bundle status (from control plane interface)
- **Manual controls:** Pause quoting, flatten inventory, force-widen spreads, kill switch. Prominent and unambiguous.
- **Round-trip latency:** Order submit→ack, submit→fill, cancel→confirmed
- Data sourced from the same persistence/metrics layer the system uses internally (no separate observation path)

Historical drill-down is not required in this phase but the data model should support it.

### F. Observability Stack

- Metrics pipeline operational (chosen in Phase 0)
- Core dashboards deployed: feed health, order health, working orders, fills, inventory, PnL, risk state, kill-switch state
- Core alerts configured: stale feed, stale order state, order reject spike, fill anomaly, drawdown breach, advisory bundle expired, risk-engine halt, inconsistent internal state, exchange latency spike
- Logging standard enforced: every decision logged with timestamp, market ID, features, fair value, risk modifiers, quote output, bundle version, rationale code

---

## Phase Exit Criteria

1. Order manager can process a complete order lifecycle (place → ack → fill → position update) in paper-trade mode.
2. Inventory manager holds correct position after a sequence of fills and reconciles against exchange-reported position.
3. Risk engine independently enforces position limits, drawdown, and staleness — and can veto/halt.
4. Kill switches work (tested by triggering them).
5. State snapshot on halt and restart-with-recovery are tested.
6. Operator console displays real-time market data, order state, inventory, risk state, and signal status.
7. Manual controls in the console (pause, flatten, kill) are functional.
8. Observability stack is operational with dashboards and alerts.
9. All implementation passes Architect review.
