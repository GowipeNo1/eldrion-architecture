# Repository Boundaries & Content Policies
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Governance

---

## 1. Scope of the Eldrion Codebases

To ensure maintainability, clear security boundaries, and modular scaling, the Eldrion ecosystem is divided into five classes of repositories. Each has a strict scope and inclusion policy.

---

## 2. Inclusions (What Belongs)

### 2.1 Eldrion Architecture (`eldrion-architecture`)
* **Scope:** Ecosystem governance, blueprints, and standards.
* **Inclusions:**
  - High-level system architecture diagrams and blueprints.
  - Ecosystem decision templates and platform roadmaps.
  - Repository policies and naming conventions.
  - Integration guidelines and compliance guidelines.

### 2.2 Eldrion Knowledge Base (`Eldrion-Knowledge-Base`)
* **Scope:** Passive, multi-product institutional memory storage.
* **Inclusions:**
  - Standardized JSON/markdown indexes for ADRs, failure profiles, instincts, and skills.
  - Active registry telemetry files (`memory_impact_registry.json`, `confidence_calibration.json`).
  - Generated static analytical reports (degradation, token usage, performance logs).

### 2.3 Eldrion Company Brain (`eldrion-company-brain`)
* **Scope:** Core intelligence and reasoning services.
* **Inclusions:**
  - Context routing algorithms and graph traversal queries.
  - Calibration engines (Sigmoid math, Platt scaling).
  - FastAPI server files (`brain_server.py`, `brain_router.py`).
  - Unit tests for reasoning modules and algorithm performance benchmarks.

### 2.4 Eldrion Intelligence Core (`eldrion-intelligence-core`)
* **Scope:** Cognitive orchestration and developer tooling.
* **Inclusions:**
  - MCP (Model Context Protocol) server configurations and integrations.
  - Agent runtimes, cognitive prompt structures, and planning/review workflow scripts.
  - Daily synchronization engines and codebase index checkers.

### 2.5 Product Repositories (e.g. `Attendance-SRM`)
* **Scope:** Product-specific source code and databases.
* **Inclusions:**
  - Client-facing application logic, database schemas (e.g., SQLite DB), and frontend components.
  - Product-specific scripts and assets (e.g., scheduled notifications, schedules, biometrics hooks).
  - Configuration proxies routing to the standalone Company Brain API.

---

## 3. Exclusions (Strictly Forbidden Content)

The following tables define what is strictly prohibited in each codebase:

| Repository | Strictly Forbidden Content |
|---|---|
| **Eldrion Architecture** | Python/JS execution code, configuration variables, API keys, telemetry databases, and product databases. |
| **Eldrion Knowledge Base** | Runtime execution engines, server scripts, product logic, and external dependencies. |
| **Eldrion Company Brain** | Frontend dashboards, product database schemas, raw markdown files (outside tests), and core developer MCP client scripts. |
| **Eldrion Intelligence Core** | Product schemas, user scheduling logic, biometrics configurations, and passive telemetry logs. |
| **Product Repositories** | Candidate evaluation math, Platt scaling code, decay metrics scripts, local ADR indexes, and direct reads to the Knowledge Base. |
