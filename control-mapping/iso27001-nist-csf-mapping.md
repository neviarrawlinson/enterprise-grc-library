# ISO 27001:2022 to NIST Cybersecurity Framework (CSF) Mapping

This reference provides a practical alignment between ISO/IEC 27001:2022 Annex A controls and the NIST CSF 2.0 Core Functions (Govern, Identify, Protect, Detect, Respond, Recover). It is intended for organizations leveraging both frameworks or transitioning between them.

---

## Overview

| ISO 27001 Annex A Control | NIST CSF 2.0 Function | NIST CSF 2.0 Subcategory (paraphrased) |
|---------------------------|-----------------------|----------------------------------------|
| A.5.31 Legal, statutory, regulatory and contractual requirements | Govern | GV.OC-03: Legal, regulatory, and contractual requirements are understood and managed |
| A.5.1 Policies for information security | Govern | GV.PO-01, GV.PO-02: Policy is established, communicated, reviewed, and updated |
| A.5.19 Information security in supplier relationships | Govern | GV.SC-07: Supplier risks are assessed, addressed, and monitored |
| A.5.20 Addressing information security within supplier agreements | Govern | GV.SC-05: Security requirements are built into supplier contracts |
| A.5.23 Information security for use of cloud services | Govern | GV.SC-07, GV.SC-10: Provider risks are managed during the relationship and after it ends |
| A.5.7 Threat intelligence | Identify | ID.RA-02, ID.RA-03: Threat intelligence is received, and threats are identified and recorded |
| A.8.32 Change management | Identify | ID.RA-07: Changes and exceptions are managed, assessed for risk, and tracked |
| A.5.16 Identity management | Protect | PR.AA-01: Identities and credentials are managed |
| A.5.15 Access control, A.5.18 Access rights | Protect | PR.AA-05: Access permissions are defined, enforced, and reviewed |
| A.8.2 Privileged access rights | Protect | PR.AA-05: Permissions follow least privilege and separation of duties |
| A.8.9 Configuration management | Protect | PR.PS-01: Configuration management practices are established and applied |
| A.8.16 Monitoring activities | Detect | DE.CM-01, DE.CM-03, DE.CM-09: Networks, user activity, and systems are monitored for adverse events |
| A.5.26 Response to information security incidents | Respond | RS.MA-01: The incident response plan is executed once an incident is declared |
| A.5.29 Information security during disruption, A.5.30 ICT readiness for business continuity | Recover | RC.RP-01, RC.RP-02: Recovery is started from the incident response process, and recovery actions are prioritized and performed |

Control numbers and titles follow ISO/IEC 27001:2022. The 2022 edition reuses some short numbers for new topics, so A.6.1 is now Screening, not access control. Check the title as well as the number when you update an older mapping.

*This is a simplified view. Detailed mappings may depend on organizational context and control implementation.*

---

## References

- [ISO/IEC 27001:2022](https://www.iso.org/standard/82875.html)
- [NIST Cybersecurity Framework 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
