# Investigation 1 — Multi-Stage Web Exploit → Ransomware Deployment

**Alert ID:** UR-INT-20250603-0047 · **Source:** security@0x2asec.com · **Severity:** Critical · **Disposition:** True Positive

## Incident Summary
A public-facing **Joomla CMS** server (`imreallynotbatman.com`) was compromised via brute-forced admin credentials. The attacker used the access to pivot internally, ultimately deploying **ransomware** that encrypted files on an internal file server. Total attack duration: **~14 days** from initial compromise to ransomware execution.

## Investigation Process (SIEM-driven, Splunk SPL)
Using SIEM log analysis, I identified and confirmed:
- **Attacking source IP:** `40.80.148.42`, repeatedly communicating with the target.
- **Attack tool fingerprint:** `WVS/10.0` — identified as **Acunetix Web Vulnerability Scanner (Free Edition)**, used for reconnaissance.
- **Exploited CMS:** Joomla, confirmed via HTTP stream/user-agent analysis.
- **Defacement artifact:** located the specific defacement image filename served to visitors post-compromise.
- **Malicious FQDN** associated with the campaign, and a **pre-staging IP** used before the main attack.

## Timeline of Key Events

| Date/Time | Event |
|---|---|
| Aug 10, 2016 9:45 PM | Attacker began password-guessing on the admin page |
| Aug 10, 2016 9:46 PM | Admin login succeeded |
| Aug 10, 2016 9:48 PM | Password attempts stopped (attacker now had access) |
| Aug 24, 2016 4:42 PM | USB device connected to an employee workstation |
| Aug 24, 2016 4:43 PM | Malicious script executed on the endpoint |
| Aug 24, 2016 4:48 PM | Endpoint contacted a known-malicious domain; malware downloaded |
| Aug 24, 2016 4:48 PM | Ransomware executed |
| Aug 24, 2016 5:15 PM | Ransomware contacted its C2 server |

## Scope
- **Entry point:** Public website admin page (Joomla)
- **Affected systems:** Website server, employee workstation, internal file server
- **Affected user:** `bob.smith`
- **Impact:** File encryption on internal file server via ransomware payload

## Skills Demonstrated
- SIEM log correlation across a multi-week, multi-stage attack
- Attacker tooling fingerprinting from HTTP artifacts
- Timeline reconstruction spanning initial access to impact
- IR triage reporting under a "critical/active investigation" disposition
