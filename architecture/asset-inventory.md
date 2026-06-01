# Asset Inventory

## Overview

This document tracks planned and deployed assets in the lab environment.

---

## Infrastructure Assets

| Asset Name | Type | Operating System | Network Zone | Status | Purpose |
|---|---|---|---|---|---|
| pfsense-fw01 | Firewall/Router | pfSense | Multiple | Planned | Routing, firewall rules, segmentation |
| dc01 | Server | Windows Server | Server LAN | Planned | Active Directory, DNS, file services |
| winclient01 | Workstation | Windows 10/11 | Employee LAN | Planned | Domain-joined employee client |
| ubuntu-web01 | Server | Ubuntu Server | Server LAN | Planned | Internal web service and Linux administration |
| kali01 | Testing VM | Kali Linux | Guest/Test LAN | Planned | Security testing and scan simulation |
| siem01 | Security Server | Wazuh/Splunk | Security LAN | Planned | SIEM and log analysis |
| monitor01 | Monitoring Server | Uptime Kuma/Zabbix | Security LAN | Planned | NOC-style monitoring |

---

## Asset Criticality

| Asset | Criticality | Reason |
|---|---|---|
| pfsense-fw01 | High | Controls routing and firewall rules between all networks |
| dc01 | High | Provides identity, DNS, and domain services |
| ubuntu-web01 | Medium | Hosts internal service used for testing |
| winclient01 | Medium | Simulates employee workstation activity |
| kali01 | Low/Controlled | Used only for authorized testing inside the lab |
| siem01 | High | Centralizes security logs and detections |
| monitor01 | Medium | Tracks service availability and system health |

---

## Notes

This inventory will be updated as each lab is completed.