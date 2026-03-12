# Phase 3 — Live Deployment, Signal Pipeline, and US→Dublin Transport

**Active agents:** Architect (review + coordination), all agents as needed
**Duration target:** Days 90+
**Depends on:** Phase 2 complete, v1 Definition of Done met, board approval for live deployment
**Gate:** Stable live trading in one market with proven risk controls, plus operational US→Dublin signal pipeline

---

## Objective

Deploy the system live on one market with tightly controlled risk limits. Split the advisory plane to the US compute infrastructure. Build the signal generation pipelines and the US→Dublin transport layer. Establish the pipeline management UI for the US side.

This phase is ongoing and iterative. The system is live and generating real PnL. Improvements are incremental and carefully deployed.

## Deliverables

### A. Live Deployment (Dublin)

- Deploy execution plane to Dublin VPS
- Tight initial risk limits: small position sizes, narrow drawdown thresholds, conservative widening
- All monitoring, alerting, and kill switches proven and active
- Board has real-time access to operator console
- On-call rotation or escalation path established
- Credential and wallet security verified for production
- API key rotation tested in production environment

### B. US→Dublin Transport Layer

- Secure, authenticated communication channel between US compute and Dublin VPS
- Advisory bundles transmitted via this channel (same schema, same validation as local bundles)
- Latency measured and monitored (US→Dublin round trip)
- Fallback behavior when transport is down: Dublin continues with degraded quoting, alerts fire
- Bundle delivery confirmation: US side knows Dublin received and validated
- Connection health monitoring on both ends

### C. Signal Generation Pipelines (US)

Build and deploy on the Threadripper-class US compute:

- Data ingestion: Polymarket market data mirroring, external data feeds
- Model training infrastructure: training pipelines, model versioning, convergence monitoring
- Signal generation: compute advisory signals, package as bundles conforming to the canonical schema
- Bundle publishing: send to Dublin on schedule, monitor delivery
- Initially simple signals (may be as basic as an external fair value estimate or volatility model)
- Pipeline reliability: monitoring, alerting, automatic retries, failure escalation

### D. Pipeline Management UI (US)

The US-side operational dashboard:

- Data ingestion health: feed status, lag, gaps
- Model training status: current run, convergence metrics, completion schedule
- Signal generation status: last bundle generated, contents summary
- Bundle publishing status: last sent, delivery confirmed by Dublin, rejected bundles
- Connected to Dublin's operator console via the bundle handoff:
  - US side shows: "bundle v47 published at 14:32:00 UTC, acknowledged by Dublin at 14:32:03 UTC"
  - Dublin side shows: "bundle v47 received at 14:32:03 UTC, validated, applied at 14:32:04 UTC, TTL expires 15:02:04 UTC"

### E. Live Operations

- Daily review of PnL, fill quality, and system health
- Weekly parameter review based on post-trade analysis
- Incident response per runbooks; post-mortems for any significant event
- Progressive risk limit relaxation as confidence grows (board-approved)
- Continuous adversarial monitoring for new failure modes

### F. Research Iteration

- Replay engine running against live recorded data
- Strategy improvements proposed based on measured fill quality, adverse selection, and PnL decomposition
- Parameter sensitivity analysis informing configuration changes
- Model improvements deployed through the advisory bundle path (not direct strategy changes)

---

## Near-Term Expansion Roadmap (Post-Phase 3 Stability)

Once single-market live trading is stable and profitable:

**Phase 4 — Multi-Market Independent Quoting**
- Multiple markets with independent quoting instances
- Portfolio state abstraction across markets
- Group-level exposure limits
- Market-ranking layer (which markets to trade, with what allocation)
- Shared control-plane bundle infrastructure

**Phase 5 — Related-Market Intelligence**
- Related-market graph (shared entities, event families)
- Factor/covariance estimation across markets
- Coordinated capital allocation
- Market-family risk controls

**Phase 6 — Arbitrage-Aware Quoting**
- Structural arbitrage detection
- Passive arb-aware quoting (adjust quotes based on cross-market consistency)
- Lead/lag relationship modeling

**Phase 7 — Active Arbitrage Execution**
- Active basket/arbitrage execution
- Partial-fill hedge logic
- Coordinated multi-strategy opportunity routing

---

## Phase 3 Success Criteria

1. Live trading in one market with real capital, positive or flat PnL after fees.
2. All risk controls functioning in production (drawdown limits respected, kill switches proven).
3. US→Dublin signal pipeline operational and producing fresh bundles on schedule.
4. Dublin handles US compute loss gracefully (tested in production by intentional disconnection).
5. Pipeline management UI accurately reflects US-side operational status.
6. Operator console and pipeline UI bundle handoff shows consistent state.
7. Post-trade analysis identifies clear improvement opportunities.
8. System is ready for multi-market expansion without architectural rewrite.
