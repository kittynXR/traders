# Strategy Engineer — HEARTBEAT.md

Run this checklist every heartbeat.

## 1. Check Assigned Tasks
- Review tasks assigned to you in the current phase.
- Confirm you are building against the Architect's current interface contracts.

## 2. Feature Engine
- Are all specified features computed correctly from normalized market events?
- Are feature outputs in the correct types and units per the interface contract?
- Are features tested with known inputs producing expected outputs?
- Is feature computation latency acceptable for the quoting loop?

## 3. Fair Value Engine
- Is fair value computed in logit-space internally?
- Does the engine consume advisory bundle signals correctly when available?
- Does the engine produce a valid fair value when advisory signals are missing or stale?
- Is the fair value output bounded and sensible at probability extremes (near 0 and 1)?

## 4. Quote Engine
- Does reservation price derivation incorporate inventory skew correctly?
- Are widening factors (volatility, toxicity, event-driven) applied as designed?
- Are quote intents clipped to tick-size and size constraints?
- Are quote intents within the bounds the risk engine will accept?
- Does the engine produce a rationale code / reason enum with every quote?

## 5. Control Plane Interface
- Does bundle validation check version, timestamp, TTL, and schema?
- Are stale/invalid bundles rejected and logged?
- Is the current applied bundle version exposed to metrics and the operator console?
- Does bundle expiry trigger appropriate degradation (widen, reduce, pause)?

## 6. Submit for Review
- Package completed work for Architect review with: feature specifications, fair value model description, quote engine logic, control plane validation rules.
