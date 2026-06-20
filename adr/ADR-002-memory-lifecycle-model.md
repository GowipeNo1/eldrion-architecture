# ADR-002: Eldrion Memory Lifecycle & Telemetry Decay Model

* **Status:** Accepted
* **Date:** 2026-06-21
* **Author:** Chief Systems Architect

---

## Context

As agents run tasks across products, they generate telemetry logs. If the platform retains every single historical log, context windows will bloat, leading to search latencies and high token costs. Conversely, if memory is discarded too early, the platform loses its capacity to learn from past failures and mistakes.

We need a systematic lifecycle model that routes temporary execution data, decays obsolete records, promotes high-value patterns, and prunes low-impact metrics.

---

## Decision

We establish the **Eldrion Memory Lifecycle Model** consisting of four stages: Ingestion, Calibration, Decay, and Pruning.

```text
 [ Ingestion ] ──> [ Calibration ] ──> [ Decay ] ──> [ Pruning / Archiving ]
  (Outcomes)        (Sigmoid/Platt)     (Exponential)   (Weight < 0.70/Obsolete)
       │                                     ▲
       └───────────> [ Promotion ] ──────────┘
                    (High Success)
```

---

## Operational Details

### 1. Ingestion (Transient State)
* Task execution outcomes are posted to `POST /api/brain/log_outcome` by consumers.
* Telemetry logs are appended to `context_router_telemetry.json`.
* Initial entry is assigned a base weight of `1.0` in the registry.

### 2. Calibration (Cognitive Adaptation)
* Company Brain calculates the Expected Calibration Error (ECE).
* Sigmoid-based Platt Scaling curves are updated periodically to adjust retrieval baseline scores.
* Success counts increase item weights; failures decrease item weights.

### 3. Decay (Exponential Aging)
* Memory weights decay exponentially over time if they are not selected or verified.
* The decay function is defined as:
  $$W(t) = W_0 \cdot e^{-\lambda \cdot t}$$
  where:
  - $W_0$ is the initial weight (or last calibrated weight).
  - $\lambda$ is the decay constant (default: `0.05` per week).
  - $t$ is the idle duration (number of task runs where the item was not selected).
* Memory items whose weights drop below the **Low-Impact Threshold (`0.70`)** are flagged for warnings in the Retrieval Observatory.

### 4. Promotion (Pattern Extraction)
* Temporary execution logs that show a high success rate (e.g. 5+ consecutive successes with positive feedback scores) are promoted:
  - Developer-extracted lessons are written to the `Instinct Registry`.
  - Recurrent bug categories are consolidated into structural `Failure Profiles` (e.g. `FAIL-NNN`).

### 5. Pruning (Context Optimization)
* Pruning runs automatically during Stage 4 daily sync cycles.
* Items marked as **Low-Impact** (weight $< 0.70$) for more than 30 days are archived:
  - Removed from the active `memory_impact_registry.json`.
  - Stored inside the `archives/` directory of the Knowledge Base.
  - Helps keep the context routing engine fast and lightweight.

---

## Rationale

1. **Context Window Efficiency:** Eliminating unused, degraded, or obsolete files prevents context bloat.
2. **Dynamic Adaptation:** Platt scaling and exponential decay ensure the system adapts to changes in coding styles, tooling, or infrastructure.
3. **No Loss of History:** Archiving records rather than permanently deleting them preserves historic audit trails.

---

## Consequences

* **Pros:**
  - Automatic context footprint optimization.
  - Active learning curves based on actual success.
* **Cons:**
  - Archiving items might occasionally require manual "restoration" if an old codebase pattern becomes relevant again.
