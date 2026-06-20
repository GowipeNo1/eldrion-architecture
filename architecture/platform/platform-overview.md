# Eldrion Platform Overview
**Date:** 2026-06-21 | **Classification:** Architectural Blueprint

---

## 1. Ecosystem Topology

The Eldrion platform is organized as a decoupled, directional architecture where the standalone reasoning service (Company Brain) sits between the consumers (Products and Intelligence Core) and passive memory storage (Knowledge Base).

```text
  [ Product clients ]             [ Intelligence Core ]
   (Attendance SRM)                (Agents & Workflows)
           │                                │
           │ (HTTP REST)                    │ (HTTP REST)
           └───────────────┬────────────────┘
                           ▼
               [ Eldrion Company Brain ]
             (Reasoning, Context Routing, API)
                           │
                           ▼ (disk I/O)
               [ Eldrion Knowledge Base ]
                 (Passive Storage Layer)
```

---

## 2. Platform Architecture Dimensions

### 2.1 Dependency Flow (Strictly Downward)
Dependencies flow in a strictly downward direction:
* **Products** depend directly on the HTTP REST APIs exposed by **Company Brain**. They have no dependency on the agent runtime/MCP stack of the Intelligence Core.
* **Intelligence Core** depends on **Company Brain** APIs to retrieve contexts, decay parameters, and calibrate reasoning models during automated workflows.
* **Company Brain** depends on the **Knowledge Base** directory structure to query schemas, ADR files, and write telemetry logs.
* **Knowledge Base** has zero dependencies on any upper layer; it is completely self-contained.

### 2.2 Data Flow
Data flows bidirectionally across clear network and filesystem boundaries:
* **North-to-South (Execution Contexts):** Task specifications and execution feedback are sent down from the Products or the Intelligence Core directly to the Company Brain API endpoints.
* **South-to-North (Reasoning & Prompts):** Selected ADRs, failures, instincts, and calibrated skill weights are assembled in Company Brain and returned up to the consumer.
* **Storage Writes (Operational Logs):** Telemetry updates, task logs, and dynamic registry weights are written directly to the Knowledge Base filesystem by the Company Brain.
* **Sync Pipelines:** Intelligence Core daily sync workflows commit and push telemetry changes in Knowledge Base to the remote repository.

### 2.3 Ownership Boundaries
* **Product Repositories:** Owned by product developers (e.g. EduAttend team, Attendance SRM team). Focus is entirely on user experience, business databases, and feature workflows.
* **Intelligence Core:** Owned by Platform Engineers. Focus is on developer tooling, automation workflows, model benchmarks, and MCP server schemas.
* **Company Brain & Knowledge Base:** Owned by the Chief Systems Architect and AI Core team. Focus is on model calibration, retrieval mechanics, memory decay math, and institutional knowledge preservation.

### 2.4 Deployment Boundaries
* **Eldrion Knowledge Base:** Git-backed static folder. No active process. Synced to GitHub periodically.
* **Eldrion Company Brain:** Deployed as a standalone FastAPI service (typically running via Uvicorn inside a Docker container on port `8090`).
* **Eldrion Intelligence Core:** Deployed as a Node/TypeScript background service or MCP engine alongside AI assistants.
* **Eldrion Products:** Each product is deployed independently (e.g., Attendance SRM UI as a Next.js client on port `3000` with its backend on port `8080`). Products can scale and fail without taking down other products or the reasoning layer.
