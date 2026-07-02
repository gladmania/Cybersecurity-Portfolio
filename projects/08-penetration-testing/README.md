# 08 · Penetration Testing

**Simulated client:** MegaQuagga Publishing

## Overview
Conducted an authorized penetration test to validate whether vulnerabilities identified in the prior vulnerability assessment were actually exploitable — moving from theoretical risk to demonstrated, real-world impact.

## Tools & Technologies
Exploit research/POC validation, WordPress security testing, sandboxed test environment

## Scope & Rules of Engagement
- **Target:** `www.megaquagga.local` — public-facing website and backend services only.
- **Explicitly excluded:** internal networks, unrelated subdomains, third-party services.
- **Testing limitations:** no excessive brute-forcing, no DoS/DDoS without explicit approval, no data destruction or alteration.
- Entire engagement conducted in an isolated **sandbox environment**.

## Methodology
1. Reviewed prior vulnerability scan results to identify the highest-likelihood exploitable target.
2. Identified an **outdated WordPress installation with a vulnerable plugin** — chosen because version disclosure made it possible to match against publicly known exploits.
3. Located and validated a **proof-of-concept (POC)** exploit.
4. Executed the POC in the sandbox to confirm real-world exploitability (not just theoretical risk).

## Key Findings
- Outdated WordPress core + vulnerable plugin combination was confirmed exploitable via POC execution.
- A single vulnerable plugin was enough to undermine the security of the entire WordPress install — reinforcing that plugin hygiene matters as much as core updates.

## Recommendations Delivered
- Update WordPress core to the latest release immediately.
- Remove or update unnecessary/vulnerable plugins on a recurring basis.
- Treat version disclosure as an information-leakage risk in itself.

## Skills Demonstrated
- Penetration test scoping and rules-of-engagement documentation
- Exploit research and POC validation
- Risk communication (theoretical vs. demonstrated exploitability)
- Ethical, boundary-respecting testing methodology
