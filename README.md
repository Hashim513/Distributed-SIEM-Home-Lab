# Distributed SIEM Home Lab

**Wazuh 5.0 | Ubuntu Server | Tailscale | Wireshark | MITRE ATT&CK**

## Overview

Built a distributed Security Information and Event Management (SIEM) home lab with a fellow cybersecurity student using two Ubuntu ARM64 virtual machines hosted on separate MacBooks.

Deployed Wazuh 5.0 for centralized security monitoring and connected both virtual machines across different networks using Tailscale.

## Technologies Used

- **Wazuh 5.0:** SIEM, log analysis, and endpoint monitoring
- **Ubuntu Server 24.04:** Server and monitored endpoint
- **UTM:** Virtualization on Apple Silicon
- **Tailscale:** Secure private networking
- **Wireshark & tcpdump:** Network traffic analysis
- **MITRE ATT&CK:** Security event classification

## Project Implementation

1. **SIEM Deployment:** Installed and configured the Wazuh manager, indexer, and dashboard on Ubuntu Server.
2. **Network Security:** Connected two remote virtual machines through Tailscale and configured restricted access policies.
3. **Endpoint Monitoring:** Deployed a Wazuh agent to monitor the remote Ubuntu endpoint.
4. **Threat Detection:** Investigated SSH authentication events and file integrity changes.
5. **Traffic Analysis:** Examined TCP connections, TLS handshakes, and encrypted traffic using Wireshark.
6. **Security Investigation:** Reviewed Wazuh findings and MITRE ATT&CK classifications.

## Lab Architecture

```
MacBook 1 (24 GB RAM)
    Ubuntu VM — Wazuh SIEM Server
                 |
           Tailscale VPN
                 |
    Ubuntu VM — Wazuh Agent
MacBook 2 (8 GB RAM)
```

## Screenshots & Lab Evidence

### 1. Wazuh SIEM Dashboard
![Wazuh SIEM Dashboard](screenshots/03-siem-overview.png)

### 2. Active Wazuh Agent
![Wazuh Agent Monitoring](screenshots/02-active-wazuh-agent.png)

### 3. SSH Authentication Monitoring
![SSH Authentication Findings](screenshots/04-ssh-authentication-findings.png)

### 4. File Integrity Monitoring
![File Modification Detection](screenshots/09-fim-modification-detection.png)

### 5. Network Traffic Analysis
![Wireshark Traffic Analysis](screenshots/16-wireshark-syn-filter.png)

### 6. MITRE ATT&CK Analysis
![MITRE ATT&CK Dashboard](screenshots/24-mitre-attack-dashboard.png)

## Skills Demonstrated

SIEM administration • Linux security • Log analysis • Endpoint monitoring • Network traffic analysis • Threat detection • Security documentation

## Contributors

Collaborative project developed by two cybersecurity students.
