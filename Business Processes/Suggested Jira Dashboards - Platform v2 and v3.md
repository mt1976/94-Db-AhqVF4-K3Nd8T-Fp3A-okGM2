# Suggested Jira Dashboards

**Platform v2 and v3 · Draft for review · v0.1 · 1 December 2026**

These are example dashboards for Product, Engineering and QA to track delivery using the shared Jira workflow. They are suggestions, not configured Jira dashboards. Replace `PLATFORM` with the project key and adjust issue type names, status names and custom-field names to match the Jira configuration in each project.

## 1. Product Delivery Overview

**Audience:** Product Manager, Product Owner, Engineering leads  
**Purpose:** See what is ready to start, what is being worked on, and what is approaching release.

Example saved filters:

```jql
project = PLATFORM AND status = "Ready" ORDER BY priority DESC, created ASC
```

```jql
project = PLATFORM AND status in ("In Progress", "In Review", "In Test", "In UAT", "Ready for Release")
```

Suggested gadgets:

- **Two Dimensional Filter Statistics:** Issue Type by Status for a type-by-stage overview.
- **Filter Results:** Ready items with Summary, Issue Type, Owner, Assignee, Priority and Due Date columns.
- **Created vs Resolved:** Work entering and completing the delivery system over time.

## 2. UAT and Release Readiness

**Audience:** Product, QA, Support / Release  
**Purpose:** Focus attention on work awaiting user acceptance or production release.

Example saved filter:

```jql
project = PLATFORM AND status in ("In UAT", "Ready for Release") ORDER BY priority DESC, duedate ASC
```

Suggested gadgets:

- **Filter Results:** Summary, Issue Type, Owner, Assignee, status and Due Date.
- **Pie Chart:** Status to compare UAT work with release-ready work.
- **Two Dimensional Filter Statistics:** Issue Type by Status to see which types are awaiting acceptance or release.

## 3. On Hold Actions

**Audience:** Product Manager, ticket Owners, action owners  
**Purpose:** Make blockers, next actions and overdue follow-ups visible.

Example saved filters:

```jql
project = PLATFORM AND status = "On Hold" ORDER BY duedate ASC
```

```jql
project = PLATFORM AND status = "On Hold" AND duedate < startOfDay() ORDER BY duedate ASC
```

Suggested gadgets:

- **Filter Results:** Summary, Hold Reason, Action Required, Action With, Owner, Assignee, Due Date and Review Date.
- **Two Dimensional Filter Statistics:** Hold Reason by Action With.
- **Average Age:** Identify holds that have been open for a long time.

Set a Due Date or Review Date for each hold. If Review Date is a separate custom field rather than Jira's Due Date, use the configured field name in the filter and columns.

## 4. Bug and Security Triage

**Audience:** Product, Engineering, QA and authorized Security team members  
**Purpose:** Track newly reported issues through triage and accepted work without exposing restricted security details.

Example saved filter:

```jql
project = PLATFORM AND issuetype in (Bug, "Security Story") AND status in ("New", "Triage", "Ready")
```

Suggested gadgets:

- **Two Dimensional Filter Statistics:** Issue Type by Status for the triage queue.
- **Filter Results:** Summary, Severity, Owner, Assignee, Status and Due Date.
- **Pie Chart:** Severity for the authorized audience.

Restrict this dashboard and its saved filters to people authorized to view security work. Keep sensitive vulnerability details in the approved restricted record and show only the appropriate reference in Jira.

## Dashboard conventions

- Use the same filter logic and status definitions in both Platform projects.
- Include Owner for delivery accountability and Assignee for the person doing the work.
- Prefer counts and links to restricted records over copying sensitive details into dashboard gadgets.
- Review saved filters when Jira status or field names change.
