# Lab Roadmap

## Overview

This roadmap outlines the planned progression for the Secure Infrastructure Home Lab. Each lab builds on the previous one while still being documented as a separate portfolio-ready project.

---

## Lab 00: Lab Architecture and Environment Plan

### Focus

Planning the lab environment, network zones, IP addressing, assets, and documentation structure.

### Deliverables

- Main repository structure
- Lab roadmap
- IP addressing plan
- Asset inventory
- Security zones
- Initial network diagram notes

---

## Lab 01: pfSense Segmented Network Build

### Focus

Building the core virtual network using pfSense.

### Topics

- Virtual networking
- pfSense interfaces
- WAN/LAN routing
- Subnets
- Gateways
- Firewall rules
- Connectivity testing

### Deliverables

- pfSense VM
- Employee LAN
- Server LAN
- Basic firewall rules
- Connectivity validation screenshots

---

## Lab 02: Active Directory Domain Services

### Focus

Deploying Windows Server as a Domain Controller and joining a Windows client to the domain.

### Topics

- Active Directory
- Domain Controller
- DNS
- OUs
- Users and groups
- Group Policy
- Domain join troubleshooting

---

## Lab 03: File Share and Least Privilege Access

### Focus

Configuring department-based file shares with group-based access control.

### Topics

- NTFS permissions
- Share permissions
- Security groups
- Least privilege
- Access denied troubleshooting
- File access auditing

---

## Lab 04: Linux Internal Web Server

### Focus

Deploying a Linux server inside the internal network.

### Topics

- Ubuntu Server
- Static IP addressing
- SSH
- Nginx/Apache
- UFW firewall
- Linux logs
- Service troubleshooting

---

## Lab 05: Firewall Policy and Traffic Validation

### Focus

Creating and validating firewall rules between lab network zones.

### Topics

- Source/destination/port rules
- Rule order
- Allow/deny logic
- Guest isolation
- Admin access
- Lateral movement prevention
- Firewall logs

---

## Lab 06: Vulnerability Assessment and Remediation

### Focus

Scanning lab systems, identifying findings, and documenting remediation.

### Topics

- Nmap
- OpenVAS/Nessus
- CVSS
- Service enumeration
- Risk prioritization
- Remediation
- Re-scan validation

---

## Lab 07: IDS Detection with Snort/Suricata

### Focus

Detecting network activity such as scans, ICMP traffic, SSH attempts, and suspicious web requests.

### Topics

- IDS rules
- Alert tuning
- Packet evidence
- False positives
- Nmap detection
- Custom signatures

---

## Lab 08: SIEM Log Collection and Alert Triage

### Focus

Centralizing Windows and Linux logs and creating SOC-style detections.

### Topics

- Wazuh/Splunk
- Windows Event Logs
- Linux auth logs
- Log forwarding
- Failed login detection
- Account change alerts
- SOC triage notes

---

## Lab 09: NOC Monitoring and Outage Response

### Focus

Monitoring uptime, services, and system health.

### Topics

- Uptime monitoring
- Service monitoring
- Alert thresholds
- Root cause analysis
- Outage response
- Incident documentation

---

## Lab 10: Incident Response Capstone

### Focus

Combining firewall logs, IDS alerts, SIEM events, vulnerability scan results, and monitoring alerts into a full investigation.

### Topics

- Incident response lifecycle
- Timeline building
- Evidence collection
- Containment
- Remediation
- Lessons learned