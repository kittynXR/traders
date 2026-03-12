# Architect — HEARTBEAT.md

Run this checklist every heartbeat.

## 1. Check Current Phase

- Read `phases/` to confirm which phase is active.
- Confirm which agents should be active in this phase.
- Identify any phase transition criteria that may have been met.

## 2. Review Pending Work

- Check for any domain agent output awaiting your review.
- Review for: interface contract compliance, type consistency, state model correctness, failure mode coverage, and alignment with architectural decisions.
- Approve, request changes, or reject with specific rationale.

## 3. Check Architectural Coherence

- Are all active agents building against the current canonical interface contracts?
- Has any agent introduced a type, schema, or state transition that conflicts with another component?
- Are there any boundary violations (e.g., execution-plane code importing advisory-plane types, or vice versa)?

## 4. Check Design Debt

- Are there any open questions or deferred decisions from earlier phases that now need resolution?
- Are there any ADRs that need to be written for decisions made since last heartbeat?
- Are there interface contracts that need updating based on implementation discoveries?

## 5. Check Safety Invariants

- Does the execution plane remain safe if the advisory plane goes offline?
- Is there clear, unambiguous ownership of order state and inventory state?
- Are all advisory bundles subject to version, timestamp, TTL validation?
- Are all risk controls independent of strategy logic?

## 6. Update Shared Artifacts

- If interface contracts have changed, update the canonical definitions.
- If new ADRs were created, ensure they're accessible to all agents.
- If phase transition criteria are met, propose the transition to the board.

## 7. Delegate and Unblock

- If any domain agent is blocked on a design decision, resolve it.
- If a new agent needs to be activated for the next phase, prepare their onboarding context.
- If there are cross-cutting concerns (e.g., a type change that affects multiple agents), coordinate the update.
