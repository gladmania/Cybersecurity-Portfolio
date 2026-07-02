# 02 · Asset Discovery & Enumeration

**Simulated client:** MegaQuagga Publishing

## Overview
Performed network enumeration and asset discovery against MegaQuagga Publishing's environment, using tool output analysis (LDAP enumeration) to build an accurate device/user inventory and flag anomalies for follow-up.

## Tools & Technologies
`ldapsearch`, network scanning/enumeration tools, spreadsheet-based asset tracking

## My Approach
- Ran enumeration tooling against the target environment and captured raw tool output (including an `ldapsearch` user dump) for analysis.
- Cross-referenced discovered hosts against expected asset records to identify inconsistencies.
- Flagged anomalies for deeper forensic review rather than dismissing them.

## Key Findings
- Identified **two devices sharing the same MAC address**, a red flag that can indicate spoofing, misconfigured virtualization, or cloned hardware — escalated for further forensic verification.
- Confirmed a host (`10.170.0.1`) was **down/unreachable**, which was documented for infrastructure follow-up.

## Skills Demonstrated
- Network/asset enumeration and reconnaissance
- LDAP-based user/device discovery
- Anomaly detection in raw scan output
- Analytical documentation and escalation judgment
