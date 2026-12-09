# Enterprise LAN Design & Branch Connectivity | Cisco Packet Tracer

## Project Overview

This project demonstrates a basic enterprise network connecting a Head Office (HQ) and a Branch Office using Cisco routers and switches.

The network was designed and configured in Cisco Packet Tracer to practice fundamental networking concepts, including VLANs, inter-VLAN routing, DHCP, OSPF dynamic routing, and Access Control Lists (ACLs).

## Network Topology

![Enterprise LAN Network Topology](Enterprise%20LAN%20Design%20%26%20Branch%20Connectivity.png)
- 2 × Cisco 2911 Routers
- 3 × Cisco 2960 Switches
- 4 × End Devices (PCs)
- 1 × Server

## Technologies Implemented

- IPv4 Addressing and Subnetting
- VLAN Configuration
- IEEE 802.1Q Trunking
- Router-on-a-Stick Inter-VLAN Routing
- DHCP Configuration
- OSPF Dynamic Routing (Area 0)
- Extended Access Control Lists (ACLs)
- HTTP Server Configuration
- Network Connectivity Testing and Troubleshooting

## IP Addressing Scheme

| Network | Subnet | Default Gateway |
|---|---|---|
| HQ HR – VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| HQ Sales – VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| HQ IT – VLAN 30 | 192.168.30.0/24 | 192
