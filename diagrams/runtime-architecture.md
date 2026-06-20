# Runtime Architecture Diagram
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Diagrams

---

## Runtime Architecture

This diagram illustrates how the runtime components, port mappings, and API boundaries are structured:

```mermaid
graph TD
    %% Clients/Browsers
    User["End User Browser"]
    Agent["AI Agent Developer / Workspace"]

    subgraph Level3 [Level 3: Platform Consumers]
        UI["EduAttend Next.js UI<br>(Port 3000)"]
        SRM_BE["Attendance SRM Backend<br>(Port 8080)"]
        IC_SRV["Eldrion Intelligence Core<br>(Orchestration Daemon / Port 8000)"]
    end

    subgraph Level2 [Level 2: Platform Core Components]
        CB_SRV["FastAPI Company Brain<br>(Port 8090)"]
        KB_FS["Eldrion Knowledge Base<br>(Disk Filesystem Storage)"]
    end

    %% Flow lines
    User -- "HTTPS (Access UI)" --> UI
    UI -- "FastAPI Proxy Passes" --> SRM_BE
    SRM_BE -- "Asynchronous HTTP REST" --> CB_SRV
    Agent -- "Executes tasks & MCP calls" --> IC_SRV
    IC_SRV -- "Asynchronous HTTP REST" --> CB_SRV
    CB_SRV -- "Disk I/O Reads & Writes" --> KB_FS

    %% Styling
    style User fill:#374151,stroke:#111827,stroke-width:2px,color:#ffffff
    style Agent fill:#374151,stroke:#111827,stroke-width:2px,color:#ffffff
    style UI fill:#2563eb,stroke:#1e3a8a,stroke-width:2px,color:#ffffff
    style SRM_BE fill:#1d4ed8,stroke:#172554,stroke-width:2px,color:#ffffff
    style IC_SRV fill:#d97706,stroke:#78350f,stroke-width:2px,color:#ffffff
    style CB_SRV fill:#b91c1c,stroke:#7f1d1d,stroke-width:2px,color:#ffffff
    style KB_FS fill:#059669,stroke:#064e3b,stroke-width:2px,color:#ffffff
```
