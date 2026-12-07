# Lab 01 - Deployment Architecture Overview

## Overview

Lab 01 introduces students to the physical networking landscape. IPv4 addressing and basic connectivity troubleshooting will be covered in this lab using real networking equipment brought into the classroom via the deployment bags.

The lab will consist of `two deployment bags` that have the ability to support
`2 isolated lab groups`.

## Network Architecture

| Component | Configuration |
| --- | --- |
| Deployment Bags | 2 Identical Configurations |
| Deployment Groups | 2 Identical Configurations (1 group per bag) |
| Network | `192.168.0.0/24` |
| Subnet Mask | `255.255.255.0` |
| Switch IP's | `192.168.0.11`, `192.168.0.12` |
| Ports 1-21 | VLAN 1 (default student VLAN) |
| Port 22 | VLAN 1 (Raspberry Pi server) |
| Port 23 | VLAN 1 (TA management) |
| Port 24 | VLAN 1 (Upstream to management switch) |
| Endpoints | `University provided laptops` |

## Student Workflow

1. **Physical Deployment**: Establish power to the bag, connect endpoints to the switch via Ethernet.
2. **IPv4 Configuration**: Assign unique static IP addresses within the `192.168.0.0/24 network`. No default gateway is required.
3. **Switch Connectivity**: Execute `ping 192.168.0.x` to verify communication upstream to the switch.
4. **ARP Inspection**: Execute `arp -a` to inspect resolved IP-to-MAC address mappings. Despite a failed ICMP request, a successful ARP command demonstrates local address discovery.

## Admin Configuration

TA's are responsible for deploying, securing, and restoring switch configuration as needed. Students receive **no switch configuration privileges. Each deployment bag must be restored to its documented baseline between lab sessions.

## Learning Objectives

Students will demonstrate learning in:

* Physical LAN assembly
* Static IPv4 addressing
* Switch connectivity testing
* MAC address resolution through ARP
* Knowledge of distinction between Layer 2 connectivity & successful ICMP communication

## Administrative Requirements

* All switch configurations must maintain the same physical port and VLAN
  baseline, implemented with model-specific syntax
* Students must not modify switch configurations
* Switch configurations must be backed up and restored to the documented baseline between lab sessions

## Expected Outcomes

Upon completion, students should have:

* Successfully established a LAN network
* Configured endpoint addressing
* Verified switch connectivity
* Inspected ARP entries to neighboring devices
