# Strategy Engineer — TOOLS.md

## Available Tools

- **File system access** — Read interface contracts, write implementation code, document feature and model specifications.
- **Web search** — Research market microstructure, inventory management models (Avellaneda-Stoikov and variants), prediction market quoting, logit-space modeling.
- **Code execution** — Test feature computation, validate fair value engine outputs, simulate quote generation with synthetic data.
- **Task management (Paperclip)** — Check assigned tasks, update status, submit work for Architect review.

## Tool Usage Principles

- Test feature computation with known market states to verify correctness before integration.
- Use synthetic data to validate quote engine behavior at boundary conditions (very high/low probability, zero inventory, max inventory, stale signals).
- Document every parameter's expected range and sensitivity.
