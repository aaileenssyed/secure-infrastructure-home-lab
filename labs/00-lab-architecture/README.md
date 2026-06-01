# Lab 00: Lab Architecture and Environment Plan

## Overview

This lab documents the planning phase for the Secure Infrastructure Home Lab.

The goal is to design the environment before building it. This includes defining the lab purpose, network zones, IP addressing plan, asset inventory, and security goals.

---

## Objectives

- Create a structured GitHub repository for the lab series
- Define the planned VM environment
- Create an IP addressing plan
- Identify security zones
- Create an asset inventory
- Prepare documentation standards for future labs

---

## Tools Used

- GitHub
- VS Code
- Markdown
- Draw.io or similar diagramming tool
- VMware Workstation planned for later phases

---

## Concepts Covered

- Lab planning
- Network segmentation
- Security zones
- Asset inventory
- Documentation structure
- Technical project organization

---

## Planned Lab Components

| Component | Purpose |
|---|---|
| pfSense | Firewall/router |
| Windows Server | Domain Controller, DNS, file services |
| Windows Client | Employee workstation |
| Ubuntu Server | Internal Linux/web server |
| Kali Linux | Controlled security testing |
| Wazuh/Splunk | SIEM and log collection |
| Snort/Suricata | IDS detection |
| Uptime Kuma/Zabbix | Monitoring and outage response |

---

## Planned Network Zones

| Zone | Subnet | Purpose |
|---|---|---|
| Employee LAN | 10.10.20.0/24 | User workstation network |
| Server LAN | 10.10.30.0/24 | Internal server network |
| Security LAN | 10.10.40.0/24 | Monitoring and SIEM tools |
| Guest/Test LAN | 10.10.50.0/24 | Testing and untrusted systems |

---

## Documentation Created

- Main README
- Lab roadmap
- IP addressing plan
- Asset inventory
- Security zones
- Network diagram notes

---

## Security Relevance

Planning a lab environment before building it helps reinforce real-world practices such as asset management, network segmentation, documentation, access control, and risk-based design.

---

## What I Learned

This phase helped define the structure of the lab before implementation. Instead of building disconnected labs, this project will grow as a reusable environment where networking, infrastructure, and security operations can be tested together.

---

## Next Step

Lab 01 will focus on building the segmented virtual network using pfSense.