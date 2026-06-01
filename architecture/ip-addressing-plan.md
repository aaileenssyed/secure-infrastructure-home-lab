# IP Addressing Plan

## Overview

This document tracks the planned IP addressing scheme for the Secure Infrastructure Home Lab.

---

## Network Zones

| Zone | Subnet | Gateway | Purpose |
|---|---|---|---|
| WAN | DHCP/NAT | Provided by host network | Internet access |
| Employee LAN | 10.10.20.0/24 | 10.10.20.1 | Employee workstation network |
| Server LAN | 10.10.30.0/24 | 10.10.30.1 | Domain services and internal servers |
| Security LAN | 10.10.40.0/24 | 10.10.40.1 | SIEM, monitoring, IDS, security tools |
| Guest/Test LAN | 10.10.50.0/24 | 10.10.50.1 | Untrusted/testing network |

---

## Planned Host Assignments

| Hostname | System | Zone | IP Address | Purpose |
|---|---|---|---|---|
| pfsense-fw01 | pfSense | All zones | Multiple interfaces | Firewall/router |
| dc01 | Windows Server | Server LAN | 10.10.30.10 | Domain Controller, DNS |
| winclient01 | Windows 10/11 | Employee LAN | 10.10.20.10 | Employee workstation |
| ubuntu-web01 | Ubuntu Server | Server LAN | 10.10.30.20 | Internal web/Linux server |
| kali01 | Kali Linux | Guest/Test LAN | 10.10.50.10 | Security testing |
| siem01 | Wazuh/Splunk | Security LAN | 10.10.40.10 | Log collection and SIEM |
| monitor01 | Uptime Kuma/Zabbix | Security LAN | 10.10.40.20 | Infrastructure monitoring |

---

## Notes

- Static IPs will be used for servers and infrastructure systems.
- DHCP may be used for employee and guest systems where appropriate.
- The firewall/router will act as the default gateway for each internal subnet.
- Firewall rules will control which zones can communicate with each other.