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

## Screenshots

Screenshots of the SIEM dashboard, security findings, file integrity monitoring, and network traffic analysis are available in the `screenshots/` folder.

## Skills Demonstrated

SIEM administration • Linux security • Log analysis • Endpoint monitoring • Network traffic analysis • Threat detection • Security documentation

## Contributors

Collaborative project developed by two cybersecurity students.
