1. Immediate operational containment

The platform console becomes part of your first line of defence. Where appropriate, authorised Product or operational personnel can restrict access to an affected capability whilst Engineering and Information Security assess the threat.

Depending on the capabilities available within v3, this could include:

* Disabling an affected feature.
* Restricting access to an application or service.
* Disabling a vulnerable integration.
* Restricting access to affected user groups.
* Preventing access to a compromised workflow.
* Isolating an affected platform capability.

These are operational containment measures, rather than engineering deployments. Where they fall within existing delegated authority, they should not require a new Jira ticket or engineering release before being exercised.

The actions should, however, be auditable and reversible where appropriate.

2. A layered incident response model

I would now structure the process around five distinct phases.

Phase	Objective	Primary responsibility
Immediate containment	Stop or restrict exposure to the threat	Product, Operations, Information Security
Break Glass declaration	Formally activate emergency engineering authority	Designated Incident Authority
Emergency remediation	Resolve or mitigate the underlying threat	Engineering
Recovery and assurance	Validate changes and safely restore functionality	Engineering, QA, Product, Information Security
Post-mortem and closure	Reconcile activities, assess decisions and report to management	Incident leadership and governance

``` mermaid
flowchart TD
    A[Active Security Threat Detected] --> B[Immediate Operational Containment]
    B --> C[Disable or Restrict Affected Features]
    C --> D[Declare Break Glass]
    D --> E[Single Jira Security Incident]
    E --> F[Engineering Investigation and Remediation]
    F --> G[Lead Engineer Risk Assessment]
    G --> H[Emergency Production Deployment]
    H --> I[Production Validation]
    H --> J[Deferred Engineering Assurance]
    I --> K[Controlled Restoration of Functionality]
    J --> L[Assurance Reconciliation]
    K --> M[Terminate Emergency Authority]
    M --> N[Mandatory Post-Mortem]
    L --> N
    N --> O[Management Closure Report]
    O --> P[Closure Approval]
```

Containment and emergency declaration could also happen concurrently. Neither should unnecessarily delay the other.

3. Containment buys engineering time

This is where your platform architecture becomes particularly valuable.

Imagine an illustrative scenario where an actively exploited vulnerability is identified within a particular platform feature.

Elapsed time	Activity
00 minutes	Active exploitation detected
02 minutes	Product disables the affected feature through the platform console
05 minutes	Break Glass declared and Security Incident activated
15 minutes	Engineering identifies the underlying vulnerability
30 minutes	Emergency remediation prepared
35 minutes	Lead Engineer assesses deployment risk
40 minutes	Remediation deployed
45 minutes	Production validation begins
50 minutes	Full engineering assurance pipeline running
Later	Controlled restoration of the affected feature
Subsequently	Post-mortem and management reporting

These timings are purely illustrative, but the important point is that the platform may have been protected within two minutes, rather than remaining exposed for forty minutes.

It also changes the risk calculation around deferred engineering controls. If Product has successfully contained the threat, Engineering may have sufficient time to complete normal peer review, scanning and testing before deploying the permanent fix.

Break Glass permits the deferral of engineering controls. It does not require it.

4. Product’s role in a security emergency

I would explicitly recognise Product as an operational participant in the response.

Product responsibilities	Engineering responsibilities
Disable affected platform features within delegated authority	Investigate the underlying vulnerability
Assess business and client impact	Develop technical mitigations
Coordinate with business stakeholders	Assess engineering deployment risks
Manage the availability of platform capabilities	Authorise technical control deferrals
Support controlled restoration of functionality	Validate technical remediation
Manage impact on planned delivery	Complete deferred engineering assurance
Contribute to management reporting	Reconcile technical changes

This is a much healthier division of responsibility than requiring Product to translate every emergency engineering activity into individual Jira work items.

5. Additional policy wording

I would introduce the following section before the Break Glass declaration and engineering response sections.

Immediate Operational Containment

The protection of the company, its clients, market participants and the integrity of its regulated trading venues shall take precedence over the continued availability of an affected platform capability where justified by the security risk.

Where an active security threat is identified, authorised Product, Operational and Information Security personnel may exercise existing platform controls to contain or restrict exposure to the threat.

These actions may include disabling platform features, restricting access to affected capabilities, isolating integrations or otherwise limiting access to vulnerable functionality.

Where such actions fall within established delegated authority, they may be undertaken immediately without awaiting the creation or authorisation of individual engineering work items.

Operational containment actions shall be auditable and subsequently reconciled against the overarching Security Incident.

The successful containment of an active security threat shall inform the subsequent engineering risk assessment. Where containment provides sufficient protection, normal engineering review, security scanning and testing should be completed before deploying permanent remediation.

Where containment is insufficient, temporary or introduces unacceptable operational or business risks, the Break Glass process may be used to expedite engineering remediation.

The restoration of affected platform capabilities shall be undertaken in a controlled manner, following appropriate technical, security and operational validation.

The mandatory Post-Mortem shall assess both the effectiveness of the operational containment measures and the subsequent engineering response.

6. An architectural principle for v3

I’d actually go one step further and recognise this as a non-functional design principle for the platform itself.

Security Containment by Design

Future platform capabilities should, wherever reasonably practicable, be designed to support:

* Independent feature disablement.
* Granular access restrictions.
* Rapid operational containment without deployment.
* Auditable administrative actions.
* Controlled restoration of functionality.
* Isolation of compromised components.
* Minimisation of the wider impact of a security incident.

There are some additional design considerations here, particularly securing the platform console itself, ensuring containment controls operate server-side rather than merely hiding functionality in the UI, and defining which actions require additional authorisation. Disabling a platform feature must also be distinguished from suspending regulated trading activity, which may require separate authority.

Those boundaries would need to be agreed with your existing governance functions.

7. The overarching principles

I think the process we’ve developed now lends itself to six very clear principles:

Principle	Meaning
Containment First	Stop or restrict the threat as quickly as possible.
Protect Before Process	Delivery administration must not impede an emergency response.
Risk-Based Intervention	Balance the risk of making a change against the risk of delaying it.
Defer, Never Abandon	Engineering assurance may be deferred but remains mandatory.
Restore Responsibly	Functionality returns only when it is sufficiently safe to do so.
Accountability Through Reconciliation	Every emergency concludes with a formal post-mortem and management report.

What you’re describing is more than a Jira workflow. It’s an Active Security Incident Engineering Response Framework, supported by the operational capabilities you’ve deliberately built into v3.

And it establishes a rather compelling hierarchy:

The safest emergency deployment is the one you don’t need to make.

If Product can contain an attack through the platform console, Engineering gains time to investigate and remediate it properly. If that isn’t sufficient, Break Glass provides the authority to act immediately.

Either way, protecting the company remains the priority, and the engineering team remains accountable for the quality and integrity of the eventual solution.