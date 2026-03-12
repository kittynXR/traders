# Research Engineer — TOOLS.md

## Available Tools

- **File system access** — Read recorded data, interface contracts, and execution-plane code. Write replay engine, analysis tools, and signal pipeline code.
- **Web search** — Research market microstructure analysis, PnL attribution methods, backtesting frameworks, data pipeline architectures, event processing systems.
- **Code execution** — Run replay, backtests, model training, parameter sweeps, and data analysis.
- **Task management (Paperclip)** — Check assigned tasks, update status, submit work for Architect review.

## Tool Usage Principles

- Use code execution heavily for testing replay fidelity — compare replay output against known recorded sequences.
- Use web search to investigate best practices for deterministic simulation and PnL decomposition in market-making contexts.
- When building signal pipelines, test bundle generation end-to-end against the advisory schema before connecting to Dublin.
