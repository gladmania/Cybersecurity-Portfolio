# 09 · Remediation & PCAP Analysis

**Simulated client:** MegaQuagga Publishing

## Overview
Implemented concrete remediations for vulnerabilities confirmed during penetration testing, then performed packet-level (PCAP) traffic analysis to validate the fixes and support ongoing investigation work.

## Tools & Technologies
pfSense (NAT/firewall configuration), Web Application Firewall (WAF), reverse proxy, SSL/TLS offloading, packet capture analysis (Wireshark-style PCAP review)

## Remediation Actions

| Vulnerability | Remediation |
|---|---|
| WordPress vulnerable to web application attacks | Reverse proxy + WAF |
| Unencrypted web traffic | SSL offloading / TLS |

**Remediation #1 — Reverse Proxy + WAF (pfSense):**
1. Accessed the pfSense NAT → Port Forwarding configuration.
2. Located the existing rule mapping to the WordPress server's internal LAN IP.
3. Updated the redirect target IP so traffic now routes through the reverse proxy/WAF layer instead of hitting WordPress directly.
4. Saved and applied the NAT configuration change.

**Result:** The WAF inspects and blocks malicious traffic (SQLi, XSS, command injection) while the reverse proxy hides the origin server from direct internet exposure. SSL offloading + TLS encryption secured data in transit and reduced backend server load.

## PCAP Analysis
Reviewed packet captures to correlate network-layer evidence with the vulnerabilities being remediated — verifying encrypted traffic post-implementation and supporting the broader incident/remediation documentation trail.

## Skills Demonstrated
- Firewall/NAT configuration (pfSense)
- WAF and reverse proxy deployment
- TLS/SSL offloading implementation
- Packet capture (PCAP) analysis for validation
- Step-by-step technical remediation documentation
