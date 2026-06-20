# Product Integration Flow Diagram
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Diagrams

---

## Product Integration Flow

This diagram outlines how multiple client products and platform tools integrate onto the shared Company Brain instance via isolated network proxies:

```mermaid
graph TD
    %% Products
    subgraph Products [Level 3: Platform Consumers]
        SRM["Attendance SRM<br>(Port 8080)"]
        EDU["EduAttend<br>(Port 8000)"]
        IC["Eldrion Intelligence Core<br>(Port 8000)"]
    end

    %% Network Boundary
    subgraph Gateway [API Boundary Gateway]
        Proxy["HTTP Proxy Handler<br>(Injects X-Backend-Token & role headers)"]
    end

    %% Reasoning Layer
    subgraph Platform [Level 2: Reasoning Core]
        Brain["Eldrion Company Brain<br>(FastAPI Port 8090)"]
    end

    %% Flow lines
    SRM --> |Async HTTP API Proxy| Proxy
    EDU --> |Async HTTP API Proxy| Proxy
    IC --> |Async HTTP API Proxy| Proxy
    Proxy --> |Forwarded validated requests| Brain

    %% Styling
    style SRM fill:#4b5563,stroke:#1f2937,stroke-width:2px,color:#ffffff
    style EDU fill:#4b5563,stroke:#1f2937,stroke-width:2px,color:#ffffff
    style IC fill:#d97706,stroke:#78350f,stroke-width:2px,color:#ffffff
    style Gateway fill:#374151,stroke:#111827,stroke-width:2px,color:#ffffff
    style Platform fill:#b91c1c,stroke:#7f1d1d,stroke-width:2px,color:#ffffff
```
