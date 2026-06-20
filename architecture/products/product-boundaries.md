# Product Boundaries & Integration Guidelines
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Governance

---

## 1. Scope of Products

Products are user-facing client portals in the Eldrion ecosystem. The primary products currently active or planned are:
1. **Attendance SRM:** The student attendance, biometrics, and faculty scheduling system.
2. **EduAttend:** An institutional student management portal.
3. **Future Products:** Administrative platforms, automated grading assistants, and student portals.

---

## 2. Hard Architectural Constraints

To prevent code bleed, secure data, and preserve the independence of each component, all products must adhere to the following three architectural rules:

### Rule 2.1: Zero Direct Knowledge Base Access
Products must **never** read from or write to the Eldrion Knowledge Base directory structure. 
* **Incorrect:** Products opening files under `F:\Desktop\Eldrion-Knowledge-Base\decisions` or mapping paths to the KB telemetry folder.
* **Correct:** Products making REST calls to the Company Brain API endpoints (`/api/brain/*`) to request reasoning data or log outcomes.

### Rule 2.2: API-Only Communications
All communication between Products and Platform Components must route through network API interfaces.
* Products consume reasoning and context routing via the Company Brain HTTP REST API boundary (default: `http://localhost:8090`).
* Products integrate with automated workflows via Model Context Protocol (MCP) tool bindings or webhook triggers.
* The API endpoints are authenticated using proxy middleware headers (e.g. `X-Backend-Token` or identity headers `X-User-Role`, `X-User-Id`).

### Rule 2.3: Independent Deployability
Products must remain strictly decoupled. The deployment, crash, or scaling of one product must never disrupt another product or the platform.
* Each product runs its own runtime engine, database schemas, and caching layers.
* Products must fail gracefully (e.g. degrade functionality with a `503 Service Unavailable` response) if the Company Brain reasoning server goes offline, rather than crashing or hanging indefinitely.
