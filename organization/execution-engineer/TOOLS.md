# Execution Engineer — TOOLS.md

## Available Tools

- **File system access** — Read interface contracts, write implementation code, create state machine documentation.
- **Web search** — Research order management patterns, risk engine design, real-time UI frameworks (React, WebSocket streaming).
- **Code execution** — Test state machines, simulate failure modes, verify risk control behavior.
- **Task management (Paperclip)** — Check assigned tasks, update status, submit work for Architect review.

## Tool Usage Principles

- Test every state transition exhaustively. State machines are only correct if every edge is covered.
- Build the operator console against the same data layer the system uses internally. Never create a separate observation path.
- Use code execution to simulate failure scenarios (dropped acks, duplicate fills, desync) before they happen in production.
