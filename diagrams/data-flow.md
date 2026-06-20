# Data Flow Diagram
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Diagrams

---

## Data Flow

This diagram traces the flow of operational data, task descriptions, telemetry metrics, and JSON payloads across the stack:

```mermaid
sequenceDiagram
    autonumber
    participant Product as Product Client (e.g. Attendance SRM)
    participant Core as Eldrion Intelligence Core
    participant Brain as Eldrion Company Brain (Port 8090)
    participant KB as Eldrion Knowledge Base (Disk)

    %% Flow 1: Context Routing Request
    Product->>Core: 1. Trigger development task (description, files)
    Core->>Brain: 2. Request context routing (POST /api/brain/route_context)
    Brain->>KB: 3. Query schemas (ADR, Skill, Failure indexes)
    KB-->>Brain: 4. Return matching records & baseline weights
    Brain->>Brain: 5. Apply Platt Scaling & Memory Decay
    Brain-->>Core: 6. Return calibrated context payload
    Core-->>Product: 7. Inject context into active agent workspace

    %% Flow 2: Telemetry Logging
    Product->>Brain: 8. Log task success/failure (POST /api/brain/log_outcome)
    Brain->>KB: 9. Write outcome to context_router_telemetry.json
    Brain->>KB: 10. Update weights in memory_impact_registry.json
    KB-->>Brain: 11. Confirm disk write
    Brain-->>Product: 12. Return HTTP 200 OK
```
