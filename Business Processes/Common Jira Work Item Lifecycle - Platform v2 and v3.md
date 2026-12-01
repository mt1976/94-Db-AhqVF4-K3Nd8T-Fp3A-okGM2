# Common Jira Work Item Lifecycle

**Platform v2 and v3 · Draft for review · v0.2 · 1 December 2026**

Use **Jira Product Discovery (JPD)** to decide which internal Platform changes are worth pursuing and to check their value after release. Use **Jira** to deliver Features, Stories and Bugs through the same workflow in v2 and v3. The link between the records carries the reason for doing the work through to the release and its outcome.

## 1. Decide what to deliver

Capture an internal request as a JPD idea when it needs a product or investment decision. Link related requests or evidence to the same idea. Routine Stories and Bugs can start directly in Jira. For work tied to a **Scheduled** idea, link its parent or link the item directly if it stands alone.

```mermaid
flowchart LR
    N["New"] --> D["In Discovery"]
    D --> A["Accepted"]
    A --> S["Scheduled"]
    D --> P["Parked"]
    P -.->|Revisit| D
    D --> X["Declined"]
    S --> J["Linked Jira work"]
    classDef approved fill:#e6f2ed,stroke:#307962,color:#174f40
    classDef quiet fill:#f1f3f6,stroke:#8a98a8,color:#34475b
    class A approved
    class P,X quiet
```

| Idea status | What Product does |
| --- | --- |
| New | Assign an owner. Capture the problem, intended benefit and any evidence or deadline. |
| In Discovery | Check strategic fit, impact, urgency and likely effort. With Engineering, identify the smallest useful slice and what will stay out of scope. Ask for missing evidence here. |
| Accepted | Record the scope, decision, approver and date. Product agrees the work should be done, but timing and delivery capacity are not yet committed. Record the value measure, owner and review date. |
| Scheduled | Engineering accepts the work in PI planning, committing it to a delivery timeframe. Link or create the Jira Feature or Story and record the PI or planned timeframe. |
| Parked | Record why it should wait and when, or on what trigger, to revisit it. |
| Declined | Record the reason and link any existing idea that already covers the request. |

The Product Owner records the decision. Use the existing internal investment approval route where required, with more detail on options, cost, risks and dependencies for larger commitments. **Accepted** records the decision to pursue the slice; it does not promise when Engineering will start. Move the idea to **Scheduled** once the work is accepted in PI planning, then link its Jira delivery item. Jira shows when the team is ready to start and when work actually starts. If the benefit, scope or cost changes materially, revisit the decision in JPD and link any follow-on scope.

## 2. Deliver work in Jira

Features and Stories go from **New** to **Refinement**. Bugs go through **Triage** first. Both Platform projects use the same status meanings and gates.

```mermaid
flowchart LR
    N["New"] --> R["Refinement"]
    N --> B["Triage<br/>(Bugs)"]
    B -->|Accepted| R
    R --> RD["Ready for<br/>Development"]
    RD --> W["In Progress"]
    W --> V["In Review"]
    V --> T["In Test"]
    T --> RL["Ready for<br/>Release"]
    RL --> D["Done"]
    V -.->|Rework| W
    T -.->|Rework| W
    classDef queue fill:#e8eff8,stroke:#5f7da3,color:#223b56
    classDef done fill:#e6f2ed,stroke:#307962,color:#174f40
    class RD,RL queue
    class D done
```

| Jira status | Accountable role | What happens here |
| --- | --- | --- |
| New | Intake owner | Capture the problem and route it for refinement or bug triage. |
| Triage | Product with Engineering and QA | Check impact, severity, evidence and duplicates. Accept, hold for evidence, reject or close as a duplicate. Record severity and ownership if accepted. |
| Refinement | Product with BA, Engineering and QA | Analyse the work, agree scope and acceptance criteria, identify dependencies and estimate. |
| Ready | Product approves. Engineering picks up. | The readiness gate has passed. Move to In Progress when work starts. |
| In Progress | Engineering | Implement the change and link relevant code or change evidence. |
| In Review | Engineering reviewer | Complete technical review. Return changes to In Progress. |
| In Test | QA | Verify acceptance criteria and relevant regression coverage. Return failures to In Progress. |
| Ready for Release | Support / Release | The release gate has passed. Wait for the scheduled production deployment. |
| Done | Support / Release | Record production deployment, release/version and successful verification. |

Bug acceptance means the team has agreed the issue belongs in the backlog. Its priority determines when it is picked up. If scope or acceptance criteria change after refinement, return the item to **Refinement** and recheck readiness before picking it up again.

## 3. Apply the gates and record exceptions

**Ready.** Product confirms that acceptance criteria are complete and testable, Engineering has recorded an estimate, and Product, BA, Engineering and QA have agreed scope and readiness. Capture the agreement once on the Jira item. Straightforward work still passes this gate.

**Ready for Release.** Release Management / Support confirms that applicable code is linked, reviewed and merged, builds and tests pass, and required documentation, release approval and scheduling are complete. Record known risks and the deployment and rollback approach where applicable.

**Done.** Release Management / Support records successful production deployment and verification. If either fails, return the item to the stage that owns the fix, or use **On Hold** while a dependency is resolved. For a Feature delivered over several releases, close it when its agreed release scope has been deployed and verified. Child Story status alone is insufficient. Record flag or rollout state where relevant and track any activation needed to complete the agreed scope. Start the value review once the intended users or process are exposed to the change.

### Holds and closure decisions

| Jira status | When to use it | What to record |
| --- | --- | --- |
| On Hold | An item cannot progress because it needs information, a decision, a dependency, capacity or an environment, or because release is blocked. A normal scheduled deployment stays Ready for Release. | Keep the internal **Assignee**. Record **Hold Reason**, **Action Required**, **Action With** when someone else must act, requested date and previous status. Add a due date or review date. |
| Rejected | Product decides the item should not enter the delivery backlog. | Reason and brief explanation. |
| Cancelled | Product withdraws work it previously accepted. | Reason and brief explanation. |
| Duplicate | The same work is already tracked elsewhere. | Link to the canonical issue and record the explanation. |

When a hold clears, record the outcome and end date, resume at the appropriate prior stage and recheck any affected gate. Keep each hold period in Jira history so repeated interruptions are visible. For a Bug awaiting evidence, return to **Triage** when it arrives.

## 4. Check value and report from the work

At approval, Product agrees what improvement to look for and how to observe it. On the JPD idea, capture the **measure or evidence**, **baseline where available**, **target or success criteria**, **outcome owner** and **review date**. Use the same measure at review. Where a number is impractical, agree what evidence would count, such as a manual step removed or an agreed control demonstrated.

After rollout, the outcome owner records the actual result, evidence and review date on the idea. Mark the outcome **Met**, **Partly met**, **Not met** or **Insufficient evidence**. If rollout moves, update the review date. An empty outcome is a pending review. If more evidence or follow-up is needed, record the next date or link the next action. For phased work, keep milestone results on the same idea.

| View | What to report |
| --- | --- |
| Product Discovery | Idea owner, decision and reason, intended value, linked delivery progress, outcome due and actual result. |
| Delivery | Readiness and release queues with age, Engineering work in progress and review, QA activity and returns to development, and verified delivery throughput. |
| Holds and closure | Time on hold by reason and Action With, overdue actions, and separate counts for Rejected, Cancelled and Duplicate. Report total elapsed time separately from active and held time. |

Use the JPD idea and its linked Jira records for progress reporting. Link Features to their Stories and capture the release reference on the issue. Update the record when a decision, risk, blocker or plan changes. Use the same reporting definitions in both projects. Count only **Done** as delivered and show totals by work item type. Report release progress and value outcomes together so stakeholders can see what shipped and what changed.

### Rollout

Agree the gates, authorised roles and evidence with both Platform teams. Pilot the shared Feature/Story and Bug workflows in one project, with validators at the gates, distinct closure resolutions and a shared list of hold reasons. Test bug triage, holds and return paths, failed releases, phased Features and an idea through to value review. Then map existing statuses to the shared workflow, preserve Jira history and check the reports across both projects.