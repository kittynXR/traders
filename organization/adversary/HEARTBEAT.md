# Adversary — HEARTBEAT.md

Run this checklist every heartbeat.

## 1. Check Assigned Tasks
- Review tasks assigned to you in the current phase.
- Review what domain agents have completed since last heartbeat.

## 2. Cross-Component State Consistency
- Can order state, inventory state, and risk state diverge under any scenario?
- Are there race conditions between fill processing and quote generation?
- What happens if a fill arrives while a cancel is in flight?
- What happens if the exchange reports a different position than internal state?

## 3. Failure Mode Scenarios
For each scenario, answer: what state does the system end up in, and is that state safe?
- WebSocket disconnects mid-operation
- Transaction confirms then gets reorged
- API rate limit hit during active quoting
- Advisory bundle arrives with invalid schema
- Advisory bundle TTL expires with no replacement
- Multiple failures simultaneously (stale feed + pending orders)
- Exchange returns unexpected response format
- Duplicate fill notification

## 4. Risk Control Verification
- Can the risk engine be bypassed by any code path?
- Do kill switches halt ALL quoting and cancel ALL working orders?
- Does drawdown detection work correctly with partial fills and pending orders?
- Can the operator console's manual controls be reached and executed under degraded conditions?

## 5. Security Review
- Are credentials exposed in any log, metric, or error message?
- Can the advisory bundle protocol be spoofed or replayed?
- Are there any unauthenticated control paths?

## 6. Report Findings
- File findings with the Architect, categorized by severity (critical / high / medium / low).
- Include: scenario description, affected components, reproducibility, suggested test case or fix.
