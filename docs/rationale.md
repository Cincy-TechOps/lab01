# Lab 01 Rationale Explanations

## Hostname Configuration

The main goal for the hostnames is to leverage the unique inventory ID, while also giving administrators an exact location of the hardware. The `InventoryID` can be found on any piece of equipment, with a white label.

**Current hostnames**:

```text
# Juniper EX4550
SW00
# Cisco 3750
SW01
# Cisco 2960
SW02
```

## Disable HTTP-Based Management

**HTTP-based management is disabled to reduce unnecessary management services and the device’s attack surface**.

HTTP transmits credentials and configuration data in cleartext, exposes an additional listening service that is frequently targeted, and is not required when more secure management options (such as SSH or console access) are available. Disabling it eliminates an unneeded attack vector and aligns with least-functionality hardening practices.

## Student Port Configuration

Ports 1–22 on `SW01` and `SW02` are configured as access ports in VLAN 1. Each port is intended for a student laptop, allowing students to connect to the classroom network without additional switch configuration.

Two spanning-tree features are enabled on these ports:

- **PortFast:** Allows end devices to begin communicating without waiting through the normal spanning-tree transition.
- **BPDU Guard:** Disables a port if it receives a spanning-tree BPDU, helping prevent unauthorized switches from affecting the network topology.

These settings are intended for end devices, not switch-to-switch connections. BPDU Guard is therefore not enabled on the uplink to SW00.

## TA Management Interface

Port `fa0/23` & `fa1/0/23` are reserved exclusively for authorized teaching assistants and
instructors to provide a **dedicated physical connection for network
administration**. It remains in the default `VLAN 1`, like the student and
server ports. During lab day a small cable will be inserted to deter students from connection into the management port.
