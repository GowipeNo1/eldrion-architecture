# ADR-003: Eldrion Agent Governance & Execution Security Model

* **Status:** Accepted
* **Date:** 2026-06-21
* **Author:** Chief Systems Architect

---

## Context

AI developer agents and automated background loops operate within the Eldrion platform codebase to build features, check security, and maintain the Knowledge Base. If these agents execute code with unrestricted shell privileges, download unverified dependencies, or modify critical constitutional frameworks without approval, they pose severe security risks.

We need a clear governance model defining agent execution limits, sandboxing boundaries, and mandatory human-in-the-loop checkpoints.

---

## Decision

We establish the **Eldrion Agent Governance & Execution Security Model** outlining limits for tool use, network routing, and verification checkpoints.

### 1. The Security Boundary Model

```text
 [ Agent Workspace Sandbox ]
             │
             ├── [ Forbidden ] ────> Arbitrary Code Execution / Remote Fetch
             │
             ├── [ Read/Write ] ───> Workspace Directories & Files
             │
             └── [ MCP Bridge ] ───> Exposes validated local tools only
```

---

## Execution Standards & Constraints

### 1. Shell and Execution Sandboxing
* Agents are strictly forbidden from downloading or running unverified executable scripts (e.g., `curl | sh`, `wget`, `npm install` without package lock).
* Any terminal commands that run processes (such as `python` or `npm run dev`) must run on the local host with standard developer permissions and are subject to immediate user approval.
* Agents must not modify git credentials, tailscale routing nodes, or environment variables containing API tokens.

### 2. Model Context Protocol (MCP) Privileges
* The `Intelligence Core` exposes read-only MCP capabilities by default:
  - `obsidian` tool reads markdown files but cannot delete them.
  - `graphify` tool reports dependency structures but cannot modify codebase directories.
* Read/write tools (such as editing code or creating files) are bound to the agent's local directory sandbox and must be approved by the human operator.

### 3. Mandatory Human-In-The-Loop (HITL) Checkpoints
Agents must halt execution and await explicit human approval in the following scenarios:
* **The Planning Checkpoint:** After creating an implementation plan (under `/plan`) and before modifying any codebase files.
* **The Governance Checkpoint:** Before committing edits that affect the `adr/` or `governance/` folders.
* **The Deployment Checkpoint:** Before pushing commits to the remote repositories.

---

## Rationale

1. **Defense-in-Depth:** Prevents agents from introducing security exploits, leaking API keys, or downloading malicious dependencies.
2. **Preventing Code Drifts:** Human-in-the-loop checkpoints ensure a developer reviews structural logic before files are modified, keeping code quality high.
3. **Traceability:** Forces the agent to output a detailed walkthrough and test log prior to commits, making reviews simple.

---

## Consequences

* **Pros:**
  - Mitigates shell injection and remote code execution vulnerabilities.
  - Restricts access to sensitive infrastructure (Tailscale, Git credentials).
  - Enforces review discipline.
* **Cons:**
  - Slightly reduces development velocity by requiring human review clicks for plan approvals.
