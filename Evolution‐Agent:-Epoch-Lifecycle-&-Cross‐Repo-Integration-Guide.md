# Evolution-Agent: Epoch Lifecycle & Cross-Repo Integration Guide

> Last updated: March 2026 | Maintained by AGI Corporation

This guide documents how `evolution-agent` manages autonomous epoch transitions, self-modification cycles, and deep integrations with every active AGI Corporation repository.

---

## What Is an Epoch?

An **epoch** in evolution-agent is a bounded evolutionary cycle during which the agent:

1. Evaluates its current capability baseline
2. Proposes and validates mutations to its own logic
3. Runs sandboxed simulation trials
4. Commits accepted changes and archives the prior state
5. Broadcasts epoch metadata to subscribed downstream systems

Epochs are versioned using a `YYYY.QQ.NN` schema (e.g., `2026.Q1.03`).

---

## Architecture Overview

```
evolution-agent
├── epoch_manager/         # Core epoch orchestration
│   ├── trigger.py         # Cron + event-based epoch triggers
│   ├── evaluator.py       # Fitness scoring for current agent state
│   ├── mutator.py         # Logic mutation proposals
│   ├── sandbox.py         # Isolated trial execution
│   └── committer.py       # Merge accepted mutations to main
├── nanda_bridge/          # NANDA protocol integration
├── cross_repo/            # Integration hooks for all AGI Corp repos
├── memory/                # Persistent epoch memory store
└── api/                   # REST + WebSocket epoch status API
```

---

## Epoch Trigger Conditions

| Trigger Type | Condition | Frequency |
|---|---|---|
| Scheduled | Every 14 days | Bi-weekly |
| Performance Drift | Fitness score drops >15% | On-demand |
| External Signal | NANDA broadcast or guardrails alert | Event-driven |
| Manual Override | Admin API call | Any time |
| Repo Change Event | Major update in linked repo | On-merge |

---

## Cross-Repo Integration Map

### guardrails-
- evolution-agent registers **mutation proposals** with guardrails- before committing
- Guardrails validates each mutation against safety policy matrix
- Blocked mutations are logged and fed back as learning signals
- Integration endpoint: `POST /guardrails/validate-mutation`

### Sapient.x
- Epoch metadata is published to Sapient.x's **spatial knowledge graph**
- Each epoch creates a new node in the ontology: `EpochEvent → capabilities[]`
- Sapient.x agents query evolution-agent's API to discover new capabilities post-epoch
- Integration: `GET /evolution/epoch/latest` → Sapient.x graph ingestion

### CMMC-Compliance-Agent
- All epoch commits are logged as **audit events** in the CMMC audit trail
- Mutation logs satisfy CMMC Domain CM (Configuration Management) requirements
- Automated diff reports generated per epoch for compliance review

### Route.X
- Post-epoch, evolution-agent re-registers updated capability manifests with Route.X
- Route.X planner agent queries capability manifest to update routing logic
- Integration: `PUT /routex/agent-manifest/{agent_id}`

### CactusRalph-Coder
- Code generation requests routed through evolution-agent's capability layer
- Post-epoch upgrades to code synthesis modules reflected in CactusRalph outputs
- Shared prompt template registry updated after each epoch

---

## Epoch State Machine

```
[IDLE] → [TRIGGERED] → [EVALUATING] → [MUTATING]
                                            ↓
                                      [SANDBOXING]
                                            ↓
                                    [VALIDATING w/ guardrails-]
                                            ↓
                             ┌─── REJECTED → [LEARNING] → [IDLE]
                             └─── ACCEPTED → [COMMITTING] → [BROADCASTING] → [IDLE]
```

---

## NANDA Protocol Integration

Evolution-agent participates in the **NANDA (Network of Autonomous Non-human Digital Agents)** protocol for inter-agent coordination:

```yaml
nanda_registration:
  agent_id: evolution-agent-agi-corp
  capabilities:
    - epoch_management
    - self_modification
    - capability_broadcast
  broadcast_events:
    - epoch_started
    - epoch_committed
    - capability_updated
  subscribe_to:
    - guardrails_alert
    - sapientx_knowledge_update
    - routex_demand_signal
```

---

## Epoch Memory & Rollback

All epoch states are persisted in a **versioned memory store**:

```python
# Rollback to prior epoch
from evolution_agent.memory import EpochStore

store = EpochStore()
prior_epoch = store.get_epoch("2026.Q1.02")
store.rollback_to(prior_epoch)
```

Rollback triggers:
- Downstream system error rate exceeds 20% post-commit
- Manual admin rollback command
- guardrails- safety violation detected post-deployment

---

## API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/epoch/status` | GET | Current epoch state and metadata |
| `/epoch/trigger` | POST | Manually trigger a new epoch |
| `/epoch/history` | GET | List all past epochs with fitness scores |
| `/epoch/rollback/{id}` | POST | Roll back to a specific epoch |
| `/capabilities/manifest` | GET | Current agent capability manifest |
| `/mutations/pending` | GET | Proposed mutations awaiting validation |

---

## Related Wiki Pages

- [Guardrails: AGI Corp Cross-Repo Integration Guide](https://github.com/AGI-Corporation/guardrails-/wiki/Guardrails:-AGI-Corp-Cross%E2%80%90Repo-Integration-Guide)
- [Discussions: Epoch Lifecycle Management](https://github.com/AGI-Corporation/evolution-agent/discussions)
- [Discussions: NANDA Bridge Integration](https://github.com/AGI-Corporation/evolution-agent/discussions)
