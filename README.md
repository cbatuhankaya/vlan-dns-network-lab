# VLAN and DNS Network Topology (GNS3 Lab)

A Computer Networks course term project completed at OSTİM Technical University.

## Overview

This lab models a segmented network in GNS3 using a Cisco L2 switch, a MikroTik router (configured via Winbox), and a lightweight Linux DNS server.

Main setup:
- **VLAN segmentation:** VLAN 10 (Client 1), VLAN 20 (Client 2), and VLAN 50 (Internal DNS server at `172.16.50.254`).
- **Firewall rules:** Inter-VLAN communication between client subnets is blocked with `DROP` rules, with a top-priority `UDP/53 ACCEPT` rule so all hosts can reach the DNS server.
- **DHCP and DNS:** MikroTik DHCP hands out the internal DNS address to clients. DNS resolution and blocked pings were verified using Wireshark packet captures.

## Topology

![Network Topology](screenshots/topology.png)

## Repository Contents

- `topology/project.gns3` - GNS3 topology layout (vendor router/switch disk images are not included)
- `captures/vpc1-dns-capture.pcapng` - Wireshark capture of DNS queries and traffic from VPC1
- `screenshots/` - Configuration, ping, Winbox, DNS, and Wireshark verification screenshots
- `report/Project_Report.pdf` - Course project report covering setup and troubleshooting notes
