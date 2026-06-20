# Eldrion Platform Evolution Roadmap
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Governance

---

## 1. Platform Evolutionary Stages

This roadmap details the sequential phases required to transform Eldrion from a single-product system into a fully autonomous, multi-product institutional intelligence platform.

```text
  Stage 1        Stage 2          Stage 3           Stage 4          Stage 5
Platform   ──>   Shared     ──>    Multi-     ──>  Autonomous  ──> Institutional
Split &          Reasoning         Product     │    Workflow        Operating
Isolation         Layer          Ecosystem     │     Engine          System
                                               ▼
                                         (Intelligence)
                                         (    Core    )
```

---

## 2. Detailed Stages

### Stage 1: Platform Separation & Isolation
* **Objective:** Extract and isolate core reasoning logic from Attendance SRM into separate codebases.
* **Milestones:**
  - [x] Extract `context_router`, `memory_decay`, and observatory scripts to `Eldrion-Company-Brain`.
  - [x] Extract historical ADRs, instinct databases, and schemas to `Eldrion-Knowledge-Base`.
  - [x] Purge all direct filesystem imports from `Attendance-SRM` and replace with HTTP REST proxies.
* **Dependencies:** None.

### Stage 2: Shared Reasoning Layer
* **Objective:** Stabilize and harden the Company Brain FastAPI service and establish robust startup checks.
* **Milestones:**
  - [x] Launch FastAPI daemon on standalone port `8090` with CORS middleware.
  - [x] Implement [bootstrap.py](../bootstrap.py) checks inside Company Brain to self-heal missing logging paths and validate JSON schemas.
  - [x] Refine sigmoid calibration algorithms (Platt scaling) and test suite execution logic.
* **Dependencies:** Successful completion of Stage 1.

### Stage 3: Multi-Product Intelligence
* **Objective:** Integrate new client applications onto the shared reasoning platform.
* **Milestones:**
  - [ ] Connect the second product (`EduAttend` dashboard) to the Company Brain API.
  - [ ] Set up centralized cross-product headers (`X-User-Role`, `X-User-Id`) to gate reasoning endpoints.
  - [ ] Measure multi-tenant context routing response latencies under concurrent product loads.
* **Dependencies:** Stage 2 validation and deployment of port `8090` API.

### Stage 4: Autonomous Workflow Engine
* **Objective:** Deploy the Eldrion Intelligence Core to orchestrate automated cognitive workflows.
* **Milestones:**
  - [ ] Establish `Eldrion-Intelligence-Core` as a standalone TypeScript orchestration backend.
  - [ ] Deploy Model Context Protocol (MCP) servers (`graphify`, `obsidian`) to allow agents to interact with architecture structures.
  - [ ] Release automated workflow triggers (such as auto-planning `/plan` and auto-review `/code-review`).
* **Dependencies:** Stage 3.

### Stage 5: Institutional Operating System
* **Objective:** Implement self-healing system loops and autonomous governance gates.
* **Milestones:**
  - [ ] Deploy background reasoning crons that check code modifications against ADR records automatically.
  - [ ] Implement automated telemetry feedback loops where task success rates dynamically recalculate skill weights without manual human review.
  - [ ] Integrate long-range multi-agent planning engines that coordinate feature roadmaps.
* **Dependencies:** Stage 4.
