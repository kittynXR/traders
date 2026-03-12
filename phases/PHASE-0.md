# Phase 0 — Architecture and Foundations

**Active agents:** Architect
**Duration target:** First 30 days
**Gate:** Board approval of architecture before Phase 1 begins

---

## Objective

Produce the canonical technical documents that all subsequent phases build against. Nothing gets built until this is done and approved.

## Deliverables

### A. System Architecture Memo

Concrete and specific, covering:

- **Service boundaries:** What processes run on the Dublin VPS, what runs on US compute, and how they communicate.
- **Language and runtime choices:** Likely live stack language(s), messaging model, single binary vs. multiple services.
- **Deployment model:** Dublin VPS provisioning, US compute setup, connectivity between them.
- **State model:** Event sourcing vs. hybrid persistence, canonical order/inventory source of truth, persistence technology choices.
- **Failure model:** What happens when each component fails. What happens when combinations fail. Explicit degradation behaviors.

### B. Shared Type Definitions

The canonical types that all components build against:

- `MarketId`, `MarketState`, `MarketLifecycle` (pre-open, active, halted, approaching-resolution, resolved, settled)
- `PortfolioState`, `ExposureGroup`, `ConstraintGroup`
- `QuoteIntent`, `OrderState`, `InventoryState`
- `SignalBundle`, `RiskSnapshot`
- `OpportunityDescriptor` (defined concretely or deferred with justification)
- Normalized market event types (book update, trade, market metadata)
- Advisory bundle envelope (version, timestamp, TTL, confidence, schema version)

### C. Interface Contracts

The API boundaries between components:

- Market data adapter → feature engine (normalized event stream)
- Feature engine → fair value engine → quote engine (feature vector, fair value, quote intents)
- Quote engine → order manager (quote intents)
- Order manager → exchange adapter (order submission interface)
- Exchange adapter → order manager (fills, acks, rejects, confirmations)
- Order manager → inventory manager (fill events)
- Risk engine observation points (what it monitors, from which components)
- Control plane interface (advisory bundle ingestion contract)
- Real-time state schema (what the operator console consumes)

### D. Advisory Bundle Protocol Specification

- Schema definition
- Validation rules (version, timestamp, TTL)
- Staleness detection and degradation behavior
- Hot-swap semantics (how a new bundle replaces the old one atomically)
- Rollback logic
- Trust validation (signature or equivalent)

### E. Risk Control Specification

- Order limits (per-order, per-time-window)
- Position limits (per-market, portfolio-level ready)
- Stale-data rules (feed staleness, parameter staleness thresholds)
- Kill-switch conditions and hierarchy (automatic vs. manual)
- Drawdown thresholds and breach behavior
- Operator procedures (manual halt, manual flatten, degraded-mode activation)
- State snapshot on halt requirements

### F. Real-Time State Schema

The unified data structure the operator console displays:

- Market data health (feed status, latency, last update)
- Order state (working orders, recent fills, cancel/replace activity)
- Inventory state (current position, unrealized PnL)
- Risk state (limit utilization, drawdown, staleness flags, kill-switch status)
- Signal state (current bundle version, receipt time, TTL countdown, validation status)
- Strategy state (current fair value, current quote intents, widening reasons)
- Round-trip order latency (submit→ack, submit→fill, cancel→confirmed)

### G. Repository Plan

- Repo structure and module boundaries
- Shared types location and import strategy
- Config strategy (how parameters are managed, versioned, deployed)
- Testing strategy (unit, integration, replay-based)
- ADR (Architectural Decision Record) template and location

### H. Exchange Selection and Integration Plan

- Polymarket API surface documentation (REST endpoints, WebSocket streams, CLOB mechanics)
- Polygon chain interaction requirements (signing, gas, confirmation, reorg handling)
- API rate limits and throttling behavior
- Wallet and credential management approach
- Fallback behavior if Polymarket API changes or degrades

### I. First Build Plan

- Phase 1a/1b/1c milestones with engineering estimates
- Dependencies between phases (what must complete before what can start)
- External dependencies with timeline risk (exchange access, API keys, funding, VPS provisioning)

### J. Architectural Decision Records (ADRs)

Initial ADRs for major decisions made during Phase 0:

- Language and runtime choice
- State management approach
- Persistence technology
- Single binary vs. microservices
- Advisory bundle transport mechanism
- Observability stack selection

---

## Phase Exit Criteria

Phase 0 is complete when:

1. All deliverables above are produced and approved by the board.
2. Interface contracts are concrete enough that domain agents can build against them without ambiguity.
3. The shared type definitions compile (or are schema-validated if language choice uses a schema-first approach).
4. The risk control spec has specific numbers, not placeholders.
5. External dependencies (exchange access, VPS, credentials) are identified with status and timeline.
