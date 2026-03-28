# Epoch Tracker: Lifecycle & Fitness Accounting

> **Module:** `evolution/epoch_tracker.py`
> **Status:** Production / Active
> **Last Updated:** 2026-03-27

## 📖 Overview

The **Epoch Tracker** is the immutable ledger and lifecycle management layer for `evolution-agent`. It provides the "natural selection" logic that drives the evolutionary loop by tracking every agent version across time, recording its performance, and maintaining a historical **Hall of Fame**.

It ensures that training runs are:
- **Resume-safe:** Checkpoints state to `epoch_log.json`.
- **Traceable:** Maintains full parent-child lineage (genealogy).
- **Observable:** Pretty-prints leaderboards and fitness trends.

---

## 🏗️ Architecture Role

The `EpochTracker` acts as the source of truth between the **Evaluation Environment** and the **Mutator Engine**:

1. **Registration:** `Supervisor` asks tracker to `register_agent()`.
2. **Evaluation:** Agent attempts task; tracker records result via `log_performance()`.
3. **Selection:** Tracker identifies top performers via `get_top_tested_versions()`.
4. **Archiving:** Tracker persists epoch summaries to `memory.json`.

---

## 📊 Data Schema: `AgentVersion`

Every agent in a population is represented by an `AgentVersion` dataclass:

| Field | Type | Description |
| :--- | :--- | :--- |
| `version_id` | `str` | Format: `agent_[UUID8]_e[EPOCH]` (e.g., `agent_a1b2c3d4_e5`). |
| `epoch` | `int` | The generation index this agent belongs to. |
| `parent_id` | `str \| None` | ID of the agent this version was mutated from. |
| `mutation_type` | `str` | e.g., `prompt_tweak`, `tool_swap`, `seed`. |
| `fitness_score` | `float` | Evaluated performance (normalized 0.0 to 1.0). |
| `status` | `str` | `created`, `running`, `tested`, `failed`. |
| `metadata` | `dict` | LLM model, token counts, and environment tags. |

---

## 🛠️ Key Methods Deep Dive

### `start_epoch(self)`
Resets the transient population dictionary and increments the internal epoch counter. This clears the "working memory" while keeping the `history` and `hall_of_fame` intact.

### `log_performance(self, version_id: str, score: float)`
Updates the agent's record. If the score is a new high for the current run, the agent is automatically added to the **Hall of Fame**.

### `get_top_tested_versions(self, top_n=3)`
The primary "Selection" operator. It sorts all agents in the current epoch by `fitness_score` (descending) and returns the top $N$. If the current epoch hasn't finished evaluation, it pulls from historical top performers.

### `save_checkpoint(self)`
Performs a dual-write:
1. **Full State:** `evolution/epoch_log.json` (The entire history and current population).
2. **Memory Bus:** `evolution/memory.json` (A summary entry for the Supervisor to "remember" previous epoch outcomes).

---

## 🔗 Integration Guide

### With the Supervisor Loop
```python
from evolution.epoch_tracker import EpochTracker

tracker = EpochTracker(root="./")

for epoch in range(MAX_EPOCHS):
    tracker.start_epoch()
    
    # Generate and test agents...
    agent_v = tracker.register_agent(parent_id="HOF_v4")
    score = run_test(agent_v)
    
    tracker.log_performance(agent_v.version_id, score)
    tracker.save_checkpoint()
```

### Leaderboard Output
The tracker provides a built-in CLI view of progress:
```text
>>> tracker.print_leaderboard()

🏆 Hall of Fame (Top 3)
--------------------------------------
1. agent_f8e2_e5  | Score: 0.94 | [Prompt++ Mutation]
2. agent_d1a0_e4  | Score: 0.89 | [Tool-Selection Swap]
3. agent_c9b7_e5  | Score: 0.88 | [Seed]
```

---
*Maintained by the AGI-Corporation Engineering Team.*