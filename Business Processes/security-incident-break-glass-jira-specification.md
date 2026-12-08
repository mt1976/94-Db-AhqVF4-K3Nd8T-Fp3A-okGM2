# Security Incident – Break Glass
## Jira Issue Type and Workflow Specification

**Status:** Proposed | **Version:** 0.1 | **Classification:** Internal

## 1. Purpose and principles

A single Jira Security Incident represents the collective engineering response to an active security threat against the company, its platforms or regulated trading venues. Delivery administration must not delay protection of the company, clients, market participants or market integrity.

- Containment first: use existing operational controls to restrict exposure.
- Exceptional use: Break Glass is not a substitute for normal or expedited delivery.
- Single incident record: individual Stories, Bugs and Tasks are not required during the emergency.
- Risk-based intervention: balance the risk of change against the risk of delay.
- Defer, never abandon: applicable engineering assurance remains mandatory retrospectively.
- Restore responsibly, reconcile all changes, and report to management.

## 2. Entry criteria

All three conditions must be satisfied:

1. Confirmed or credible evidence of an active attack, attempted exploitation or ongoing compromise affecting the company or its platforms.
2. Immediate engineering intervention is necessary to contain, disrupt or mitigate the threat.
3. Normal or expedited delivery would materially impede the response or increase exposure to harm.

| Scenario | Process |
|---|---|
| Routine SAST, DAST or dependency findings; newly published CVE | Normal delivery |
| Critical CVE or zero-day without evidence of attack against the company | Expedited delivery |
| Exploitation elsewhere without evidence of local attack | Expedited delivery and heightened monitoring |
| Credible attempted exploitation, active exploitation, ongoing attack or suspected active compromise | Break Glass, subject to all entry criteria |

## 3. Immediate operational containment

Authorised Product, Operations and Information Security personnel may exercise existing delegated controls immediately, without waiting for Jira creation or activation. In Fusion v3, Product may disable affected features through the Platform Console. Other available controls may restrict access or isolate affected integrations and capabilities.

Reference console audit records in the incident. Verify that containment actually prevents access, rather than merely hiding functionality. Successful containment informs whether emergency deployment remains necessary. Trading suspension and restoration remain subject to established venue authority.

## 4. Issue type configuration

| Property | Configuration |
|---|---|
| Name | Security Incident – Break Glass |
| Hierarchy | Standard issue type |
| Default priority | Critical / Highest |
| Estimation | Not required |
| Sprint | Optional |
| Subtasks | Optional, not mandatory |
| Visibility | Restricted issue security scheme |
| Workflow and screens | Dedicated |
| Post-mortem, assurance reconciliation, management report and closure approval | Mandatory for activated incidents |

**Description:** Represents a declared active security emergency and a temporary, risk-based exception to standard engineering delivery, subject to mandatory retrospective assurance and management reporting.

## 5. Workflow

```mermaid
stateDiagram-v2
    state "Active Emergency" as ActiveEmergency
    state "Clean-Up" as CleanUp
    state "Post-Mortem" as PostMortem
    state "Closure Review" as ClosureReview
    [*] --> Triage
    Triage --> ActiveEmergency: Declare Break Glass
    Triage --> Rejected: Entry criteria not met
    ActiveEmergency --> CleanUp: Confirm containment
    CleanUp --> ActiveEmergency: Resume emergency response
    CleanUp --> PostMortem: Terminate emergency authority
    PostMortem --> ClosureReview: Submit closure report
    ClosureReview --> PostMortem: Request further work
    ClosureReview --> Closed: Approve closure
    Rejected --> [*]: Convert to normal ticket? or stand-down.
    Closed --> [*]
```

| Status | Jira category | Emergency authority | Purpose |
|---|---|---|---|
| Triage | To Do | No | Assess eligibility |
| Active Emergency | In Progress | Yes | Investigate, contain and remediate |
| Clean-Up | In Progress | Yes, while justified | Validate containment and recovery |
| Post-Mortem | In Progress | No | Reconcile changes and complete assurance |
| Closure Review | In Progress | No | Review management report |
| Closed | Done | No | Formal closure |
| Rejected | Done | No | Entry criteria not met |

There is no direct transition from **Active Emergency** or **Clean-Up** to **Closed**. Development, testing and deployment are not individual statuses. Renewed threats after termination require a new authorised declaration linked to the original incident where appropriate.

## 6. Transitions and validators

| From | Transition | To | Authority | Validation |
|---|---|---|---|---|
| Creation | Report incident | Triage | Authorised personnel | Summary and description |
| Triage | Declare Break Glass | Active Emergency | Designated emergency authority | All entry criteria satisfied, evidence, scope and ownership |
| Triage | Reject Break Glass | Rejected | Emergency authority | Rejection rationale |
| Active Emergency | Confirm containment | Clean-Up | Incident Lead | Containment evidence |
| Clean-Up | Resume emergency response | Active Emergency | Incident Lead | Reason recorded |
| Clean-Up | Terminate emergency authority | Post-Mortem | Emergency authority | Threat contained, stability confirmed, authority no longer justified |
| Post-Mortem | Submit closure report | Closure Review | Incident Lead | Post-mortem, reconciliation, deferred controls completed, report available |
| Closure Review | Request further work | Post-Mortem | Closure approver | Review comments |
| Closure Review | Approve closure | Closed | Closure approver | Report approved, findings assessed, actions assigned, risks governed |

## 7. Fields and screens

Use progressive mandatory fields rather than requiring a comprehensive form during an attack. Dates and actor identities should be automated where possible.

### 7.1 Incident overview

| Field | Type | Mandatory from |
|---|---|---|
| Summary | Short text | Creation |
| Incident Description | Rich text | Creation |
| Priority | System priority | Creation |
| Reporter | User | Creation |
| Incident Lead | User picker | Activation |
| Lead Engineer | User picker | Activation |
| Product Owner | User picker | Activation |
| Information Security Contact | User picker | Activation |
| Affected Platforms | Multi-select | Activation |
| Affected Components | Components | When known |
| Affected Environments | Multi-select | Activation |
| Incident Detected At | Date/time | Activation |
| External Incident Reference | Text/link | Where applicable |
| CVE References | Text | Where applicable |

Jira is the central engineering record, not a replacement for corporate SOC, major incident, emergency change or regulatory reporting systems.

### 7.2 Break Glass declaration

| Field | Type | Mandatory from |
|---|---|---|
| Threat Classification | Single-select | Activation |
| Evidence of Active Threat | Rich text/link | Activation |
| Immediate Intervention Required | Boolean (must be Yes) | Activation |
| Normal Delivery Insufficient | Boolean (must be Yes) | Activation |
| Break Glass Justification | Rich text | Activation |
| Emergency Scope | Rich text | Activation |
| Declared By | Automated user | Activation |
| Declared At | Automated date/time | Activation |
| Emergency Authority Active | Derived Boolean | Automated |
| Next Authority Review | Date/time | Activation |
| Rejection Rationale | Rich text | Rejection |

Threat classifications: Confirmed Active Exploitation; Credible Attempted Exploitation; Suspected Active Compromise; Confirmed Active Compromise; Ongoing Cyberattack; Other Active Security Threat. Routine vulnerability findings do not qualify alone.

### 7.3 Operational containment

| Field | Type | Mandatory from |
|---|---|---|
| Containment Status | Single-select | Activation |
| Containment Actions | Rich text | Clean-Up |
| Disabled Features | Rich text | Where applicable |
| Access Restrictions Applied | Rich text | Where applicable |
| Containment Evidence | Links | Clean-Up |
| Containment Effectiveness | Rich text | Clean-Up |
| Business Impact of Containment | Rich text | Clean-Up |
| Containment Confirmed At | Date/time | Clean-Up |

Containment values: Not Contained; Partially Contained; Contained; Containment Not Required. Reference console audit records rather than duplicating them.

### 7.4 Emergency engineering response

| Field | Type | Mandatory from |
|---|---|---|
| Engineering Response Summary | Rich text | Post-Mortem |
| Emergency Changes Register | Document/register link | Post-Mortem |
| Pull Request References | Links | Where applicable |
| Commit References | Links/text | Where applicable |
| Deployment References | Links | Where applicable |
| Configuration Change References | Links | Where applicable |
| Emergency Change Records | Links | Where applicable |
| Production Validation | Rich text | Post-Mortem |
| Rollback and Recovery Considerations | Rich text | Where applicable |
| Temporary Mitigations | Rich text | Post-Mortem |

Reference the single issue key in commits, PRs and pipeline executions, e.g. `SEC-104: Emergency mitigation for active security incident`.

## 8. Risk-based engineering assurance

The designated Lead Engineer may defer applicable controls within delegated authority when the risk of delaying deployment exceeds the risk of the change. Consider existing containment, trading integrity, client impact, compensating controls and recovery options. Non-deferrable legal and operational controls remain applicable.

| Control | During emergency | Afterwards |
|---|---|---|
| Individual Jira work items, estimation and refinement | Not required | Not required retrospectively |
| Peer code and configuration review | Risk-based | Mandatory where applicable |
| SAST, DAST, software composition analysis | Risk-based | Mandatory where applicable |
| Unit, integration, regression and functional testing | Risk-based | Mandatory where applicable |
| Source and deployment traceability | Mandatory | Mandatory |
| Evidence preservation and regulatory obligations | Unchanged | Unchanged |

```mermaid
flowchart TD
    A[Emergency change] --> B[Lead Engineer risk assessment]
    B --> C{Can normal assurance complete safely?}
    C -->|Yes| D[Normal pipeline]
    C -->|No| E[Emergency deployment]
    D --> F[Production]
    E --> F
    E --> G[Retrospective assurance pipeline]
    F --> H[Production validation and monitoring]
    G --> I[Assess findings and reconcile]
    H --> J[Post-mortem]
    I --> J
```

Run the normal assurance pipeline in parallel or immediately after deployment where practicable. Validate the exact production commit, configuration revision or artefact, not merely a later version. Retrospective pipeline execution does not automatically require redeployment.

## 9. Engineering Assurance Register

Maintain one repeatable entry per emergency production change, without mandatory separate Jira tickets.

| Field | Description |
|---|---|
| Change Reference | Commit, artefact, configuration revision or deployment ID |
| Change Description | What changed |
| Deployed At | Timestamp |
| Authorising Lead Engineer | Technical decision owner |
| Risk of Delaying Deployment | Justification for deferral |
| Risk Introduced by Change | Known risks |
| Deferred Controls | Applicable controls outstanding |
| Compensating Controls | Monitoring, targeted validation, recovery readiness |
| Assurance Pipeline Reference | Retrospective execution |
| Assurance Status | Reconciliation progress |
| Findings and Disposition | Results and treatment |

Control states: Completed Before Deployment; Deferred – Outstanding; Completed Retrospectively – Passed; Completed Retrospectively – Findings; Not Applicable (with justification).

Failed controls require assessment, not automatic rollback: rollback could reintroduce the original vulnerability. Authorised decision makers shall determine whether to retain, remediate, replace or roll back the change and record the rationale.

Use a controlled Confluence register, approved extension or linked document if Jira cannot support repeatable records natively.

## 10. Clean-Up and recovery fields

| Field | Type | Mandatory from |
|---|---|---|
| Immediate Threat Contained | Boolean | Transition to Post-Mortem |
| Production Stability Confirmed | Boolean | Transition to Post-Mortem |
| Security Validation Summary | Rich text | Transition to Post-Mortem |
| Feature Restoration Status | Single-select | Transition to Post-Mortem |
| Outstanding Temporary Mitigations | Rich text | Transition to Post-Mortem |
| Residual Security Risk | Rich text | Transition to Post-Mortem |
| Emergency Authority Ended By | Automated user | Transition to Post-Mortem |
| Emergency Authority Ended At | Automated date/time | Transition to Post-Mortem |
| Emergency Duration | Calculated | Transition to Post-Mortem |

Restoration values: All Restored; Partially Restored; Capabilities Remain Disabled; Restoration Not Required. Full restoration is not required to end emergency authority if the threat is safely contained. Deferred assurance may continue in Post-Mortem without emergency authority.

## 11. Mandatory post-mortem

All activated incidents require a blameless but accountable review. Assess appropriateness of activation using evidence available at the time, proportionality of deferrals, effectiveness of containment, duration of emergency authority and whether normal delivery would have sufficed. Do not penalise good-faith declarations merely because the threat later proves less severe.

The following fields are mandatory before Closure Review (links to the controlled report may satisfy detailed sections):

| Field | Type |
|---|---|
| Executive Summary | Rich text |
| Incident Timeline | Rich text/document link |
| Root Cause Analysis | Rich text |
| Business Impact Assessment | Rich text |
| Client and Market Participant Impact | Rich text |
| Trading and Market Integrity Impact | Rich text |
| Security Impact Assessment | Rich text |
| Containment Effectiveness | Rich text |
| Engineering Response Assessment | Rich text |
| Break Glass Activation Review | Rich text |
| Deferred Assurance Reconciliation | Register link |
| Residual Risk Assessment | Rich text |
| Regulatory Considerations | Rich text/external reference |
| Lessons Learned | Rich text |
| Preventative Actions | Rich text |
| Follow-up Jira Items | Issue links, where applicable |
| Security Incident Closure Report | Document link |
| Post-Mortem Completed At | Date/time |

Document uncertainties where root cause or impact cannot be established conclusively.

## 12. Management closure report

The report must be suitable for escalation through the management chain, with sensitive technical evidence restricted separately. Include:

- Executive summary, activation justification and incident timeline.
- Business, client, market integrity and security impacts.
- Operational containment and engineering response.
- Deferred controls, authorisations, significant decisions and retrospective assurance results.
- Root cause, uncertainties, residual risks and regulatory considerations.
- Lessons learned and remediation plan with owners and target dates.
- Assessment of the appropriateness of Break Glass and formal closure statement.

## 13. Closure fields

| Field | Type |
|---|---|
| All Emergency Changes Reconciled | Boolean |
| All Applicable Deferred Controls Completed | Boolean |
| Assurance Findings Assessed | Boolean |
| Outstanding Actions Assigned | Boolean |
| Residual Risks Addressed or Accepted | Boolean |
| Regulatory Obligations Assessed | Boolean |
| Management Report Submitted | Boolean |
| Management Report Reference | Link |
| Closure Decision | Single-select |
| Closure Approval Comments | Rich text |
| Approved By | Automated user |
| Closed At | Automated date/time |

All closure checks must be satisfied. Completion of a control is not necessarily a pass; findings require documented disposition. Closure does not extinguish ongoing regulatory or remediation obligations.

## 14. Roles and permissions

| Role | Responsibility |
|---|---|
| Designated Emergency Authority | Activate and terminate Break Glass |
| Incident Lead | Coordinate response and post-mortem |
| Lead Engineer | Direct technical response and authorise risk-based deferrals within delegated authority |
| Engineers | Investigate, remediate and validate |
| Product Owner | Authorised console containment, business impact and stakeholder coordination |
| Information Security | Threat assessment, evidence and security validation |
| Operations | Operational containment and recovery |
| QA | Targeted and retrospective assurance |
| Operational Risk and Compliance | Risk and regulatory obligations |
| Closure Approver | Independently review and approve closure |

Restrict activation and termination transitions to designated roles. Engineers may create incidents and record activities but may not independently activate emergency authority unless delegated. Product may exercise existing containment permissions independently of activation. Separate technical deployment decisions from final closure approval wherever practicable.

## 15. Automation

| Trigger | Action |
|---|---|
| Creation | Set priority and restricted security level |
| Activation | Record actor/time, notify stakeholders, derive active authority indicator |
| Authority review due | Notify Incident Lead for reassessment |
| Clean-Up | Record containment milestone |
| Response resumed | Record transition and notify stakeholders |
| Post-Mortem commenced | Record end time, calculate duration, remove active authority indicator, link report template |
| Assurance or post-mortem overdue | Escalate to owners and management |
| Closure Review | Notify approvers |
| Closure approved | Record actor/time and resolution |
| Rejection | Set rejection resolution |

Authority indicator must be derived from workflow state, not independently editable. Define an out-of-hours and Jira-unavailable declaration mechanism; record the incident as soon as practicable.

## 16. Issue security and evidence

Restrict issue visibility, transitions, attachments and report access. Preserve issue history and significant decisions. Store secrets and sensitive forensic evidence in approved secure systems, linking only appropriate references. Maintain corporate incident reporting and evidence preservation throughout the emergency.

## 17. Management dashboard

Track active incidents, incidents awaiting post-mortem or closure, time to containment, emergency authority duration, outstanding and overdue deferred controls, unauthorised exceptions, overdue post-mortems, inappropriate activations and outstanding remediation. Do not use activation counts as individual performance targets.

## 18. Minimum activation screen

Summary; affected platform; threat classification; evidence and justification; Incident Lead; Lead Engineer; emergency scope; containment status; immediate intervention required; normal delivery insufficient. Populate other information progressively and use automated identity/timestamps. Do not delay authorised immediate containment for form completion.

## 19. Delivery management

Suspend individual ticket administration, refinement and estimation for direct emergency work. Reallocate engineering capacity and renegotiate sprint commitments as necessary. Link all relevant changes to the incident. Create normal backlog items for outstanding remediation only; do not retrospectively reconstruct completed work where sufficient audit evidence exists.

## 20. Definition of Done

- [ ] Threat sufficiently contained and emergency authority terminated.
- [ ] Operational and engineering changes reconciled.
- [ ] All applicable deferred peer and configuration reviews completed.
- [ ] All applicable deferred SAST, DAST and dependency scans completed.
- [ ] All applicable deferred unit, integration, regression and functional tests completed.
- [ ] Assurance validates the relevant production changes.
- [ ] Findings assessed and appropriately governed.
- [ ] Temporary mitigations documented; residual risks addressed or formally accepted.
- [ ] Outstanding remediation assigned to accountable owners.
- [ ] Formal post-mortem completed, including appropriateness of activation.
- [ ] Closure report completed and submitted to management.
- [ ] Corporate and regulatory obligations assessed.
- [ ] Formal closure approval obtained.

## 21. Configuration summary and open decisions

Configure one dedicated issue type, one workflow, seven statuses and nine transitions including creation; lightweight creation and activation screens; containment, termination, post-mortem and approval screens; role-based validators; restricted security scheme; repeatable assurance register; mandatory report templates; automated timestamps, notifications and escalation.

Before implementation, agree activation and out-of-hours authorities, Lead Engineer deferral scope, non-deferrable controls, console containment permissions, trading suspension and feature restoration authority, authority review frequency, assurance and post-mortem deadlines, closure approvers, regulatory integration, evidence retention, Jira Cloud/Data Center capabilities, register implementation and pipeline integration.

## 22. Industry alignment

Relevant principles include NIST SP 800-61 Rev. 3, NIST CSF 2.0, Google SRE incident response and blameless post-mortems, ITIL 4 Incident Management and Emergency Change Management, and ISO/IEC 27035. The proposed Jira workflow and deferral mechanism are organisation-specific recommendations, not verified regulatory requirements.

## 23. Summary

The emergency lifecycle is designed for speed; the accountability lifecycle is designed for rigour. Break Glass changes the sequencing of engineering assurance, not the obligation to complete it.

**Protect the platform. Restore security. Reconcile the engineering. Report to management.**
