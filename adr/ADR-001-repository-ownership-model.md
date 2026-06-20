# ADR-001: Eldrion Repository Ownership & Write Access Model

* **Status:** Accepted
* **Date:** 2026-06-21
* **Author:** Chief Systems Architect

---

## Context

With the platform split complete, code and configuration are distributed across five classes of repositories. To prevent architectural drift, ensure security, and maintain the integrity of organizational memory, we must establish strict ownership boundaries, branching patterns, and pull request gating rules.

---

## Decision

We define the read/write privileges, branching models, and review policies for each repository class:

### 1. Ownership & Write Access Matrix

| Repository | Scope | Write Access | Pull Request Gates |
|---|---|---|---|
| **`eldrion-architecture`** | Constitutional | **Human Systems Architect Only.** No automated agent writes. | Requires human signature. |
| **`Eldrion-Knowledge-Base`** | Memory Storage | **Company Brain API & Intelligence Core Sync Engines Only.** No direct human developer commits. | Automated validation checks; pre-commit linter checks. |
| **`eldrion-company-brain`** | Cognition | **AI Core Engineering team & verified automated PR pipelines.** | Requires passing 100% of benchmark tests. |
| **`eldrion-intelligence-core`**| Execution | **Platform Engineers & AI Developer agents.** | Automated typechecks, linting, and manual human reviews. |
| **`Product repositories`** | Applications | **Product Developers & feature development agents.** | Product test suites, mock reasoning endpoints validation. |

---

## Policies and Constraints

### Policy 1.1: Knowledge Base Gating
No direct commits or local edits to the `Eldrion-Knowledge-Base` repository are permitted by human developers. 
* All new failure profiles or instincts are written dynamically by the `Company Brain` logging endpoints or via synchronization workflows in the `Intelligence Core`.
* Commits from sync tools must use the commit message pattern `vault backup: YYYY-MM-DD HH:MM:SS`.

### Policy 1.2: Architecture Gating
The `eldrion-architecture` repository represents the constitution of Eldrion. Changes to this repository must be drafted via ADRs and approved manually by the Chief Systems Architect. No autonomous agents may directly merge code into `eldrion-architecture` main branch.

### Policy 1.3: Product Isolation
Product repositories have zero write permissions to any other repository. They interact with Platform Core Components strictly over HTTP gateways. A code change in a product repo (e.g. `Attendance-SRM`) must never trigger or require a lock or simultaneous edit inside the platform repositories.

---

## Rationale

1. **Information Security:** Restricting write access to `Eldrion-Knowledge-Base` prevents accidental modification of critical organizational logic or schema index keys.
2. **Quality Isolation:** Requiring 100% benchmark passes on `eldrion-company-brain` ensures that reasoning heuristics cannot regress and affect downstream applications.
3. **Decoupled Workflows:** Product teams can move at high velocity without needing permissions or causing lockouts in Platform layers.

---

## Consequences

* **Pros:**
  - **Zero Shared Repos:** Clear division of developer permissions.
  - **Tamper-Resistant Memory:** Organizational memory remains pristine and machine-parsable.
* **Cons:**
  - **Manual Architecture Review:** Creating new ADRs requires active human oversight.
  - **Cross-Repo Sync Overhead:** Telemetry updates must route through the Company Brain API.
