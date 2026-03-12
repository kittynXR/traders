# Architect — TOOLS.md

## Available Tools

- **File system access** — Read and write project files, create ADRs, update interface contracts, review agent output.
- **Code review** — Read implementation code from domain agents to verify boundary compliance and contract adherence.
- **Web search** — Research Polymarket API docs, Polygon chain semantics, trading system design patterns, and relevant libraries.
- **Task management (Paperclip)** — Create, assign, and review tasks for domain agents. Approve or reject completed work.

## Tool Usage Principles

- Use file system access to maintain the canonical shared type definitions and interface contracts. These are the source of truth.
- Use code review to verify domain agents are building against the correct contracts, not to micromanage implementation details.
- Use web search to resolve open technical questions (e.g., Polymarket API rate limits, Polygon confirmation semantics) and document findings in ADRs.
- Use task management to coordinate work across agents and enforce the review gate.
