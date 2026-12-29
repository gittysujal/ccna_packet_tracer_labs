# CCNA 200-301 Hands-On Packet Tracer Labs

A documented repository of my practical Cisco Packet Tracer labs completed while preparing for the **CCNA 200-301** certification. Every lab includes the saved `.pkt` topology file along with key concepts, commands, and verification notes.

## Lab Index

| Day | Topic | Key Skills & Commands | Lab File | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Day 1** | Network Devices | Routers, switches, firewalls, clients/servers, Packet Tracer intro | [Day 01 Lab](./day-01-network-devices/Day%2001%20Lab%20-%20Packet%20Tracer%20Introduction.pkt) | Completed |
| **Day 2** | Interfaces & Cables | Ethernet copper (UTP, straight-through/crossover), fiber (SMF/MMF), cabling topologies | [Day 02 Lab](./day-02-interfaces-cables/Day%2002%20Lab%20-%20Connecting%20Devices.pkt) | Completed |
| **Day 3** | OSI Model & TCP/IP Suite | 7-layer OSI model, TCP/IP suite, encapsulation & decapsulation | [Day 03 Lab](./day-03-osi-tcp-ip/Day%2003%20Lab%20-%20OSI%20Model.pkt) | Completed |
| **Day 4** | Intro to the CLI & Basic Device Security | User/Privileged/Global Config modes, `enable secret`, `service password-encryption`, `copy run start` | [Day 04 Lab](./day-04-cli-security/Day%2004%20Lab%20-%20Basic%20Device%20Security.pkt) | Completed |
| **Days 5–6** | Ethernet LAN Switching | Switch forwarding, MAC address table, ARP, flooding/unknown unicast, `show mac address-table` | [Day 06 Lab](./day-05-06-ethernet-lan-switching/Day%2006%20Lab%20-%20Ethernet%20LAN%20Switching.pkt) | Completed |
| **Days 7–8** | IPv4 Addressing (Parts 1 & 2) | IPv4 header, subnetting, network/broadcast/usable host ranges, CIDR | [Day 08 Lab](./day-07-08-ipv4-addressing-1-2/Day%2008%20Lab%20-%20IPv4%20Addresses.pkt) | Completed |
| **Day 9** | Interface Configuration | Speed/duplex, `description`, `shutdown`/`no shutdown`, `show interfaces`, `show ip interface brief` | [Day 09 Lab](./day-09-interface-configuration/Day%2009%20Lab%20-%20Interface%20Configuration.pkt) | Completed |
| **Day 10** | IPv4 Header | Version, IHL, DSCP/ECN, Total Length, TTL, Protocol, Checksum, Source/Destination IP | No lab (theory studied) | Completed |
| **Day 11** | Static Routing (Troubleshooting) | Static routes, `ip route`, `show ip route`, `ping`, `traceroute`, verifying next-hop & exit interface | [Day 11 Lab](./day-11-troubleshooting-static-routes/Day%2011%20Lab%20-%20Troubleshooting%20Static%20Routes.pkt) | Completed |
| **Day 12** | Life of a Packet (Theory) | Layer 2/Layer 3 encapsulation, ARP, MAC rewrite per hop, IP stays end-to-end | [Day 12 Notes](./day-12-life-of-a-packet/README.md) | Completed |
| **Day 13** | IPv4 Subnet Mastery Notes | Cheat sheet (`/25`–`/32`), multi-octet shorthand, 7-attribute workflow, odometer rule, hosts ↔ CIDR, VLSM, splitting networks, common pitfalls | [Day 13 Notes](./day-13-subnetting/README.md) | Completed |
## Tools & Study Track
* **Simulator:** Cisco Packet Tracer
* **Course & Materials:** Jeremy's IT Lab (CCNA 200-301), *Cisco: A Beginner's Guide*, and daily Anki spaced repetition
* **Target Roles:** Junior SOC Analyst, NOC Analyst, Junior Network Engineer, IT Support

## How to Open These Labs
1. Install [Cisco Packet Tracer](https://www.netacad.com/).
2. Download any `.pkt` file from the folders above.
3. Open it in Packet Tracer and use `show` commands (e.g., `show running-config`, `show ip interface brief`) to inspect the live configuration.
