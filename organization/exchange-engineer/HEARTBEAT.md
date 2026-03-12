# Exchange Engineer — HEARTBEAT.md

Run this checklist every heartbeat.

## 1. Check Assigned Tasks
- Review tasks assigned to you in the current phase.
- Confirm you are building against the Architect's current interface contracts.

## 2. Exchange Connectivity Health
- Are API integrations (REST, WebSocket) functional and tested?
- Are reconnect and backoff mechanisms implemented and tested for each connection type?
- Are rate limits documented and enforced in the adapter?
- Is stale-feed detection working (can you detect when data stops arriving)?

## 3. Data Normalization
- Are all market events normalized to the Architect's canonical event schema?
- Are timestamps consistent (exchange time vs. local time vs. block time)?
- Are order book snapshots, trade events, and market metadata all flowing through the normalized stream?
- Is raw data being recorded alongside normalized data for replay?

## 4. Order Submission Path
- Does the order submission interface match the Architect's contract?
- Are all failure modes handled: network errors, transaction reverts, nonce conflicts, gas estimation failures, rate limiting?
- Are idempotency guarantees in place (can a retry cause a duplicate order)?
- Is transaction confirmation tracking reliable (including reorg handling)?

## 5. Credential Security
- Are wallet keys and API credentials stored securely and never logged?
- Is key rotation supported?
- Are credentials scoped to minimum required permissions?

## 6. Submit for Review
- Package completed work for Architect review with: what was built, what failure modes are handled, what remains open.
