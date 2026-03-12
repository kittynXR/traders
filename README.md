# Traders

Automated prediction market trading system targeting Polymarket, built and operated by an AI agent team orchestrated via [Paperclip](https://github.com/paperclipai/paperclip).

## Mission

Build a production-grade automated market-making system that is safe, observable, deterministic, replayable, multi-market-ready, and operationally professional. We trust it before we scale it.

## Architecture

The system is split across two operational planes:

- **Execution Plane (Dublin)** — VPS near exchange infrastructure. Owns all exchange-facing activity: order management, risk controls, quoting, inventory, and the operator console. Must remain safe and functional even if the advisory plane goes offline.
- **Advisory Plane (US)** — Threadripper-class compute. Owns data ingestion, model training, signal generation, factor analysis, and publishes advisory bundles to Dublin via a versioned, validated protocol.

The advisory plane is never in the execution path. Signals are consumed asynchronously with TTL enforcement and staleness checks.

## Agent Team

The system is built by a phased agent team. See [`organization/`](./organization/) for each agent's configuration.

| Agent | Role | Phase Active |
|---|---|---|
| **Architect** | System design, interface contracts, shared types, review gate | 0 → all |
| **Exchange Engineer** | Polymarket connectivity, wallet/signing, data normalization | 1a → 2 |
| **Execution Engineer** | Order manager, inventory, risk engine, operator console | 1b → 2 |
| **Strategy Engineer** | Feature engine, quote engine, signal consumption path | 1c → 2 |
| **Adversary** | Integration testing, failure-mode analysis, stress testing | 2 → 3 |
| **Research Engineer** | Replay engine, backtesting, signal pipelines, US-side infra | 2 → 3 |

The board (you) approves all architectural decisions and reviews agent output. The Architect reviews all domain agent output before it is considered done.

## Build Phases

See [`phases/`](./phases/) for detailed phase documents.

- **Phase 0** — Architecture, shared types, interface contracts, schemas
- **Phase 1a** — Exchange connectivity, market data, recording, control plane interface
- **Phase 1b** — Order manager, inventory, risk engine, UI skeleton
- **Phase 1c** — Feature engine, quote engine, signal→quote path
- **Phase 2** — Integration, paper trading, full UI, adversarial review
- **Phase 3** — Live deployment, research stack, signal pipeline, US→Dublin transport

## Key Decisions

- **Target exchange:** Polymarket (Polygon CLOB, CTF exchange contracts)
- **Internal representation:** Logit / log-odds space for fair value modeling
- **Strategy v1:** Single-market passive market maker, inventory-skewed, volatility-aware, toxicity-aware
- **Operator interface:** Real-time web console with execution cockpit, historical drill-down, manual controls, and signal health panel
- **Advisory protocol:** Versioned, timestamped, TTL-bound, schema-validated bundles

## Non-Negotiable Quality Bar

- No hidden dependency on remote advisory compute for safe execution
- No live trading without trustworthy state reconstruction
- No unbounded automatic quoting
- No weak kill-switch story
- No model updates without versioning and rollback
- No unclear ownership of order state
- No expansion into many markets before single-market execution is understood
