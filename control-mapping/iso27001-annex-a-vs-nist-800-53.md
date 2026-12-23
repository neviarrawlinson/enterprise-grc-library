# ISO 27001 Annex A vs NIST SP 800-53 Control Mapping

This document provides a comparative reference between ISO/IEC 27001:2022 Annex A controls and NIST SP 800-53 Rev. 5 controls. It helps organizations that operate in regulated environments or are preparing for dual-framework audits.

---

## Overview

| ISO 27001:2022 Control | Description (ISO) | Mapped NIST 800-53 Controls |
|------------------------|-------------------|-----------------------------|
| A.5.1 Policies for information security | Management direction, set out in approved policies | PM-1, PL-1, and the "-1" control in each family |
| A.5.7 Threat intelligence | Collecting and analyzing information about threats | PM-16, RA-10 |
| A.5.15 Access control | Rules for physical and logical access | AC-1, AC-3, AC-6 |
| A.5.16 Identity management | Managing identities from creation to removal | AC-2, IA-4 |
| A.5.18 Access rights | Granting, reviewing, changing, and removing access | AC-2 |
| A.5.19 Information security in supplier relationships | Managing security risks from suppliers | SR-1, SR-2, SR-3 |
| A.5.22 Monitoring, review and change management of supplier services | Checking supplier security over time | SA-9, SR-6 |
| A.5.23 Information security for use of cloud services | Buying, using, and leaving cloud services securely | SA-4, SA-9, SR-5 |
| A.5.24 Information security incident management planning and preparation | Incident plans, roles, and procedures | IR-1, IR-8 |
| A.5.26 Response to information security incidents | Responding to incidents by documented procedures | IR-4 |
| A.5.29 Information security during disruption | Keeping security in place during a disruption | CP-2, CP-10 |
| A.5.30 ICT readiness for business continuity | Planning and testing technology recovery | CP-2, CP-4, CP-10 |
| A.7.2 Physical entry | Controlling who can enter secure areas | PE-2, PE-3 |
| A.7.4 Physical security monitoring | Watching premises for unauthorized entry | PE-6 |
| A.8.2 Privileged access rights | Restricting and managing admin privileges | AC-2, AC-6 |
| A.8.9 Configuration management | Secure baselines and settings | CM-2, CM-6 |
| A.8.13 Information backup | Keeping and testing backups | CP-9 |
| A.8.15 Logging | Recording, protecting, and reviewing logs | AU-2, AU-6, AU-12 |
| A.8.16 Monitoring activities | Watching systems for unusual behavior | AU-6, SI-4 |
| A.8.32 Change management | Controlling changes to systems | CM-3, CM-4, CM-5 |

Control numbers and titles follow ISO/IEC 27001:2022. The 2022 edition reuses some short numbers for new topics, so A.6.1 is now Screening, not access control. Check the title as well as the number when you update an older mapping.

Controls in the same row share a theme. They are not equivalent, so confirm coverage before you rely on a row.

---

## Key Similarities

- **Risk-Based Approach**: Both standards emphasize risk assessment and control selection based on risk.
- **Control Families**: ISO groups controls by themes. NIST organizes into control families (AC, AU, IR, PE, etc.), but both emphasize access, auditing, monitoring, and continuity.
- **Documentation and Governance**: Each requires formal policies, implementation evidence, and review cycles.

---

## Key Differences

| Area | ISO 27001 | NIST 800-53 |
|------|-----------|-------------|
| Prescriptiveness | High-level, outcome-oriented | Granular, control-specific |
| Industry Usage | Global, broad industries | U.S. Federal and regulated industries |
| Certification | Formal ISO certification possible | No direct certification, but audit evidence required |
| Scope | Focused on ISMS and related risks | Broad coverage including privacy, personnel, systems, and supply chain |

---

## Use Cases for Mapping

- Bridging ISO-based and FedRAMP/NIST-based compliance requirements
- Demonstrating alignment for SOC 2 + ISO 27001 dual audits
- Developing unified GRC dashboards and control libraries
- Supporting crosswalk tables for audit readiness

---

## References

- [ISO/IEC 27001:2022](https://www.iso.org/standard/82875.html)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [NIST 800-53 Control Catalog](https://csrc.nist.gov/Projects/risk-management/sp800-53-controls)

*This mapping is for educational and planning use only. Always consult a certified auditor or compliance expert before relying on mappings for assessments.*

