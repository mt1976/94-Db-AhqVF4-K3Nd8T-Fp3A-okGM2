# Common Jira Ticket Required Fields

**Platform v2 and v3 · Draft for review · v0.1 · 1 December 2026**

Use the same required-field expectations for Features, Stories, Spikes, Enabler Stories, Tech Debt Stories, Security Stories, Bugs and Tasks in both Platform projects. A Security Story tracks planned vulnerability remediation or other security improvement. Handle urgent active incidents through the established security incident response process, and link related engineering remediation work. This list covers Jira delivery tickets; JPD idea fields remain on the idea. A field may be a Jira built-in field or an existing custom field. Do not create a duplicate custom field where Jira already provides the information.

## Jira ticket relationships

The diagram distinguishes issue links from subtasks. Features and the work related to them remain separate Jira issues; a **Task** is a child subtask of its parent issue.

```mermaid
flowchart TD
    Idea["JPD Idea"]
    Feature["Feature"]
    Story["Story"]
    Spike["Spike"]
    Enabler["Enabler"]
    Debt["Tech Debt"]
    Security["Security"]
    Bug["Bug"]
    Task["Task<br/>(subtask)"]


    Idea -->|has| Feature
    Idea -->|has| Spike

    Feature -->|Has related work| Story
    Feature -.->|Optional related work| Enabler
    Feature -.->|Optional related work| Debt
    Feature -.->|Optional related work| Security
    Feature -.->|Optional related work| Bug

    Story -->|Has subtask| Task
    Bug -->|Has subtask| Task
    Security -->|Has subtask| Task
    Spike -->|Has subtask| Task
    Enabler -->|Has subtask| Task
    Debt -->|Has subtask| Task

```

For now, only Features and Spikes link directly to a JPD Idea. Other related work items link to their Feature or Spike where applicable; they remain separate Jira issues rather than subtasks. Tasks are subtasks of their parent issue. Link types should express the relationship without making one ticket the owner of another issue's status or lifecycle.

## Fields shared by all Jira ticket types

| Field | Required by | What to record |
| --- | --- | --- |
| Issue Type | Ticket creation | Select Feature, Story, Spike, Enabler Story, Tech Debt Story, Security Story, Bug or Task. |
| Summary | Ticket creation | A concise statement of the work or defect. |
| Description | Before acceptance into the delivery backlog | The problem, context and relevant details for the ticket type. Use the existing Jira Description field. |
| Acceptance Criteria | Before Ready | Clear, testable conditions for completion. Use the existing Acceptance Criteria field if available; otherwise agree a consistent field or template across both projects. |
| Owner | Ticket creation | The person accountable for delivery of this ticket. Required for every issue type, including Tasks. |
| Assignee | When work is assigned | The person performing the work. May be the same as the Owner or a different resource; assigning work does not change delivery ownership. |

The Owner is accountable for delivery, while the Assignee is the resource doing the work. For example, a lead engineer can remain Owner while assigning implementation to another engineer.

Acceptance Criteria are required for every Jira ticket that represents delivery work. They must be complete and testable before the item passes the **Ready** gate. For a Bug, state the corrected behavior and how the fix will be verified. For a Spike, define the question to answer and the evidence, decision or other outcome that will complete the investigation. For a Security Story, state the security outcome and how remediation or the improvement will be validated.

## States by ticket type

Use the shared Jira statuses below so Product can track work consistently. **Ready** is the development-readiness gate. **On Hold** is available only for Features, Stories and Spikes; when a hold clears, resume at the appropriate previous state. A Product Owner can move any ticket from any state to **Closed** or **Cancelled**. Use Closed with a resolution reason for rejected or duplicate work.

| Ticket type | State path | Product tracking / completion |
| --- | --- | --- |
| Feature | New → Refinement → Ready → In Progress → In Test → In UAT → Ready for Release → Done | Skip In Review. Track linked child work and release scope. Done means the agreed Feature scope is deployed and verified. |
| Story | New → Refinement → Ready → In Progress → In Review → In Test → In UAT → Ready for Release → Done | Track acceptance criteria, parent Feature where applicable, UAT and release outcome. |
| Enabler Story | New → Refinement → Ready → In Progress → In Review → In Test → Ready for Release → Done | Track the enabled capability and related Feature/outcome; complete on deployment and verification. |
| Tech Debt Story | New → Refinement → Ready → In Progress → In Review → In Test → Ready for Release → Done | Track the debt addressed and intended improvement; complete on deployment and verification. |
| Security Story | New → Triage → Ready → In Progress → In Review → In Test → Ready for Release → Done | Shares the Bug triage-to-ready path. Track severity, ownership, remediation and security validation. |
| Bug | New → Triage → Ready → In Progress → In Review → In Test → Ready for Release → Done | No Refinement state. Triage first; track severity, ownership, fix verification and release. |
| Spike | New  → Ready → In Progress → In Review → Done | Complete when the agreed investigation outcome is reviewed against its Acceptance Criteria; a production release is not required. |
| Task | New → In Progress → Done | Complete when its Acceptance Criteria pass. The parent issue tracks any release; a Task does not have separate refinement, review, test or release states. |

For any ticket type, keep the current state visible and update it when work advances, is blocked, or completes. A parent issue's state does not automatically close its related independent issues.

## On Hold action fields

Use **On Hold** only for Features, Stories and Spikes when they cannot progress because they need information, a decision, a dependency, capacity or an environment, or because release is blocked. A normal wait for a scheduled deployment remains **Ready for Release**. Other ticket types do not use On Hold.

| Field | Required when | What to record |
| --- | --- | --- |
| Hold Reason | Every time the ticket enters On Hold | The reason work cannot progress. Use the shared hold-reason values. |
| Action Required | Every time the ticket enters On Hold | The specific action or information needed to resume. |
| Action With | Someone else must act | The person or team responsible for the action. Keep the ticket Owner and Assignee as recorded; this field identifies the blocker/action owner. |
| Requested Date | An action or information is requested from someone else | The date the request was made. |
| Due Date or Review Date | Every time the ticket enters On Hold | Set at least one next-action due date or date to review the hold so it is not indefinite. |

When the hold clears, record the outcome and hold end date, then resume at the appropriate previous state and recheck affected gates. Keep each hold period in Jira history.

## Type-specific fields and details

| Ticket type | Required fields or details | When required |
| --- | --- | --- |
| Feature | Linked JPD idea and Jira Goal; agreed scope, including exclusions where relevant; estimate; identified dependencies. | Link the JPD idea when the work is **Scheduled** and link a Jira Goal. Complete scope, estimate and dependencies during **Refinement**, before **Ready**. |
| Story | Parent Feature when the Story contributes to a Feature; estimate; identified dependencies. | Link the parent when applicable. Complete the estimate and identify dependencies during **Refinement**, before **Ready**. |
| Spike | Investigation question or objective; timebox; expected outcome (such as findings, a recommendation or a decision); related ticket or Feature when applicable. | Define the question, timebox and Acceptance Criteria before moving from **New** to **Ready**. Link the work being investigated when applicable. |
| Enabler Story | Technical capability or foundation being enabled; related Feature or outcome when applicable; estimate; identified dependencies. | Describe the intended technical enablement and link related work during **Refinement**. Complete the estimate and identify dependencies before **Ready**. |
| Tech Debt Story | Debt or constraint being addressed; impact or risk of leaving it unresolved; intended improvement; estimate; identified dependencies. Link affected work or components when applicable. | Describe the debt and its impact during **Refinement**. Complete the estimate and identify dependencies before **Ready**. |
| Security Story | Finding source and reference when available; affected service or component; risk/severity (include CVSS when available); remediation or improvement; target date when required. Link to the approved restricted security record for sensitive details rather than copying them into a broadly visible ticket. | Capture the finding and affected component at **Triage**. Agree risk, remediation, ownership and any target date with the appropriate security role before **Ready**. Record security validation in the Acceptance Criteria. |
| Bug | Description includes observed and expected behavior, reproduction steps where available, and supporting evidence or environment details where relevant; Severity; optional Jira Goal link. | Capture defect details at **Triage**. Record Severity and Owner when accepted into the backlog. Complete Acceptance Criteria before **Ready**. |
| Task | Parent Story, Bug, Security Story, Spike, Enabler Story or Tech Debt Story; a discrete piece of work with its own Summary, Description, Acceptance Criteria and Owner. | Create as a subtask of its parent. Record an Assignee when the work is assigned. Complete its Acceptance Criteria before starting work. |

Keep the Feature's overall outcome and value measure on its linked JPD idea. The Jira Feature should describe the agreed delivery scope. Record dependencies and estimates on the Jira work so the team can assess readiness and plan delivery. A Spike records investigation results on the ticket and links to the work it informs.
