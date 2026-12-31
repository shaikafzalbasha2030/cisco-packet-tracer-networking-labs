# Office Multi-VLAN, DNS & Multi-Scope DHCP Lab

An end-to-end enterprise-style office network lab built and verified using **Cisco Packet Tracer** (switching, 802.1Q trunking, Inter-VLAN routing, DNS, and HTTP web services) and **Windows Server 2022** running inside **VMware Workstation** (centralized multi-scope DHCP).

---

## Lab Objectives

- Segment a multi-department office LAN (IT, HR, Sales, Finance, and Servers) using VLANs.
- Configure Router-on-a-Stick Inter-VLAN routing with 802.1Q trunking.
- Deploy internal DNS name resolution (`afzal.com`) and verify HTTP access from client PCs.
- Configure and activate centralized multi-scope DHCP pools on Windows Server 2022 for departmental subnets.
- Validate end-to-end connectivity using Cisco IOS verification commands and ICMP tests.

---

## Architecture & Technologies

| Component | Platform / Details |
| :--- | :--- |
| **Network Simulation** | Cisco Packet Tracer 9.0.1 (`office dhcp lan.pkt`) |
| **Routing & Switching** | Cisco 2911 Router (`Router4` / `R1`), Cisco 2960 Switches (`Switch0` / `sw1`, `Switch1`) |
| **Server Virtualization** | VMware Workstation — Windows Server 2022 (`win-hv7lvg7csvi.afzal.com`) |
| **Core Services** | 802.1Q Trunking, Inter-VLAN Routing, DNS, HTTP, Multi-Scope DHCP |

---

## IP Addressing & VLAN Design

### Cisco Packet Tracer Topology
- **Server VLAN (`VLAN 50`)**
  - Switch trunk interface: `Gig0/1` (`802.1q`, native VLAN `1`, allowed VLANs `10, 20, 50`)
  - Server access ports: `Fa0/21`, `Fa0/22`, `Fa0/23`
  - Router subinterfaces: `GigabitEthernet0/0.10`, `GigabitEthernet0/0.50`
  - **DNS-WEB Server:** `10.10.50.11` (`A Record`: `afzal.com` → `10.10.50.11`)
  - **DHCP-SRV:** `10.10.50.10`
- **Departmental Segments:** IT Department, HR Department, Sales Department, Finance Department

### Windows Server 2022 DHCP Scopes (`IPv4`)
All five scopes are configured and active on `win-hv7lvg7csvi.afzal.com`:

| Scope / Subnet | Description | Status |
| :--- | :--- | :--- |
| `192.168.40.0` | Servers-DC-Subnet | Active |
| `192.168.10.0` | IT Department | Active |
| `192.168.10.64` | Sales | Active |
| `192.168.10.128` | HR | Active |
| `192.168.10.192` | Finance | Active |

---

## Verification & Proof

### 1. Full Topology
Multi-department office topology separating IT, HR, Sales, Finance, and the dedicated Server zone.

![Full Topology](images/Full%20Topology.png)

### 2. Switch Trunk & MAC Table Verification (`sw1`)
Confirmed `Gig0/1` is actively trunking (`802.1q`) for VLANs `10, 20, 50` and dynamically learning MAC addresses across VLANs.
```text
sw1#show interfaces trunk
sw1#show mac address-table dynamic
