# Investigation 3 — Brute Force Attack: Live Alert Triage

**Alert ID:** ZgUGhV1CEwAABx43AYAAAAAB · **Source:** ModSecurity v3.0.9 · **Severity:** Critical · **Disposition:** True Positive

## Incident Summary
Triaged a live WAF alert flagging a brute-force credential attack against a WordPress login endpoint. Confirmed the attack succeeded and resulted in unauthorized administrative access — using PCAP evidence and SIEM correlation to build the full picture in a time-boxed triage window.

## Investigation Process (PCAP + SIEM correlation)
- Identified the **attacker IP** (`192.168.100.2`) and the **targeted internal host** (`192.168.100.20` → `10.20.30.12`, running **WordPress 6.7.2**).
- Fingerprinted the attack tool via **User-Agent string**: `Mozilla/5.0 (Hydra)` — a known automated credential-guessing tool.
- Traced the attack path: `GET /wp-login.php` → successful redirect to `/wp-admin/` using compromised credentials.
- Extracted **exposed credentials directly from packet capture**: `admin / Triple10` and a second account, `elliot`, with its password recovered from the relevant TCP stream.
- Established the full **attack timerange** from first to last malicious packet across both provided PCAPs, down to the millisecond.

## Findings
- **Attack type:** Brute Force — mapped to **MITRE ATT&CK T1110**
- **Duration:** ~6 minutes 19 seconds for the initial compromise window
- **Impact:** Unauthorized admin access gained; risk of lateral movement and access to sensitive data
- **Evidence:** Rapid, automated succession of authentication attempts consistent with tooling (not manual/legitimate login behavior)

## Recommended Actions (delivered as part of the triage report)

**Immediate containment**
- Isolate host `10.20.30.12` to prevent lateral movement.
- Reset credentials for `admin` and `elliot`; terminate active sessions.
- Block attacker IP `192.168.100.2`; preserve logs for forensics.

**Infrastructure prevention**
- Enforce MFA on WordPress and all privileged accounts.
- Add account lockout / rate-limiting on `/wp-login.php`.
- Deploy WAF rules to detect brute-force tooling and suspicious user-agents (e.g., Hydra).

**Policy prevention**
- Prohibit shared/generic admin accounts.
- Mandate MFA for all administrative and remote-access users.
- Enforce strong password standards (length, complexity, rotation).

**Detection improvements**
- Alert on repeated failed logins followed by a success.
- Add detection logic for `/wp-login.php` → `/wp-admin/` access pivots paired with suspicious user-agents.

## Skills Demonstrated
- Live alert triage under time pressure
- PCAP-based credential/IOC extraction
- MITRE ATT&CK technique mapping
- Full-spectrum recommendation writing (containment → prevention → detection)
