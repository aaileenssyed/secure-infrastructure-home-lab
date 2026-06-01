# Network Diagram Notes

## Initial Lab Design

The lab will use pfSense as the central firewall/router. Each internal network zone will connect to a separate pfSense interface or virtual network.

---

## Planned Traffic Flow

```text
Internet/WAN
    |
 pfSense Firewall
    |
    |--- Employee LAN: 10.10.20.0/24
    |
    |--- Server LAN: 10.10.30.0/24
    |
    |--- Security LAN: 10.10.40.0/24
    |
    |--- Guest/Test LAN: 10.10.50.0/24