# Mutation Engine: Algorithmic Diversity & Semantic Evolution

The **Mutation Engine** is the creative core of the Evolution-Agent framework. It is responsible for transforming successful "Hall of Fame" agents into a new generation of diverse, experimental versions by modifying their underlying "Genomes."

---

## 🛠️ How Mutation Works

Unlike standard genetic algorithms that mutate binary strings, the `evolution-agent` Mutation Engine operates on **Semantic Genomes**—structured configurations containing:
- **System Prompts:** The instructions that define agent behavior.
- **Tool-Call Policies:** Probability weights for specific API/MCP interactions.
- **Planning Strategies:** Parameters for task decomposition and re-planning.

### 1. Semantic Mutation (LLM-Driven)
The engine uses a "Meta-Mutator" LLM to rewrite segments of an agent's system prompt. It can be configured to:
- **Simplify:** Reduce verbosity to improve latency.
- **Specialize:** Add domain-specific context (e.g., "Think like a Rust security auditor").
- **Creative Leap:** Drastically change the persona or logic flow to break out of fitness plateaus.

### 2. Parameter Tweak (Point Mutation)
Modifies scalar values within the genome, such as:
- `temperature` and `top_p` settings.
- `max_search_depth` for planning agents.
- Thresholds for triggering safety guardrails.

---

## 🧬 Crossover (Recombination)

Crossover allows the system to merge the "best of both worlds" from two parents:
- **Parent A:** High success rate in code generation.
- **Parent B:** Low latency and efficient tool-use.
- **Offspring:** Inherits Parent A’s prompt logic and Parent B’s tool-use policy.

---

## 🛡️ Safeguards: Avoiding Fitness Collapse

Uncontrolled mutation can lead to "Garbage In, Garbage Out." The engine implements several safeguards:
- **Elitism:** The top $N$ agents are cloned directly into the next epoch with zero mutation.
- **Diversity Cap:** Prevents the population from becoming too similar (converging on a local optimum).
- **Guardrail Pre-Validation:** Mutations are passed through `guardrails-` before being deployed to ensure the new "mutant" agent hasn't lost its core safety constraints.

---

## ⚙️ Configuration Example

```python
mutator = MutationEngine(
    semantic_rate=0.4,    # 40% chance of LLM-driven prompt rewrite
    parameter_rate=0.2,   # 20% chance of tweaking scalars
    crossover_rate=0.3,   # 30% chance of multi-parent recombination
    elitism_count=2       # Always keep the top 2 survivors
)
```

---
*Maintained by the AGI-Corporation Engineering Team.*