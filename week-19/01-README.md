# Week 19: Detect, Respond, Recover, and TLS -- A Cybersecurity and GRC Study Portfolio

> **Type:** Self-directed learning portfolio (Monday, Wednesday, Friday)
> **Target roles:** Junior GRC (Governance, Risk, and Compliance) Analyst, Junior Cybersecurity Consultant, Junior Security Consultant
> **Scenario:** One fictional online learning platform, BlueHarbor Learning, used for practice analysis only
> **Standards referenced:** the International Organization for Standardization (ISO) and International Electrotechnical Commission (IEC) standard ISO/IEC 27001:2022, and the Payment Card Industry Data Security Standard (PCI DSS) as conditional context only
> **Nature of the work:** Conceptual study and written analysis. This is **not** professional work experience.

---

## Project Overview

| Question | Answer |
|---|---|
| **What was studied?** | The National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF) 2.0 **Detect, Respond, and Recover** Functions, incident response fundamentals, and **Transport Layer Security (TLS)** with HTTP Strict Transport Security (HSTS) |
| **How do the three days connect?** | As a conceptual lifecycle: **Continuous Monitoring -> Detection -> Incident Response -> Recovery -> Improvement** |
| **What can be shown?** | Explanations of how controls reduce business risk, **four evidence types used in this portfolio: Design, Implementation, Operating, and Operating Effectiveness**, a defined qualitative risk register, and practiced scenarios |
| **What is not claimed?** | No deployed monitoring, no operated security operations center, no handled incident, no restored production backups, no live TLS scanning, no audit, and no ISO/IEC 27001 or PCI DSS control put into practice |

---

## Executive Summary

Monday studied the **Detect** Function and continuous monitoring: why logging alone does not make monitoring effective, how rules generate alerts, and why every alert needs an owner and an escalation path. Wednesday studied **Respond and Recover**, the incident response lifecycle, and the difference between having backups and demonstrating that restoration works. Friday studied **TLS**: what the handshake does, how TLS 1.2 and TLS 1.3 differ, what forward secrecy offers, and why certificate expiry, legacy versions, weak configuration, and missing HSTS are separate business risks.

Across the week, one question recurs: **does a control exist on paper, and is there evidence that it operates effectively?** The written work answers it with a four-tier evidence model, and it is explicit about what is conceptual and what is not.

---

## Learning Objectives

- **Explain** how continuous monitoring creates visibility, and how coverage gaps and unclear alert ownership weaken it.
- **Distinguish** logging, monitoring, alerting, detection, and incident response, and events, alerts, incidents, and crises.
- **Describe** how detection, response, and recovery connect, and separate the operational lifecycle studied from the official CSF 2.0 structure and from NIST SP 800-61 Revision 3.
- **Explain** the TLS handshake, TLS 1.2 versus TLS 1.3, cipher suites, forward secrecy, certificate management, and what HSTS does and does not do.
- **Connect** each control to a business risk, an accountable owner, and the evidence an analyst would request.

---

## Weekly Training Summary

| Day | Topic | What was studied (per the learning record) | Read more |
|---|---|---|---|
| **Monday** | Detect and Continuous Monitoring | Studied DE.CM; reviewed the flow Logging -> Monitoring -> Alerting -> Analysis -> Response -> Improvement; summarized five monitoring domains; explained how logging, monitoring, alerting, detection, and incident response differ; practiced scenario analysis, alert ownership with RACI (Responsible, Accountable, Consulted, Informed), and risk prioritization | [02-write-up: Part A](02-write-up.md#part-a-nist-csf-20-detect-function-monday), [Part B](02-write-up.md#part-b-continuous-monitoring-in-practice-monday) |
| **Wednesday** | Respond, Recover, and Incident Response | Studied the Respond and Recover Functions; reviewed the lifecycle Prepare -> Detect and Analyze -> Contain -> Eradicate -> Recover -> Learn and Improve; summarized events, alerts, incidents, and crises; practiced scenario analysis, containment evaluation, and Post-Incident Review prioritization | [02-write-up: Part C](02-write-up.md#part-c-nist-csf-20-respond-function-wednesday), [Part D](02-write-up.md#part-d-nist-csf-20-recover-function-wednesday), [Part E](02-write-up.md#part-e-incident-response-fundamentals-wednesday) |
| **Friday** | Web Security and TLS for GRC | Reviewed the Cloudflare Learning Center material on TLS handshakes; summarized TLS 1.2 versus TLS 1.3 (round trips, cipher suites, forward secrecy); connected TLS weaknesses to business risk and evidence; practiced active recall and scenario analysis | [02-write-up: Part F](02-write-up.md#part-f-web-security-and-tls-fundamentals-friday), [Part G](02-write-up.md#part-g-tls-security-risks-and-grc-mapping-friday) |

### The Study Lifecycle Connection

```
Continuous Monitoring -> Detection -> Incident Response -> Recovery -> Improvement
        (Monday)                          (Wednesday)                  (feeds back)
```

**This is a conceptual learning connection, not a claim that these activities were carried out in a real organization.** The two lifecycles studied (Monday and Wednesday) are practical operational models. They are **not** the category structure of NIST CSF 2.0, and NIST SP 800-61 Revision 3 describes incident response differently from the earlier Revision 2.

---

## Frameworks and Standards

| Framework or standard | How it is used here | Important distinction |
|---|---|---|
| **NIST CSF 2.0** | Describes outcomes for Detect (DE.CM, DE.AE), Respond (RS.MA, RS.AN, RS.CO, RS.MI), and Recover (RC.RP, RC.CO) | Used for reasoned mappings; a mapping does not establish compliance |
| **NIST SP 800-61 Rev. 3** | The reference for modern incident response guidance, written as a CSF 2.0 Community Profile | It **supersedes Rev. 2**, and the six-stage lifecycle studied is not its structure |
| **ISO/IEC 27001:2022** | Reference for information security management system requirements and Annex A controls, mapped illustratively | **Not equivalent** to the CSF; no claim of conformity |
| **PCI DSS (context)** | Requirement 4 concerns protecting payment account data in transit with strong cryptography | The fictional organization is **not assumed** to be in scope, and the requirement names no specific TLS version |
| **IETF documents** | Internet Engineering Task Force (IETF) Requests for Comments (RFCs): RFC 9846 (TLS 1.3), RFC 9325 with its updates RFC 9852 and RFC 10015, and RFC 6797 (HSTS) | RFC 9846 obsoletes RFC 8446 and RFC 5246 as documents; this does not itself deprecate TLS 1.2 |

---

## Repository Structure

| File | Contents |
|---|---|
| **01-README.md** | This page: overview, summary, frameworks, topics, competencies, scope |
| [02-write-up.md](02-write-up.md) | The technical and GRC deep-dive: Parts A to H covering Detect, monitoring scenarios, Respond, Recover, incident response, TLS, TLS risks, and four scenario walkthroughs |
| [03-business-impact.md](03-business-impact.md) | The executive view: fictional context, a [prioritization framework](03-business-impact.md#3-risk-prioritization-framework), an [eight-risk register](03-business-impact.md#4-risk-register), consequences, executive messages, and a [RACI matrix](03-business-impact.md#7-governance-and-accountability) |
| [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md) | Eleven control areas mapped to CSF 2.0, ISO/IEC 27001:2022, and four evidence types, with the owner for each |
| [05-resources.md](05-resources.md) | Source index with verification notes, glossary, interview-preparation questions, and optional further practice |

---

## Key Security Topics Reviewed

| Topic | Where it appears |
|---|---|
| Continuous monitoring, monitoring domains, and coverage gaps | [02-write-up: Parts A and B](02-write-up.md#part-a-nist-csf-20-detect-function-monday) |
| Alert handling, ownership, and escalation | 02-write-up Part A; [03-business-impact: RACI](03-business-impact.md#7-governance-and-accountability) |
| Incident classification, severity, containment, and Post-Incident Review | [02-write-up: Part E](02-write-up.md#part-e-incident-response-fundamentals-wednesday) |
| Recovery planning and backup restoration testing | [02-write-up: Part D](02-write-up.md#part-d-nist-csf-20-recover-function-wednesday) |
| TLS handshake, TLS 1.2 versus TLS 1.3, cipher suites, and forward secrecy | [02-write-up: Part F](02-write-up.md#part-f-web-security-and-tls-fundamentals-friday) |
| Certificate management, deprecated versions, weak configuration, and HSTS | 02-write-up Parts F and G |
| Evidence tiers for each control | [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md) |

---

## GRC Competencies Demonstrated

| Competency | Where it is shown |
|---|---|
| **Connecting technical controls to business impact** | [03-business-impact: risk register](03-business-impact.md#4-risk-register) |
| **Risk-based reasoning with transparent criteria** | [03-business-impact: framework](03-business-impact.md#3-risk-prioritization-framework) |
| **Governance and accountability** (owners, RACI, escalation) | [03-business-impact: RACI](03-business-impact.md#7-governance-and-accountability) |
| **Evidence literacy** (design, implementation, operation, effectiveness) | [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md) |
| **Technical accuracy and care about limits** (TLS 1.2 status, forward secrecy, HSTS) | 02-write-up Part F |
| **Source checking and honesty about uncertainty** | [05-resources.md](05-resources.md) |

---

## Key Takeaways

- **Logging is not monitoring.** Monitoring needs coverage, rules, a named reviewer, and evidence that alerts are handled.
- **Detection, response, and recovery form one capability.** NIST SP 800-61 Revision 3 treats incident response as part of enterprise cybersecurity risk management.
- **Backups are not recovery until restoration is demonstrated.**
- **TLS 1.2 is not automatically insecure, and HTTPS alone does not establish a sound configuration.** Security depends on versions, cipher suites, key exchange, and certificates.
- **HSTS is a browser policy delivered over HTTPS.** It is not an encryption protocol and does not replace correct TLS.
- **A policy is not evidence of effectiveness.** Each control needs evidence of design, configuration, operation, and consistent operation over time.

---

## Scope and Limitations

- **Self-directed study.** This repository records personal study, not professional work experience.
- **Fictional organization.** BlueHarbor Learning, its hostnames, assumptions, and roles are invented. The risks are hypothetical.
- **No tools were deployed or run.** No security information and event management (SIEM), endpoint detection and response (EDR), or intrusion detection (IDS) platform was deployed, no security operations center (SOC) was operated, and no live TLS scan or penetration test was performed.
- **No incidents or restorations.** No real incident was investigated or contained, and no production backup was restored.
- **No audit and no compliance claim.** No real organization was audited. The entry does not claim ISO/IEC 27001 conformity or PCI DSS compliance, and no control was put into practice.
- **Evidence entries are requests.** No logs, tickets, test results, screenshots, or audit records were collected or invented.
- **Mappings are illustrative.** NIST and ISO mappings are reasoned examples, not official equivalences.
- **Obligations require verification.** Any regulatory, contractual, or service-level obligation is potential, and PCI DSS scope is not established.
- **Source limits.** The ISO/IEC 27001 and PCI DSS full texts were not accessed in full, and verification dates come from system timestamps. Details are in [05-resources.md](05-resources.md).

---

*This portfolio entry is part of a self-directed cybersecurity and GRC learning program.*
