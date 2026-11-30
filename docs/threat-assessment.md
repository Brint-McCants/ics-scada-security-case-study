# Threat Assessment and Proposed Controls

The exercise evaluated threats against a fictional water and wastewater environment. The table intentionally avoids exploit recipes or actual utility configuration details.

| Threat scenario | Potential operational effect | Recommended layers of defense |
| --- | --- | --- |
| Phishing / stolen employee credentials | Unauthorized entry into business systems, possible movement toward OT | Awareness training, phishing reporting, MFA, separate privileged accounts, segmentation |
| Compromised vendor remote access | Unauthorized supervisory access or interruption of controls | Managed VPN, approved jump path, MFA, time limits, session logs, access reviews |
| PLC or RTU manipulation | Unexpected process behavior, alarms, pump/valve effects | Restricted engineering access, change approval, configuration monitoring, resilient control procedures |
| Supply-chain compromise | Trusted update or service pathway becomes an attack route | Vendor assurance, software validation, access review, logging, tested rollback |
| Physical intrusion | Direct equipment access, service disruption or sabotage | Visitor verification, restricted areas, surveillance, access logs and incident escalation |
| Ransomware in IT or supervisory systems | Delayed visibility, lost administrative services or impaired restoration | IT/OT separation, endpoint safeguards where compatible, offline backups, recovery drills |

## Prioritization approach

1. Identify **safety and continuity impact** before focusing on technical severity alone.
2. Map which paths could cross from corporate IT or third parties into the OT environment.
3. Prioritize controls that reduce multiple attack scenarios: inventory, strong remote access, segmentation and recovery readiness.
4. Validate recommendations with both IT security and plant operations; never assume a security measure is safe for a control process without testing.

## What this analysis does—and does not—show

This is a documented threat-modeling and risk-communication exercise, not a claim that I penetrated a water utility, audited real PLC logic, or deployed production monitoring products. The project demonstrates how I connect cyber threats to safety, operational reliability and management decisions.

**Source:** Adapted from my ISSC 477 Week 7 attack-vector analysis and Week 8 business-case presentation, June 2026.
