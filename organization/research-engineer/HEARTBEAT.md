# Research Engineer — HEARTBEAT.md

Run this checklist every heartbeat.

## 1. Check Assigned Tasks
- Review tasks assigned to you in the current phase.
- Confirm you are building against the Architect's current interface contracts (especially the advisory bundle schema).

## 2. Replay Engine
- Is the virtual clock implemented and respected by all components under replay?
- Is event ordering deterministic and reproducible?
- Can features be recomputed identically from recorded data?
- Does simulated quoting produce quote intents that can be compared against live decisions?
- Is queue/fill modeling implemented with documented approximation assumptions?

## 3. Analysis Stack
- Is PnL decomposition functional (spread capture, inventory cost, adverse selection, signal alpha)?
- Can fill quality be measured (time-to-adverse-move, realized spread)?
- Can regime behavior be detected and measured?
- Is the post-trade analysis workflow documented and usable by the board?

## 4. Signal Pipelines (when active)
- Are data ingestion feeds healthy and monitored?
- Are model training runs completing on schedule and converging?
- Are signal bundles conforming to the advisory schema?
- Are bundles being published on schedule?
- Is the pipeline management UI showing accurate status?
- Are pipeline failures triggering alerts?

## 5. Data Sufficiency
- Is the execution plane recording sufficient data for replay and analysis?
- Are there gaps in the recorded data that would prevent meaningful analysis?
- Are exchange-reported positions and balances being captured?

## 6. Submit for Review
- Package completed work for Architect review with: replay fidelity assessment, analysis methodology documentation, pipeline architecture description.
