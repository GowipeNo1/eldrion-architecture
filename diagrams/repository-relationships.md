# Repository Relationships Diagram
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Diagrams

---

## Repository Relationships

This diagram represents the boundary separations and import/sync guidelines across the repositories:

```mermaid
graph TD
    %% Repositories
    EA["eldrion-architecture<br>(Governance & Strategy)"]
    KB["Eldrion-Knowledge-Base<br>(Passive Memory)"]
    CB["eldrion-company-brain<br>(FastAPI Reasoning Server)"]
    IC["eldrion-intelligence-core<br>(Orchestration & Workflows)"]
    SRM["Attendance-SRM<br>(Product client)"]
    EDU["EduAttend<br>(Product client)"]

    %% Relationships
    IC -- "Sync & Write Manifests" --> KB
    CB -- "Read/Write Telemetry & Read Schemas" --> KB
    SRM -- "HTTP API Calls (Proxy)" --> CB
    EDU -- "HTTP API Calls (Proxy)" --> CB
    IC -- "Route Prompts & Queries" --> CB

    %% Styling
    style EA fill:#4338ca,stroke:#312e81,stroke-width:2px,color:#ffffff
    style KB fill:#065f46,stroke:#064e3b,stroke-width:2px,color:#ffffff
    style CB fill:#b91c1c,stroke:#7f1d1d,stroke-width:2px,color:#ffffff
    style IC fill:#d97706,stroke:#78350f,stroke-width:2px,color:#ffffff
    style SRM fill:#4b5563,stroke:#1f2937,stroke-width:2px,color:#ffffff
    style EDU fill:#4b5563,stroke:#1f2937,stroke-width:2px,color:#ffffff
```
