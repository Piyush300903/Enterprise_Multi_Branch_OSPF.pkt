# Enterprise Multi-Branch OSPF Network

## Project Overview
This project demonstrates an enterprise multi-branch network designed and simulated using Cisco Packet Tracer.

The network uses a three-router full-mesh topology with OSPF dynamic routing to enable communication between three different LAN networks.

## Network Topology
- 3 Cisco ISR 4321 Routers
- 3 Layer 2 Switches
- 3 LAN networks
- Serial connections between all three routers
- Full-mesh router topology

## IP Addressing Scheme

### WAN – Router-to-Router Links

| Connection | Network |
|---|---|
| R1 – R2 | 10.0.12.0/30 |
| R1 – R3 | 10.0.14.0/30 |
| R2 – R3 | 10.0.13.0/30 |

### LAN – Branch Networks

| Router | LAN Network | Default Gateway |
|---|---|---|
| R1 | 192.168.10.0/24 | 192.168.10.1 |
| R2 | 192.168.20.0/24 | 192.168.20.1 |
| R3 | 192.168.30.0/24 | 192.168.30.1 |

## Technologies Used
- Cisco Packet Tracer
- Cisco IOS CLI
- IPv4 Addressing
- Subnetting (/30 and /24)
- OSPF Dynamic Routing
- OSPF Area 0
- Serial WAN Connectivity
- LAN Configuration

## Key Configurations
- Configured three routers in a full-mesh topology.
- Assigned IP addresses to serial and GigabitEthernet interfaces.
- Configured OSPF Process ID 1 in Area 0.
- Advertised LAN and WAN networks through OSPF.
- Configured PCs with static IPv4 addresses and default gateways.

## Testing and Verification
- Verified router interface status.
- Checked OSPF routing tables using `show ip route`.
- Verified router-to-router and router-to-PC connectivity.
- Tested end-to-end communication between branch PCs using ping.

## Project File
[Download Enterprise_Multi_Branch_OSPF.pkt](./Enterprise_Multi_Branch_OSPF.pkt)

## Learning Outcomes
- Practical understanding of OSPF dynamic routing.
- Experience designing full-mesh network topologies.
- Understanding of WAN and LAN addressing.
- Hands-on experience with Cisco IOS configuration and troubleshooting.
