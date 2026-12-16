# ZeroOut Solutions Enterprise Network

**CCNA Routing & Switching Project**  
Multi-Site Hierarchical Architecture | VLSM Addressing | Inter-VLAN Routing | Layer 2 Security Hardening

## Project Overview
This project implements a dual-site enterprise network (Head Office & Branch Office) using Cisco Packet Tracer. It includes hierarchical design, VLSM IP addressing, EtherChannel, Inter-VLAN routing, EIGRP, DHCP, Wireless, and Layer 2 security hardening.

## Team Members
| Name | Role |
|------|------|
| Momen Ahmed Omar | Team Leader & Core L3 Switching |
| **Mohanad Mohy Mohamed** | **WAN & Inter-Site Routing** |
| Mostafa Abdo Ramadan | Layer 2 Security Hardening |
| Kerolos Ayad | VLSM & IP Addressing Design |
| Ali Taher Ali | DHCP, Wireless & Testing |

## My Contribution (Mohanad Mohy Mohamed)
- Designed and implemented the WAN link between HQ and Branch using `/30` subnet (`10.0.0.0/30`)
- Configured Point-to-Point links between Routers and Core Switches (`10.0.0.4/30` and `10.0.0.8/30`)
- Implemented **EIGRP** for Inter-Site Routing
- Ensured full end-to-end connectivity between Head Office and Branch Office networks

## Key Features
- Dual-site hierarchical topology (HQ + Branch)
- VLSM addressing on `192.168.0.0/16`
- Point-to-Point `/30` WAN links
- EIGRP for Inter-Site Routing
- EtherChannel Trunks
- SVI-based Inter-VLAN Routing
- Site-local DHCP with IP Helper
- Port Security, BPDU Guard, and Blackhole VLAN
- Staff & Guest Wi-Fi

## Technologies Used
- **Cisco Packet Tracer**
- Routers: Cisco 2911
- Switches: Catalyst 3560 (Core) + 2960 (Access)
- Routing Protocol: EIGRP
- Security Features: Port Security, BPDU Guard, Errdisable Recovery

## How to Use
1. Download the `.pkt` file
2. Open it using **Cisco Packet Tracer**
3. Review the configurations and test connectivity between sites
