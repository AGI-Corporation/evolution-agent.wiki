
![evolution agent](https://github.com/user-attachments/assets/c9e27cd7-2ed0-4f5b-8349-865bd07936b6)


Here is a vivid, comprehensive wiki **Home** page you can paste into `https://github.com/AGI-Corporation/evolution-agent/wiki` and then expand into subpages as the project grows. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

# Evolution Agent

The **Evolution Agent** is an experimental AI-native agent system that doesn’t just execute tasks – it **evolves** them. Built on top of the AGI-Corporation/ralph foundation, it treats prompts, tools, and workflows as living organisms that adapt to their environment: your repo, your users, and your constraints. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

Instead of a single, static “assistant,” the Evolution Agent maintains a dynamic population of agents, strategies, and prompts that compete, cooperate, and improve over time, guided by performance signals from real tasks. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## Concept and Design Goals

The core idea is to bring **evolutionary search** to applied AI agents: rather than hand-tuning prompts, tools, and chains, we let them mutate, recombine, and be selected based on measurable outcomes. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

Primary goals:

- **Adaptive performance** – Automatically discover better prompts, tool sequences, and policies as tasks are repeated. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **Robustness** – Maintain diversity in the agent population so the system can pivot when context shifts or tools break. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **Observability** – Log, score, and replay high-performing “agent genomes” so humans can audit and refine them. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **Modularity** – Allow plug-and-play tools (code editing, web search, simulations, CMMC APIs, etc.) wired into the evolutionary loop. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## High-Level Architecture

While the implementation details live in the repo, the system can be understood as four main layers orchestrating evolving agents. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

1. **Environment Layer**  
   - Defines tasks, reward functions, and constraints (e.g., “fix tests in this repo,” “draft CMMC SSP sections,” “optimize a prompt”). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
   - Provides interfaces to real-world resources: codebases, APIs, data stores, simulations. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

2. **Genome & Population Layer**  
   - Represents each agent configuration as a **genome**: model choice, prompts, tool sets, planning strategy, and safety rules. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
   - Maintains a **population** of genomes, each capable of instantiating a runnable agent. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

3. **Evolution Engine**  
   - Runs episodes in which agents attempt tasks, collect logs, and receive scores (fitness). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
   - Applies evolutionary operators: mutation (tweak prompts or parameters), crossover (combine parts of strong genomes), selection (keep top performers). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

4. **Execution & Orchestration Layer**  
   - Provides a unified API to “ask the Evolution Agent to solve X,” while internally routing work to candidate agents. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
   - Surfaces best-performing results plus diagnostics about which genomes produced them. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## Example Use Cases

The Evolution Agent is designed to be **repo- and domain-agnostic**, making it a natural fit for AGI Corp’s other projects. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

- **Code evolution**  
  - Discover better coding agents for complex repos (e.g., CactusRalph-Coder, CMMC backend). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
  - Evolve prompts that lead to safer, more reliable refactors and feature additions. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

- **Compliance & GRC**  
  - Tune agents that interact with the CMMC MCP server to maximize coverage and minimize assessor time. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
  - Experiment with different questioning strategies to extract evidence from humans and systems efficiently. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

- **Metaverse and Sapient OS**  
  - Evolve parcel-specific agents in Sapient.x that adapt to user behavior, time of day, or parcel objectives. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
  - Optimize conversational flows and action policies for immersive experiences. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

- **Prompt & tool R&D**  
  - Treat prompts as evolvable assets; run tournaments to find variants that consistently outperform baselines. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## Repository Layout (Conceptual)

This wiki describes the conceptual layout you’ll find or build in the repo. Use it as a guide when exploring the codebase. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

```text
evolution-agent/
  README.md
  requirements.txt

  evolution/
    genomes/
      base_genomes.py        # Canonical starting configurations
      mutation.py            # Operators for changing genomes
      crossover.py           # Recombining two genomes
      selection.py           # Fitness-based selection methods
    population.py            # Population management
    fitness/
      metrics.py             # Task-specific scoring functions
      logging.py             # Run logs, traces, telemetry

  environments/
    codebase_env.py          # Tasks defined over Git repos
    compliance_env.py        # Tasks defined over CMMC / OSCAL APIs
    metaverse_env.py         # Tasks for Sapient.x / parcel agents

  agents/
    runner.py                # Turn a genome into a live agent
    tools/
      git_tools.py           # Repo operations
      http_tools.py          # API calls
      mcp_tools.py           # Model Context Protocol integration
      sandbox_tools.py       # Local execution, simulations

  cli/
    evolve.py                # Command-line entry point for running experiments

  docs/
    experiments.md           # Example experiment setups and results
    design.md                # Deep-dive into architecture
```


***

## Getting Started

This section outlines a typical workflow for running your first evolutionary experiment. Adapt the commands to match the actual repository structure. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

1. **Install dependencies**

```bash
git clone https://github.com/AGI-Corporation/evolution-agent.git
cd evolution-agent
pip install -r requirements.txt
```


2. **Configure your environment**

- Create a `.env` file or use environment variables for API keys (LLMs, MCP hosts, GitHub, etc.). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- Point environments at the resources you care about (e.g., a local CMMC backend, a Sapient.x parcel, or a code repo). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

3. **Run a simple evolution loop**

```bash
python -m cli.evolve \
  --env codebase_env \
  --task "fix failing tests in this repo" \
  --population-size 8 \
  --generations 5
```


4. **Inspect results**

- Check logs to see which genomes performed best and what changes they made. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- Save high-performing genomes as **baselines** for future experiments or production agents. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## Evolution Concepts in Practice

To make the underlying ideas easy to work with, the project exposes explicit concepts you can modify. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

- **Genome** – A structured config describing the agent (model, prompts, tools, planning style, safety checks). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **Episode** – One attempt to solve a task with a specific genome, producing logs, artifacts, and a score. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **Fitness** – A function that turns episode outcomes into numbers (e.g., tests passed, time taken, human rating). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **Generation** – A full cycle where all genomes are evaluated, then selected and mutated to form the next population. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

By editing these pieces, you can shift from “generic evolution” to tightly honed R&D loops for your domain. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## Integration with Other AGI Corp Projects

The Evolution Agent is designed to plug into the rest of the AGI Corp ecosystem. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

- **CactusRalph-Coder** – Evolve better coding strategies and agent profiles for stubborn repos. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **CMMC** – Evolve MCP-based compliance agents that minimize time-to-SSP and maximize control coverage. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- **Sapient.x / Sapient OS** – Evolve parcel-level agents that adapt to user behavior in the metaverse. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

This makes evolution-agent a **meta-tool**: it improves the agents that run everywhere else. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## Roadmap

Areas where evolution-agent can grow: [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

- Richer fitness functions combining automated metrics (tests, scores) with human feedback. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- Visualization tools to explore the lineage of high-performing genomes. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- Library of “starter genomes” tuned for common AGI Corp stacks (FastAPI backends, React frontends, CMMC MCP flows). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- Distributed evolution runs using containers or cloud jobs for large-scale experiments. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

***

## Contributing

Contributions are welcome, especially from researchers and engineers exploring **auto-optimization of agents and prompts**. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

You can help by:

- Adding new environments, tools, or fitness metrics. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- Documenting experiments and sharing what worked (and what failed). [github](https://github.com/AGI-Corporation/evolution-agent/wiki)
- Improving logging, visualization, and safety mechanisms around automated changes. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)

Fork the repo, open an issue with your idea or bug, then submit a pull request following the project’s coding style and structure. [github](https://github.com/AGI-Corporation/evolution-agent/wiki)