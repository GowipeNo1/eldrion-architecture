# ADR-000: Eldrion Platform Foundation & Hierarchical Decoupling

* **Status:** Accepted
* **Date:** 2026-06-21
* **Author:** Chief Systems Architect

---

## Context

Historically, Eldrion's organizational reasoning, context routing, and knowledge telemetry were coupled within the same repository as the initial client product (Attendance SRM). This single-product architecture violates the separation of concerns, complicates deployment boundaries, and prevents Eldrion from scaling to a multi-product ecosystem. 

To support the introduction of future products (EduAttend, Product A, Product B) without duplicating reasoning engines or compromising data isolation, we require a formal platform hierarchy that separates governance, reasoning services, and client portals.

---

## Decision

We establish a formal, directional three-level architectural hierarchy for the Eldrion platform. The hierarchy enforces a strict dependency flow: consumers (Level 3) consume reasoning services from cognition (Level 2), and no component may directly access the passive storage layer (Knowledge Base) except the cognition engine itself.

### 1. The Eldrion Platform Hierarchy

```text
Level 1: [ Eldrion Architecture ]
             (Governance, Blueprints, Strategy)
                       │ (governs rules of)
                       ▼
Level 2: [ Platform Core Components ]
             ├── Eldrion Knowledge Base (Passive Memory Storage)
             │         ▲
             │         │ (disk I/O)
             └── Eldrion Company Brain (Reasoning & Cognition - Port 8090)
                       ▲                      ▲
                       │ (HTTP REST)          │ (HTTP REST)
Level 3: [ Platform Consumers ]               │
             ├── Products (Attendance SRM, EduAttend...)
             └── Eldrion Intelligence Core (Execution: Agents, Workflows, MCP)
```

---

## Component Responsibilities

### Level 1: Eldrion Architecture
* **Purpose:** Constitutional layer. Ecosystem-level blueprints, standards, governance, and strategy.
* **Responsibilities:**
  - Establishes repository boundaries and structural standards.
  - Defines naming conventions for decision records, skills, instincts, and files.
  - Governs platform roadmap, deployment guidelines, and cross-repo interfaces.
* **Runtime Constraints:** Contains **no execution code**, runtime config, or telemetry.

### Level 2: Platform Core Components

#### A. Eldrion Knowledge Base (Memory)
* **Purpose:** Canonical passive memory layer.
* **Responsibilities:**
  - Hosts markdown ADR records, failure profiles, instinct rules, and skill definitions.
  - Stores passive JSON schemas and telemetry logs (historical runs, decay stats, analytics reports).
* **Runtime Constraints:** Contains **no runtime code** or execution engines. Accessed primarily by Company Brain.

#### B. Eldrion Company Brain (Cognition)
* **Purpose:** Standalone reasoning, context evaluation, and analytics service.
* **Responsibilities:**
  - Exposes FastAPI endpoints (default: port `8090`) for routing, calibration, decay, and observatory metrics.
  - Houses the context routing algorithms, Platt calibration engines, and memory decay calculations.
  - Serves as the primary operational gateway accessing the passive Knowledge Base filesystem.
* **Runtime Constraints:** Communicates with consumers exclusively over authenticated HTTP REST APIs.

### Level 3: Platform Consumers

#### A. Products (Applications)
* **Purpose:** End-user client portals (e.g., Attendance SRM, EduAttend, Future Products).
* **Responsibilities:**
  - Implement client-facing workflows (timetables, biometrics, student dashboards).
  - Interact with Company Brain directly for reasoning (via HTTP REST on Port 8090) without routing through the agent/workflow layer.
* **Runtime Constraints:** Must **never** directly access the Knowledge Base filesystem or run local context routing engines.

#### B. Eldrion Intelligence Core (Execution)
* **Purpose:** Agent execution, workflow orchestration, and tooling integrations.
* **Responsibilities:**
  - Manages AI agent runtimes, planners, and task coordinators.
  - Hosts MCP (Model Context Protocol) servers to expose platform capability endpoints.
  - Executes long-running automation workflows (e.g. PR reviews, data synchronizations).
  - Consumes Company Brain APIs directly for context routing and retrieval checks.
* **Runtime Constraints:** Relies on Company Brain APIs for reasoning and does not access the Knowledge Base directly. Does not own or lock reasoning logic.

---

## Rationale

1. **Decoupled Client Development:** Product repositories can be updated, linted, and deployed independently without loading large math libraries or telemetry engines.
2. **Centralized Institutional Memory:** By pulling memory (Knowledge Base) and reasoning (Company Brain) out of client repositories, all past failures, lessons, and instincts are shared instantly across all future Eldrion products.
3. **Ecosystem Scalability:** Adding a new product requires only mounting a standard HTTP proxy configuration block, eliminating code duplication.

---

## Consequences

* **Pros:**
  - **Zero Code Bleed:** Client portal environments are lightweight and clean.
  - **Multi-Product Reusability:** Future products leverage the same reasoning engine out of the box.
  - **Independent Scaling:** Reasoning heuristics can be updated without rebuilding student/faculty dashboards.
* **Cons:**
  - **Network Latency:** Adds a minimal HTTP hop (FastAPI portal proxy to port `8090`) for reasoning tasks.
  - **Local Deployment Setup:** Developers working on reasoning features must boot both `Company Brain` and the respective client product locally.
