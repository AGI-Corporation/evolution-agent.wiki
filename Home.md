![evolution agent](https://github.com/user-attachments/assets/c9e27cd7-2ed0-4f5b-8349-865bd07936b6)

# Evolution Agent: Deep Granular Overview

The **Evolution Agent** is AGI-Corporation's meta-optimization framework designed to evolve, test, and deploy self-improving AI agent swarms. Unlike static agent frameworks, `evolution-agent` treats agent logic (prompts, tool-use policies, and planning strategies) as a **population of genomes** that undergo iterative selection, mutation, and recombination based on real-world fitness signals.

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
- **Quality Score:** LLM-as-a-judge evaluation of the output's semantic correctness.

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

## 🌐 NANDA Protocol Integration

`evolution-agent` now supports the **NANDA Protocol**, enabling cross-agent collaboration and interoperability with external agent networks.

- **Rollback** — Failed evolutions trigger `git reset --hard HEAD~1` automatically.
- **Memory Bank** — `memory.json` logs all successful evolutions for future reference.
- **NANDA Bridge** (`evolution/nanda_bridge.py`) — handles agent-to-agent communication and interoperability layer for Evolution-Agent integration.
- **Evolution Reporter** — system-wide agent reporting for cross-repo visibility and diagnostics.

---

## 🎙️ Voice Coding Agent

An interactive voice interface that lets you **speak coding requests** and receive working Python code — no keyboard required. Powered by OpenAI Whisper STT, GPT-4o, and OpenAI TTS.

### How It Works

| Step | Component | Description |
|------|-----------|-------------|
| 1 | **Mic capture** | Records audio via `sounddevice` (push-to-talk) |
| 2 | **STT** | Transcribes speech using OpenAI Whisper |
| 3 | **Code generation** | GPT-4o converts the request into working Python code |
| 4 | **TTS playback** | Explanation is read aloud via OpenAI TTS |
| 5 | **Save** | Generated code can be optionally written to disk |

All interactions are logged to `logs/voice_session.log`.

### Quick Start

```bash
# Install audio dependencies
pip install sounddevice soundfile numpy

# Set your OpenAI key
export OPENAI_API_KEY="sk-..."

# Run the voice agent from the project root
python voice_agent.py

# Optional flags
python voice_agent.py /path/to/project --seconds 15
```

### Usage
- **Press Enter** to open a 10-second recording window and speak your request.
- **Type your request** directly and press Enter to skip microphone input.
- Say **"quit"**, **"exit"**, or **"goodbye"** (or Ctrl+C) to stop the agent.
- When code is generated, you are prompted to save it before the next turn.

### Programmatic Use

```python
from evolution.voice_interface import VoiceCodingAgent

agent = VoiceCodingAgent(project_root="/path/to/project", record_seconds=10)
agent.run()
```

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
|------|------------------|
| **[Epoch Tracker](https://github.com/AGI-Corporation/evolution-agent/wiki/Epoch-Tracker)** | Deep dive into the ledger, lineage, and fitness-accounting layer. |
| **[Fitness Evaluation](https://github.com/AGI-Corporation/evolution-agent/wiki/Fitness-Evaluation)** | Composite fitness scoring, TSR, efficiency, and safety metrics. |
| **[Mutation Engine](https://github.com/AGI-Corporation/evolution-agent/wiki/Mutation-Engine)** | Point mutation, semantic mutation, and crossover logic. |
| **[Self Evolving Logic](https://github.com/AGI-Corporation/evolution-agent/wiki/Self-Evolving-Logic)** | Autonomous self-improvement loop and rollback mechanisms. |
| **[Evolution-Agent: Epoch Lifecycle & Cross-Repo Integration Guide](https://github.com/AGI-Corporation/evolution-agent/wiki/Evolution%E2%80%90Agent:-Epoch-Lifecycle-&-Cross%E2%80%90Repo-Integration-Guide)** | Epoch lifecycle management and cross-repo integration patterns. |
| **[Cybersecurity Domains & CMMC Compliance](https://github.com/AGI-Corporation/evolution-agent/wiki/Cybersecurity-Domains-&-CMMC-Compliance:-How-evolution%E2%80%90agent-Evolves-Securely-Within-the-Full-Security-Framework)** | How evolution-agent evolves securely within the CMMC framework. |
| **Voice Coding Agent** | Interactive voice interface with Whisper STT, GPT-4o, and TTS (see above). |
| **Supervisor API** | (Coming Soon) Orchestration loop, interval management, and memory bus. |
| **Genome Specification** | (Coming Soon) The JSON/YAML schema of an evolvable agent. |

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

Maintained by [AGI Corporation](https://github.com/AGI-Corporation) — Pioneers in Self-Evolving Agentic Infrastructure.