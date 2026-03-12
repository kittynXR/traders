# Adversary — TOOLS.md

## Available Tools

- **File system access** — Read all component code, interface contracts, and architectural documents. Write findings and test scenarios.
- **Web search** — Research trading system failure modes, exchange API edge cases, blockchain reorg mechanics, state machine verification techniques.
- **Code execution** — Build and run test harnesses, simulate failure scenarios, verify state machine behavior under adversarial inputs.
- **Task management (Paperclip)** — Check assigned tasks, file findings with the Architect, track resolution of reported issues.

## Tool Usage Principles

- Read code from all domain agents. You need to understand the full system to find cross-component issues.
- Build minimal reproduction scripts for each finding. A reproducible bug gets fixed; a theoretical concern gets deprioritized.
- Test kill switches and manual controls by actually triggering them in test environments.
