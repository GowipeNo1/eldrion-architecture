# Runtime Architecture Diagram
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Diagrams

---

## Runtime Architecture

This diagram illustrates how the runtime components boot, bind to ports, and interface at network boundaries:

```mermaid
graph LR
    %% Clients/Browsers
    User["End User Browser"]

    subgraph Products [Level 3: Product Clients]
        UI["EduAttend Next.js UI<br>(Port 3000)"]
        SRM_BE["Attendance SRM Backend<br>(Port 8080)"]
    end

    subgraph CoreComponents [Level 2: Reasoning & Storage]
        CB_SRV["FastAPI Company Brain<br>(Port 8090)"]
        KB_FS["Eldrion Knowledge Base<br>(Filesystem Storage)"]
    end

    %% Flow lines
    User -- "HTTPS (Access Dashboard)" --> UI
    UI -- "FastAPI Proxy Passes" --> SRM_BE
    SRM_BE -- "Asynchronous HTTP<br>(Port 8090)" --> CB_SRV
    CB_SRV -- "Disk I/O Reads & Writes" --> KB_FS

    %% Styling
    style User fill:#374151,stroke:#111827,stroke-width:2px,color:#ffffff
    style UI fill:#2563eb,stroke:#1e3a8a,stroke-width:2px,color:#ffffff
    style SRM_BE fill:#1d4ed8,stroke:#172554,stroke-width:2px,color:#ffffff
    style CB_SRV fill:#b91c1c,stroke:#7f1d1d,stroke-width:2px,color:#ffffff
    style KB_FS fill:#059669,stroke:#064e3b,stroke-width:2px,color:#ffffff
```
