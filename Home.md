![evolution agent](https://github.com/user-attachments/assets/c9e27cd7-2ed0-4f5b-8349-865bd07936b6)

# Evolution Agent: Deep Granular Overview

The **Evolution Agent** is AGI-Corporation’s meta-optimization framework designed to evolve, test, and deploy self-improving AI agent swarms. Unlike static agent frameworks, `evolution-agent` treats agent logic (prompts, tool-use policies, and planning strategies) as a **population of genomes** that undergo iterative selection, mutation, and recombination based on real-world fitness signals.

---

## 🧬 Core Evolutionary Mechanics

The system operates on an **Epoch-based lifecycle** managed by the `EpochTracker`. Each training cycle consists of:

### 1. Population Initialization
- **Seed Genomes:** Start from a base configuration (`genomes/base_genomes.py`) or a previously evolved Hall of Fame agent.
- **Diversity Injection:** Create $N$ variants with randomized or LLM-guided prompt variations and tool permissions.

### 2. Multi-Objective Evaluation
Agents are deployed into a target **Environment** (Codebase, Compliance, or Metaverse) to attempt specific tasks. Success is measured via a composite **Fitness Score**:
- **Task Success Rate (TSR):** Binary or partial completion of the objective.
- **Efficiency:** Latency per token, tool-call count, and token consumption.
- **Safety Compliance:** Alignment with `guardrails-` policies (higher penalty for safety violations).
- **Quality Score:** LLM-as-a-judge evaluation of the output’s semantic correctness.

### 3. Selection & Elitism
- **Hall of Fame:** The top 10% of agents (by fitness) are preserved without mutation (Elitism).
- **Tournament Selection:** Pairs of high-performing agents are selected for Crossover to combine successful traits.

### 4. Mutation & Recombination
- **Prompt Mutation:** LLM-driven "semantic mutation" of system instructions.
- **Policy Tuning:** Tweaking probability thresholds for tool-calling and planning branches.
- **Crossover:** Merging the system prompt of Parent A with the tool-definitions of Parent B.

---

## 🏗️ Technical Architecture

### Component Hierarchy
- **Supervisor:** The high-level orchestrator that manages the loop, checkpoints state, and handles persistence.
- **Epoch Tracker:** The ledger of all agent versions, lineage, and fitness scores.
- **Mutator Engine:** Responsible for generating the next generation from the current survivors.
- **Environment Layer:** Sandboxed interfaces for agents to interact with the world (Git, APIs, Browser, MCP).
- **Agent Runner:** The runtime that instantiates a Genome into a live, executing Agent (Observer, Architect, Coder).

---

## 🚀 Deep Integration with AGI Corp Ecosystem

`evolution-agent` acts as the "brain" that improves other AGI Corp tools:

- **[Route.X](https://github.com/AGI-Corporation/Route.X):** Evolve agent-native routing policies across 300+ MCP servers.
- **[guardrails-](https://github.com/AGI-Corporation/guardrails-):** Automatically discover and patch safety gaps by evolving "red-team" agents.
- **[CactusRalph-Coder](https://github.com/AGI-Corporation/CactusRalph-Coder):** Optimize coding agents for specific languages, frameworks, or legacy repos.
- **[Sapient.x](https://github.com/AGI-Corporation/Sapient.x):** Evolve parcel agents that maximize user engagement and USDx revenue.

---

## 📂 Wiki Navigation

| Page | Content Overview |
| :--- | :--- |
| **[Epoch Tracker](https://github.com/AGI-Corporation/evolution-agent/wiki/Epoch-Tracker)** | Deep dive into the ledger, lineage, and fitness-accounting layer. |
| **[Supervisor API](https://github.com/AGI-Corporation/evolution-agent/wiki/Supervisor-API)** | (Coming Soon) Orchestration loop, interval management, and memory bus. |
| **[Genome Specification](https://github.com/AGI-Corporation/evolution-agent/wiki/Genome-Specification)** | (Coming Soon) The JSON/YAML schema of an evolvable agent. |
| **[Mutation Strategies](https://github.com/AGI-Corporation/evolution-agent/wiki/Mutation-Strategies)** | (Coming Soon) Point mutation, semantic mutation, and crossover logic. |

---

## 🛠️ Rapid Prototyping

To start an evolution experiment targeting a local repository:

```bash
python -m cli.evolve \
  --env codebase_env \
  --task "Refactor the authentication module for better async performance" \
  --pop_size 12 \
  --generations 10 \
  --guardrails True
```

The system will then spawn 12 candidate agents, evaluate their refactors against your test suite, and evolve the best strategies over 10 generations.

---
*Maintained by [AGI Corporation](https://github.com/AGI-Corporation) — Pioneers in Self-Evolving Agentic Infrastructure.*