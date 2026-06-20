# Company Brain: Reasoning & Retrieval Services
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Governance

---

## 1. Executive Summary

The **Eldrion Company Brain** is the central reasoning, context evaluation, and analytics service of the ecosystem. It operates as a standalone FastAPI backend running on port `8090`. It analyzes incoming task parameters, retrieves the most appropriate contextual decisions and skills, calibrates decision weights, and monitors memory retrieval efficiency.

---

## 2. Core Modules & Responsibilities

### 2.1 Context Router
* **Purpose:** Matches developer tasks to relevant ADRs, failures, instincts, and skills.
* **Responsibilities:**
  - Performs keyword matching and dependency proximity checks on the Knowledge Base schemas.
  - Dynamically builds a dependency graph using node links to trace affected architectural nodes.
  - Assembles the context payload injected into developer agents.
* **Interface:**
  - **Endpoint:** `POST /api/brain/route_context`
  - **Input Payload:** `{ "task_description": string, "files_affected": string[] }`
  - **Output:** `{ "retrieved_memories": MemoryObject[], "routing_confidence": float }`

### 2.2 Confidence Calibration
* **Purpose:** Calibrates confidence scores using historical metrics to prevent overconfidence.
* **Responsibilities:**
  - Calculates the Expected Calibration Error (ECE) across active task runs.
  - Fits Platt Scaling parameters (Sigmoid calibration curves) against expected vs. observed success rates.
* **Interface:**
  - **Endpoint:** `GET /api/brain/observatory` (returns calibration curves and Platt coefficients).

### 2.3 Retrieval Observatory
* **Purpose:** Analytics layer monitoring memory usage patterns.
* **Responsibilities:**
  - Records which memory items (ADRs, skills, etc.) are selected, ignored, or associated with task success.
  - Identifies combinations of memories that result in high rates of success or regression.
  - Exposes metrics for compiler logs.
* **Interface:**
  - **Endpoint:** `GET /api/brain/observatory` (exposes distribution stats, ECE, and combination analyses).

### 2.4 Memory Decay
* **Purpose:** Reduces weights of obsolete, redundant, or contradictory memories over time.
* **Responsibilities:**
  - Implements exponential weight decay based on age, inactivity, and fail counts.
  - Flags memories with weights below threshold (`0.70`) as low-impact.
* **Interface:**
  - **Endpoint:** `GET /api/brain/decay`
  - **Output:** `{ "decayed_memories": DecayedObject[], "low_impact_warnings": string[] }`

### 2.5 Benchmarking Framework
* **Purpose:** Automates validation of the routing algorithms against historical test suites.
* **Responsibilities:**
  - Compares context router recommendations against a golden dataset of evaluated tasks.
  - Measures routing latency, precision, and recall.
* **Interface:** Standalone CLI tool (`src/benchmarking/execution_evaluator.py`).
