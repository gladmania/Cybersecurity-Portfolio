# 11 · SOC Incident Investigations

## Overview
Three end-to-end SOC investigations simulating real analyst workflows: triaging a live alert under time pressure, and conducting full-scope investigations using SIEM queries (Splunk SPL), packet capture analysis, and IOC correlation mapped to MITRE ATT&CK.

| Investigation | Scenario | Severity | Disposition |
|---|---|---|---|
| [1 — Ransomware Attack](./investigation-1-ransomware-attack) | Public CMS compromise → internal ransomware deployment | Critical | True Positive |
| [2 — Cloud Compromise](./investigation-2-cloud-compromise) | AWS IAM abuse, S3 exposure, cryptomining, O365 abuse | High | True Positive |
| [3 — Brute Force Triage](./investigation-3-brute-force-triage) | WordPress brute-force under active alert triage | Critical | True Positive |

## Tools & Technologies
Splunk (SPL queries), Wireshark/PCAP analysis, ModSecurity logs, AWS CloudTrail, MITRE ATT&CK mapping, IR triage reporting

## Skills Demonstrated Across All Three
- Alert triage and true/false-positive disposition under time constraints
- SIEM query writing (SPL) to trace attacker activity across logs
- Timeline reconstruction from disparate log sources
- IOC identification and MITRE ATT&CK technique mapping
- Actionable containment, prevention, and detection recommendations
