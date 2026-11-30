# ICS/SCADA Security: Water Utility Defense-in-Depth Case Study

**Author:** Brint McCants  
**Context:** American Military University — ISSC 477, ICS and SCADA Security (June 2026)  
**Domain:** Operational technology (OT), industrial control systems (ICS), water and wastewater  
**Work type:** Academic architecture and risk-analysis project; **fictional organization, not a production deployment**

## The challenge

A fictional municipal organization, **Zenith City Water Authority**, depends on pumps, treatment controls, supervisory workstations, remote telemetry and other ICS/SCADA components to sustain water and wastewater services. A cyber incident could create consequences beyond data loss: disrupted operations, public-safety exposure, costly recovery and lost community trust.

The assignment was to evaluate the attack surface and present a practical improvement program to senior leadership. The solution had to respect the availability, safety and maintainability requirements of OT equipment.

## What I produced

- A high-level defense-in-depth architecture separating business IT, the industrial DMZ and control zones.
- A threat assessment covering phishing, remote access, PLC/RTU manipulation, suppliers, physical intrusion and ransomware.
- Recommended safeguards: inventory, controlled vendor pathways, multifactor authentication, network access control, centralized monitoring, application restrictions, tested backups and operational recovery.
- A phased **12-month improvement roadmap** translating technical risks into leadership decisions and measurable milestones.
- A concluding cybersecurity enhancement business case integrating earlier course analysis into a June 2026 presentation.

## Project artifacts

| Artifact | What a reviewer can assess |
| --- | --- |
| [Conceptual security architecture](docs/architecture.md) | Network zones, access controls, monitoring and safety-focused recovery |
| [Threat and control assessment](docs/threat-assessment.md) | Attack paths, operational consequences and layered mitigations |
| [12-month security roadmap](docs/roadmap.md) | Sequencing, ownership, tradeoffs and validation criteria |

## Skills demonstrated

OT/ICS architecture reasoning · network segmentation · threat modeling · defense in depth · risk prioritization · security policy communication · incident and recovery planning · translating technical findings for management.

## Scope and honesty

This repository is a **sanitized, original portfolio summary of my coursework**, not a copy of a complete course submission. Zenith City Water Authority is fictional. No real utility networks were assessed, no industrial devices were changed, and the diagrams are illustrative rather than production configurations. Technologies such as SIEM, IDS/IPS and NAC are **proposed controls** here, not claims of professional tool administration.

## Context and standards

- [NIST SP 800-82 Rev. 3 — Guide to Operational Technology (OT) Security](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [CISA — Industrial Control Systems](https://www.cisa.gov/topics/industrial-control-systems)

**More about the author:** [Brint-McCants on GitHub](https://github.com/Brint-McCants)
