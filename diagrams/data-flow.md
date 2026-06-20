# Data Flow Diagram
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Diagrams

---

## Data Flow Sequences

This diagram traces how requests and payloads flow through the decoupled platform tiers for both Product features and Intelligence Core workflows:

```mermaid
sequenceDiagram
    autonumber
    actor User as Product User / Frontend
    participant Product as Product Backend (e.g. Attendance SRM)
    participant Core as Eldrion Intelligence Core (MCP/Agents)
    participant Brain as Eldrion Company Brain (Port 8090)
    participant KB as Eldrion Knowledge Base (Disk)

    %% Scenario A: Product Client Reasoning
    User->>Product: 1. Request client feature (e.g. schedule audit)
    Product->>Brain: 2. Request reasoning context (POST /api/brain/route_context)
    Brain->>KB: 3. Read active schemas & registry values
    KB-->>Brain: 4. Return files
    Brain->>Brain: 5. Perform calibration and decay calculations
    Brain-->>Product: 6. Return calibrated context payload
    Product-->>User: 7. Deliver feature response

    %% Scenario B: Intelligence Core Agent Planning
    Core->>Brain: 8. Request task context routing (POST /api/brain/route_context)
    Brain->>KB: 9. Read decision & skill definitions
    KB-->>Brain: 10. Return files
    Brain->>Brain: 11. Calculate routing weights
    Brain-->>Core: 12. Return task context payload
    Core->>Core: 13. Inject context and execute workflow
```
