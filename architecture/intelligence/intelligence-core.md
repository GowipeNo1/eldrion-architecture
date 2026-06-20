# Intelligence Core: Orchestration & Tooling
**Date:** 2026-06-21 | **Classification:** Platform Blueprints & Governance

---

## 1. Executive Summary

The **Eldrion Intelligence Core** is the orchestration infrastructure, developer tooling layer, and runtime wrapper for AI agents. It binds development tools (MCP servers) to cognitive workflows and automates routine platform actions such as PR reviews, typecheck audits, and synchronization pipelines.

---

## 2. Core Operational Capabilities

### 2.1 Model Context Protocol (MCP) Servers
* **Purpose:** Exposes platform APIs and filesystem operations as tool schemas readable by LLM agents.
* **Responsibilities:**
  - Exposes `obsidian` MCP tools (`query_wiki`, `wiki_card`) for reading architectural knowledge vaults.
  - Exposes `graphify` MCP tools (`query_graph`, `shortest_path`) for topological dependency audits.
  - Exposes `stitch` tools for UI/UX component previews.

### 2.2 Agent Runtime
* **Purpose:** Sets the cognitive prompt structures and limits for active developmental models.
* **Responsibilities:**
  - Resolves standard and complex context budgets during multi-file edits.
  - Manages short-term context injection based on the routing parameters received from Company Brain.
  - Loads mandatory rules (such as `plan-workflow` and `code-review-workflow`).

### 2.3 Tool Orchestration
* **Purpose:** Mediates agent file I/O and process execution tools.
* **Responsibilities:**
  - Enforces safety controls around commands (such as blocking remote fetches or shell scripts).
  - Handles terminal output pagers and virtual environment wrappers.

### 2.4 Workflow Execution
* **Purpose:** Executes complex, multi-phase developmental recipes.
* **Responsibilities:**
  - Orchestrates planning phases (compiles PRDs, validates against design standards, and waits for user confirmation).
  - Executes validation chains (linting, typechecking, running pytest suites).
  - Generates walkthrough diffs and commits changes.

### 2.5 Future Autonomous Systems
* **Purpose:** Unattended platform management.
* **Responsibilities:**
  - Scheduled crons executing refactoring sweeps and memory pruning.
  - Automated pull request review bots scoring security against OWASP guidelines.
  - Multi-agent consensus systems evaluating architectural decision compliance.
