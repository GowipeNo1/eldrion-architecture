# Eldrion Platform Overview
**Date:** 2026-06-21 | **Classification:** Architectural Blueprint

---

## 1. Ecosystem Topology

The Eldrion platform is organized as a decoupled, directional stack where each tier has isolated concerns and exposes clean interfaces to the layers above it.

```text
                  [ Products / Consumers ]
                      (Attendance SRM)
                             │
                             ▼
                 [ Eldrion Intelligence Core ]
               (Workflows, Orchestration, MCP)
                             │
                             ▼
                  [ Eldrion Company Brain ]
               (Reasoning, Context Routing, API)
                             │
                             ▼
                  [ Eldrion Knowledge Base ]
                   (Passive Storage Layer)
```

---

## 2. Platform Architecture Dimensions

### 2.1 Dependency Flow (Strictly Downward)
Dependencies flow in a strictly downward direction:
* **Products** depend on the APIs exposed by **Intelligence Core** or **Company Brain**.
* **Intelligence Core** depends on **Company Brain** APIs to calibrate reasoning, evaluate task contexts, and query skills.
* **Company Brain** depends on the **Knowledge Base** directory structure to query ADR files, read schemas, and update telemetry JSON databases.
* **Knowledge Base** has zero dependencies on any upper layer; it is completely self-contained.

### 2.2 Data Flow
Data flows bidirectionally across clear API and system boundaries:
* **North-to-South (Execution Contexts):** Task specifications, user roles, and operation telemetry are sent down from the Products tier through the Intelligence Core to the Company Brain.
* **South-to-North (Reasoning & Prompts):** Calibrated confidence curves, selected active skills/instincts, and retrieved decision records are assembled in Company Brain and returned up the stack.
* **Storage Syncs (Background Writes):** Telemetry updates, task execution logs, and memory decay states are written directly to the Knowledge Base filesystem by the Company Brain and synced to GitHub via Daily Sync pipelines in the Intelligence Core.

### 2.3 Ownership Boundaries
* **Product Repositories:** Owned by product developers (e.g. EduAttend team, Attendance SRM team). Focus is entirely on user experience, business databases, and feature workflows.
* **Intelligence Core:** Owned by Platform Engineers. Focus is on developer tooling, automation workflows, model benchmarks, and MCP server schemas.
* **Company Brain & Knowledge Base:** Owned by the Chief Systems Architect and AI Core team. Focus is on model calibration, retrieval mechanics, memory decay math, and institutional knowledge preservation.

### 2.4 Deployment Boundaries
* **Eldrion Knowledge Base:** Git-backed static folder. No active process. Synced to GitHub periodically.
* **Eldrion Company Brain:** Deployed as a standalone FastAPI service (typically running via Uvicorn inside a Docker container on port `8090`).
* **Eldrion Intelligence Core:** Deployed as a Node/TypeScript background service or MCP engine alongside AI assistants.
* **Eldrion Products:** Each product is deployed independently (e.g., Attendance SRM UI as a Next.js client on port `3000` with its backend on port `8080`). Products can scale and fail without taking down other products or the reasoning layer.
