# Proposed ICS/SCADA Security Architecture

## Design intent

The design separates ordinary business activity from operational control, funnels approved access through a monitored boundary, and preserves local operations and recovery pathways if enterprise systems are compromised.

```mermaid
flowchart TB
    IT["Enterprise IT / users"] --> F1["Boundary controls"]
    F1 --> DMZ["Industrial DMZ / approved services"]
    Remote["Approved vendors"] --> MFA["VPN + MFA + time-limited access"]
    MFA --> DMZ
    DMZ --> F2["OT boundary firewall"]
    F2 --> SCADA["SCADA servers / HMI / historian"]
    SCADA --> CONTROL["PLC / RTU control zone"]
    CONTROL --> FIELD["Field equipment / process"]
    DMZ -. "Logged events" .-> MON["Central security monitoring"]
    SCADA -. "Operational telemetry" .-> MON
```

*Conceptual zones only; no vendor or site-specific operational configuration is provided.*

## Control decisions and reasons

1. **Asset inventory and ownership.** Establish what is connected, what it controls, which vendor supports it and whether it can be patched safely. Inventory must precede major network changes.
2. **Network separation.** Distinguish enterprise IT, DMZ, supervisory systems and controller/field devices. Limit cross-zone paths to documented business and operational purposes.
3. **Vendor access.** Require a controlled entry point, individual accounts, MFA, approved hours, logging and prompt termination of no-longer-needed sessions.
4. **Access governance.** Apply least privilege and role separation while preserving emergency access and operator availability needs.
5. **Monitoring.** Collect relevant firewall, authentication and workstation events; tune alerts for unexpected remote connections and configuration changes. Passive visibility is generally preferable to intrusive scanning of fragile devices.
6. **Recovery.** Maintain tested offline/isolated backups and documented manual procedures, prioritizing safe water operations over routine IT restoration order.

## OT-specific constraints

- Changes require safety and operations approval, maintenance windows and rollback plans.
- Patching and active scanning can disrupt legacy or sensitive equipment.
- An incident plan should include control-room operators, engineering, public-safety communication and restoration testing.

**Source:** Original simplified summary of Brint McCants's ISSC 477 Week 2, Week 6 and Week 8 conceptual academic work (June 2026).
