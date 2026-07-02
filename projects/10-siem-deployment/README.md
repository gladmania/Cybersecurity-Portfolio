# 10 · SIEM Deployment (Wazuh + Suricata + pfSense)

## Overview
Deployed and validated a centralized SIEM pipeline that ingests network-layer security events from a pfSense firewall and correlates them with IDS alerts from Suricata — then proved detection efficacy using an Atomic Red Team attack simulation.

## Tools & Technologies
**Wazuh** (SIEM), **Suricata** (IDS), **pfSense** (firewall), **Atomic Red Team** (adversary simulation), syslog/UDP log forwarding

## My Approach

### Modification: Centralized Log Forwarding
Goal: give the SIEM visibility into network-layer events so they can be correlated with endpoint/IDS telemetry.

1. Logged into pfSense → **Status → System Logs → Settings**.
2. Enabled Remote Logging and set the Wazuh server as the syslog destination (UDP/514).
3. Enabled forwarding for Firewall Events and System Events.
4. On the Wazuh server, edited `/var/ossec/etc/ossec.conf` to add a `<remote>` block allowing syslog ingestion on UDP 514.
5. Restarted the Wazuh manager and **verified log reception** using `tcpdump -n -i any udp port 514`.
6. Confirmed logs landed in `/var/ossec/logs/archives/archives.log`, including source IP, destination IP, protocol, port, and allow/block action — all searchable in Wazuh Discover.

### Experiment: C2-Style DNS Detection
**Goal:** simulate command-and-control (C2) style DNS traffic and validate that Suricata detects it and forwards alerts to Wazuh.

**Setup:** Atomic Red Team (Windows VM) → traffic traverses pfSense → monitored by Suricata (Observer VM) → Suricata generates IDS alerts from emerging-threat rules → alerts ingested into Wazuh for centralized analysis.

## Key Outcome
Validated an end-to-end detection pipeline: a simulated C2 DNS technique executed on an endpoint was captured at the network layer, flagged by the IDS, and surfaced in the SIEM for analyst review — closing the loop from attack simulation to detection.

## Skills Demonstrated
- SIEM architecture and log source onboarding (Wazuh)
- IDS rule-based detection (Suricata)
- Firewall log forwarding configuration (pfSense)
- Adversary emulation / detection validation (Atomic Red Team)
- Purple-team style test design (attack → detect → verify)
