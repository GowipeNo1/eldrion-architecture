# Eldrion Architectural Decision Records (ADRs)

Architectural Decision Records (ADRs) document significant architectural decisions made for the Eldrion platform, including their context, choices, rationale, and consequences.

## Structure of an ADR

Every ADR in this directory must follow the format defined in [ADR-template.md](ADR-template.md). It contains:
* **Status:** The lifecycle state of the decision (Draft, Accepted, Deprecated, Superseded).
* **Context:** The problem or requirement driving the decision.
* **Decision:** The specific approach, architecture, or policy chosen.
* **Consequences:** The trade-offs, restrictions, or improvements resulting from the decision.

## Lifecycle States

1. **Draft:** The decision is proposed and under review, but not yet approved or implemented.
2. **Accepted:** The decision has been approved by the Chief Systems Architect and is implemented.
3. **Deprecated:** The decision is no longer followed (e.g., the subsystem has been decommissioned), but remains as historical context.
4. **Superseded:** The decision has been replaced by a newer ADR (must reference the new ADR ID).

## How to Author a New ADR

1. Copy [ADR-template.md](ADR-template.md) to a new file in this directory.
2. Name the file `ADR-NNN-short-description.md` where `NNN` is the next sequential zero-padded number (e.g. `ADR-001`).
3. Fill out the fields completely.
4. Set status to `Draft` and submit for review.
5. Once accepted, update status to `Accepted`.
