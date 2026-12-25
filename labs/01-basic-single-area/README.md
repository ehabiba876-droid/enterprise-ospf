# Single-Area OSPF Network Implementation (Cisco Packet Tracer)

## 📌 Project Overview

This project demonstrates the design, configuration, and verification of a **Single-Area OSPF (Area 0)** routing topology using Cisco Packet Tracer.

The network interconnects four distinct Local Area Networks (LANs) across four Cisco routers arranged in a redundant ring topology, allowing automatic failover and Equal-Cost Multi-Path (ECMP) load balancing when equal-cost paths are available.

## 🌐 Network Topology

![Network Topology](images/Screenshot%202026-12-25%20020129.png)

---

## 🛠️ Devices & Technologies Used

- **Routers:** 4x Cisco 2911 (`R0`, `R1`, `R2`, `R3`)
- **Switches:** 4x Cisco 2960-24TT
- **End Devices:** 4x PC-PT
- **Routing Protocol:** OSPFv2 (Single Area 0)
- **Optimization:** OSPF `passive-interface` configured on all LAN-facing interfaces.

---

## 🌐 IP Addressing Table

| Router | Interface | IP Address | Subnet Mask | Connected To |
| :--- | :--- | :--- | :--- | :--- |
| **R0** (Top-Left) | `Gig0/2` | `172.16.10.1` | `255.255.255.0` (/24) | Switch0 (LAN 1) |
| **R0** | `Gig0/0` | `192.168.1.1` | `255.255.255.252` (/30) | R1 (`Gig0/0`) |
| **R0** | `Gig0/1` | `192.168.4.1` | `255.255.255.252` (/30) | R2 (`Gig0/1`) |
| **R1** (Top-Right) | `Gig0/2` | `172.16.20.1` | `255.255.255.0` (/24) | Switch2 (LAN 2) |
| **R1** | `Gig0/0` | `192.168.1.2` | `255.255.255.252` (/30) | R0 (`Gig0/0`) |
| **R1** | `Gig0/1` | `192.168.2.1` | `255.255.255.252` (/30) | R3 (`Gig0/0`) |
| **R3** (Bottom-Right) | `Gig0/2` | `172.16.30.1` | `255.255.255.0` (/24) | Switch3 (LAN 3) |
| **R3** | `Gig0/0` | `192.168.2.2` | `255.255.255.252` (/30) | R1 (`Gig0/1`) |
| **R3** | `Gig0/1` | `192.168.3.2` | `255.255.255.252` (/30) | R2 (`Gig0/0`) |
| **R2** (Bottom-Left) | `Gig0/2` | `172.16.40.1` | `255.255.255.0` (/24) | Switch1 (LAN 4) |
| **R2** | `Gig0/0` | `192.168.3.1` | `255.255.255.252` (/30) | R3 (`Gig0/1`) |
| **R2** | `Gig0/1` | `192.168.4.2` | `255.255.255.252` (/30) | R0 (`Gig0/1`) |

---

## 💻 Router Configurations (CLI)

### Router 0 (`R0`)

```cisco
enable
configure terminal
hostname R0
no ip domain-lookup

interface Gig0/2
 ip address 172.16.10.1 255.255.255.0
 no shutdown
exit

interface Gig0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
exit

interface Gig0/1
 ip address 192.168.4.1 255.255.255.252
 no shutdown
exit

router ospf 1
 passive-interface Gig0/2
 network 172.16.10.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.3 area 0
 network 192.168.4.0 0.0.0.3 area 0
end
write memory
```

### Router 1 (`R1`)

```cisco
enable
configure terminal
hostname R1
no ip domain-lookup

interface Gig0/2
 ip address 172.16.20.1 255.255.255.0
 no shutdown
exit

interface Gig0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown
exit

interface Gig0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
exit

router ospf 1
 passive-interface Gig0/2
 network 172.16.20.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.3 area 0
 network 192.168.2.0 0.0.0.3 area 0
end
write memory
```

### Router 3 (`R3`)

```cisco
enable
configure terminal
hostname R3
no ip domain-lookup

interface Gig0/2
 ip address 172.16.30.1 255.255.255.0
 no shutdown
exit

interface Gig0/0
 ip address 192.168.2.2 255.255.255.252
 no shutdown
exit

interface Gig0/1
 ip address 192.168.3.2 255.255.255.252
 no shutdown
exit

router ospf 1
 passive-interface Gig0/2
 network 172.16.30.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.3 area 0
 network 192.168.3.0 0.0.0.3 area 0
end
write memory
```

### Router 2 (`R2`)

```cisco
enable
configure terminal
hostname R2
no ip domain-lookup

interface Gig0/2
 ip address 172.16.40.1 255.255.255.0
 no shutdown
exit

interface Gig0/0
 ip address 192.168.3.1 255.255.255.252
 no shutdown
exit

interface Gig0/1
 ip address 192.168.4.2 255.255.255.252
 no shutdown
exit

router ospf 1
 passive-interface Gig0/2
 network 172.16.40.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.3 area 0
 network 192.168.4.0 0.0.0.3 area 0
end
write memory
```

---

## ✅ Verification & Testing

### 1. OSPF Neighbor Adjacencies, LSDB & Routing Table

- Confirmed `FULL` neighbor states on `R0` with directly connected neighbors `192.168.1.2` (R1) and `192.168.4.2` (R2) using `show ip ospf neighbor`.
- Verified the Link-State Database (Router & Network LSAs) using `show ip ospf database`.
- Verified dynamic OSPF route installation (`O`) and Equal-Cost Multi-Path (ECMP) routing to `172.16.30.0/24` through two equal-cost next hops using `show ip route`.

![OSPF Verification](images/Screenshot%202026-12-25%20020348.png)

### 2. End-to-End Connectivity (Ping Test)

Successfully verified full reachability from PC0 (`172.16.10.2`) to all remote LANs (`172.16.30.2`, `172.16.40.2`, and `172.16.20.2`) with **0% packet loss** after initial ARP resolution.

![Ping Test Results](images/Screenshot%202026-12-25%20020418.png)

---

## 🔄 Redundancy & Failover

The ring topology provides alternative paths between routers.

OSPF dynamically recalculates routes when a link fails, allowing traffic to use an available alternative path.

When multiple paths have the same OSPF cost, OSPF can install multiple next hops in the routing table to support ECMP.

---

## 🎯 Key Learning Outcomes

- Understanding Link-State Routing Protocols.
- Configuring and verifying OSPFv2.
- Understanding OSPF neighbor adjacency states.
- Exploring LSDB and routing table concepts.
- Implementing passive interfaces.
- Understanding routing redundancy and failover.
- Verifying end-to-end connectivity using ICMP.
- Understanding Equal-Cost Multi-Path (ECMP) routing.

## 🧰 Tools & Technologies

- Cisco Packet Tracer
- Cisco IOS
- OSPFv2
- IPv4 Subnetting
- Dynamic Routing

---

**Project:** Single-Area OSPF Network Implementation  
**Routing Domain:** Area 0  
**Status:** Successfully Implemented and Verified
