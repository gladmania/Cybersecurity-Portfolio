# 04 · Threat Modeling

**Simulated client:** Xibalba Interactive (gaming company)

## Overview
Built a full threat model for a gaming company, identifying threat actors, mapping the attack surface to MITRE ATT&CK TTPs, scoring risk, and proposing a layered security roadmap protecting intellectual property, payment data, and the in-game chat system.

## Tools & Technologies
MITRE ATT&CK framework, threat modeling worksheets, likelihood/impact risk scoring

## My Approach
1. **Identified key assets:** intellectual property, payment information, in-game chat system.
2. **Profiled threat actors and motives:**
   - *Cybercriminals* — financial gain via theft/fraud (e.g., phishing to disable services)
   - *APTs* — sabotage while evading detection (e.g., disgruntled ex-employee credential misuse)
   - *Nation-state actors* — targeting high-level accounts for political intelligence gathering
3. **Mapped the attack surface** (end users, APIs/OS, databases, servers) to specific MITRE ATT&CK techniques (e.g., **T1566 – Phishing**) and scored each by likelihood and impact.
4. **Designed a layered security roadmap**, including honeytokens/decoy services, command monitoring, file access control, network segmentation, user account management, MFA, and phishing simulations.

## Business Impact Framing
- **Executives:** clear visibility into business-critical risk and proactive investment in early threat detection.
- **IT/Security teams:** practical, high-impact controls to reduce breach likelihood and attacker dwell time.
- **Legal/Compliance:** role-based access, logging, and data protection to support regulatory readiness.

## Skills Demonstrated
- Threat actor profiling and scenario development
- MITRE ATT&CK TTP mapping
- Attack surface analysis and risk scoring (likelihood × impact)
- Security roadmap design communicated across executive, technical, and legal audiences
