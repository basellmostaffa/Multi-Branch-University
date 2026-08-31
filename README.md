# University Multi-Branch Network

A two-branch enterprise network built in Cisco Packet Tracer, connecting 
university campuses in Egypt and Saudi Arabia over a WAN link — with VLAN 
segmentation, inter-VLAN routing, OSPF, and ACL-based security.

![Topology](screenshots/topology.png)

---

## What it demonstrates

- **OSPF routing** across a WAN link between two branch routers
- **VLAN segmentation** — five VLANs per branch, isolating user groups
- **Inter-VLAN routing** via router-on-a-stick (802.1Q subinterfaces)
- **ACL-based security** controlling traffic between segments
- **Structured IP addressing** — a consistent, scalable scheme across branches

---

## Architecture
    Egypt (R1-EGY)              Saudi Arabia (R2-KSA)
    172.16.0.1  ←———— WAN 172.16.0.0/30 ————→  172.16.0.2
         │                              │
  Core Switch                     Core Switch
         │                              │

┌─────────┼─────────┐ ┌─────────┼─────────┐
VLAN 10 VLAN 20 VLAN 30 ... VLAN 10 VLAN 20 VLAN 30 ...


---

## VLAN Design

The same VLAN scheme is applied at both branches — only the third octet 
changes, keeping the design consistent and easy to scale.

| VLAN | Purpose | Egypt Subnet | KSA Subnet |
|------|---------|--------------|------------|
| 10 | Students | 192.168.10.0/24 | 192.168.110.0/24 |
| 20 | Faculty | 192.168.20.0/24 | 192.168.120.0/24 |
| 30 | Admin | 192.168.30.0/24 | 192.168.130.0/24 |
| 40 | Servers | 192.168.40.0/24 | 192.168.140.0/24 |
| 99 | Management | 192.168.99.0/24 | 192.168.199.0/24 |

**WAN link:** 172.16.0.0/30 between R1-EGY (.1) and R2-KSA (.2)

---

## Inter-VLAN Routing

Each branch router uses 802.1Q subinterfaces (router-on-a-stick) to route 
between VLANs on a single physical link:

GigabitEthernet0/1.10 → 192.168.10.1 (Students)
GigabitEthernet0/1.20 → 192.168.20.1 (Faculty)
GigabitEthernet0/1.30 → 192.168.30.1 (Admin)
GigabitEthernet0/1.40 → 192.168.40.1 (Servers)
GigabitEthernet0/1.99 → 192.168.99.1 (Management)


---

## Verification

Inter-branch connectivity — ping from a Student host in Egypt to a host 
in the KSA branch:

![Ping test](screenshots/ping-test.png)

The `TTL=126` in the reply confirms the packet traversed two routers 
(128 − 2) between branches — proof that OSPF is routing traffic across 
the WAN correctly, not resolving locally.

---

## Files

| File | Description |
|------|-------------|
| `uni Project.pkt` | The Packet Tracer simulation |
| `screenshots/` | Topology and verification captures |

---

## Skills applied

`OSPF` · `VLANs` · `Inter-VLAN Routing` · `802.1Q` · `ACLs` · 
`Subnetting` · `WAN` · `Cisco IOS`

---

**Basel Mostafa** · [LinkedIn](https://linkedin.com/in/baselmostafa)
