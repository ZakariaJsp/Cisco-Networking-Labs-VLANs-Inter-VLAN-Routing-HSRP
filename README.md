from pathlib import Path

readme = r'''# Cisco Networking Labs – VLANs, Inter-VLAN Routing & HSRP

A collection of hands-on networking labs built using **Cisco Packet Tracer**, focusing on VLAN segmentation, inter-VLAN communication, and first-hop gateway redundancy.

These labs are part of my practical learning journey in **Networking and Digital Infrastructure**.

---

## Labs Overview

| Lab | Topic | Estimated Time |
|---|---|---|
| 01 | VLANs + Inter-VLAN Routing (Router-on-a-Stick) | 60 min |
| 02 | HSRP Gateway Redundancy | 45 min |

---

# LAB 01 – VLANs + Inter-VLAN Routing

**Technology:** Cisco Packet Tracer  
**Routing Method:** Router-on-a-Stick

## Objective

Divide a LAN into two separate VLANs and enable communication between them using a single physical router interface configured with multiple subinterfaces.

## Network Topology

The network consists of:

- 1 Cisco Router (R1)
- 1 Cisco Switch (SW1)
- 2 PCs (PC1 and PC2)

Two VLANs are configured:

- VLAN 10 – SALES
- VLAN 20 – IT

The connection between the router and switch operates as an IEEE 802.1Q trunk.

## IP Addressing Plan

| Device | Interface | VLAN | IP Address |
|---|---|---|---|
| R1 | G0/0.10 | 10 | 10.0.10.1/24 |
| R1 | G0/0.20 | 20 | 10.0.20.1/24 |
| PC1 | Fa0 | 10 | 10.0.10.10/24 |
| PC2 | Fa0 | 20 | 10.0.20.10/24 |

**Default gateways:**
- VLAN 10: `10.0.10.1`
- VLAN 20: `10.0.20.1`

**Switch port configuration:**
- Fa0/1: Access port – VLAN 10
- Fa0/2: Access port – VLAN 20
- G0/1: Trunk port – VLANs 10 and 20
- Native VLAN: 99

## Configuration

### 1. Switch Configuration (SW1)

```cisco
enable
configure terminal

vlan 10
 name SALES

vlan 20
 name IT

vlan 99
 name NATIVE

interface fa0/1
 switchport mode access
 switchport access vlan 10

interface fa0/2
 switchport mode access
 switchport access vlan 20

interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20

end
write memory
```

### 2. Router Configuration (R1)

```cisco
enable
configure terminal

interface g0/0
 no shutdown

interface g0/0.10
 encapsulation dot1Q 10
 ip address 10.0.10.1 255.255.255.0

interface g0/0.20
 encapsulation dot1Q 20
 ip address 10.0.20.1 255.255.255.0

end
write memory
```

## Verification

Use the following commands to verify the configuration:

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
```

Test connectivity between the two VLANs from PC1:

```bash
ping 10.0.20.10
```

A successful ping confirms inter-VLAN connectivity.

## Key Concepts

- VLAN creation and segmentation
- Access ports and trunk ports
- IEEE 802.1Q encapsulation
- Native VLAN configuration
- Router subinterfaces
- Router-on-a-Stick architecture
- Inter-VLAN routing

---

# LAB 02 – HSRP Gateway Redundancy

**Technology:** Cisco Packet Tracer  
**Protocol:** Hot Standby Router Protocol (HSRP)

## Objective

Implement gateway redundancy using two routers.

HSRP allows multiple routers to share a virtual IP address that acts as the default gateway for clients. One router operates as the Active router, while the other remains in Standby mode and can take over if the Active router becomes unavailable.

## Network Topology

The network consists of:

- 2 Cisco Routers (R1 and R2)
- 1 Cisco Switch (SW1)
- 2 PCs (PC1 and PC2)

Both routers are connected to the same LAN through the switch.

The HSRP configuration uses:

- HSRP Group: 1
- Virtual IP: `10.0.10.1`
- R1: Active Router
- R2: Standby Router

## IP Addressing Plan

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 10.0.10.2/24 |
| R2 | G0/0 | 10.0.10.3/24 |
| HSRP Virtual Gateway | Group 1 | 10.0.10.1 |
| PC1 | Fa0 | 10.0.10.10/24 |
| PC2 | Fa0 | 10.0.10.11/24 |

**Default gateway for both PCs:** `10.0.10.1`

## Configuration

### 1. R1 – Active Router

```cisco
enable
configure terminal

interface g0/0
 ip address 10.0.10.2 255.255.255.0
 standby version 2
 standby 1 ip 10.0.10.1
 standby 1 priority 110
 standby 1 preempt
 no shutdown

end
write memory
```

### 2. R2 – Standby Router

```cisco
enable
configure terminal

interface g0/0
 ip address 10.0.10.3 255.255.255.0
 standby version 2
 standby 1 ip 10.0.10.1
 standby 1 priority 100
 standby 1 preempt
 no shutdown

end
write memory
```

## Verification and Failover Testing

Verify HSRP status:

```cisco
show standby brief
```

Test connectivity to the virtual gateway:

```bash
ping 10.0.10.1
```

### Failover Test

1. Confirm that R1 is Active and R2 is Standby.
2. Shut down R1's G0/0 interface:

```cisco
interface g0/0
 shutdown
```

3. Check the HSRP status on R2.
4. R2 should transition to Active and take responsibility for the virtual gateway.
5. Test connectivity again.

Restore R1 when finished:

```cisco
interface g0/0
 no shutdown
```

With its higher priority and preemption enabled, R1 should reclaim the Active role after recovery.

## Key Concepts

- Gateway redundancy
- HSRP operation
- Active and Standby router roles
- Virtual IP addresses
- HSRP priorities
- Preemption
- First-hop redundancy
- Network availability and failover

---

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS CLI
- VLANs
- IEEE 802.1Q
- Router-on-a-Stick
- Inter-VLAN Routing
- HSRP Version 2

## Learning Goals

These labs demonstrate practical knowledge of:

1. Designing and segmenting LAN networks.
2. Configuring Cisco switches and routers.
3. Establishing communication between VLANs.
4. Implementing gateway redundancy.
5. Verifying network configurations and testing failover.

## Project Status

- [x] Lab 01 – VLANs and Inter-VLAN Routing
- [x] Lab 02 – HSRP Gateway Redundancy

More networking and infrastructure administration labs will be added as I continue developing my practical skills.

---

**Author:** Zakaria El Jarni  
**Field:** Digital Infrastructure and Network Administration
'''

script = f'''from pathlib import Path

# This script generates a README.md file for the Cisco networking labs.
README_CONTENT = {readme!r}

output_file = Path(__file__).resolve().parent / "README.md"
output_file.write_text(README_CONTENT, encoding="utf-8")

print(f"README created successfully: {{output_file}}")
'''

path = Path("/mnt/data/generate_readme.py")
path.write_text(script, encoding="utf-8")
print(f"Created: {path}")
