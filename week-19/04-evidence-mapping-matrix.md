# Evidence Mapping Matrix: Monitoring, Incident Response, Recovery, and TLS

> **Purpose:** A practical reference connecting technical controls to the governance and audit evidence an analyst could request
> **Scenario:** BlueHarbor Learning, a fictional online learning platform (see [03-business-impact.md](03-business-impact.md#2-business-context-and-assumptions))
> **Status of every entry:** Evidence an analyst **would request**. **None has been collected.** No monitoring logs, incident tickets, test results, screenshots, or audit records exist or are claimed.
> **Abbreviations:** NIST = National Institute of Standards and Technology; CSF = Cybersecurity Framework; ISO = International Organization for Standardization; IEC = International Electrotechnical Commission; TLS = Transport Layer Security; HTTP = Hypertext Transfer Protocol; HTTPS = HTTP over TLS; HSTS = HTTP Strict Transport Security; RACI = Responsible, Accountable, Consulted, Informed; RTO = Recovery Time Objective; RPO = Recovery Point Objective; IT = information technology; ICT = information and communication technology
> **Companion files:** [01-README.md](01-README.md) -- [02-write-up.md](02-write-up.md) -- [03-business-impact.md](03-business-impact.md) -- [05-resources.md](05-resources.md)

---

## Bottom Line Up Front

| Question | Answer |
|---|---|
| **What does this file do?** | Maps 11 control areas to NIST CSF 2.0 and ISO/IEC 27001:2022 concepts and to four evidence types |
| **What is the main message?** | A control that exists on paper is not the same as a control that operates. Each evidence tier answers a **different question**. |
| **What has been collected?** | **Nothing.** The matrix lists what could be requested, not what was seen. |

---

## The Four Evidence Types Used in This Portfolio

| Evidence type | Purpose | Example |
|---|---|---|
| **Design Evidence** | Shows that a control is appropriately designed | Approved monitoring policy, incident response procedure, TLS security standard |
| **Implementation Evidence** | Shows that a control has been configured or put in place | Monitoring configuration, alert rules, incident response system configuration, TLS settings |
| **Operating Evidence** | Shows that a control was performed for actual activities or samples | Alert investigation records, incident tickets, escalation records, certificate renewal records |
| **Operating Effectiveness Evidence** | Helps establish that the control operated consistently across its intended scope and period | Periodic monitoring coverage reviews, incident response exercises, backup restoration test results, recurring certificate management reviews |

**About the tiers:**

- **Implementation Evidence is shown as its own tier here for clarity.** It is not necessarily a separate required category in every audit methodology. In a three-tier presentation it can be treated as supporting Design or Operating Evidence, depending on what it is used to show.
- **A policy is Design Evidence.** It is not evidence that the control operated effectively.
- **A configuration export or screenshot shows one moment.** By itself it does not establish that the control operated consistently over a period.
- **Operating Effectiveness is a conclusion supported by evidence**, including review of exceptions, bypasses, and failures. It is not claimed here for any control.

---

## Evidence Mapping Matrix

*ISO/IEC 27001:2022 control titles are shortened where long. Full titles and the reason each control is relevant are in [05-resources.md](05-resources.md). CSF and ISO mappings are reasoned and illustrative, and the two frameworks are not equivalent.*

| Control Area | Security Objective | NIST CSF 2.0 Mapping | ISO/IEC 27001 Mapping | Design Evidence | Implementation Evidence | Operating Evidence | Operating Effectiveness Evidence | Responsible Owner |
|---|---|---|---|---|---|---|---|---|
| **Continuous Monitoring** | Observe assets so adverse events are found | DE.CM | A.8.16 Monitoring activities; A.8.15 Logging | Approved monitoring policy; defined log sources and retention | Log collection settings; monitoring rules in place | Samples of alerts with timestamps, assigned reviewers, investigation notes, and recorded outcomes. | Periodic coverage reviews showing sources and reviews continued, with gaps tracked | IT and security lead |
| **Identity and Endpoint Monitoring** | Detect suspicious sign-ins and endpoint activity | DE.CM-03, DE.CM-09; DE.AE | A.8.16; A.8.15; A.8.7 Protection against malware | Standard naming the events to watch; alert ownership list | Identity and endpoint alert rule settings | Investigated sign-in and endpoint alerts with outcomes | Reviews across the period showing consistent triage, with exceptions and gaps followed up | IT and security lead; platform engineers |
| **Network and Cloud Monitoring** | Detect unusual traffic and unapproved configuration changes | DE.CM-01, DE.CM-09 | A.8.16; A.8.20 Network security; A.8.9 Configuration management | Network monitoring and change standards | Flow and configuration-change log settings; alert rules | Reviewed traffic alerts; change-log reviews matched to approvals | Periodic reconciliation of changes to approvals; recurring alert reviews | Platform engineers; IT and security lead |
| **Incident Management** | Run a coordinated response from declaration to closure | RS.MA | A.5.24 Incident management planning and preparation; A.5.26 Response to incidents; A.6.8 Event reporting | Approved procedure; severity and escalation criteria; RACI matrix | Case workflow settings and templates | Incident tickets showing declaration, severity, escalation, and ownership | Exercises and incident reviews across the period showing the procedure was followed, with exceptions reviewed | Head of engineering |
| **Incident Analysis** | Establish what happened, its scope, and root cause with preserved evidence | RS.AN; DE.AE | A.5.25 Assessment and decision on events; A.5.28 Collection of evidence | Analysis and evidence-handling procedure | Evidence storage and log retention settings | Investigation records with preserved log extracts and root-cause notes | Reviews of closed incidents showing consistent analysis and evidence handling | IT and security lead |
| **Incident Mitigation** | Limit spread and effects through containment and eradication | RS.MI | A.5.26 Response to incidents | Containment options and approval rules in the procedure | Capability settings to disable accounts, isolate devices, and block paths | Containment and eradication records with approvals | Exercises and reviews showing actions were timely and approved, with failures examined | Head of engineering (Accountable); IT and security lead (Responsible) |
| **Incident Recovery** | Return to normal operation with validated systems and clear communication | RC.RP; RC.CO | A.5.29 Information security during disruption; A.5.30 ICT readiness for business continuity; A.8.14 Redundancy | Recovery plan with priorities, criteria, and a communication plan | Recovery tooling settings; documented dependencies | Records of recovery steps, validation, sign-off, and communications | Recovery exercises and incident reviews across the period, with follow-up of issues | Head of engineering |
| **Backup Restoration** | Show that backups can be restored within objectives | RC.RP-03, RC.RP-05 | A.8.13 Information backup | Backup policy; defined RTO and RPO; restoration test procedure | Backup schedules and retention settings | Restoration test records for specific systems and dates | Repeated restoration tests across the period, with results compared to objectives and issues followed up | Platform engineers; head of engineering |
| **TLS Configuration Management** | Keep protocol versions and cipher suites within an approved standard | PR.DS; PR.PS | A.8.24 Use of cryptography; A.8.20; A.8.9 | Approved TLS configuration standard | Current server settings for versions and suites | Review or scan results for specific hostnames and dates; exception approvals | Periodic reviews across hostnames and time showing continued conformity, with deviations tracked | IT and security lead |
| **Certificate Lifecycle Management** | Prevent lapses and manage certificates through their life | ID.AM; PR.PS | A.5.9 Inventory of information and other associated assets; A.8.24; A.8.9 | Certificate management procedure and ownership | Certificate inventory; expiry alert settings; automation settings | Renewal records and alert handling for specific certificates | Recurring reviews of the inventory and alerts showing no unmanaged lapses, with any lapse analyzed | Platform engineers; IT and security lead |
| **HSTS Configuration** | Have browsers enforce HTTPS for approved hostnames | PR.PS; PR.DS | A.8.9; A.8.20 | Standard stating where HSTS applies, with its duration and scope | Header configuration for each hostname | Response header samples for specific hostnames and dates | Periodic checks across hostnames and time showing the header stayed in place, with changes approved | IT and security lead |

---

## How an Analyst Would Use the Matrix

| Step | Action |
|---|---|
| 1 | Pick a control area and confirm its objective and owner |
| 2 | Request Design Evidence first: is the control specified and assigned? |
| 3 | Request Implementation Evidence: is it configured or in place? |
| 4 | Request Operating Evidence: was it performed for real activities? Check that the sample covers the intended scope, not only convenient examples |
| 5 | Ask for Operating Effectiveness Evidence: did it keep operating across the period, and how were exceptions, bypasses, and failures handled? |
| 6 | Record what was requested, what was received, and what remains uncertain |

## Cautions

- **Requested is not collected.** Every entry above is a request, not a finding.
- **A single sample is not a period.** Spot checks show a point in time. Sustained operation needs evidence across the review period.
- **Evidence selected by the control owner needs care.** Ask how samples were chosen.
- **Exceptions matter.** A control that mostly operates but has unexamined bypasses has not been shown to operate effectively.
- **No fabricated evidence.** This repository contains no logs, tickets, test results, screenshots, or audit records.

---

*Return to: [01-README.md](01-README.md)*
