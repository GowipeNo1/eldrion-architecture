# Eldrion Naming Conventions & Standards
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Governance

---

## 1. Scope & Objective

To ensure semantic discoverability, automated parsing by cognitive engines (such as the Context Router), and clean repository audits, all assets and systems in the Eldrion ecosystem must follow these naming conventions.

---

## 2. Platform Entity Naming Rules

### 2.1 Architectural Decision Records (ADRs)
* **Format:** `ADR-NNN-imperative-verb-short-description.md`
  - `ADR-` prefix (uppercase).
  - `NNN` three-digit sequential zero-padded number (e.g. `000`, `001`).
  - Lowercase, hyphen-separated description.
* **Examples:**
  - `ADR-000-platform-foundation.md`
  - `ADR-002-enforce-token-validation.md`

### 2.2 Skill IDs
* **Format:** `SK-CAT-NNN`
  - `SK-` prefix (uppercase).
  - `CAT` three-letter uppercase category:
    - `SEC` (Security)
    - `DES` (Design/UI)
    - `ENG` (Engineering/Workflow)
    - `KNW` (Knowledge/MCP)
    - `DOC` (Documentation)
    - `WFL` (Workflow Orchestration)
  - `NNN` three-digit sequential zero-padded number.
* **Examples:**
  - `SK-SEC-001`
  - `SK-WFL-002`

### 2.3 Failure Profile IDs
* **Format:** `FAIL-NNN`
  - `FAIL-` prefix (uppercase).
  - `NNN` three-digit sequential zero-padded number.
* **Examples:**
  - `FAIL-001`
  - `FAIL-003`

### 2.4 Instinct IDs
* **Format:** `INS-NNN`
  - `INS-` prefix (uppercase).
  - `NNN` three-digit sequential zero-padded number.
* **Examples:**
  - `INS-001`
  - `INS-005`

---

## 3. Codebase & Service Naming Rules

### 3.1 Repository Names
* **Format:** `eldrion-kebab-case` (for core platform repositories) or `Product-PascalCase` (for client products).
* **Core Platform Repositories:**
  - `eldrion-architecture` (Governance)
  - `Eldrion-Knowledge-Base` (Passive Memory - maintains legacy capitalization rules)
  - `eldrion-company-brain` (Reasoning Service)
  - `eldrion-intelligence-core` (Orchestration Engine)
* **Product Repositories:**
  - `Attendance-SRM`
  - `EduAttend`

### 3.2 Service Names
* **Format:** lowercase, snake_case or hyphen-separated service identifiers.
* **Server processes:**
  - `brain_server` (Company Brain server)
  - `ai_server` (Attendance SRM backend)
* **Configuration variables:**
  - `ELDRION_KNOWLEDGE_BASE_PATH` (Directory path reference)
  - `COMPANY_BRAIN_URL` (HTTP network URL reference)
