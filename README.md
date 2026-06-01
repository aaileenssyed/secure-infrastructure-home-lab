# Secure Infrastructure Home Lab

## Overview

This project is a hands-on cybersecurity, networking, and infrastructure home lab series designed to simulate a small business environment.

The lab starts with a segmented virtual network and expands into Windows Server, Active Directory, Linux services, firewall policy validation, vulnerability scanning, IDS detection, SIEM log collection, NOC monitoring, and incident response workflows.

The goal is to build one reusable lab environment and expand it step by step instead of completing disconnected labs.

---

## Project Goals

- Build a reusable segmented virtual network
- Configure pfSense as a firewall/router
- Deploy Windows Server and Active Directory
- Join a Windows client to the domain
- Configure Linux internal services
- Apply least privilege access controls
- Validate firewall rules between network zones
- Perform vulnerability scanning and remediation
- Configure IDS and SIEM detection workflows
- Simulate outages and security events
- Document troubleshooting, risk, and incident response steps

---

## Planned Lab Environment

| Component | Purpose |
|---|---|
| pfSense | Firewall/router and network segmentation |
| Windows Server | Domain Controller, DNS, file services |
| Windows Client | Employee workstation |
| Ubuntu Server | Internal Linux/web service host |
| Kali Linux | Security testing and attack simulation |
| Wazuh or Splunk | SIEM/log collection and alert triage |
| Snort or Suricata | IDS/network detection |
| Uptime Kuma or Zabbix | NOC-style monitoring |

---

## Network Zones

| Zone | Subnet | Purpose |
|---|---|---|
| WAN | NAT/DHCP | Internet access |
| Employee LAN | 10.10.20.0/24 | User workstations |
| Server LAN | 10.10.30.0/24 | Domain services and internal servers |
| Security LAN | 10.10.40.0/24 | SIEM, monitoring, and security tools |
| Guest/Test LAN | 10.10.50.0/24 | Untrusted/testing network |

---

## Lab Series

| Lab | Title | Status |
|---:|---|---|
| 00 | Lab Architecture and Environment Plan | In Progress |
| 01 | pfSense Segmented Network Build | Planned |
| 02 | Active Directory Domain Services | Planned |
| 03 | File Share and Least Privilege Access | Planned |
| 04 | Linux Internal Web Server | Planned |
| 05 | Firewall Policy and Traffic Validation | Planned |
| 06 | Vulnerability Assessment and Remediation | Planned |
| 07 | IDS Detection with Snort/Suricata | Planned |
| 08 | SIEM Log Collection and Alert Triage | Planned |
| 09 | NOC Monitoring and Outage Response | Planned |
| 10 | Incident Response Capstone | Planned |

---

## Skills Demonstrated

- Network segmentation
- Firewall rule design
- Virtual infrastructure setup
- Active Directory administration
- DNS and domain troubleshooting
- Linux server administration
- Least privilege access control
- Vulnerability scanning
- IDS/SIEM detection
- Log analysis
- Incident response
- Infrastructure monitoring
- Technical documentation

---

## Repository Structure

```text
secure-infrastructure-home-lab/
│
├── architecture/
│   ├── lab-roadmap.md
│   ├── ip-addressing-plan.md
│   ├── asset-inventory.md
│   ├── security-zones.md
│   └── network-diagram-notes.md
│
├── labs/
│   ├── 00-lab-architecture/
│   ├── 01-pfsense-segmented-network/
│   ├── 02-active-directory-domain/
│   ├── 03-file-share-access-control/
│   ├── 04-linux-internal-web-server/
│   ├── 05-firewall-policy-validation/
│   ├── 06-vulnerability-assessment/
│   ├── 07-ids-detection/
│   ├── 08-siem-log-collection/
│   ├── 09-noc-monitoring/
│   └── 10-incident-response-capstone/
│
├── screenshots/
├── reports/
├── resources/
└── resume-bullets.md