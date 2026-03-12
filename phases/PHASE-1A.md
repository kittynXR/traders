# Phase 1a — Exchange Connectivity, Market Data, and Recording

**Active agents:** Architect (review), Exchange Engineer (build)
**Duration target:** Days 30–45
**Depends on:** Phase 0 complete and approved
**Gate:** Clean normalized market data flowing and being recorded; control plane interface skeleton accepting trivial local bundles

---

## Objective

Establish read-only exchange connectivity to Polymarket. Produce a clean, normalized stream of market events. Record everything. Build the control plane interface skeleton with a trivial local signal producer so the advisory consumption path is real from the start.

## Deliverables

### A. Polymarket API Integration (Read Path)

- WebSocket connection to Polymarket market data streams
- REST API integration for market metadata, order book snapshots, and fallback data
- Reconnect logic with exponential backoff and rate-limit awareness
- Stale-feed detection (time since last update, heartbeat monitoring)
- API rate-limit tracking and enforcement

### B. Market Data Normalization

- Raw exchange events → normalized event types per Architect's interface contracts
- Consistent internal timestamps (exchange time, receive time, local monotonic time)
- Order book representation (snapshots and/or incremental diffs)
- Trade events with exchange-reported metadata
- Market metadata (lifecycle state, resolution info, liquidity tier)

### C. Event Recording

- All raw exchange events persisted (for replay fidelity)
- All normalized events persisted (for feature engine consumption)
- Storage format chosen and documented (append-only, timestamped, queryable)
- Recording includes exchange-reported balances and positions where available

### D. Control Plane Interface Skeleton

- Bundle ingestion endpoint that validates version + timestamp + TTL + schema
- Trivial local signal producer that publishes a hardcoded/static advisory bundle
- The quote engine (when built in Phase 1c) will consume signals through this path
- Bundle status exposed to metrics: current version, receipt time, TTL countdown, validation status
- Stale/invalid bundle rejection with logging

### E. Wallet and Credential Infrastructure

- Wallet setup for Polymarket interaction
- Secure credential storage (never in code, never in logs)
- Key rotation capability
- Minimum-privilege API key scoping

---

## Phase Exit Criteria

1. Normalized market data is flowing for at least one target market.
2. Raw and normalized events are being recorded continuously.
3. Stale-feed detection is functional and produces alerts.
4. The control plane interface accepts and validates a trivial local bundle.
5. Wallet and credentials are set up securely.
6. Exchange Engineer's implementation passes Architect review for interface contract compliance.
7. All exchange-specific behaviors and edge cases discovered during integration are documented.
