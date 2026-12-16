# Resources: Knowledge Base and References

> **Purpose:** Source index with official URLs and verification notes, a glossary, interview-preparation questions, and optional further practice
> **Verification window:** 12 to 28 November 2026, based on system timestamps at the start and end of the work. Individual checks were not date-stamped separately.
> **Abbreviations:** NIST = National Institute of Standards and Technology; CSF = Cybersecurity Framework; ISO = International Organization for Standardization; IEC = International Electrotechnical Commission; IETF = Internet Engineering Task Force; RFC = Request for Comments; BCP = Best Current Practice; TLS = Transport Layer Security; DTLS = Datagram TLS; HTTP = Hypertext Transfer Protocol; HTTPS = HTTP over TLS; HSTS = HTTP Strict Transport Security; PCI DSS = Payment Card Industry Data Security Standard; PCI SSC = PCI Security Standards Council; PAN = primary account number; RACI = Responsible, Accountable, Consulted, Informed; RTO = Recovery Time Objective; RPO = Recovery Point Objective; ICT = information and communication technology; GRC = Governance, Risk, and Compliance
> **Companion files:** [01-README.md](01-README.md) -- [02-write-up.md](02-write-up.md) -- [03-business-impact.md](03-business-impact.md) -- [04-evidence-mapping-matrix.md](04-evidence-mapping-matrix.md)

---

## Bottom Line Up Front

| Item | Result |
|---|---|
| **Sources listed** | 19 entries in four topic groups (A to D) |
| **Currency finding 1** | NIST SP 800-61 Revision 3 (April 2025) **supersedes Revision 2**. Rev. 3 is a CSF 2.0 Community Profile. |
| **Currency finding 2** | RFC 9846 (July 2026) obsoletes RFC 8446 and RFC 5246 as documents. This document-status change does not itself deprecate the TLS 1.2 protocol. No "Updated by" entry appeared when its RFC Editor page was opened. |
| **Currency finding 3** | RFC 9325 is **updated by RFC 9852 and RFC 10015** (both July 2026). RFC 9851 places TLS 1.2 in a feature freeze. None of these formally deprecates TLS 1.2. |
| **Currency finding 4** | NIST SP 800-52 Rev. 2 (August 2019) is the current revision listed. A planning note dated 7 May 2026 says it is under review, and no Rev. 3 appeared in the listings seen. |
| **Currency finding 5** | PCI DSS v4.0.1 (June 2024) is the current version in the PCI SSC library. Requirement 4.2.1 names no specific TLS version. |
| **Limitation** | The ISO/IEC 27001 and PCI DSS full texts were not accessed in full, and the ISO catalogue page could not be opened directly. |

**Study versus reference.** Per the learning record, the Cloudflare Learning Center material on TLS handshakes was reviewed by the author. The other sources were used to check technical claims, and this file does **not** claim they were read in full or practiced.

---

## A. NIST CSF 2.0

| # | Resource | Publisher or author | Version or date | Official URL | What it supports | Verification status or limitations |
|---|---|---|---|---|---|---|
| A1 | The NIST Cybersecurity Framework (CSF) 2.0 (CSWP 29) | NIST | February 2024 | https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final ; https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf | Function, Category, and Subcategory structure (6, 22, and 106); Category names and purposes | Category names and descriptions checked against excerpts of the NIST PDFs. The publication was not read in full, and the CSWP 29 page was not re-opened for this entry. |
| A2 | CSF 2.0 Core: Detect, Respond, and Recover Functions (sections of CSWP 29) | NIST | February 2024 | Same as A1 | DE.CM, DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO and the Subcategory examples used | Excerpts of NIST's Core text, including a NIST document marking withdrawn elements. Subcategory wording is paraphrased. |

---

## B. Incident Response

| # | Resource | Publisher or author | Version or date | Official URL | What it supports | Verification status or limitations |
|---|---|---|---|---|---|---|
| B1 | NIST SP 800-61 Rev. 3, *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile* | NIST | Final, April 2025 | https://csrc.nist.gov/pubs/sp/800/61/r3/final ; https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r3.pdf | Relationship of incident response to CSF 2.0; definitions of event, adverse event, and incident; supersedes Rev. 2 | Status and CSF relationship read from NIST's Incident Response project page (opened). Definitions and Subcategory text read from excerpts of the PDF. Not read in full. |
| B2 | NIST Incident Response project page | NIST | Web resource (page showed an update dated 20 November 2025) | https://csrc.nist.gov/projects/incident-response | The Rev. 3 purpose and life cycle: preparation in Govern, Identify, and Protect; response in Detect, Respond, and Recover; Improvement | Page opened. |
| B3 | NIST SP 800-61 Rev. 2, *Computer Security Incident Handling Guide* | NIST | August 2012 | https://csrc.nist.gov/pubs/sp/800/61/r2/final | Context for the earlier phase-based model | **Superseded by Rev. 3.** Listed for context only. The page was not opened, and the URL was taken from NIST's project page. |

---

## C. Web Security and TLS

| # | Resource | Publisher or author | Version or date | Official URL | What it supports | Verification status or limitations |
|---|---|---|---|---|---|---|
| C1 | Cloudflare Learning Center: What happens in a TLS handshake? | Cloudflare | Web resource | https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/ | Handshake purposes and the TLS 1.2 and TLS 1.3 differences | **Reviewed by the author per the learning record.** The assistant checked it through search-result excerpts only. It is vendor educational material, not a standard. Its walkthrough describes one TLS 1.2 variant, and steps vary by key exchange. |
| C2 | RFC 9846: The Transport Layer Security (TLS) Protocol Version 1.3 | IETF (E. Rescorla) | Proposed Standard, July 2026 | https://www.rfc-editor.org/info/rfc9846/ | Handshake, cipher suite structure, forward secrecy, and 0-RTT limits; obsoletes RFC 8446 and RFC 5246 | RFC Editor page opened and read in part. No "Updated by" entry seen when opened. |
| C3 | RFC 9325: Recommendations for Secure Use of TLS and DTLS | IETF (Y. Sheffer, P. Saint-Andre, T. Fossati) | BCP 195, November 2022; obsoletes RFC 7525 | https://www.rfc-editor.org/rfc/rfc9325.pdf ; https://rfc-editor.org/bcp/bcp195 | Configuration recommendations for TLS deployments | **Updated by RFC 9852 and RFC 10015** per IETF and RFC Editor excerpts. Not read in full. |
| C4 | RFC 9852: New Protocols Using TLS Must Require TLS 1.3 | IETF (R. Salz, N. Aviram) | BCP 195, July 2026; updates RFC 9325 | https://www.rfc-editor.org/info/rfc9852/ | New protocols that use TLS are required to require TLS 1.3 | Read from RFC Editor text and excerpts. It concerns **new protocols** and applies to TLS, not DTLS. |
| C5 | RFC 10015: Deprecating Obsolete Key Exchange Methods in TLS 1.2 and DTLS 1.2 | IETF | Standards Track, July 2026; updates RFC 9325 | https://www.rfc-editor.org/rfc/rfc10015.html | RSA and finite-field Diffie-Hellman key exchange deprecated in TLS 1.2; RSA key exchange lacks forward secrecy | IETF and RFC Editor excerpts only. Not read in full. |
| C6 | RFC 9851: TLS 1.2 is in Feature Freeze | IETF (R. Salz, N. Aviram) | Standards Track, July 2026 | https://www.rfc-editor.org/rfc/rfc9851.html | TLS 1.2 status: no new features, which is **not** a deprecation | IETF and RFC Editor excerpts only. Not read in full. |
| C7 | RFC 8996: Deprecating TLS 1.0 and TLS 1.1 | IETF (K. Moriarty, S. Farrell) | BCP 195, March 2021 | https://www.rfc-editor.org/info/rfc8996/ | TLS 1.0 and 1.1 are formally deprecated | Confirmed through an excerpt of the BCP 195 abstract page and through RFC 9846's reference to it. The status page was not re-opened. |
| C8 | RFC 6797: HTTP Strict Transport Security (HSTS) | IETF (J. Hodges, C. Jackson, A. Barth) | Proposed Standard, November 2012 | https://www.rfc-editor.org/info/rfc6797/ | HSTS header, max-age, processing rules, and treatment of secure-connection errors | RFC Editor info page and text excerpts. Errata exist. Not read in full. |
| C9 | NIST SP 800-52 Rev. 2, *Guidelines for the Selection, Configuration, and Use of Transport Layer Security (TLS) Implementations* | NIST | August 2019 | https://csrc.nist.gov/pubs/sp/800/52/r2/final | TLS configuration guidance written for U.S. government servers and clients | Official page seen through an excerpt. A planning note dated 7 May 2026 says the publication is under review. No Rev. 3 appeared in the listings seen. Not read in full. |
| C10 | Strict-Transport-Security header (supplementary) | MDN Web Docs (Mozilla) | Web resource | https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security | A practical description of the HSTS header | Search-result excerpt only. Documentation site, not a standard. |

---

## D. GRC Standards

| # | Resource | Publisher or author | Version or date | Official URL | What it supports | Verification status or limitations |
|---|---|---|---|---|---|---|
| D1 | ISO/IEC 27001:2022, Information security management systems -- Requirements | ISO and IEC | Edition 3, 2022; Amendment 1:2024 | https://www.iso.org/standard/27001 | Clause 9.1 and the Annex A controls listed below | The catalogue page **could not be opened directly** (access blocked). Edition and amendment details come from ISO catalogue excerpts seen in an earlier check and were not re-checked. The standard text is paid and was not accessed. The amendment was not studied. |
| D2 | ISO/IEC 27001:2022 Annex A control lists (published summaries) | Independent catalogues | Web resources | https://iseoblue.com/iso-27001/annex-a/iso-27001-controls-list/ ; https://www.dataguard.com/iso-27001/annex-a/ | Control numbers and titles in the table below | Titles checked across several independent summaries. These are **not** the paid standard text. |
| D3 | PCI DSS v4.0.1 | PCI SSC | June 2024 | https://www.pcisecuritystandards.org/document_library/ ; https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1 | Requirement 4: strong cryptography and security protocols for PAN in transit; 4.2.1 and 4.2.1.1 | Library listing and PCI SSC blog seen through excerpts. Requirement wording was checked in copies of the v4.0.1 text (including a PCI SSC-hosted document), not in the official PDF from the library, which needs a license acceptance. Effective dates of future-dated requirements come from secondary sources. |
| D4 | PCI SSC Glossary | PCI SSC | Web resource | https://www.pcisecuritystandards.org/glossary/ | The definition of strong cryptography | Excerpt only. |

---

## Updated, Superseded, and Pending Relationships

| Item | Relationship found | Handling in this repository |
|---|---|---|
| **NIST SP 800-61 Rev. 2** | Superseded by Rev. 3 (April 2025) | Cited for context only; Rev. 3 is cited as current |
| **RFC 8446 and RFC 5246** | Obsoleted by RFC 9846 | Not cited as current; RFC 9846 is cited |
| **RFC 9325** | Obsoletes RFC 7525; updated by RFC 9852 and RFC 10015 | Cited together with both updates |
| **TLS 1.2** | Not deprecated. RFC 9851 (feature freeze) and RFC 10015 (some key exchanges deprecated) change what is acceptable inside it | Described as not automatically insecure, and dependent on configuration |
| **TLS 1.0 and 1.1** | Formally deprecated by RFC 8996 | Described as deprecated |
| **NIST SP 800-52 Rev. 2** | Under review per a planning note; no newer revision seen | Cited with that status |
| **PCI DSS v4.0** | Replaced by v4.0.1 | v4.0.1 cited; applicability to the fictional organization is not established |

---

## ISO/IEC 27001:2022 Annex A Controls Referenced

Titles were checked against published summaries from independent catalogues, not the paid standard text. The mappings that use them are reasoned and illustrative. Clause 9.1 (Monitoring, measurement, analysis and evaluation) is also referenced, to separate management-system performance evaluation from security event monitoring.

| Control | Title | Used for |
|---|---|---|
| A.5.9 | Inventory of information and other associated assets | Certificate and asset inventory |
| A.5.19 | Information security in supplier relationships | Supplier notification expectations |
| A.5.22 | Monitoring, review and change management of supplier services | Supplier-side monitoring |
| A.5.23 | Information security for use of cloud services | Cloud configuration monitoring |
| A.5.24 | Information security incident management planning and preparation | Roles and procedures for incidents |
| A.5.25 | Assessment and decision on information security events | Deciding whether an event is an incident |
| A.5.26 | Response to information security incidents | Handling an incident |
| A.5.27 | Learning from information security incidents | Post-Incident Review |
| A.5.28 | Collection of evidence | Evidence handling |
| A.5.29 | Information security during disruption | Operating during disruption |
| A.5.30 | ICT readiness for business continuity | Continuity and recovery preparation |
| A.5.31 | Legal, statutory, regulatory and contractual requirements | Identifying notification obligations |
| A.6.8 | Information security event reporting | Staff reporting channels |
| A.8.7 | Protection against malware | Endpoint monitoring |
| A.8.9 | Configuration management | Configuration and TLS settings |
| A.8.13 | Information backup | Backup and restoration testing |
| A.8.14 | Redundancy of information processing facilities | Availability and continuity |
| A.8.15 | Logging | Event records |
| A.8.16 | Monitoring activities | Watching for anomalous behavior |
| A.8.17 | Clock synchronization | Consistent timestamps across logs |
| A.8.20 | Network security | Network traffic and TLS exposure |
| A.8.24 | Use of cryptography | TLS configuration and certificate management |
| A.8.28 | Secure coding | Certificate validation in client code |

---

## E. Glossary

| Term | Meaning |
|---|---|
| **Continuous Monitoring** | Ongoing observation of assets and signals to find anomalies and potentially adverse events (CSF DE.CM) |
| **Logging** | Recording events in records that are retained under a policy |
| **Alerting** | A notification generated when a monitoring rule or threshold matches |
| **Detection** | Analysis that characterizes events and decides whether they indicate a cybersecurity incident (CSF DE.AE) |
| **Security Event** | Any observable occurrence involving computing assets. An adverse event is one with a potentially negative effect on cybersecurity |
| **Security Incident** | An occurrence that actually or imminently jeopardizes the integrity, confidentiality, or availability of information or a system, or that violates or imminently threatens security policies |
| **Crisis** | A practical term for a situation, often involving a severe incident, that threatens the organization broadly and needs executive-level decisions. Not defined by CSF 2.0 or SP 800-61 Rev. 3 in the sources checked |
| **Incident Containment** | Actions that stop an incident spreading and limit its effects (RS.MI-01) |
| **Eradication** | Removing the cause of an incident, such as malicious software or unauthorized access (RS.MI-02) |
| **Recovery** | Restoring affected assets and operations and confirming normal operation (the Recover Function) |
| **Post-Incident Review** | A structured review after an incident that captures the timeline, root cause, effectiveness, and improvement actions |
| **RACI** | A matrix assigning Responsible, Accountable, Consulted, and Informed roles to each activity, with one Accountable role per activity |
| **RTO** | Recovery Time Objective: the target time to restore a service |
| **RPO** | Recovery Point Objective: the point in time to which data must be recoverable, expressed as the data loss the business can accept |
| **TLS** | Transport Layer Security: a cryptographic protocol that protects a connection between two endpoints |
| **HTTPS** | HTTP carried over TLS |
| **TLS Handshake** | The exchange at the start of a TLS connection in which the parties agree on parameters, authenticate the server, and establish keys |
| **Cipher Suite** | A named set of algorithms used to protect a TLS connection. In TLS 1.2 it bundles key exchange, authentication, bulk cipher, and hash. In TLS 1.3 it names only the record-protection algorithm and a hash |
| **Forward Secrecy** | The property that later exposure of a long-term key does not allow earlier sessions to be decrypted, because the per-session keys were temporary |
| **Digital Certificate** | A document signed by a certificate authority that binds a public key to an identity, such as a hostname, for a validity period |
| **HSTS** | An HTTP response header policy that tells a browser to use only HTTPS for a host. It is not an encryption protocol |
| **Strong Cryptography** | As the PCI SSC glossary describes it, cryptography based on industry-tested and accepted algorithms, with appropriate key lengths and key-management practices. What counts as strong changes over time |

---

## F. Interview Preparation

| # | Question | Model-answer outline (reasoning, not recall) |
|---|---|---|
| 1 | A manager says, "We collect all the logs, so we are monitored." How do you respond? | Separate logging from monitoring; ask which sources and domains are covered, which rules exist, who reviews, and what shows review happened; request a coverage matrix and alert handling records |
| 2 | Alerts go to a shared mailbox. What risks do you see, and what do you propose? | Everyone may assume someone else reads it; no record of decisions; propose named owners and a backup, a reviewed queue, escalation steps, and handling records |
| 3 | How would you explain event, alert, incident, and crisis to a manager? | Describe a funnel: many events, some alerts, analysis against defined criteria decides incidents, few become crises; stress who declares and on what criteria |
| 4 | A suspicious sign-in was detected but escalated late. What do you review? | Declaration authority, severity and escalation criteria, the RACI matrix, timestamps in records, and whether exceptions were reviewed; then feed findings into a Post-Incident Review |
| 5 | Disabling a compromised account stops access but interrupts work and may alert an unauthorized party. How do you choose containment? | Weigh criticality, confidence, evidence preservation, reversibility, speed, and approval; preserve relevant logs promptly, preferably in parallel with containment, without delaying urgent containment actions; record the decision and rationale |
| 6 | The team says nightly backups succeed. Is that enough? | Backups existing is not restoration working; ask for RTO and RPO, test records, integrity checks, and dependency documentation; separate configuration evidence from test and period evidence |
| 7 | What makes a Post-Incident Review useful rather than a formality? | Blameless approach; a timeline and root cause; actions with owners and dates; prioritization; tracking to closure; changes to plans and tests |
| 8 | Is TLS 1.2 insecure? Should we require TLS 1.3? | Not automatically insecure and configuration-dependent; note that some TLS 1.2 key exchanges are deprecated and the version is in feature freeze; weigh legacy clients; treat the minimum version as an organizational standard; PCI DSS names no TLS version |
| 9 | A certificate expired and customers saw errors. What governance gaps do you look for? | Inventory, ownership, renewal process, monitoring and escalation, and the effect of HSTS; request records; use a Post-Incident Review to find process improvements |
| 10 | How do you decide whether a control works, given only documents? | Use the evidence tiers; a policy is design, a configuration is a moment, samples must cover scope and period; ask how exceptions were handled; avoid claiming effectiveness without sustained evidence |

---

## Suggested Further Practice

**None of the items below was performed during the week.** They are optional ideas for continued study.

- Build a blank monitoring coverage matrix for a sample environment.
- Draft a sample RACI matrix and escalation criteria for a fictional organization.
- Compare a sample TLS configuration standard with a sample list of cipher suites.
- Draft a certificate inventory template with owners and expiry dates.
- Use a read-only TLS test tool, only against a system you own or have permission to test, and compare its output with a written standard.

---

## Notes on Use and Verification

- **Reading claim.** Listing a source means it supports concepts in this repository. It is **not** a claim that every page or standard was read in full or practiced. The Cloudflare material is the one source the learning record states was reviewed.
- **How status was checked.** Entries marked "opened" were read directly. Entries marked "excerpt" were checked through excerpts from the official site and should be re-opened before being cited elsewhere.
- **Dates.** The verification window comes from system timestamps. Re-open key pages and record your own date before publishing.
- **Paid standards.** ISO/IEC 27001 and PCI DSS full texts were not accessed in full, and control wording is paraphrased.
- **No quotations.** Source content is paraphrased in original wording.

---

*Return to: [01-README.md](01-README.md)*
