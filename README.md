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

**Result:** Set up Wazuh 5.0 to monitor an Ubuntu computer. The dashboard shows security alerts, file monitoring activity, and possible security threats.

### 2. Active Wazuh Agent

![Wazuh Agent Monitoring](screenshots/02-active-wazuh-agent.png)

**Result:** Connected a second Ubuntu computer to our SIEM server using Tailscale, allowing us to monitor its security activity remotely.

### 3. SSH Authentication Monitoring

![SSH Authentication Findings](screenshots/04-ssh-authentication-findings.png)

**Result:** Monitored SSH login attempts and reviewed security alerts to identify successful and failed login activity.

### 4. File Integrity Monitoring

![File Modification Detection](screenshots/09-fim-modification-detection.png)

**Result:** Used Wazuh to detect changes made to files, showing how security tools can identify unexpected file modifications.

### 5. Network Traffic Analysis

![Wireshark Traffic Analysis](screenshots/16-wireshark-syn-filter.png)

**Result:** Used Wireshark to examine network traffic and understand how computers establish connections and communicate.

### 6. MITRE ATT&CK Analysis

![MITRE ATT&CK Dashboard](screenshots/24-mitre-attack-dashboard.png)

**Result:** Used the MITRE ATT&CK framework to better understand different types of security activity and how they relate to potential cyberattacks.

## Key Findings & Lessons Learned

### 1. SSH Authentication Monitoring
We learned how to track SSH login attempts using Wazuh. By reviewing the logs, we saw how failed and successful login attempts can help identify suspicious activity.

### 2. File Integrity Monitoring
We used Wazuh to detect when files were modified or deleted. This helped us understand how file monitoring can identify unexpected changes that could be a security concern.

### 3. Network Traffic Analysis
Using Wireshark and tcpdump, we analyzed network traffic between computers. We examined TCP connections and encrypted traffic to better understand how data travels across a network.

### 4. SIEM and Endpoint Monitoring
We learned how a SIEM collects and organizes security logs from other devices. By connecting our Ubuntu machines through Tailscale, we were able to monitor an endpoint across different networks.

### 5. Challenges and Troubleshooting
Throughout the lab, we faced challenges with software installation, network settings, and connecting the Wazuh agent. Solving these problems helped us improve our Linux troubleshooting and networking skills.

### 6. Overall Takeaway
This project gave us hands-on experience with security monitoring and threat detection. We learned how to collect logs, investigate alerts, and use cybersecurity tools to better understand potential security threats.

## Skills Demonstrated

SIEM administration • Linux security • Log analysis • Endpoint monitoring • Network traffic analysis • Threat detection • Security documentation

## Contributors

Collaborative project developed by two cybersecurity students.
