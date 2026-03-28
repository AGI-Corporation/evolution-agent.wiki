# Epoch Tracker

> **File:** `evolution/epoch_tracker.py`
> **Added:** 2026-03-27
> **Module status:** Active

---

## Overview

The **Epoch Tracker** is the lifecycle and fitness-accounting layer of the Evolution-Agent framework. It sits at the center of the evolutionary control loop, between the Supervisor's evaluation cycles and the mutation/selection pipeline.

It is responsible for:

- **Registering** every agent version spawned in an epoch (with full lineage via `parent_id`)
- **Logging** fitness scores once an agent has been evaluated
- **Selecting** the top-N fittest survivors (Hall of Fame) to seed the next generation
- **Checkpointing** state to `epoch_log.json` and appending summaries to the shared `memory.json`

---

## Architecture Position

```
Environment
    │
    ▼
Agent (attempts task)
    │
    ▼
EpochTracker.log_performance()   ← records score
    │
    ▼
EpochTracker.get_top_tested_versions()   ← natural selection
    │
    ▼
Mutator (creates next population)
    │
    ▼
EpochTracker.start_epoch()   ← new generation begins
```

The `Supervisor` calls `start_epoch()` at the top of each `run()` cycle and `save_checkpoint()` before sleeping.

---

## Key Classes & Methods

### `AgentVersion` (dataclass)

| Field | Type | Description |
|---|---|---|
| `version_id` | `str` | Unique ID, format: `agent_<uuid8>_e<epoch>` |
| `epoch` | `int` | Epoch in which this agent was born |
| `parent_id` | `Optional[str]` | Lineage pointer (`None` for seed agents) |
| `mutation_params` | `Dict` | Hyperparameters, architecture tags, git branch |
| `fitness_score` | `float` | Result of evaluation (0.0–1.0) |
| `status` | `str` | `created` → `tested` or `failed` |

---

### `EpochTracker`

#### Constructor
```python
EpochTracker(project_root: str, memory_path: Optional[str] = None)
```
Loads state from `evolution/epoch_log.json` if it exists (resume-safe).

#### `start_epoch()`
Increments `current_epoch`, resets the active `population` dict. Call once per Supervisor cycle.

#### `register_agent(parent_id, mutation_params) → AgentVersion`
Creates and tracks a new agent version for the current epoch.

#### `log_performance(version_id, score, status="tested")`
Records the fitness score after evaluation. Appends to `history` for cross-epoch persistence.

#### `get_top_tested_versions(top_n=3) → List[AgentVersion]`
Returns the top-N fittest agents. Searches the current population first, then falls back to `history` for cross-epoch Hall of Fame lookup.

#### `save_checkpoint()`
Writes `evolution/epoch_log.json` and appends an `epoch_checkpoint` summary entry to `memory.json` (compatible with the `Supervisor.save_memory()` format).

#### `print_leaderboard(top_n=5)`
Pretty-prints the Hall of Fame to stdout.

---

## Checkpoint Files

| File | Purpose |
|---|---|
| `evolution/epoch_log.json` | Full checkpoint: epoch number, population size, top versions, full history |
| `evolution/memory.json` | Shared memory bus — epoch summaries appended alongside bug-fix and feature records |

---

## Integration with Supervisor

Add the following to `evolution/supervisor.py`:

```python
from evolution.epoch_tracker import EpochTracker

class Supervisor:
    def __init__(self, project_root):
        ...
        self.epoch_tracker = EpochTracker(project_root)

    def run(self, interval=30):
        while True:
            self.epoch_tracker.start_epoch()
            # ... existing bug-fix / feature logic ...
            self.epoch_tracker.save_checkpoint()
            time.sleep(interval)
```

Pass `agent.version_id` and fitness scores from your test harness into `log_performance()`.

---

## Version ID Format

```
agent_3f8a1b2c_e4
       ^^^^^^^^  ^
       UUID-8    epoch number
```

This ensures version IDs are sortable by epoch and globally unique across runs.

---

## Related Files

- [`evolution/supervisor.py`](https://github.com/AGI-Corporation/evolution-agent/blob/main/evolution/supervisor.py) — Main orchestration loop
- [`evolution/version_control.py`](https://github.com/AGI-Corporation/evolution-agent/blob/main/evolution/version_control.py) — GitManager for branch/merge ops
- [`evolution/memory.json`](https://github.com/AGI-Corporation/evolution-agent/blob/main/evolution/memory.json) — Shared memory bus
- [`evolution/agents.py`](https://github.com/AGI-Corporation/evolution-agent/blob/main/evolution/agents.py) — Agent definitions (Observer, Architect, etc.)
