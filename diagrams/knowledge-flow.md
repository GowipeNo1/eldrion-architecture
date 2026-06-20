# Knowledge Flow Diagram
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Diagrams

---

## Knowledge Flow

This diagram illustrates how organizational knowledge (failures, skills, instincts, ADRs) is collected, refined, and applied throughout the platform's lifecycle:

```mermaid
graph TD
    %% Source Knowledge Gatherers
    DevTasks["Developer Tasks / Failures"] --> |Lessons Extracted| INS["Instinct Registry"]
    DevTasks --> |Incident Reviews| FAIL["Failure Profiles"]
    ArchReviews["Architecture Reviews"] --> |Governance Decisions| ADR["Architecture Decision Records (ADRs)"]
    SkillCreations["Skill Creation Workflows"] --> |Tooling & Guides| SKILL["Skill Registry"]

    %% Platform Processing
    subgraph KB [Eldrion Knowledge Base (Passive storage)]
        INS
        FAIL
        ADR
        SKILL
    end

    subgraph CB [Eldrion Company Brain (Active processing)]
        Cal["Sigmoid Calibration (Platt Scaling)"]
        Decay["Exponential Memory Decay"]
    end

    %% Context Extraction
    KB --> |Read Indexes & Baseline Weights| CB
    Cal --> |Adjust weights based on success rate| CB
    Decay --> |Reduce weights of obsolete items| CB

    %% Parallel Delivery
    CB --> |Calibrated Context Payload| Core["Intelligence Core (MCP/Agents)"]
    CB --> |Calibrated Context Payload| Prod["Products (Client Runtimes)"]
    Core --> |Injected Prompt Context| Agent["AI Developer Agent Workspace"]
    Prod --> |Dynamic Feature Gating| UI["End-User Client Interfaces"]

    %% Styling
    style DevTasks fill:#4b5563,stroke:#1f2937,stroke-width:1px,color:#ffffff
    style ArchReviews fill:#4b5563,stroke:#1f2937,stroke-width:1px,color:#ffffff
    style SkillCreations fill:#4b5563,stroke:#1f2937,stroke-width:1px,color:#ffffff
    style KB fill:#065f46,stroke:#064e3b,stroke-width:2px,color:#ffffff
    style CB fill:#b91c1c,stroke:#7f1d1d,stroke-width:2px,color:#ffffff
    style Core fill:#d97706,stroke:#78350f,stroke-width:2px,color:#ffffff
    style Agent fill:#111827,stroke:#000000,stroke-width:2px,color:#ffffff
    style Prod fill:#1d4ed8,stroke:#172554,stroke-width:2px,color:#ffffff
    style UI fill:#2563eb,stroke:#1e3a8a,stroke-width:2px,color:#ffffff
```
