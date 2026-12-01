# Jira Ticket Type Workflows

**Platform v2 and v3 · Draft for review · v0.1 · 1 December 2026**

This document defines the happy path for each Jira ticket type. Main arrows show normal progress. Dashed callouts show alternate transitions. **Any state** and **Any active state** are explanatory callouts, not Jira statuses.

For every ticket type, a Product Owner may move the ticket from any state to **Closed** or **Cancelled**. Use **Closed** when no more delivery work will happen, including rejected or duplicate work; record the reason or resolution. Use **Cancelled** when previously accepted work is withdrawn. **Done** remains the successful completion state.

Only Features, Stories and Spikes may move to **On Hold**. When the hold clears, resume at the previous appropriate state. Other ticket types do not use On Hold.

## Feature

The Feature skips **In Review** and includes **In UAT** before release.

```mermaid
flowchart LR
    N["New"] --> R["Refinement"] --> RD["Ready"] --> W["In Progress"] --> T["In Test"] --> U["In UAT"] --> RL["Ready for Release"] --> D["Done"]
    A["Any active state"] -.->|blocked| H["On Hold"]
    H -.->|cleared; resume prior state| A
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## Story (Normal Story)

Normal Stories use technical review, testing and UAT before release.

```mermaid
flowchart LR
    N["New"] --> R["Refinement"] --> RD["Ready"] --> W["In Progress"] --> V["In Review"] --> T["In Test"] --> U["In UAT"] --> RL["Ready for Release"] --> D["Done"]
    A["Any active state"] -.->|blocked| H["On Hold"]
    H -.->|cleared; resume prior state| A
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## Spike

A Spike is Done when the investigation outcome has been reviewed against its Acceptance Criteria; it does not need a production release.

```mermaid
flowchart LR
    N["New"] --> RD["Ready"] --> W["In Progress"] --> V["In Review"] --> D["Done"]
    A["Any active state"] -.->|blocked| H["On Hold"]
    H -.->|cleared; resume prior state| A
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## Enabler Story

Enabler Stories use the standard delivery and release path. They do not use On Hold.

```mermaid
flowchart LR
    N["New"] --> R["Refinement"] --> RD["Ready"] --> W["In Progress"] --> V["In Review"] --> T["In Test"] --> RL["Ready for Release"] --> D["Done"]
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## Tech Debt Story

Tech Debt Stories use the standard delivery and release path. They do not use On Hold.

```mermaid
flowchart LR
    N["New"] --> R["Refinement"] --> RD["Ready"] --> W["In Progress"] --> V["In Review"] --> T["In Test"] --> RL["Ready for Release"] --> D["Done"]
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## Security Story

Security Stories share the Bug triage-to-ready path, followed by review, testing and release. They do not use On Hold.

```mermaid
flowchart LR
    N["New"] --> TR["Triage"] -->|Accepted| RD["Ready"] --> W["In Progress"] --> V["In Review"] --> T["In Test"] --> RL["Ready for Release"] --> D["Done"]
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## Bug

Bugs share the Security Story path: triage first, then directly to Ready when accepted. They do not use On Hold.

```mermaid
flowchart LR
    N["New"] --> TR["Triage"] -->|Accepted| RD["Ready"] --> W["In Progress"] --> V["In Review"] --> T["In Test"] --> RL["Ready for Release"] --> D["Done"]
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## Task

Tasks use the short path and do not use On Hold.

```mermaid
flowchart LR
    N["New"] --> W["In Progress"] --> D["Done"]
    X["Any state"] -.->|Product Owner| C["Closed"]
    X -.->|Product Owner| CX["Cancelled"]
```

## State and closure rules

- **Ready** is the development-readiness gate. Bugs and Security Stories enter Ready directly from Triage when accepted.
- A Feature moves from In Progress directly to In Test, skipping In Review. It then goes through In UAT.
- A Normal Story goes through In Review, In Test and In UAT.
- Spikes are reviewed, then closed as Done when their investigation outcome meets the agreed criteria.
- Enabler Stories, Tech Debt Stories, Security Stories and Bugs use In Review, In Test and Ready for Release; Security Stories and Bugs share the same path after Triage.
- Tasks move from New to In Progress to Done; their parent tracks any release.
- **On Hold** is available only for Features, Stories and Spikes. Keep the Owner and Assignee, record the hold action fields, and resume at the previous appropriate state when cleared.
- A Product Owner can transition any ticket from any state, including Done or On Hold, to **Closed** or **Cancelled**. Record the closure reason. Use Closed for rejected or duplicate work, and Cancelled for work withdrawn after acceptance.
