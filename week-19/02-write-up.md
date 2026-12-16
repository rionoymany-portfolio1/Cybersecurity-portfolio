# Technical and GRC Write-Up: Detect, Respond, Recover, and TLS

> **Scope:** Monday (National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF) 2.0 Detect Function and continuous monitoring), Wednesday (CSF 2.0 Respond and Recover Functions and incident response fundamentals), Friday (Transport Layer Security (TLS) fundamentals, including the Hypertext Transfer Protocol (HTTP) over TLS (HTTPS) and HTTP Strict Transport Security (HSTS), and Governance, Risk, and Compliance (GRC) mapping)
> **Method:** Studying the topics listed for each day, summarizing them in original wording, and connecting them to governance questions and evidence. Per the learning record, the Cloudflare Learning Center material on TLS handshakes was reviewed. Other sources in [05-resources.md](05-resources.md) were used to check technical claims, and this entry does not claim they were read in full.
> **Scenario:** BlueHarbor Learning, a fictional online learning platform. Assumptions B1 to B10 are in [03-business-impact.md](03-business-impact.md#2-business-context-and-assumptions).
> **Standards referenced:** the International Organization for Standardization (ISO) and International Electrotechnical Commission (IEC) standard ISO/IEC 27001:2022, and the Payment Card Industry Data Security Standard (PCI DSS) as conditional context only
> **Roles used:** generic organizational roles in a fictional company, including the chief executive officer (CEO) and information technology (IT) staff. RACI means Responsible, Accountable, Consulted, Informed.
> **Companion files:** [01-README.md](01-README.md) -- [03-business-impact.md](03-business-impact.md) -- [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md) -- [05-resources.md](05-resources.md)

---

## Bottom Line Up Front

| Day | Key takeaway | Why it matters for GRC |
|---|---|---|
| **Monday: Detect** | **Logging alone does not make monitoring effective.** Monitoring needs coverage, rules, review, and a named owner for every alert. | Evidence of coverage and alert handling is what separates collected logs from detection |
| **Wednesday: Respond and Recover** | Detection, response, and recovery are one connected capability. **Having backups is not the same as demonstrating that restoration works.** | Governance asks who decides, who acts, and what evidence shows the capability works |
| **Friday: TLS** | TLS protects data in transit only when configured well. **HTTPS alone does not establish that**, and HSTS is a browser policy, not an encryption protocol. | Legacy versions, weak configuration, expired certificates, and missing HSTS are separate risks with separate evidence |
| **Across the week** | The three days connect conceptually as **Continuous Monitoring -> Detection -> Incident Response -> Recovery -> Improvement**. | A conceptual learning connection, not a claim that these activities were carried out in a real organization |

## What This Write-Up Is and Is Not

| Activity | Status |
|---|---|
| Studied the CSF 2.0 Detect, Respond, and Recover Categories listed for the week, at Category level | Conceptual study |
| Reviewed the Cloudflare Learning Center material on TLS handshakes and summarized the TLS 1.2 and TLS 1.3 differences | Study and summary |
| Practiced scenario analysis, alert ownership evaluation with RACI, containment evaluation, and Post-Incident Review prioritization | Written exercises |
| Deployed or operated a monitoring platform, or acted as part of a security operations center | **Not done** |
| Investigated or contained a real incident, or restored real backups | **Not done** |
| Scanned or tested a real TLS configuration, or audited a real organization | **Not done** |
| Put any ISO/IEC 27001 or PCI DSS control into practice | **Not done** |

**Labels used:** **Study fact** (summarized from the sources in [05-resources.md](05-resources.md)), **Scenario assumption** (fictional), **Hypothetical example** (illustrative), and **Proposed action** (not performed).

---

## Part A: NIST CSF 2.0 Detect Function (Monday)

### A.1 Function, Category, and Subcategory

| Level | Meaning | Detect example |
|---|---|---|
| **Function** | The highest-level group of cybersecurity outcomes. CSF 2.0 has six: Govern, Identify, Protect, Detect, Respond, and Recover | **Detect (DE):** possible attacks and compromises are found and analyzed |
| **Category** | A group of related outcomes within a Function. The CSF has 22 in total | **DE.CM** Continuous Monitoring and **DE.AE** Adverse Event Analysis |
| **Subcategory** | A specific outcome within a Category. The CSF has 106 in total | DE.CM-06: activities and services of external service providers are monitored |

Detect contains two Categories. Subcategories are cited only as examples; they were not studied in full.

### A.2 DE.CM: Continuous Monitoring

**Purpose (paraphrased from NIST):** assets are monitored to find anomalies, indicators of compromise, and other potentially adverse events.

| Subcategory example (paraphrased) | What it asks |
|---|---|
| DE.CM-01 | Are networks and network services monitored? |
| DE.CM-03 | Are personnel activity and technology usage monitored? |
| DE.CM-06 | Are external service provider activities and services monitored? |
| DE.CM-09 | Are computing hardware and software, runtime environments, and their data monitored? |

### A.3 DE.AE: Adverse Event Analysis

**Purpose (paraphrased from NIST):** anomalies, indicators of compromise, and other potentially adverse events are analyzed to characterize them and to detect cybersecurity incidents.

| Subcategory example (paraphrased) | What it asks |
|---|---|
| DE.AE-02 | Are potentially adverse events analyzed to understand the associated activity? |
| DE.AE-03 | Is information correlated from multiple sources? |
| DE.AE-06 | Is information on adverse events provided to authorized staff and tools? |
| DE.AE-08 | Are incidents declared when adverse events meet defined incident criteria? |

**How the two fit together:** DE.CM finds potentially adverse events by observing assets. DE.AE analyzes them and decides whether they indicate an incident. NIST SP 800-61 Rev. 3 notes that the volume of potentially adverse events is generally high, so organizations rely on technical solutions that filter large event datasets, and further analysis is often needed before an event is treated as an incident.

### A.4 Monitoring Domains

| Domain | What is observed (example sources) | Example signals worth review | CSF reference (illustrative) | ISO/IEC 27001:2022 reference (illustrative) |
|---|---|---|---|---|
| **Identity and access** | Sign-in events, multi-factor authentication (MFA) prompts, privilege changes | Repeated failures followed by success; new privileged assignment; changed MFA method | DE.CM-03 | A.8.15 Logging; A.8.16 Monitoring activities |
| **Endpoints** | Endpoint protection alerts, process and file events, device health | Protection disabled; malware detection; unexpected software | DE.CM-09 | A.8.7 Protection against malware; A.8.15; A.8.16 |
| **Network traffic** | Flow logs, firewall and load balancer logs | Unusual volumes; unexpected destinations; scanning patterns | DE.CM-01 | A.8.16; A.8.20 Network security |
| **Cloud configuration** | Provider configuration-change and audit logs | Permission changes; storage made more widely accessible; logging reduced | DE.CM-09 | A.8.9 Configuration management; A.5.23 Information security for use of cloud services |
| **Third-party services** | Supplier status notices, security advisories, provider event logs | Supplier incident notices; outage announcements; advisories for components in use | DE.CM-06 | A.5.22 Monitoring, review and change management of supplier services |

### A.5 Logging, Monitoring, Alerting, Detection, and Incident Response

| Term | What it is | Question it answers | Typical output | Hypothetical example |
|---|---|---|---|---|
| **Logging** | Recording events in records | What happened, when, and on which system? | Log entries retained under a policy | The identity service records sign-in events |
| **Monitoring** | Ongoing observation of logs and signals against expectations | Is anything unusual or outside expectations? | Rule matches; dashboards; review records | Rules watch for repeated failed sign-ins |
| **Alerting** | A notification generated when a rule or threshold matches | Who needs to look at this now? | An alert with context and an assigned recipient | An alert reaches the reviewer queue |
| **Detection** | Analysis that characterizes events and decides whether they indicate a cybersecurity incident | Is this an incident? | An analysis outcome and, if criteria are met, an incident declaration | A reviewer correlates a sign-in anomaly with an endpoint alert and declares an incident |
| **Incident response** | Coordinated actions to contain, eradicate, recover from, and communicate about an incident | What do we do about it? | Incident record, actions, and communications | Account disabled, endpoint isolated, credentials reset |

An alert is a notification. It becomes detection of an incident only after analysis applies defined criteria.

### A.6 The Security Operations Lifecycle Studied

```
Logging -> Monitoring -> Alerting -> Analysis -> Response -> Improvement
   ^                                                              |
   +------------------ lessons learned feed back -----------------+
```

This is a **conceptual operational flow used for study**. It is not the official structure of NIST CSF 2.0.

| Stage | Where it relates in CSF 2.0 (illustrative) | Example evidence of operation |
|---|---|---|
| **Logging** | Inputs to DE.CM | Log source list; retention settings |
| **Monitoring** | DE.CM | Rule inventory; coverage review records |
| **Alerting** | DE.CM and DE.AE | Alert records with recipients and times |
| **Analysis** | DE.AE | Triage notes; correlation records; incident declarations |
| **Response** | Respond (RS) | Incident records; containment records |
| **Improvement** | Improvement within Identify (ID.IM), informed by all Functions | Post-Incident Review actions; updated rules and procedures |

### A.7 Why Logging Alone Does Not Make Monitoring Effective

| Gap | Effect | Governance question |
|---|---|---|
| Logs are not collected in one reviewable place | Events are scattered across systems and not seen together | Which sources are collected, and who confirmed it? |
| No rules or thresholds | Nothing is flagged, so nothing reaches a reviewer | Which conditions generate alerts, and who approved them? |
| No assigned reviewer | Alerts are generated but not read | Who is named to review each alert type? |
| Short retention | Evidence is gone when an investigation starts | How long are logs kept, and does this meet investigation needs? |
| Inconsistent timestamps | Events cannot be placed in order across systems | Are clocks synchronized (ISO/IEC 27001:2022 A.8.17 Clock synchronization)? |
| Systems outside monitoring | Events on those systems are never seen | Where is the coverage review that shows what is not monitored? |

### A.8 How Rules and Thresholds Generate Alerts

| Element | Description | Hypothetical example |
|---|---|---|
| **Rule** | A condition applied to incoming events | More than a set number of failed sign-ins for one account in a short window |
| **Threshold** | The value at which a rule matches | The number of failures and the length of the window, set by the organization |
| **Alert** | The notification a match produces | A message to the alert queue with account name and sources |
| **Tuning** | Adjusting rules after review | Reducing noise from a known harmless pattern, with the change recorded |

A rule that is too sensitive produces many alerts that reviewers learn to ignore. A rule that is too lax misses events. Rules and thresholds are therefore governed items: they need an owner, a change record, and periodic review.

### A.9 How Alerts Are Reviewed, Investigated, Escalated, and Assigned

| Step | Purpose | Output | Example evidence |
|---|---|---|---|
| **Receive and triage** | Validate the alert and judge its priority | Validated alert with a category and priority | Alert record with triage notes |
| **Investigate** | Gather context and correlate sources | Findings on what happened and what is affected | Investigation notes; log extracts |
| **Decide** | Close as benign, track as an event, or declare an incident against defined criteria | A recorded decision with rationale | Closure note or incident declaration |
| **Escalate** | Notify the roles the procedure names for that severity | Notification record | Escalation message or ticket history |
| **Assign and track** | Give each action an owner and a status | Owner, status, and next action | Ticket with owner and due dates |
| **Close and record** | Keep the rationale and evidence for later review | Closed record | Retained ticket and evidence references |

**Why ownership and escalation matter:** when no one is named, each person can reasonably assume someone else is reviewing. Defined escalation tells reviewers when a matter is beyond their authority, and it gives management evidence that alerts are handled.

### A.10 Identifying Monitoring Coverage Gaps

| Step | Question | Output |
|---|---|---|
| 1 | What assets, data, and systems exist? | An inventory (the Identify Function supports this) |
| 2 | Which monitoring domains apply to each? | A list of domains per asset |
| 3 | Which log sources and rules cover each domain? | A coverage matrix |
| 4 | Which assets or domains have no source, no rule, or no reviewer? | A gap list |
| 5 | Who owns each gap, and how often is coverage reviewed? | Owners and a review frequency |
| 6 | What changed since the last review? | A triggered re-review when systems or suppliers change |

### A.11 Third-Party and Cloud Services

- **Responsibility is split.** A cloud provider monitors its own infrastructure. The customer remains responsible for monitoring what it controls, such as identities, configuration, data access, and application logs.
- **Supplier notices are monitoring inputs.** A supplier advisory is an event the customer must receive, assess, and act on.
- **Contracts and processes matter.** What a supplier notifies, how quickly, and to whom is a governance question, supported by DE.CM-06 and by supplier governance in the Govern Function.
- **Provider monitoring does not replace customer monitoring.** Visibility into a customer's own configuration changes is a customer-side responsibility.

### A.12 How Monitoring Supports Early Detection and Continuity

- Earlier detection shortens the time an issue goes unnoticed, which can limit its spread.
- Monitoring of availability and configuration signals can show a developing failure before customers report it.
- Records produced by monitoring support investigation, recovery decisions, and later review.
- A monitored environment gives continuity planning real information about what normally happens.

### A.13 GRC and ISO/IEC 27001 Relationships

ISO/IEC 27001:2022 is **not equivalent** to the CSF. The mappings are reasoned examples, not claims that a mapping establishes compliance.

| Concept | CSF 2.0 | ISO/IEC 27001:2022 (illustrative) | Why related |
|---|---|---|---|
| **Logging** | Inputs to DE.CM | A.8.15 Logging | Produces the records that monitoring and investigation depend on |
| **Monitoring activities** | DE.CM | A.8.16 Monitoring activities | Calls for networks, systems, and applications to be monitored for anomalous behavior |
| **Event assessment** | DE.AE | A.5.25 Assessment and decision on information security events | Events are assessed and a decision made on whether they are incidents |
| **Event reporting by people** | DE.AE-06 (information provided to staff and tools) | A.6.8 Information security event reporting | Staff need a channel to report observed events |
| **Supplier monitoring** | DE.CM-06 | A.5.22 Monitoring, review and change management of supplier services | Supplier services and changes are reviewed |
| **Management-system performance** | Not a CSF concept | Clause 9.1 Monitoring, measurement, analysis and evaluation | Evaluates the performance of the information security management system; it is **different** from monitoring security events |

---

## Part B: Continuous Monitoring in Practice (Monday)

*All five scenarios are hypothetical examples for BlueHarbor Learning, a fictional organization. None describes a real event.*

### B.1 Suspicious Identity Activity

| Element | Description |
|---|---|
| **What is observed** | Several failed sign-ins for a staff account, then a successful sign-in from an unfamiliar location, followed by a change to the account's MFA method |
| **What could indicate suspicious activity** | The sequence of failures then success; an unfamiliar location or device; an MFA change the user did not request; a new privilege assignment |
| **Who should review it** | The alert reviewer on rotation, with the IT and security lead confirming |
| **Escalation that may be required** | If the account is privileged or the MFA change is unconfirmed, declare an incident under the defined criteria and notify the head of engineering |
| **Evidence to retain** | Sign-in log extract; alert record; triage notes; the user's confirmation; the ticket |
| **Potential business impact** | Unauthorized access to learner data or administrative functions; interruption while the account is restricted |

### B.2 Endpoint Monitoring

| Element | Description |
|---|---|
| **What is observed** | An endpoint protection alert for a suspicious process on a developer laptop, and the protection component is reported as disabled |
| **What could indicate suspicious activity** | Disabled protection; an unusual process; connections to unfamiliar destinations |
| **Who should review it** | The IT and security lead |
| **Escalation that may be required** | If confirmed, isolate the device and notify the head of engineering because source code and credentials may be exposed |
| **Evidence to retain** | Alert details; device inventory entry; user confirmation; isolation approval |
| **Potential business impact** | Credential theft, exposure of source code, and movement to other systems |

### B.3 Unusual Network Traffic

| Element | Description |
|---|---|
| **What is observed** | Sustained outbound data volume from a cloud workload to an unfamiliar external destination, outside its normal pattern |
| **What could indicate suspicious activity** | A volume or destination that differs from the baseline, with no matching change record |
| **Who should review it** | The platform engineers, with the IT and security lead informed |
| **Escalation that may be required** | If it cannot be explained by a legitimate change, treat it as a possible data exposure and declare an incident |
| **Evidence to retain** | Flow log extracts; the baseline comparison; change records checked |
| **Potential business impact** | Possible exposure of learner data; extra cost; effort to investigate |

### B.4 Cloud Configuration Changes

| Element | Description |
|---|---|
| **What is observed** | A change log shows a storage access setting widened and audit logging reduced, outside an approved change window |
| **What could indicate suspicious activity** | A change with no approved ticket; an unusual actor or time; logging reduced at the same time |
| **Who should review it** | The platform engineers, with the IT and security lead informed |
| **Escalation that may be required** | If the change is unapproved, reverse it under approval and treat it as a possible incident, including who made it |
| **Evidence to retain** | Change log entries; ticket and approval references; the record of reversal |
| **Potential business impact** | Possible exposure of data and loss of evidence because logging was reduced |

### B.5 Third-Party Service Notifications

| Element | Description |
|---|---|
| **What is observed** | A supplier email about a service incident affecting a component BlueHarbor uses, received in a shared mailbox |
| **What could indicate suspicious activity** | A supplier advisory naming authentication, storage, or availability issues for services in use |
| **Who should review it** | A named supplier notification owner |
| **Escalation that may be required** | Assess impact; if learner data or availability may be affected, declare an incident and contact the supplier |
| **Evidence to retain** | The notice; the impact assessment; supplier correspondence |
| **Potential business impact** | Delayed awareness of exposure or outage; delayed customer communication |

---

## Part C: NIST CSF 2.0 Respond Function (Wednesday)

### C.1 NIST SP 800-61 Revision 3 and Its Relationship to CSF 2.0

| Item | What it says (study fact) |
|---|---|
| **Publication** | NIST SP 800-61 Rev. 3, *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*, finalized in April 2025 |
| **Status** | It **supersedes SP 800-61 Rev. 2** (2012). Rev. 2 is not the latest revision. |
| **Purpose** | Helps organizations build incident response recommendations and considerations into their cybersecurity risk management activities, as described by CSF 2.0 |
| **Structure** | Incident response spans CSF 2.0 Functions. Preparation activities sit in **Govern, Identify, and Protect**. Incident response itself sits in **Detect, Respond, and Recover**. Improvement (in Identify) draws lessons learned back into all Functions. |
| **Practical meaning** | Incident response is part of enterprise cybersecurity risk management, not a separate process |

*Read from NIST's Incident Response project page. The publication itself was not read in full for this entry.*

### C.2 The Six-Stage Lifecycle Studied Is Not NIST's Category Structure

The operational lifecycle studied this week was:

```
Prepare -> Detect and Analyze -> Contain -> Eradicate -> Recover -> Learn and Improve
```

This is a **practical operational model**. It resembles the phase-based models in earlier incident handling guidance (SP 800-61 Rev. 2 used four phases and has been superseded). It is **not** the category structure of CSF 2.0, and it is not the structure of SP 800-61 Rev. 3. The mapping below is illustrative.

| Stage studied | Where it appears in CSF 2.0 or SP 800-61 Rev. 3 (illustrative) | Note |
|---|---|---|
| **Prepare** | Preparation activities of Govern, Identify, and Protect | Not a Respond Category; Rev. 3 treats preparation as broader risk management |
| **Detect and Analyze** | Detect (DE.CM, DE.AE); also RS.MA triage and RS.AN analysis | Analysis continues during response |
| **Contain** | RS.MI (RS.MI-01) | Limits the spread and effects |
| **Eradicate** | RS.MI (RS.MI-02); root cause in RS.AN-03 | Removes the cause |
| **Recover** | Recover (RC.RP, RC.CO) | Restoration and communication |
| **Learn and Improve** | Improvement within Identify (ID.IM), drawing on all Functions | Not a Respond or Recover Category |

### C.3 The Respond Categories

Respond contains four Categories. Subcategories are paraphrased examples and were not studied in full.

| Category | Purpose (paraphrased from NIST) | Plain-language question | Subcategory examples (paraphrased) |
|---|---|---|---|
| **RS.MA** Incident Management | Responses to detected incidents are managed | Who runs the response, and how is it prioritized? | RS.MA-01: the plan is executed with relevant third parties once an incident is declared. RS.MA-02: reports are triaged and validated. RS.MA-03: incidents are categorized and prioritized. RS.MA-05: criteria to start recovery are applied |
| **RS.AN** Incident Analysis | Investigations support effective response, forensics, and recovery | What happened, how far did it go, and why? | RS.AN-03: what happened and the root cause are established. RS.AN-06: investigation actions are recorded and their integrity and provenance preserved. RS.AN-08: magnitude is estimated and validated |
| **RS.CO** Incident Response Reporting and Communication | Response activities are coordinated with internal and external stakeholders as laws, regulations, or policies require | Who needs to know, and who speaks for the organization? | RS.CO-02: stakeholders are notified of incidents. RS.CO-03: information is shared with designated stakeholders |
| **RS.MI** Incident Mitigation | Actions limit the expansion of an event and its effects | How do we limit the spread and effects? | RS.MI-01: incidents are contained. RS.MI-02: incidents are eradicated |

### C.4 What These Mean in Practice

- **Incident management (RS.MA):** a plan exists, someone declares the incident, reports are triaged and prioritized, and third parties are brought in as needed.
- **Incident analysis (RS.AN):** investigators establish what happened and why, estimate the scope, and keep records whose integrity can be shown.
- **Communication (RS.CO):** designated people tell designated stakeholders what they need to know, consistent with laws, regulations, and policies that apply.
- **Containment and mitigation (RS.MI):** actions stop an incident growing (containment) and remove its cause (eradication). The Category is named Incident Mitigation in the CSF.

### C.5 Relationships to ISO/IEC 27001:2022 (Illustrative)

| Concept | CSF 2.0 | ISO/IEC 27001:2022 | Why related |
|---|---|---|---|
| **Planning and roles** | RS.MA | A.5.24 Information security incident management planning and preparation | Processes, roles, and responsibilities are defined before an incident |
| **Event assessment** | DE.AE-08, RS.MA | A.5.25 Assessment and decision on information security events | Events are assessed and a decision made on whether they are incidents |
| **Response** | RS.MA, RS.MI | A.5.26 Response to information security incidents | Incidents are handled according to documented procedures |
| **Evidence handling** | RS.AN-06 | A.5.28 Collection of evidence | Evidence is identified, collected, and preserved |
| **Learning** | Improvement (ID.IM) | A.5.27 Learning from information security incidents | Knowledge from incidents strengthens controls |
| **Reporting** | RS.CO | A.6.8 Information security event reporting | Staff and others have a channel to report events |
| **Notification obligations** | RS.CO | A.5.31 Legal, statutory, regulatory and contractual requirements | Which obligations apply must be identified. None is assumed here |

---

## Part D: NIST CSF 2.0 Recover Function (Wednesday)

### D.1 The Recover Categories

| Category | Purpose (paraphrased from NIST) | Plain-language question | Subcategory examples (paraphrased) |
|---|---|---|---|
| **RC.RP** Incident Recovery Plan Execution | Restoration activities are performed to ensure the operational availability of systems and services affected by incidents | How do we restore, and how do we know it worked? | RC.RP-01: the recovery portion of the plan is executed once initiated. RC.RP-03: the integrity of backups and other restoration assets is verified before use. RC.RP-05: the integrity of restored assets is verified, services are restored, and normal status is confirmed. RC.RP-06: the end of recovery is declared against criteria and documentation is completed |
| **RC.CO** Incident Recovery Communication | Restoration activities are coordinated with internal and external parties | Who hears about recovery progress, and how? | RC.CO-03: recovery activities and progress are communicated to designated stakeholders |

### D.2 Recovery Planning

| Element | Purpose | Example evidence |
|---|---|---|
| **Recovery priorities** | Decide which services return first, based on business criticality | Approved priority list |
| **Recovery objectives** | A Recovery Time Objective (RTO) is the target time to restore a service. A Recovery Point Objective (RPO) is the point in time to which data must be recoverable, expressed as the data loss the business can accept | Documented RTO and RPO per service |
| **Roles and approvals** | Name who restores and who approves | Roles in the recovery plan |
| **Dependencies** | Identify what restoration needs, such as keys, credentials, network access, and suppliers | Dependency list |
| **Start and end criteria** | Define when recovery begins and when it is declared complete | Documented criteria |
| **Communication plan** | Define who is told what during recovery | Communication plan and contact list |

**Scenario assumption (B6):** BlueHarbor has not formally defined recovery objectives, so the planning elements above are shown as a gap in the scenarios.

### D.3 Having Backups Versus Demonstrating That Restoration Works

| Question | What backup configuration shows | What a restoration test shows |
|---|---|---|
| Do backups exist? | Yes | Yes |
| Can the data be read and used? | No | Yes, if the restore succeeds |
| Is the data complete? | Partly | Yes, if validated against the source |
| Can the service return within the RTO? | No | The actual time can be compared with the objective |
| Is data loss within the RPO? | No | The recovery point can be compared with the objective |
| Do the people and procedures work? | No | Gaps in roles and steps appear |
| Are dependencies available (keys, credentials, access)? | No | Missing dependencies surface |

RC.RP-03 asks that the integrity of backups be verified before they are used. ISO/IEC 27001:2022 A.8.13 Information backup describes backup copies that are maintained and regularly tested. A test record should show **scope, date, result, issues found, and follow-up**. Backup configuration is Implementation Evidence; a restoration test record is Operating Evidence; repeated tests across a period support Operating Effectiveness (see [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md)).

### D.4 Recovery Validation

| Check | Purpose |
|---|---|
| **Data integrity** | Confirm restored data is complete and uncorrupted |
| **Service function** | Confirm key user journeys work |
| **Security state** | Confirm the cause was removed and no unauthorized access remains |
| **Monitoring restored** | Confirm logging and alerting cover the restored systems |
| **Sign-off** | Record who approved the return to normal operation |

### D.5 Business Continuity Relationships

- **A.5.29 Information security during disruption** relates to keeping security in place while operating in degraded conditions.
- **A.5.30 ICT readiness for business continuity** relates to preparing information and communication technology (ICT) so continuity objectives can be met.
- **A.8.14 Redundancy of information processing facilities** relates to having spare capacity so a single failure is less disruptive.
- Redundancy and backups address different needs. Redundancy reduces interruption; backups support restoration after loss or damage.

### D.6 Recovery Communication and Lessons Learned

- **Recovery communication (RC.CO):** designated people share progress with designated stakeholders, using consistent messages.
- **Lessons learned:** recovery records show what slowed restoration. These feed improvement and change the plans, tests, and priorities.

---

## Part E: Incident Response Fundamentals (Wednesday)

### E.1 Events, Alerts, Incidents, and Crises

| Term | Meaning | Source or status | Hypothetical example |
|---|---|---|---|
| **Event** | Any observable occurrence involving computing assets | SP 800-61 Rev. 3 (paraphrased) | A sign-in record |
| **Adverse event** | An event with a potentially negative effect on cybersecurity. Further analysis is often needed to decide whether it indicates an incident | SP 800-61 Rev. 3 (paraphrased) | Repeated failed sign-ins |
| **Alert** | A notification generated when monitoring rules match | A practical term, not a defined CSF term | An alert for repeated failed sign-ins |
| **Incident** | An occurrence that actually or imminently jeopardizes the integrity, confidentiality, or availability of information or an information system, or that violates or imminently threatens security policies | NIST definition (paraphrased) | A confirmed unauthorized sign-in to a staff account |
| **Crisis** | A situation, often involving a severe incident, that threatens the organization broadly and calls for executive-level decisions and coordination | A practical business continuity term, not defined by CSF 2.0 or SP 800-61 Rev. 3 in the sources checked | A prolonged outage of the learner platform |

**Relationship:** events are the most numerous. Some generate alerts. Analysis decides which are incidents. Few incidents grow into crises.

### E.2 The Operational Incident Response Lifecycle

| Stage | Purpose | Key activities | Example evidence |
|---|---|---|---|
| **1. Prepare** | Be ready before anything happens | Policy, roles, contacts, tooling, training, exercises | Incident response plan; contact list; exercise records |
| **2. Detect and analyze** | Find and understand potential incidents | Monitoring, triage, correlation, declaration | Alert records; incident declaration |
| **3. Contain** | Limit the spread and effects | Isolate, disable, or block, with approvals | Containment records with approvals |
| **4. Eradicate** | Remove the cause | Remove malicious software and unauthorized access; close the exploited weakness; confirm the cause | Eradication checklist; root-cause notes |
| **5. Recover** | Restore operations | Restore, validate integrity, and monitor | Restoration records; validation results |
| **6. Learn and improve** | Improve future capability | Post-Incident Review, action tracking, plan updates | Review record; action tracker |

### E.3 Severity Classification

*Example criteria for a hypothetical organization. They are not defined by NIST. Notification timing targets would be set by the organization, and none is assumed.*

| Severity | Example conditions | Example handling |
|---|---|---|
| **Minor** | A contained single event; no learner data or key service affected | Reviewer closes with a record; reported in routine summaries |
| **Moderate** | One account or device with possible unauthorized access; limited scope; no confirmed data exposure | IT and security lead leads; head of engineering informed |
| **Major** | Confirmed unauthorized access to systems holding learner data, a compromised privileged account, or significant degradation of a key service | Head of engineering accountable; CEO informed; support lead prepares communications |
| **Critical** | Widespread impact on the learner platform, or confirmed exposure of learner data at scale | CEO engaged; crisis-style coordination; external advisers and notification duties considered |

**Factors considered:** effect on confidentiality, integrity, and availability; criticality of assets affected; data involved; whether the incident is spreading or contained; business processes affected; external visibility; possible legal or contractual implications.

### E.4 Escalation Criteria

| Trigger | Why escalate | Hypothetical escalation target |
|---|---|---|
| A privileged or administrative account is involved | Potential impact is greater | Head of engineering |
| Learner data may have been accessed or altered | Possible obligations and customer communication | Head of engineering, CEO, support lead |
| A critical service is unavailable or degrading | Business continuity is at stake | Head of engineering, CEO |
| Containment is not achieved within the time the procedure sets | The incident may be spreading | The next level up |
| A legal, contractual, or regulatory notification may be needed | The decision goes beyond the technical team | CEO and advisers |
| Customer or media attention | Communication decisions are needed | CEO, support lead |

Escalation criteria are written in advance so reviewers do not have to improvise during an incident.

### E.5 RACI Responsibilities

| Letter | Meaning |
|---|---|
| **R: Responsible** | Does the work |
| **A: Accountable** | Answers for the outcome. There is **one** per activity |
| **C: Consulted** | Gives input before decisions or actions |
| **I: Informed** | Is told after decisions or actions |

A single accountable role prevents the ambiguity in which each person assumes another owns the decision. The full matrix for this scenario is in [03-business-impact.md](03-business-impact.md#7-governance-and-accountability).

### E.6 Containment Strategy Selection and Business Trade-Offs

| Option | Example | Benefit | Business trade-off | Evidence consideration |
|---|---|---|---|---|
| **Disable or restrict an account** | End the account's sessions and block sign-in | Quickly removes the account's access | Interrupts the employee's work and may alert an unauthorized party | Preserve relevant logs promptly, preferably in parallel with containment; do not delay urgent containment actions. |
| **Isolate an endpoint** | Cut the device from the network while keeping it powered | Limits movement while preserving device state | The employee is offline until restoration | Keep the device state; image it if the procedure requires |
| **Block a network path or destination** | Add a firewall rule | Limits communication to a destination | Legitimate traffic may be affected | Record the rule and rationale |
| **Revoke credentials and tokens** | Reset passwords and revoke sessions | Removes the value of stolen credentials | Integrations and users may be disrupted | Log the rotation events |
| **Take an affected service offline** | Disable a component | Stops continuing exposure | Revenue and availability impact; customer communication needed | Record approval and rationale |

**Selection factors:** criticality of what is affected; confidence that the incident is real; whether evidence must be preserved; whether the action can be reversed; speed; and who has authority to approve it.

### E.7 Eradication and Recovery

- **Eradication** removes the cause: malicious software, unauthorized accounts or access, and the weakness that was used. RS.MI-02 and the root-cause analysis in RS.AN-03 support it.
- **Verification** confirms the cause is gone before systems return to normal, so the incident does not simply recur.
- **Recovery** restores and validates systems as described in Part D.

### E.8 Post-Incident Review

**Purpose:** learn from the incident without assigning blame, and convert findings into tracked actions.

| Output | Description |
|---|---|
| **Timeline** | What happened and when, from first signal to closure |
| **Root cause** | Why it was possible |
| **Effectiveness** | How well detection, escalation, containment, and communication worked |
| **Decisions** | What was decided, by whom, and why |
| **Actions** | Improvements with owners and dates |

**Prioritizing review actions (hypothetical, qualitative).** High means the gap directly delayed detection, containment, or recovery and could recur. Medium means the action improves effectiveness but did not directly delay the response. Low means housekeeping.

| Hypothetical action | Priority | Reason |
|---|---|---|
| Name an owner for each alert type | **High** | The gap directly delayed review |
| Write escalation criteria into the procedure | **High** | The gap directly delayed escalation |
| Adjust a noisy alert threshold | **Medium** | Improves effectiveness but did not cause the delay |
| Add the lesson to staff awareness material | **Medium** | Reduces recurrence over time |
| Tidy the incident ticket template | **Low** | Housekeeping |

### E.9 Practical Scenario: A Compromised Employee Account or Endpoint

*Hypothetical walkthrough for the fictional BlueHarbor Learning. No real incident is described.*

| Phase | What happens (hypothetical) | Decision and owner | Evidence retained | CSF reference (illustrative) |
|---|---|---|---|---|
| **Detection** | An alert shows repeated failed sign-ins then a success from an unfamiliar location; the endpoint console also flags a suspicious process | Reviewer escalates to the IT and security lead | Alert records; sign-in log extract | DE.CM, DE.AE |
| **Analysis and declaration** | The lead correlates both signals, confirms with the employee that the sign-in was not theirs, and applies the incident criteria | Lead declares an incident and sets severity as Moderate, then Major once the account is found to be privileged | Triage notes; declaration record | DE.AE-08; RS.MA-02, RS.MA-03 |
| **Containment** | The account's sessions end and sign-in is blocked; the laptop is isolated | Head of engineering approves; platform engineers perform | Approval record; action log | RS.MI-01 |
| **Eradication** | The suspicious software is removed from a clean image; credentials and tokens are reset; the account's recent changes and access are reviewed | IT and security lead | Eradication checklist; review notes | RS.MI-02; RS.AN-03 |
| **Recovery** | The account is re-enabled after validation; the laptop is rebuilt; monitoring is watched closely | Head of engineering approves return | Validation record; sign-off | RC.RP-05, RC.RP-06 |
| **Communication** | Staff are informed internally. Whether learner data was affected is assessed, and customer communication is decided | CEO accountable; support lead drafts | Communication record; decision note | RS.CO-02, RS.CO-03 |
| **Review** | A Post-Incident Review lists actions, such as naming alert owners and writing escalation criteria | Head of engineering accountable | Review record; action tracker | Improvement (ID.IM) |

---

## Part F: Web Security and TLS Fundamentals (Friday)

### F.1 HTTP, HTTPS, TLS, and HSTS

| Item | What it is | What it provides | What it does **not** provide |
|---|---|---|---|
| **HTTP** (Hypertext Transfer Protocol) | The application protocol that carries web requests and responses | Request and response semantics | Any protection of the traffic on its own |
| **TLS** | The cryptographic protocol that protects a connection between two endpoints | Confidentiality, integrity, and server authentication for the connection | Protection of data at rest, of a compromised endpoint, or of flawed application logic |
| **HTTPS** | HTTP carried over TLS | Protected web traffic when TLS is configured well | A guarantee that the TLS configuration is sound |
| **HSTS** (HTTP Strict Transport Security) | An **HTTP response header policy** (RFC 6797) that tells a browser to use only HTTPS for a host | Browser enforcement of HTTPS for that host | Encryption. It is not an encryption protocol and is not part of the TLS handshake |

### F.2 The Purpose of TLS

- **Protects against eavesdropping, tampering, and forgery** of messages between a client and a server.
- **Authenticates the server** (the client checks who it is talking to). Client authentication is optional.
- **Works between its two endpoints.** If TLS ends at a load balancer or other intermediary, traffic beyond that point depends on separate protections.
- **Does not hide everything.** Some metadata, such as the amount of data sent, remains visible.

### F.3 The Purpose of the Handshake and the Roles of Client and Server

The handshake lets the two sides agree on how to protect the connection, authenticate the server, and establish shared keys before application data is sent.

| Role | What it does |
|---|---|
| **Client** | Starts the connection; offers supported versions, cipher suites, and key-exchange options; validates the server's certificate and its identity; takes part in the key exchange |
| **Server** | Selects parameters from the client's offer; presents its certificate; demonstrates possession of the matching private key; takes part in the key exchange |

### F.4 Protocol Negotiation

The client offers; the server selects. Items negotiated include the **protocol version**, the **cipher suite**, the **key-exchange method and parameters**, and the **signature algorithms** used for authentication. If the server and client share no acceptable option, the connection fails. If a server still offers a deprecated option, a client that supports it can end up using it, which is why server configuration matters.

### F.5 Certificate Verification and Related Concepts

Six separate questions are often confused. Each can fail independently.

| Concept | Question | Example failure | Where it is checked |
|---|---|---|---|
| **Certificate validity** | Is the certificate within its validity period and not revoked? | Expired certificate | Client, during certificate validation |
| **Certificate trust** | Does the chain lead to an authority the client trusts? | Unknown issuer or incomplete chain | Client, during certificate validation |
| **Hostname (service identity) match** | Is the certificate valid for the name the client intended to reach? | Name mismatch | Client, under the application protocol's rules (for HTTPS, the web rules) |
| **Proof of private-key possession** | Does the server hold the private key matching the certificate? | Mismatched key | TLS handshake (a signature in TLS 1.3) |
| **Protocol negotiation** | Which version and parameters will be used? | Server offers only a deprecated version | TLS handshake |
| **Cipher suite configuration** | Which algorithms are permitted? | Weak or legacy suites allowed | Server and client configuration |

A valid certificate says nothing about whether a weak protocol version or cipher suite is enabled. A strong configuration cannot make an expired or mismatched certificate acceptable. A certificate for a name does not show that a site is trustworthy.

### F.6 Key Exchange and Session Keys

- The two sides combine key-exchange material to derive **shared secret keys**. The secret itself is not sent across the connection.
- Those keys then protect the rest of the traffic with fast symmetric encryption.
- In the common modern approach, each side uses a **temporary (ephemeral)** key pair for each connection, so the shared secret differs every time.
- An older TLS 1.2 variant lets the client encrypt a secret to the server's long-term public key (RSA key exchange). This does not provide forward secrecy (see F.11).

The Cloudflare material reviewed notes that handshake steps vary with the key-exchange algorithm and cipher suite. Its description that TLS 1.3 does not support RSA refers to RSA **key exchange**. RSA can still be used for the signatures in a certificate.

### F.7 The Two Handshake Flows (Simplified)

**TLS 1.3 full handshake with certificate-based server authentication.** *Scope: a simplified full handshake. It omits client certificates, session resumption, and early data, and it is not the only possible TLS 1.3 connection flow.*

```
Client                                                  Server
  |  ClientHello (versions, cipher suites, key share)     |
  |------------------------------------------------------>|
  |        ServerHello (chosen parameters, key share)     |
  |<------------------------------------------------------|
  |  (encrypted from here) server certificate, proof of   |
  |  private-key possession, Finished                     |
  |<------------------------------------------------------|
  |  Finished                                             |
  |------------------------------------------------------>|
  |        HTTP requests and responses, encrypted         |
  |<----------------------------------------------------->|
```

**TLS 1.2 full handshake, ephemeral key-exchange variant.** *Scope: a simplified full handshake. Other variants, such as RSA key exchange, differ.*

```
Client                                                  Server
  |  ClientHello                                          |
  |------------------------------------------------------>|
  |  ServerHello, Certificate, ServerKeyExchange,         |
  |  ServerHelloDone                                      |
  |<------------------------------------------------------|
  |  ClientKeyExchange, ChangeCipherSpec, Finished        |
  |------------------------------------------------------>|
  |        ChangeCipherSpec, Finished                     |
  |<------------------------------------------------------|
  |        HTTP requests and responses, encrypted         |
  |<----------------------------------------------------->|
```

### F.8 TLS 1.2 Compared With TLS 1.3

| Aspect | TLS 1.2 | TLS 1.3 |
|---|---|---|
| **Specification** | RFC 5246, which RFC 9846 obsoletes as a document. RFC 9846 also sets requirements for TLS 1.2 support | RFC 9846 (July 2026), which obsoletes RFC 8446 |
| **Protocol status** | **Not formally deprecated.** RFC 9851 places it in a feature freeze (no new features), and RFC 9852 requires new protocols that use TLS to require TLS 1.3 | The current version |
| **Full-handshake round trips** | Typically two | One |
| **Handshake visibility** | The server certificate and most handshake messages travel in clear text | Messages after the ServerHello are encrypted |
| **Cipher suite structure** | A suite name bundles key exchange, authentication, bulk cipher, and hash | A suite names only the record-protection algorithm and a hash. Key exchange and signature algorithms are negotiated separately |
| **Key exchange** | Several methods, including ephemeral and RSA key exchange. RFC 10015 deprecates RSA and finite-field Diffie-Hellman key exchange | Static RSA and static Diffie-Hellman suites were removed |
| **Forward secrecy** | Depends on the negotiated key exchange | Ephemeral (EC)DHE key exchange provides forward secrecy; PSK-only and 0-RTT early data have different limitations (see F.11) |
| **Resumption** | Session IDs or tickets give an abbreviated handshake | Pre-shared-key resumption, with optional early data |
| **Older versions** | TLS 1.0 and 1.1 are formally deprecated (RFC 8996), and both TLS 1.2 and 1.3 sit above them | |

**TLS 1.2 is not automatically insecure.** Its security depends on the configuration and cryptographic choices in use. The IETF publications above change what is acceptable inside TLS 1.2 (for example, deprecated key exchanges) without deprecating the version itself.

### F.9 Round Trips and Performance

| Mode | TLS 1.2 | TLS 1.3 | Note |
|---|---|---|---|
| **Full handshake** | Typically two round trips before application data | One round trip | Fewer round trips cut connection setup time, most noticeably on high-latency paths |
| **Session resumption** | Abbreviated handshake | Pre-shared-key resumption | Reuses earlier state to shorten setup |
| **0-RTT early data** | Not available | Allowed in certain resumption scenarios | Saves a round trip for some application data |

**Security limits of 0-RTT:** early data does not have forward secrecy, and the protocol does not rule out replay of early data between connections. Applications that accept early data need to treat it with that in mind. It is mentioned here only to qualify the handshake diagram, and it was outside the week's study.

### F.10 Cipher Suites

| Aspect | TLS 1.2 | TLS 1.3 |
|---|---|---|
| **What a suite names** | Key exchange, authentication, bulk cipher, and hash or authentication code | The record-protection algorithm and a hash |
| **Example (illustrative strings)** | `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` (ephemeral key exchange) and `TLS_RSA_WITH_AES_128_GCM_SHA256` (RSA key exchange) | `TLS_AES_128_GCM_SHA256` |
| **Where key exchange is chosen** | Inside the suite | Negotiated separately |

The two families are **not structurally identical**. A configuration standard should list the permitted suites for each protocol version, and a review compares the live settings with that list.

### F.11 Forward Secrecy

**Definition:** forward secrecy means that exposure of a server's long-term private key later does not allow earlier recorded sessions to be decrypted, because each session used temporary keys that were discarded.

| Case | Forward secrecy? |
|---|---|
| TLS 1.3 certificate-based handshake with ephemeral key exchange | Yes |
| TLS 1.3 pre-shared-key-only mode | No, for that connection's data |
| TLS 1.3 0-RTT early data | No |
| TLS 1.2 with elliptic-curve ephemeral Diffie-Hellman key exchange (ECDHE suites) | Yes |
| TLS 1.2 with finite-field ephemeral Diffie-Hellman key exchange (DHE suites) | Yes, but finite-field Diffie-Hellman key exchange is deprecated by RFC 10015 |
| TLS 1.2 with RSA key exchange | **No** |

**Not all TLS 1.2 cipher suites provide forward secrecy.** It depends on the negotiated key exchange.

**Security value:** it limits the damage if a private key is later exposed, because recorded traffic cannot be unlocked with that key.

**Limits:** it does not protect a session if an endpoint is compromised while the session is active, it does not protect data at rest, and it does not stop an unauthorized party from impersonating the server going forward if the private key is stolen.

### F.12 Certificate Expiration and Certificate Management

| Stage | Control question | Example evidence |
|---|---|---|
| **Issuance** | Who may request certificates, and from which authority? | Issuance records |
| **Inventory** | Is every certificate recorded with its names, owner, and expiry date? | Certificate inventory |
| **Ownership** | Who is responsible for each certificate? | Owner field; role assignment |
| **Renewal** | Is renewal scheduled, automated where suitable, and verified? | Renewal records; automation settings |
| **Monitoring** | Do expiry alerts reach a reviewed queue? | Alert settings; alert history |
| **Replacement** | Is there a process to replace and revoke a certificate if its private key is exposed? | Procedure; incident records |
| **Retirement** | Are certificates for retired names removed? | Retirement records |

Automation reduces manual error but is itself a control that needs monitoring. PCI DSS v4.0.1 Requirement 4.2.1.1 asks for an inventory of trusted keys and certificates used to protect payment account data in transit, which applies only if that data is in scope (not assumed here; see B8).

### F.13 Deprecated Versions and Insecure Configurations

| Item | Status | Note |
|---|---|---|
| **TLS 1.0 and 1.1** | Formally deprecated by RFC 8996 | A server that still accepts them keeps a known weaker option available |
| **TLS 1.2** | Not deprecated; in feature freeze (RFC 9851) | Acceptable only with an appropriate configuration |
| **RSA and finite-field Diffie-Hellman key exchange in TLS 1.2** | Deprecated by RFC 10015 | A configuration standard should exclude them |
| **TLS 1.3** | Current | RFC 9852 requires new protocols that use TLS to require TLS 1.3 |

**Examples of insecure configurations:** accepting deprecated versions; permitting suites without forward secrecy; accepting legacy ciphers; serving an incomplete certificate chain; using a certificate that does not cover the hostname; client code that disables certificate validation.

### F.14 HTTP Strict Transport Security (HSTS)

| Aspect | Detail |
|---|---|
| **What it is** | An HTTP response header policy, defined in RFC 6797, that tells a browser to use only HTTPS for a host for a stated period |
| **Header example (illustrative values)** | `Strict-Transport-Security: max-age=31536000; includeSubDomains` |
| **max-age** | The number of seconds the browser should remember the policy. A value of 0 tells the browser to stop treating the host as an HSTS host |
| **includeSubDomains** | Optional; extends the policy to subdomains |
| **Where it is honored** | The header is processed only when received over a secure connection. A browser ignores it when it arrives over plain HTTP |
| **What browsers do** | Convert insecure requests for that host into secure ones, and treat secure-connection errors, including certificate errors, as failures with no option for the user to continue |
| **Limits** | It does not protect a first visit unless the hostname is covered by an appropriate browser preload list; otherwise, protection begins only after the browser has received the HSTS policy over HTTPS. It does not fix weak TLS settings or invalid certificates. Scope and duration need care |
| **Browser lists** | Browser vendors can also ship built-in lists that apply the policy from the first visit. Those lists are operated by the vendors, not by the header |
| **Relationship to HTTPS** | It is delivered over HTTPS and enforces HTTPS use. It is **not** an encryption protocol and does not replace correctly configured TLS |

**Business consequence of the hard-fail rule:** once a returning visitor's browser holds an HSTS policy, an expired or invalid certificate blocks access with no way to continue, which raises the availability impact of certificate lapses.

### F.15 HTTPS Alone Does Not Establish a Sound TLS Configuration

Turning on HTTPS does not by itself show that the protocol versions are current, the cipher suites are appropriate, the certificate covers the right names, renewal is managed, HSTS is set, or the application behind the connection is safe. Each is a separate item with its own evidence.

---

## Part G: TLS Security Risks and GRC Mapping (Friday)

*PCI DSS relevance is conditional throughout. BlueHarbor is not assumed to handle payment account data within PCI DSS scope (B8), and PCI DSS does not name TLS 1.3 as a requirement in the text reviewed.*

### G.1 Deprecated Protocol Versions

| Element | Description |
|---|---|
| **Technical weakness** | A server still accepts TLS 1.0 or 1.1, which are deprecated |
| **Potential attack or failure scenario** | A client or an intermediary ends up using a deprecated version, which leaves traffic exposed to weaknesses known in older protocol designs |
| **Business impact** | Reduced protection of learner and partner data in transit; partner or auditor concern |
| **Recommended control** | A configuration standard that sets the minimum supported version, with deprecated versions disabled after checking which clients still depend on them |
| **Evidence to request** | Approved configuration standard; current settings; scan or review results across a period; exception records for legacy clients |
| **NIST CSF and ISO/IEC 27001 concepts** | PR.DS, PR.PS; A.8.24 Use of cryptography, A.8.9 Configuration management, A.8.20 Network security |
| **PCI DSS relevance** | Requirement 4.2.1 expects protocols that support only secure versions or configurations and do not fall back to insecure ones, if payment account data is in scope |

### G.2 Weak Cryptographic Configuration

| Element | Description |
|---|---|
| **Technical weakness** | A server permits cipher suites that use RSA key exchange (no forward secrecy) or other legacy algorithms |
| **Potential attack or failure scenario** | Recorded traffic could be decrypted later if the server's private key is ever exposed, and weak algorithms are easier to attack |
| **Business impact** | Long-lived exposure of past traffic; reduced customer and partner confidence |
| **Recommended control** | A configuration standard aligned with current IETF guidance (RFC 9325 as updated), preferring forward-secret key exchange and excluding deprecated key exchanges |
| **Evidence to request** | Approved suite list; settings export; review results across a period; exception register |
| **NIST CSF and ISO/IEC 27001 concepts** | PR.DS, PR.PS; A.8.24, A.8.9 |
| **PCI DSS relevance** | Requirement 4.2.1 asks that encryption strength be appropriate for the method in use, if payment account data is in scope |

### G.3 Expired Certificates

| Element | Description |
|---|---|
| **Technical weakness** | A certificate has passed its validity period |
| **Potential attack or failure scenario** | Browsers warn or block access, and application clients fail; where HSTS applies, returning visitors cannot continue |
| **Business impact** | Lost access and sales; support load; reduced trust |
| **Recommended control** | A certificate inventory with owners, renewal scheduling (automated where suitable), expiry alerts to a reviewed queue, and an escalation path |
| **Evidence to request** | Certificate inventory; renewal records; alert settings and history; records of any past lapses |
| **NIST CSF and ISO/IEC 27001 concepts** | ID.AM, PR.PS; A.5.9 Inventory of information and other associated assets, A.8.24, A.8.9 |
| **PCI DSS relevance** | Requirement 4.2.1 asks that certificates be confirmed valid, not expired or revoked, and 4.2.1.1 asks for an inventory of trusted keys and certificates, if payment account data is in scope |

### G.4 Certificate Trust or Hostname Validation Problems

| Element | Description |
|---|---|
| **Technical weakness** | The server presents an incomplete chain or an untrusted issuer, a certificate that does not cover the hostname, or client code disables validation |
| **Potential attack or failure scenario** | Clients cannot establish trust, or code that skips validation accepts a connection to an impersonator |
| **Business impact** | Failed connections for customers or partners, or exposure of traffic to impersonation |
| **Recommended control** | Serve the complete chain; issue certificates for the intended names; set a secure development standard that forbids disabling validation, with code review |
| **Evidence to request** | Certificate details per hostname; the development standard; code review records; test results |
| **NIST CSF and ISO/IEC 27001 concepts** | PR.DS, PR.PS; A.8.24, A.8.28 Secure coding |
| **PCI DSS relevance** | Requirement 4.2.1 asks that only trusted keys and certificates are accepted, if payment account data is in scope |

### G.5 Missing HSTS

| Element | Description |
|---|---|
| **Technical weakness** | An HTTPS site does not send an HSTS header |
| **Potential attack or failure scenario** | A user on a hostile network who follows a plain HTTP link or types a bare hostname may send the first request unprotected before the redirect, creating a window for interception or downgrade. A returning browser that has already learned the HSTS policy skips that insecure request; a supported HSTS preload arrangement can also protect the first visit |
| **Business impact** | Possible exposure of session or content for some users; weaker enforcement of HTTPS |
| **Recommended control** | Set HSTS with a deliberate duration and scope, adding subdomains only after confirming they all support HTTPS, while keeping TLS correctly configured |
| **Evidence to request** | Response header samples for each hostname; configuration change records; the subdomain inventory |
| **NIST CSF and ISO/IEC 27001 concepts** | PR.PS, PR.DS; A.8.9, A.8.20 |
| **PCI DSS relevance** | HSTS is not mentioned in the Requirement 4.2.1 text reviewed. It supports transmission protection and is relevant only if payment account data is in scope |

---

## Part H: Practical Scenario Walkthroughs

*All four scenarios are hypothetical for the fictional BlueHarbor Learning. None describes a real event, and no proposed action has been performed.*

### Scenario 1: Monitoring Gap

| Element | Description |
|---|---|
| **Scenario** | The organization collects identity, endpoint, and network logs and has alert rules, but no one is assigned to review alerts |
| **Observed condition** | Alerts accumulate in a queue with no record that anyone has read them, and there is no coverage review |
| **Potential risk** | Events go undetected, and the time before an incident is noticed grows |
| **Business impact** | A larger and longer exposure of learner data or service disruption before anyone responds |
| **Relevant GRC considerations** | DE.CM and DE.AE; A.8.15, A.8.16, A.5.25. Evidence must show alerts are reviewed, not only that logs exist. Clause 9.1 concerns management-system performance and is separate |
| **Proposed actions** | Name an alert owner and a backup; set a review frequency; build a coverage matrix; record alert handling; review coverage periodically |
| **Responsible role** | IT and security lead accountable; platform engineers as reviewers |
| **Evidence to request** | Log source list; rule inventory; alert queue records showing review; coverage review records; the assignment record |
| **Residual risk or uncertainty** | Unmonitored systems may remain; rule quality is unknown; after-hours coverage is not assumed |

### Scenario 2: Incident Response Gap

| Element | Description |
|---|---|
| **Scenario** | A compromised staff account is detected, but no one is sure who may declare an incident or approve disabling the account |
| **Observed condition** | Discussion takes time while the account stays active; evidence handling and communication are inconsistent |
| **Potential risk** | Containment is delayed, evidence is lost, and messages to stakeholders are inconsistent |
| **Business impact** | Longer unauthorized access; reduced customer trust; late assessment of any obligations |
| **Relevant GRC considerations** | RS.MA, RS.MI, RS.CO; A.5.24, A.5.26, A.6.8; a RACI matrix with one accountable role per activity |
| **Proposed actions** | Define who declares an incident, severity criteria, and escalation paths; approve a RACI matrix; keep a contact list; practice with a tabletop discussion |
| **Responsible role** | Head of engineering accountable for declaration; IT and security lead responsible |
| **Evidence to request** | Incident response plan naming roles; approved RACI matrix; escalation criteria; exercise records; incident tickets with timestamps |
| **Residual risk or uncertainty** | A plan may not match a real incident; exercises may not cover every case; external dependencies remain |

### Scenario 3: Recovery Gap

| Element | Description |
|---|---|
| **Scenario** | The organization has nightly database backups configured but no recent evidence that restoration works |
| **Observed condition** | No restoration test record exists; recovery objectives are not defined; dependencies such as keys are not documented |
| **Potential risk** | Backups may be unusable or incomplete, and recovery may take longer than the business expects |
| **Business impact** | Extended downtime and data loss beyond what the business can accept; lost customer trust |
| **Relevant GRC considerations** | RC.RP-03 and RC.RP-05; A.8.13, A.5.30. A backup configuration is not evidence that restoration works |
| **Proposed actions** | Define RTO and RPO; schedule restoration tests into a separate environment; record results; verify integrity; include dependencies |
| **Responsible role** | Head of engineering accountable; platform engineers responsible |
| **Evidence to request** | Backup settings (Implementation); a recovery plan with objectives (Design); restoration test records (Operating); repeated tests with follow-up across a period (Operating Effectiveness) |
| **Residual risk or uncertainty** | A test may not represent a large-scale disaster; supplier limits may apply |

### Scenario 4: TLS Configuration Gap

| Element | Description |
|---|---|
| **Scenario** | A public-facing hostname presents an expired certificate, and a legacy endpoint still accepts TLS 1.0 and 1.1 |
| **Observed condition** | There is no certificate inventory, and renewal is tracked by one person |
| **Potential risk** | Customers see warnings or are blocked; partner clients fail or negotiate deprecated versions; where HSTS applies, returning visitors cannot continue |
| **Business impact** | Lost access and sales; support load; reduced trust; partner and auditor concern |
| **Relevant GRC considerations** | PR.PS, PR.DS, ID.AM; A.8.24, A.8.9, A.5.9. PCI DSS Requirement 4.2.1 and 4.2.1.1 would be relevant only if payment account data were in scope |
| **Proposed actions** | Build a certificate inventory with owners and expiry alerts; replace the expired certificate; disable deprecated versions after checking partner dependencies; set a configuration standard |
| **Responsible role** | IT and security lead accountable; platform engineers responsible |
| **Evidence to request** | Certificate inventory; renewal records; configuration standard; current settings; periodic review or scan results; change records |
| **Residual risk or uncertainty** | Partner clients may depend on the legacy endpoint; unknown hostnames may exist; renewal automation can itself fail |

---

## References

Sources, official URLs, and verification notes are in [05-resources.md](05-resources.md). Evidence mapping is in [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md), and the risk register is in [03-business-impact.md](03-business-impact.md#4-risk-register).

---

*Return to: [01-README.md](01-README.md)*
