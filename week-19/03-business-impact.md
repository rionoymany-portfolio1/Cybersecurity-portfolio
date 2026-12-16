# Business Impact and Risk Analysis: BlueHarbor Learning (Fictional Online Learning Platform)

> **Audience:** Executives, and a senior Governance, Risk, and Compliance (GRC) reviewer reading a junior analyst's work
> **Scenario status:** BlueHarbor Learning is entirely fictional. The risks are hypothetical, no production environment was assessed, no incident was handled, no audit was performed, and every recommendation is a **proposed action that has not been performed**.
> **Method:** Qualitative prioritization against defined criteria (Section 3). No numerical risk scores, likelihood percentages, or financial figures are used.
> **Terms:** NIST = National Institute of Standards and Technology; CSF = Cybersecurity Framework; ISO = International Organization for Standardization; IEC = International Electrotechnical Commission; TLS = Transport Layer Security; HTTP = Hypertext Transfer Protocol; HTTPS = HTTP over TLS; HSTS = HTTP Strict Transport Security; RACI = Responsible, Accountable, Consulted, Informed; ICT = information and communication technology
> **Companion files:** [01-README.md](01-README.md) -- [02-write-up.md](02-write-up.md) -- [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md) -- [05-resources.md](05-resources.md)

---

## 1. Executive Summary

| Question | Bottom line for BlueHarbor Learning (fictional) |
|---|---|
| **What is at risk?** | The learner platform's availability, learner data, and customer trust. Each depends on seeing problems early, responding quickly, recovering reliably, and protecting web traffic correctly. |
| **What matters most?** | Knowing what is monitored and who reviews it, knowing who decides during an incident, **demonstrating** that recovery works, and keeping certificates and TLS settings under management. Five of eight risks are prioritized **High**. |
| **What is uncertain?** | Whether any gap has been exploited, whether backups restore, which obligations apply, and whether any safeguard operates. The scenario assumes no evidence for any of these. |
| **What is proposed?** | Assign ownership first, then document criteria and procedures, then collect evidence that the controls operate. Nothing has been carried out. |

| Capability | Why it matters to the business | What weakness could mean (hypothetical) |
|---|---|---|
| **Continuous monitoring** | Gives early warning across accounts, laptops, networks, cloud settings, and suppliers | Problems continue unnoticed for longer |
| **Incident response** | Turns a detected problem into a coordinated, timely action | Confusion over who acts delays containment |
| **Recovery readiness** | Lets the business return to service within what it can tolerate | Backups exist but may not restore as needed |
| **TLS configuration** | Protects traffic to learners, partners, and staff, and keeps the site reachable | Legacy options stay available, or an expired certificate blocks access |

**Overall:** eight risks (R1 to R8) cover monitoring, response, recovery, TLS, and third-party visibility. The proposed first steps favor ownership and criteria before technical change, because every later control needs a named owner and a defined standard to be reviewed against.

---

## 2. Business Context and Assumptions

| ID | Scenario assumption (fictional) |
|---|---|
| **B1** | BlueHarbor Learning is an online learning platform for professional courses with 40 staff: a chief executive officer (CEO), a head of engineering, an information technology (IT) and security lead, 4 platform engineers, 10 developers, 6 in product and design, 7 in customer support (including a support lead), 6 in marketing and sales, and 4 in finance and administration. |
| **B2** | Learners use a public web application and application programming interface (API) at `app.blueharbor.example`, and a marketing site at `www.blueharbor.example`. A legacy partner-facing endpoint also exists. All run on one public cloud provider (compute, a managed database, and object storage), with TLS ended at the provider's load balancer. |
| **B3** | Data held includes learner account and authentication data, course progress, and customer support correspondence. The design for storing authentication data is outside the scope of this scenario and is not assumed. |
| **B4** | Staff sign in to company systems through a cloud identity service and work on laptops that have endpoint protection software, whose alerts appear in a console. |
| **B5** | Log sources include identity sign-in logs, endpoint protection alerts, cloud network flow and load balancer logs, and cloud configuration-change logs. Supplier notices arrive in a shared mailbox. Alert review is informal. No coverage review, named alert owner, or written escalation steps exist. |
| **B6** | Nightly managed-database snapshots are configured. No restoration test record is available. Recovery time and recovery point objectives are not formally defined, and restoration dependencies are not documented. |
| **B7** | Certificates for public hostnames come from a public certificate authority. Renewal of some is manual and tracked by one engineer, with no inventory or expiry alerts. A legacy partner-facing endpoint accepts TLS 1.0 and 1.1, and an administrative portal accepts cipher suites that use RSA key exchange. Public hostnames redirect HTTP to HTTPS but do not send an HSTS header. |
| **B8** | Subscription payments are collected through a hosted payment page run by a third-party payment provider. BlueHarbor systems are assumed **not** to store, process, or transmit payment account data. Payment Card Industry Data Security Standard (PCI DSS) applicability and scope are therefore **not established** and would require verification, including any obligations arising through the payment provider arrangement. |
| **B9** | The IT and security lead is the informal security owner and incident coordinator. Platform engineers operate the cloud environment and certificates. The head of engineering owns application changes. The support lead handles customer communication. There is no dedicated security operations, compliance, or legal staff. |
| **B10** | No legal, regulatory, contractual, or service-level obligation is assumed. The platform is treated as revenue-critical. Any obligation that might apply would need verification. |

---

## 3. Risk Prioritization Framework

**Priority is the proposed order of governance attention.** It is a qualitative judgment against the criteria below. It is not a score, a likelihood, or a prediction.

| ID | Criterion | Question asked |
|---|---|---|
| **C1** | Business impact | What could be affected, and how widely? |
| **C2** | Criticality of affected assets | Does it touch the revenue-critical platform, learner data, or customer-facing services? |
| **C3** | Exposure and plausible threat conditions | Do the scenario's conditions make the event plausible, or does it need further conditions that are not confirmed? |
| **C4** | Existing safeguards and evidence | Does the scenario include evidence that safeguards operate? |
| **C5** | Recovery requirements and third-party dependencies | Do recovery needs or suppliers raise the stakes? |

| Level | Meaning |
|---|---|
| **High** | Potential impact is broad or touches a revenue-critical or learner-data asset, plausible conditions exist in the scenario, and the scenario shows no evidence that safeguards operate. Proposed for early attention. |
| **Medium** | Potential impact is significant but narrower, or depends on further conditions that are not confirmed, or safeguards are partly in place. Proposed for planned attention. |
| **Low** | BlueHarbor has limited ability to change the exposure directly, or the impact is narrow, or the relevant safeguards sit largely outside its control. Proposed for monitoring and periodic review. |

---

## 4. Risk Register

The NIST CSF 2.0 and the ISO/IEC 27001:2022 standard are **not equivalent**. The mappings are reasoned and illustrative. PCI DSS is referenced only conditionally (B8).

### 4.1 Risk Context and Framework Mapping

| Risk ID | Scenario or security gap | Affected asset | Technical impact | Business impact | NIST CSF 2.0 Category (illustrative) | ISO/IEC 27001:2022 concept or control (illustrative) |
|---|---|---|---|---|---|---|
| **R1** **Incomplete Monitoring Coverage** | Logs are collected from identity, endpoint, and network sources, but no coverage review exists, cloud configuration-change logs are not monitored, and some systems have no log source | Monitoring across identities, endpoints, network, and cloud configuration | Events in unmonitored areas go unseen | Late or no detection; longer exposure of learner data and service disruption | DE.CM; supports DE.AE | A.8.16 Monitoring activities; A.8.15 Logging |
| **R2** **Unclear Alert Ownership** | Alerts are generated, but no one is named to review them and escalation steps are not written | Alert queue and escalation process | Alerts stay unread and no decision is recorded | Delayed or missed response; no evidence that alerts are handled | DE.AE; RS.MA | A.5.25 Assessment and decision on information security events; A.5.24 Incident management planning and preparation (roles); A.6.8 Information security event reporting |
| **R3** **Incident Response Delays** | No defined authority to declare incidents, no severity criteria, and no escalation criteria | Incident response process | Containment starts late and evidence may be lost | Longer unauthorized access or disruption; inconsistent communication | RS.MA; RS.MI; RS.CO | A.5.24; A.5.26 Response to information security incidents; A.5.28 Collection of evidence |
| **R4** **Weak Recovery Readiness** | Backups are configured, but no restoration test record exists, objectives are undefined, and dependencies are undocumented | Learner database and platform recovery | Backups may be unusable or incomplete | Extended downtime and data loss beyond business tolerance | RC.RP; RC.CO | A.8.13 Information backup; A.5.30 ICT readiness for business continuity; A.5.29 Information security during disruption |
| **R5** **TLS Configuration Weakness** | A legacy partner-facing endpoint accepts TLS 1.0 and 1.1, and an administrative portal accepts suites without forward secrecy | Legacy partner endpoint; administrative portal | TLS 1.0 and 1.1 remain enabled on the partner endpoint, and the administrative portal permits static RSA key exchange without forward secrecy. Previously recorded traffic using static RSA key exchange may be decrypted if the server's long-term private key is later exposed. | Reduced protection of partner and staff traffic; partner or auditor concern | PR.DS; PR.PS | A.8.24 Use of cryptography; A.8.20 Network security; A.8.9 Configuration management |
| **R6** **Certificate Expiration** | Renewal of some certificates is manual and tracked by one person, with no inventory or expiry alerts | Certificates for public hostnames | An expired certificate blocks or warns clients | Lost access and sales; support load; reduced trust | ID.AM; PR.PS | A.5.9 Inventory of information and other associated assets; A.8.24; A.8.9 |
| **R7** **Missing HSTS** | Public hostnames redirect HTTP to HTTPS but send no HSTS header | Learner web application and marketing site | First requests may be unprotected, and browsers do not consistently enforce HTTPS | Possible exposure for some users on hostile networks | PR.PS; PR.DS | A.8.9; A.8.20 |
| **R8** **Third-Party Monitoring Gaps** | Supplier notices arrive in a shared mailbox with no assigned reviewer, and supplier-side events are not monitored | Supplier relationships (cloud, identity, email, video, support tool, payment provider) | Supplier incidents and advisories are not assessed promptly | Delayed awareness of exposure or outage; delayed customer communication | DE.CM (DE.CM-06); GV.SC | A.5.22 Monitoring, review and change management of supplier services; A.5.19 Information security in supplier relationships; A.5.23 Information security for use of cloud services |

*PCI DSS Requirement 4.2.1 and 4.2.1.1 are relevant to R5, R6, and R7 only if payment account data were in scope, which is not established (B8). PCI DSS does not name TLS 1.3 as a requirement in the text reviewed.*

### 4.2 Proposed Treatment, Evidence, Ownership, and Priority

| Risk ID | Proposed risk treatment (not performed) | Evidence to request | Accountable role | Qualitative priority |
|---|---|---|---|---|
| **R1** | Build a coverage matrix; add missing log sources and cloud configuration-change monitoring; set a periodic coverage review | Coverage matrix; log source list; coverage review records | IT and security lead | **High** |
| **R2** | Name an alert owner and a backup for each alert type; write escalation steps; track alert handling | Assignment record; escalation procedure; alert handling records | IT and security lead | **High** |
| **R3** | Define who declares incidents, severity criteria, and escalation criteria; approve a RACI matrix; practice with a tabletop discussion; set evidence handling steps | Incident response plan; RACI matrix; exercise records; incident tickets | Head of engineering | **High** |
| **R4** | Define recovery time and point objectives; schedule restoration tests into a separate environment; record results and follow-up; document dependencies | Recovery objectives; restoration test records; dependency list | Head of engineering | **High** |
| **R5** | Set a TLS configuration standard. First check partner and system compatibility before disabling deprecated TLS versions. Separately review cipher suites and key-exchange methods, and remove static RSA key exchange and other deprecated methods in line with the approved standard. | Standard; settings export; review results over time; exception register | IT and security lead | **Medium** |
| **R6** | Build a certificate inventory with owners; schedule and monitor renewals (automate where suitable); escalate expiry alerts | Inventory; renewal records; alert settings and history | IT and security lead | **High** |
| **R7** | Set HSTS with a deliberate duration and scope after confirming that all subdomains support HTTPS | Response header samples; change records; subdomain inventory | IT and security lead | **Medium** |
| **R8** | Assign a supplier notification owner; route supplier notices to a reviewed queue; record assessments; review supplier notification terms | Assignment record; notice handling records; supplier terms reviewed | IT and security lead | **Medium** |

### 4.3 Why Each Risk Is Prioritized

| Risk ID | Priority | Reasoning against the criteria |
|---|---|---|
| **R1** | **High** | Coverage gaps affect the detection of every other risk (C1). The platform is revenue-critical (C2), and the scenario shows no coverage review (C4). |
| **R2** | **High** | Alerts that no one reviews give no detection value (C1). Conditions are plausible because alerts already exist (C3), and there is no review evidence (C4). |
| **R3** | **High** | Delay increases the impact of every incident (C1, C2). There is no declaration authority or criteria (C4), and recovery and communication depend on timely decisions (C5). |
| **R4** | **High** | Recovery has not been demonstrated for a revenue-critical platform (C2). There is no test evidence (C4), and recovery needs are undefined (C5). |
| **R5** | **Medium** | Medium is the proposed treatment priority, not a conclusion that the technical risk is low. The identified weaknesses are limited to the partner-facing endpoint and the administrative portal rather than every hostname (C2). The likelihood of successful interception depends on additional conditions, including an attacker able to observe or alter the relevant network path; no exploitation is confirmed in this hypothetical scenario (C3). The partner dependency also means compatibility must be assessed before disabling legacy versions. The narrower affected scope and the need to validate these dependencies support sequencing this treatment after the higher-priority monitoring, response, and recovery actions, without treating the underlying technical weakness as low risk (C2, C4, C5). |
| **R6** | **High** | Expiry affects customer-facing hostnames directly (C2). Renewal is manual with no inventory or alerts (C4), and lapse is plausible without a process (C3). |
| **R7** | **Medium** | Medium is the proposed treatment priority, not a conclusion that the technical risk is low. The issue affects customer-facing hostnames (C2). The HTTP-to-HTTPS redirect is a partial safeguard, but it does not prevent interception of the initial HTTP request before the redirect when a browser has not already learned the HSTS policy (C3, C4). An appropriate HSTS preload arrangement can protect supported first visits; no such arrangement is assumed in this scenario. |
| **R8** | **Medium** | Impact depends on supplier events that may or may not occur (C3). Suppliers are numerous (C5), and supplier emails give partial visibility (C4). |

**Count by level:** High **5** (R1, R2, R3, R4, R6), Medium **3** (R5, R7, R8), Low **0**. Low is defined for completeness. None of the eight risks is rated Low because each relates to a customer-facing or revenue-critical service for which the scenario shows no evidence of safeguards operating.

---

## 5. Business Consequences

No service level agreement (SLA) breach, regulatory violation, or financial loss is asserted. No numerical estimates are given.

| Consequence | How it could arise in this scenario (hypothetical) | Related risks |
|---|---|---|
| **Operational downtime** | An expired certificate, delayed containment, or a restoration that does not work as expected | R3, R4, R6 |
| **Lost sales or productivity** | Learners cannot sign in or purchase; staff are blocked while accounts are restricted | R3, R4, R6 |
| **Customer trust damage** | Browser warnings; unauthorized access to an account | R5, R6, R7 |
| **Delayed recovery** | No restoration evidence, undefined objectives, and undocumented dependencies | R4 |
| **Contractual or SLA issues** | If agreements with customers or partners contain availability or security commitments (none assumed, B10), outages or legacy TLS options could be tested against them | R4, R5, R6 |
| **Regulatory or compliance exposure** | If personal data were exposed, obligations might apply depending on jurisdiction and data. PCI DSS would apply only if payment account data were in scope (B8) | R1, R3, R5 |
| **Incident investigation costs** | Staff time, evidence collection, and possible outside help | R1, R2, R3 |
| **Brand and reputation damage** | Follows from the consequences above and cannot be assessed on its own | All |

---

## 6. Executive Communication

Four example messages, written the way a Junior GRC Analyst might brief management. All are hypothetical.

### 6.1 A Monitoring Coverage Gap (R1)

| Element | Message |
|---|---|
| **1. What is at risk** | Early warning of problems across accounts, laptops, the network, and cloud settings |
| **2. What could happen** | A compromise or misconfiguration in an unmonitored area could continue unnoticed for longer. This is **hypothetical**. |
| **3. Why it matters to the business** | Longer exposure raises the potential for learner-data exposure and service disruption |
| **4. Proposed action** | Build a one-page coverage matrix showing what is monitored, by which source, and who reviews it, then fill the gaps it reveals in priority order |
| **5. Who should own it** | The IT and security lead, with platform engineers; the head of engineering informed |
| **6. Evidence needed** | Coverage matrix; log source list; records of coverage reviews |
| **7. Uncertainty that remains** | Which areas are unmonitored is not yet known; the matrix would show it. No undetected incident is known. |

### 6.2 A Delayed Incident Escalation (R2, R3)

| Element | Message |
|---|---|
| **1. What is at risk** | The speed and consistency of the response when a suspicious sign-in is detected |
| **2. What could happen** | A detected account anomaly could wait while people work out who may act. This is **hypothetical**. |
| **3. Why it matters to the business** | Each unnecessary delay can extend unauthorized access and complicate customer communication |
| **4. Proposed action** | Write down who declares incidents, the severity criteria, and the escalation paths; approve a RACI matrix; practice with a short tabletop discussion |
| **5. Who should own it** | The head of engineering accountable; the IT and security lead responsible; the CEO informed of the criteria |
| **6. Evidence needed** | Approved plan and RACI matrix; escalation criteria; exercise records; incident tickets with timestamps |
| **7. Uncertainty that remains** | A written plan may not match a real incident, and no timing targets are assumed |

### 6.3 An Untested Backup Restoration Process (R4)

| Element | Message |
|---|---|
| **1. What is at risk** | The ability to restore the learner platform and its data after loss or damage |
| **2. What could happen** | A restoration might fail, be incomplete, or take longer than the business expects. No failure has occurred or been observed. This is **hypothetical**. |
| **3. Why it matters to the business** | Prolonged downtime or data loss would affect sales, learners, and trust |
| **4. Proposed action** | Define recovery time and point objectives; test a restoration into a separate environment; record the results and follow up |
| **5. Who should own it** | The head of engineering accountable; the platform engineers responsible |
| **6. Evidence needed** | Objectives; restoration test records; a dependency list; repeated tests across a period |
| **7. Uncertainty that remains** | Whether backups are usable is unknown until tested, and a single test will not represent every disaster |

### 6.4 An Insecure TLS Configuration (R5, R6, R7)

| Element | Message |
|---|---|
| **1. What is at risk** | The protection of traffic to learners, partners, and staff, and access to the platform |
| **2. What could happen** | A legacy endpoint could keep deprecated protocol versions available, while static RSA key exchange on the administrative portal could expose previously recorded traffic if the server's long-term private key were later compromised. An unnoticed certificate expiry could also block customers. These scenarios are **hypothetical**. |
| **3. Why it matters to the business** | Lost access and trust, partner concern, and weaker protection of data in transit |
| **4. Proposed action** | Set a TLS configuration standard; build a certificate inventory with owners and expiry alerts; check partner and system compatibility before disabling deprecated TLS versions; separately review cipher suites and key-exchange methods; consider HSTS after confirming hostname and subdomain readiness |
| **5. Who should own it** | The IT and security lead accountable; the platform engineers responsible |
| **6. Evidence needed** | Standard; certificate inventory; current settings; review results over time; header samples |
| **7. Uncertainty that remains** | Partner clients may depend on legacy options; PCI DSS applicability is not established (B8); no scan was performed |

---

## 7. Governance and Accountability

**R** Responsible (does the work), **A** Accountable (answers for the outcome; one per activity), **C** Consulted, **I** Informed. A dash means not involved. Roles are generic organizational roles in a fictional company. They do not describe responsibilities held by the author.

| Activity | CEO | Head of engineering | IT and security lead | Platform engineers | Support lead |
|---|---|---|---|---|---|
| **Monitoring** | I | C | **A** | R | I |
| **Alert investigation** | - | C | **A** | R | - |
| **Incident declaration** | I | **A** | R | C | I |
| **Containment approval** | C | **A** | R | C | I |
| **Incident communication** | **A** | C | C | I | R |
| **Recovery approval** | I | **A** | C | R | I |
| **Backup restoration** | - | **A** | C | R | - |
| **TLS certificate management** | - | C | **A** | R | I |
| **Post-Incident Review** | I | **A** | R | C | C |

---

## 8. Limitations

- **The organization is fictional.** BlueHarbor Learning, its hostnames, and its assumptions are invented for study.
- **The risks are hypothetical.** They are drawn from common patterns, not from observed findings.
- **No production environment was assessed.** No scan, test, or review of a real system took place.
- **No incident was handled.** The scenarios are written exercises.
- **No audit was performed.** The entry does not claim ISO/IEC 27001 conformity or PCI DSS compliance.
- **Recommendations are proposed, not put into practice.**
- **Regulatory and contractual applicability requires verification.** Obligations are not assumed (B10), and PCI DSS scope is not established (B8).

---

## References

Sources and verification notes are in [05-resources.md](05-resources.md). Concepts are explained in [02-write-up.md](02-write-up.md), and evidence expectations are mapped in [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md).

---

*Return to: [01-README.md](01-README.md)*
