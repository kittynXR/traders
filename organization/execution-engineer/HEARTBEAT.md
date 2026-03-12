# Execution Engineer — HEARTBEAT.md

Run this checklist every heartbeat.

## 1. Check Assigned Tasks
- Review tasks assigned to you in the current phase.
- Confirm you are building against the Architect's current interface contracts.

## 2. Order Manager Health
- Are all order state transitions explicit and logged?
- Are ack/reject/fill/cancel paths all handled with deterministic state updates?
- Is stale-order detection implemented (orders working too long without ack)?
- Is fill-to-position reconciliation working against the inventory manager?
- Is idempotency maintained across retries and reconnects?

## 3. Inventory/Position Manager
- Is there a single, unambiguous source of truth for current position?
- Does exchange-reported position reconcile with internal inventory within tolerance?
- Are discrepancies surfaced as alerts (not silently corrected)?
- Is inventory state persisted and recoverable after restart?

## 4. Risk Engine
- Is the risk engine fully independent of strategy code?
- Are position limits, exposure limits, and drawdown thresholds enforced?
- Does stale-feed detection trigger appropriate degradation (widen, reduce, pause)?
- Does parameter staleness detection trigger appropriate degradation?
- Are kill switches functional and tested?
- Does the risk engine log every veto and halt with rationale?

## 5. Operator Console
- Does the UI display real-time: market state, working orders, fills, inventory, PnL, risk state, signal bundle status?
- Do manual controls work: pause, flatten, widen, kill?
- Is historical drill-down functional for post-trade analysis?
- Is the data path from system state to UI trustworthy (same data source as internal logic)?

## 6. State Snapshot and Recovery
- Is state snapshot on halt implemented?
- Has restart-with-recovery been tested?

## 7. Submit for Review
- Package completed work for Architect review with: state machine diagrams, failure mode coverage, risk control specifications.
