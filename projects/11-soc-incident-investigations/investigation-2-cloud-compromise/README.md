# Investigation 2 — Cloud Credential Compromise & Multi-Vector Intrusion

**Alert ID:** UR-AWS-20180820-0038 · **Source:** AWS CloudTrail via SIEM · **Severity:** High · **Disposition:** True Positive

## Incident Summary
A multi-stage cloud and endpoint intrusion involving **leaked AWS IAM credentials**, a **publicly exposed S3 bucket**, **cryptocurrency-mining malware** on an endpoint, and **phishing-based initial access** with subsequent **O365/Exchange mailbox and transport-rule abuse** for persistence.

## Investigation Process (Splunk SPL against AWS CloudTrail + endpoint logs)
Wrote and executed SIEM queries to establish scope, including:
- Enumerating **all IAM users who accessed AWS services** during the incident window.
- Detecting **AWS API brute-force** attempts by filtering non-authentication CloudTrail events lacking MFA.
- Identifying the **publicly accessible S3 bucket** by querying `PutBucketAcl` events granting `AllUsers` access, and confirmed the exposed bucket name (`frothlywebcode`).
- Tracing a specific **uploaded/accessed text file** within that bucket via S3 access logs.
- Correlating a suspicious hardware/processor identifier tied to the compromised web server.

## Key Timeline

| Timestamp (UTC) | Event |
|---|---|
| 2016-11-12 16:26:15 | Malware discovered in a macro-enabled document |
| 2018-08-20 09:16:12 | Attacker's first failed attempt to create an access key using leaked credentials |
| 2018-08-20 09:16:22 | Attacker attempted to launch an EC2 instance with the compromised IAM account |
| 2018-08-20 09:16:55 | AWS sent a breach notification email (Case ID 5244329601) |
| 2018-08-20 09:27:07 | Attacker's last use of the leaked access key |
| 2018-08-20 09:55:52 | Malicious executable embedded in a delivered file |
| 2018-08-20 09:57:33 | Malicious shortcut file uploaded by the client |

## Confirmed Indicators of Compromise
- Verified **coinminer malware signature** (JS.Coinminer, Signature ID 30358)
- Actively abused **leaked AWS access key**
- **Persistence mechanisms**: unauthorized user creation, suspicious port activity
- Confirmed outbound C2 communication to **45.77.53.176**

## Skills Demonstrated
- Cloud forensics via AWS CloudTrail / SPL query authoring
- Multi-surface correlation (cloud IAM + S3 + endpoint + email)
- Malware signature verification
- Severity justification and escalation-criteria documentation (High → Critical triggers)
