# Enterprise Network Infrastructure Design

## Project Overview

This project demonstrates the design and configuration of a small enterprise network using Cisco Packet Tracer.

The network connects three departments — HR, IT and Finance — using VLAN segmentation, inter-VLAN routing and DHCP.

## Network Topology

![Enterprise Network Topology](Screenshots/network-topology.png)

## Network Architecture

| Department | VLAN ID | Network |
|---|---:|---|
| HR | 10 | 192.168.10.0/24 |
| IT | 20 | 192.168.20.0/24 |
| Finance | 30 | 192.168.30.0/24 |

### Network Devices
- 1 Cisco 2911 Router
- 3 Cisco 2960 Switches
- 6 End-user PCs

## Technologies Used
- Cisco Packet Tracer
- VLAN Configuration
- IPv4 Addressing
- DHCP
- Router-on-a-Stick
- Inter-VLAN Routing
- Network Connectivity Testing

## Key Implementations
- Designed departmental network segmentation using VLANs.
- Configured access and trunk ports.
- Implemented inter-VLAN routing using router subinterfaces.
- Configured DHCP for automatic IP allocation.
- Tested connectivity between network devices and departments.

## Project Files
- `Packet-Tracer/enterprise-network.pkt` – Complete network simulation.
- `Screenshots/` – Configuration and testing evidence.
- `Documentation/` – Network design details.

## Learning Outcomes
- Understanding enterprise network architecture.
- Practical experience with VLANs and trunking.
- Understanding inter-VLAN routing.
- DHCP configuration and troubleshooting.
- Network connectivity verification.

## Future Enhancements
- Develop a Python-based enterprise network monitoring website.
- Package the application using Podman.
- Deploy the application using Kubernetes.

---

**Project Status:** Cisco Packet Tracer network design completed. Monitoring website planned as a future enhancement.

Author: Rithish Kumaran A.
