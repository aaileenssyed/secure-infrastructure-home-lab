# Security Zones

## Overview

This document defines the network security zones used in the lab.

The purpose of zone-based design is to separate systems by trust level, function, and access requirements.

---

## Zone 1: Employee LAN

### Subnet

10.10.20.0/24

### Purpose

Simulates standard employee workstations.

### Expected Access

Allowed:

- Internet access
- DNS to domain controller
- Web access to approved internal services

Restricted:

- Direct admin access to servers
- Access to security tools
- Access to guest/test systems

---

## Zone 2: Server LAN

### Subnet

10.10.30.0/24

### Purpose

Hosts internal servers such as Active Directory, DNS, file services, and Linux web services.

### Expected Access

Allowed:

- Required access from Employee LAN
- Admin access from approved admin/security systems
- Log forwarding to Security LAN

Restricted:

- Unnecessary inbound access
- Guest/Test LAN access
- Broad any/any rules

---

## Zone 3: Security LAN

### Subnet

10.10.40.0/24

### Purpose

Hosts security and monitoring tools such as SIEM, IDS, and monitoring systems.

### Expected Access

Allowed:

- Receive logs from servers and clients
- Monitor internal systems
- Admin access for lab management

Restricted:

- General employee access
- Guest/Test LAN access

---

## Zone 4: Guest/Test LAN

### Subnet

10.10.50.0/24

### Purpose

Used for untrusted devices and controlled security testing.

### Expected Access

Allowed:

- Internet access if needed
- Limited access to specific test targets only during labs

Restricted:

- Access to Employee LAN
- Access to Server LAN
- Access to Security LAN

---

## Zone 5: WAN

### Purpose

Provides external internet access through NAT.

### Expected Access

Allowed:

- Outbound internet from approved internal systems

Restricted:

- Unsolicited inbound access from external networks