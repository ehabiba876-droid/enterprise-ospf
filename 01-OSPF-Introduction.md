# Chapter 01: OSPF Introduction

## 1. What is OSPF?

**OSPF (Open Shortest Path First)** is an open-standard, Link-State Interior Gateway Protocol (IGP) used to exchange routing information between routers within an Autonomous System (AS).

OSPF allows routers to discover network topology, exchange information about their connected links, build a common view of the network, and calculate the best paths to reach different destinations.

### 1.1 Open Standard

OSPF is an **Open Standard** routing protocol. Its specifications are publicly documented and maintained by the Internet Engineering Task Force (IETF).

- Its operation is not restricted to a single vendor.
- Different vendors can implement OSPF.
- Routers from different manufacturers can communicate using OSPF when they follow compatible protocol specifications and configurations.

For example, a Cisco router can establish an OSPF neighbor relationship with a router from another vendor.

### 1.2 Link-State Routing Protocol

OSPF is classified as a **Link-State Routing Protocol**. Link-State describes how routers collect and exchange information about the state of their links and the network topology.

Each OSPF router gathers information about its directly connected links, such as:

- Connected networks and subnets.
- Interface states.
- IP addressing information.
- Link characteristics used in path calculation.

Routers distribute this information using **Link-State Advertisements (LSAs)**. Each router stores received topology information in a **Link-State Database (LSDB)**.

Routers within the same OSPF area maintain a synchronized view of that area's topology. Each router then runs the **Shortest Path First (SPF) algorithm**, also known as Dijkstra's algorithm, to calculate the shortest paths to available destinations. The results are used to build the routing table.

| Component | Purpose |
|---|---|
| LSDB | Stores OSPF topology information. |
| SPF Algorithm | Calculates shortest paths using the LSDB. |
| Routing Table | Stores selected routes used to forward packets. |

The process can be summarized as follows:

1. Routers discover their neighbors.
2. Routers exchange topology information through LSAs.
3. Each router builds its LSDB.
4. The SPF algorithm calculates the best paths.
5. The router installs selected routes in its routing table.

### 1.3 Routing Protocol and IGP

A routing protocol allows routers to exchange routing information and learn how to reach remote networks.

OSPF is an **Interior Gateway Protocol (IGP)**. It is designed to exchange routing information within a single **Autonomous System (AS)**: a collection of IP networks and routers managed under a common administrative routing policy.

OSPF is commonly used in enterprise networks because it supports scalable network designs, fast convergence, and hierarchical routing.

---

## 2. Partial Triggered Updates Using LSAs

One important characteristic of OSPF is that it uses **Link-State Advertisements (LSAs)** to distribute network topology information.

Instead of periodically sending the entire routing table to its neighbors, OSPF distributes information about link states and topology changes.

### 2.1 What Happens When OSPF Starts?

When OSPF starts on a router, it begins discovering neighboring routers and establishing OSPF relationships.

After neighbor relationships are established, routers exchange their link-state information to build and synchronize their LSDBs. This initial synchronization allows routers to learn the topology of the OSPF area.

### 2.2 What Happens When a Network Change Occurs?

Consider a network in which three routers are running OSPF.

If a link connected to R1 goes down, R1 detects the change and generates updated link-state information. R1 then floods the relevant LSA to its OSPF neighbors.

The receiving routers process the updated information and propagate it through the OSPF area according to the flooding rules.

Each affected router updates its LSDB and runs the SPF algorithm when necessary to recalculate the best paths.

This is called a **Triggered Update** because the topology change triggers the advertisement.

### 2.3 Why Are These Updates Called Partial?

OSPF does not send its complete routing table every time a topology change occurs. Instead, it advertises the relevant changed link-state information.

This reduces unnecessary routing information exchange compared with protocols that periodically send complete routing updates.

During initial database synchronization, however, routers exchange the necessary database information to ensure that their LSDBs are synchronized.

### 2.4 LSA Structure

An LSA consists of two main parts:

**1. LSA Header**

The header contains information used to identify and manage the advertisement, including:

- LS Age.
- Options.
- LS Type.
- Link State ID.
- Advertising Router.
- LS Sequence Number.
- LS Checksum.
- Length.

**2. LSA Body**

The body contains the actual link-state information. Its structure and contents depend on the **LSA Type**.

Different LSA types describe different kinds of topology and routing information. The detailed LSA types will be discussed in the dedicated LSAs and LSDB chapter.

### 2.5 LSA vs. LSU

It is essential not to confuse an LSA with an LSU:

- **LSA (Link-State Advertisement):** A data structure that contains link-state information.
- **LSU (Link-State Update):** An OSPF packet used to carry and distribute one or more LSAs.

An LSA is not an OSPF packet by itself; it is carried inside an LSU packet. An LSU can contain one LSA or multiple LSAs.

---

## 3. OSPF Updates and Multicast Addresses

OSPF uses multicast addresses to distribute protocol information efficiently. Instead of sending separate copies of an update to every router, multicast allows a router to send one packet to a specific group of OSPF routers.

OSPFv2 uses two important IPv4 multicast addresses:

### 3.1 224.0.0.5 – AllSPFRouters

This multicast address is used to reach all OSPF routers on the local network segment. It is known as **AllSPFRouters**.

All OSPF routers on the segment listen to this multicast address.

### 3.2 224.0.0.6 – AllDRouters

This multicast address is used to reach the Designated Router (DR) and Backup Designated Router (BDR). It is known as **AllDRouters**.

On a Broadcast network, routers that are not DR or BDR (DROthers) use this address when sending certain OSPF updates to the DR and BDR.

### 3.3 How Are These Addresses Used on a Broadcast Network?

Consider a shared Ethernet network containing:

- R1: DR
- R2: BDR
- R3: DROther
- R4: DROther

When R3 needs to send an LSU containing an LSA:

1. R3 sends the LSU to 224.0.0.6.
2. The DR and BDR receive the update.
3. The DR floods the relevant information to the other OSPF routers using 224.0.0.5.
4. The routers process the received LSAs and update their LSDBs when appropriate.

This mechanism helps control unnecessary OSPF update traffic on multi-access networks.

The DR/BDR election and their responsibilities will be explained in a dedicated chapter.

### 3.4 Does OSPF Always Use Multicast?

No. OSPF packet delivery behavior depends on the OSPF network type and communication requirements.

- On Broadcast networks, OSPF commonly uses 224.0.0.5 and 224.0.0.6.
- On Point-to-Point networks, OSPF commonly uses 224.0.0.5.
- In some network types and situations, OSPF uses unicast communication.

Therefore, it is incorrect to assume that every OSPF update is always sent using the same multicast address.

---

## 4. LSA Refresh Every 30 Minutes

OSPF does not continuously retransmit its complete topology database. Instead, it uses LSA aging and refresh mechanisms to maintain the validity of link-state information.

In common OSPF implementations, the default LSA refresh interval is:

**LSRefreshTime = 1800 seconds = 30 minutes**

A router periodically refreshes its self-originated LSAs to ensure that the information remains valid in the OSPF domain.

### 4.1 Why Is LSA Refresh Necessary?

OSPF uses LSA aging to identify outdated information. Without periodic refresh, an LSA could eventually reach its maximum age and be removed from the LSDB.

Refreshing self-originated LSAs allows the router to maintain its advertisements while the corresponding information remains valid.

### 4.2 Important Note

The 30-minute refresh interval does not mean that OSPF sends the complete routing table or the entire LSDB every 30 minutes. It refers to the refresh of self-originated LSAs.

When a topology change occurs, the router can originate updated LSAs without waiting for the periodic refresh interval.

---

## 5. LSA Expiration and MaxAge

Each LSA contains a field called **LS Age**, which represents the age of the LSA in seconds.

The maximum age of an LSA in OSPF is:

**MaxAge = 3600 seconds = 60 minutes**

If an LSA reaches MaxAge, it is considered too old to remain valid.

### 5.1 What Happens When an LSA Reaches MaxAge?

1. It is treated as an expired advertisement.
2. The router floods the MaxAge LSA so that other routers can remove the corresponding information.
3. The LSA is removed from the LSDB after the required flooding and processing.

This prevents outdated topology information from remaining indefinitely in the database.

### 5.2 Refresh vs. Expiration

| Parameter | Default Value | Purpose |
|---|---:|---|
| LSA Refresh Time | 1800 seconds (30 minutes) | Refreshes self-originated LSAs. |
| LSA MaxAge | 3600 seconds (60 minutes) | Maximum permitted LSA age. |

The refresh interval is shorter than MaxAge, allowing valid self-originated LSAs to be refreshed before they expire.

**Important:** LSA aging is not the same as OSPF neighbor dead timers. Neighbor timers are separate mechanisms used to detect whether an OSPF neighbor is still reachable.

---

## 6. OSPF Routing Table Symbol and LSA Types

After OSPF calculates the best paths, selected OSPF routes can be installed in the routing table.

On Cisco routers, the main routing table code for an intra-area OSPF route is:

**O = OSPF**

Example:

```text
O    192.168.2.0/24 [110/2] via 10.0.12.2, 00:00:15, GigabitEthernet0/0
```

The letter `O` identifies the route as an OSPF-learned route.

The routing table can also display additional OSPF route codes depending on the route's origin and type.

| Code | Meaning |
|---|---|
| O | Intra-area OSPF route |
| O IA | Inter-area OSPF route |
| O E1 | OSPF External Type 1 route |
| O E2 | OSPF External Type 2 route |
| O N1 | OSPF NSSA External Type 1 route |
| O N2 | OSPF NSSA External Type 2 route |

The detailed differences between these route types will be covered in the OSPF Areas and Route Selection chapters.

### 6.1 Common OSPF LSA Types

OSPF uses different LSA types to represent different kinds of routing and topology information.

The following are six important LSA types commonly encountered in OSPFv2:

| LSA Type | Name |
|---|---|
| Type 1 | Router LSA |
| Type 2 | Network LSA |
| Type 3 | Summary LSA |
| Type 4 | ASBR Summary LSA |
| Type 5 | AS External LSA |
| Type 7 | NSSA External LSA |

Each type has a different purpose and flooding scope. Their structures, functions, and relationships with OSPF areas will be discussed in detail in the dedicated LSAs and LSDB chapter.

**Note:** LSA Types and routing table codes are two different concepts. For example, Type 5 is an LSA type, while O E2 is a routing table code.

---

## 7. Administrative Distance (AD) = 110

Administrative Distance (AD) is a value used by Cisco routers to determine the trustworthiness of routing information learned from different routing sources.

When a router learns the same destination through multiple routing protocols, it can use Administrative Distance to select the preferred routing source.

A lower Administrative Distance is preferred over a higher one.

The default Cisco Administrative Distance for OSPF is:

**OSPF AD = 110**

For example:

- Connected routes have an AD of 0.
- Static routes commonly have an AD of 1.
- EIGRP internal routes commonly have an AD of 90.
- OSPF routes have an AD of 110.
- RIP routes have an AD of 120.

Therefore, if a Cisco router learns the same destination through OSPF and RIP, the OSPF route is normally preferred because its AD is lower.

### 7.1 AD vs. Metric

Administrative Distance and Metric are not the same:

- **Administrative Distance:** Determines which routing source is preferred when multiple sources provide a route to the same destination.
- **Metric:** Determines which path is preferred within a particular routing protocol.

OSPF uses Cost as its metric.

---

## 8. OSPF Metric = Cost

OSPF uses a metric called **Cost** to calculate the best path to a destination.

The path with the lowest total OSPF cost is preferred. The cost of a path is calculated by adding the costs of the outgoing interfaces along that path.

### 8.1 OSPF Cost Formula

The commonly used Cisco OSPF cost formula is:

\[
\text{OSPF Cost} =
\frac{\text{Reference Bandwidth}}{\text{Interface Bandwidth}}
\]

The traditional default Cisco reference bandwidth is **100 Mbps**.

When bandwidth is expressed in bits per second:

\[
\text{Cost} =
\frac{10^8}{\text{Interface Bandwidth in bps}}
\]

For example:

| Interface Bandwidth | Calculated Cost |
|---|---:|
| 100 Mbps | 1 |
| 10 Mbps | 10 |
| 1 Mbps | 100 |

A higher interface bandwidth generally produces a lower OSPF cost when the reference bandwidth remains unchanged.

**Important:** The reference bandwidth must be configured consistently across routers in the OSPF domain to make cost calculations meaningful.

### 8.2 Example: T1 Serial Interface

A T1 serial connection has a bandwidth of approximately:

**1.544 Mbps = 1544 Kbps**

Using the default 100 Mbps reference bandwidth:

\[
\text{Cost} =
\frac{100}{1.544}
\approx 64.77
\]

The resulting cost is represented using the platform's integer cost calculation. A common Cisco example produces a cost of approximately 64. The exact behavior should be verified on the target platform and IOS version.

### 8.3 Three Ways to Influence OSPF Cost on Cisco Routers

#### Method 1: Manually Configure OSPF Cost

Use `ip ospf cost` under the interface configuration:

```text
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip ospf cost 20
```

This manually assigns an OSPF cost of 20 to the interface. It overrides the cost calculated from the reference bandwidth and interface bandwidth.

#### Method 2: Change the Interface Bandwidth Value

Use the `bandwidth` command under the interface configuration:

```text
Router(config)# interface Serial0/0/0
Router(config-if)# bandwidth 1544
```

The value is expressed in Kbps. This changes the interface bandwidth value used by routing protocols and other features.

**Important:** The `bandwidth` command does not physically change the interface speed or actual link capacity. It changes the configured bandwidth value used by the router.

#### Method 3: Change the Reference Bandwidth

Use `auto-cost reference-bandwidth` under the OSPF routing process:

```text
Router(config)# router ospf 1
Router(config-router)# auto-cost reference-bandwidth 1000
```

This changes the reference bandwidth to 1000 Mbps.

The reference bandwidth should be configured consistently on all routers participating in the OSPF domain. This is particularly important in modern networks that use high-speed interfaces such as 1 Gbps, 10 Gbps, and higher.

### 8.4 Important Cost Considerations

- OSPF selects the path with the lowest total cost.
- The total path cost is the sum of the outgoing interface costs along the path.
- The default Cisco reference bandwidth of 100 Mbps can cause multiple high-speed interfaces to have the same cost.
- Increasing the reference bandwidth allows OSPF to differentiate between higher-speed interfaces.
- The minimum OSPF interface cost is 1 in common Cisco implementations.

---

## 9. Maximum Hop Count Is Undefined

Unlike RIP, OSPF does not use hop count as its routing metric.

OSPF calculates the best path using the total accumulated interface cost. Therefore, OSPF does not have a fixed maximum hop-count limit comparable to RIP's maximum of 15 hops.

A route is selected based on its total cost and other OSPF routing rules, not simply on the number of routers crossed.

This makes OSPF suitable for larger and more complex network topologies.

**Important:** This does not mean that OSPF has unlimited network scalability. Practical scalability still depends on network design, router resources, topology size, and configuration.

---

## 10. Equal-Cost Load Balancing (ECMP)

OSPF supports **Equal-Cost Multi-Path (ECMP)**.

ECMP allows a router to install multiple routes to the same destination when those routes have equal total OSPF cost.

Instead of selecting only one path, the router can use multiple equal-cost paths for traffic forwarding.

### 10.1 Example

Consider a router that has two possible paths to reach the same destination network:

- Path 1: Total OSPF Cost = 20
- Path 2: Total OSPF Cost = 20

Since both paths have the same total cost, OSPF can install both paths in the routing table.

The router can then distribute traffic across the available paths according to the platform's forwarding behavior.

### 10.2 Maximum Number of Paths

On many traditional Cisco IOS configurations:

- The common default maximum number of equal-cost paths is 4.
- Some Cisco platforms and software versions support up to 16 or more paths.

The actual supported maximum depends on the router platform and software version.

### 10.3 Configure Maximum Paths

The `maximum-paths` command is configured under the OSPF routing process:

```text
Router(config)# router ospf 1
Router(config-router)# maximum-paths 8
```

This allows up to eight equal-cost paths, provided the platform supports that value and the routes satisfy OSPF's path-selection rules.

**Note:** ECMP is different from unequal-cost load balancing. OSPF's standard path selection uses equal-cost paths.

---

## 11. Hierarchical Network Design

OSPF supports hierarchical network design through the use of **Areas**.

An OSPF network can be divided into multiple areas instead of operating as one large routing domain. This design helps improve scalability and control the distribution of routing information.

### 11.1 Why Use Areas?

In a large enterprise network, having every router maintain detailed information about the entire network can increase resource requirements and routing complexity.

Dividing the network into areas helps organize the topology and limit the scope of certain OSPF operations.

Benefits include:

- Better network organization.
- Reduced LSDB size in certain area designs.
- More controlled LSA flooding.
- Improved scalability.
- Easier network administration and troubleshooting.

### 11.2 Backbone Area 0

OSPF uses a special area called the **Backbone Area (Area 0)**.

In a conventional multi-area OSPF design, other areas connect to Area 0 through Area Border Routers (ABRs).

Area 0 provides the backbone for inter-area routing.

### 11.3 Area Border Router (ABR)

An ABR is a router that connects one OSPF area to another.

It maintains separate LSDB information for its attached areas and participates in inter-area routing.

The detailed area types, ABR roles, and LSA behavior will be discussed in the OSPF Areas chapter.

---

## 12. Classless Routing Protocol

OSPF is a **Classless Routing Protocol**.

This means it supports modern IP addressing methods without relying on the old classful network boundaries.

OSPF supports:

- Classless Inter-Domain Routing (CIDR).
- Variable Length Subnet Masking (VLSM).
- Different subnet masks within the same major network.

### 12.1 CIDR

CIDR allows networks to be represented using prefix notation:

```text
192.168.1.0/24
192.168.2.0/26
10.0.0.0/16
```

The prefix length specifies how many bits belong to the network portion of the address.

### 12.2 VLSM

VLSM allows an organization to use different subnet sizes based on its requirements.

For example, one network may use a `/24` subnet while another uses a `/27` subnet.

OSPF carries the network prefix information required to support these different subnet sizes.

### 12.3 Why Is This Important?

Classless routing provides more flexibility in IP addressing and helps organizations use address space efficiently.

OSPF does not depend on traditional class A, B, and C boundaries and does not perform classful automatic summarization like older classful routing protocols.

---

## 13. OSPF Authentication

OSPF supports authentication to help protect routing information exchange between routers.

Authentication helps ensure that OSPF messages are accepted only when participating routers use compatible authentication settings and credentials. This provides an additional layer of protection against unauthorized OSPF participation.

### 13.1 Why Is Authentication Important?

Without suitable authentication and network protection, an unauthorized device may attempt to participate in OSPF or send misleading routing information.

Authentication helps reduce this risk by requiring compatible authentication settings on OSPF-speaking interfaces.

### 13.2 Common OSPFv2 Authentication Methods

Traditional Cisco OSPFv2 implementations commonly support the following methods:

**1. Null Authentication**

No authentication is configured.

**2. Simple Password Authentication**

A shared password is configured on the OSPF interface.

Example:

```text
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip ospf authentication
Router(config-if)# ip ospf authentication-key <password>
```

This is simple to configure, but the password is not protected against exposure in the same way as stronger cryptographic authentication methods.

**3. Message-Digest Authentication (MD5)**

A shared key is used to generate a message digest for authentication.

Example:

```text
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip ospf authentication message-digest
Router(config-if)# ip ospf message-digest-key 1 md5 <key>
```

The neighboring router must have compatible authentication configuration.

### 13.3 Important Security Considerations

- Authentication settings must match between neighboring routers.
- A mismatch can prevent OSPF neighbor relationships from forming.
- Simple password authentication is not recommended for modern security-sensitive deployments.
- MD5 is a legacy mechanism and should not automatically be treated as a modern cryptographic security recommendation.
- Stronger cryptographic authentication options may be available depending on the platform and software version.
- Authentication configuration differs between OSPFv2 and OSPFv3 implementations.

For production environments, use the strongest authentication method supported by the platform and approved by the organization's security policy.

---

# Chapter 01 Summary

OSPF is an open-standard Link-State Interior Gateway Protocol designed to provide dynamic routing within an Autonomous System.

It operates by discovering neighbors, exchanging LSAs, building an LSDB, and running the SPF algorithm to calculate the best paths.

Its main characteristics include:

1. Open-standard, multi-vendor protocol.
2. Link-State routing architecture.
3. Triggered topology updates using LSAs.
4. Multicast communication using 224.0.0.5 and 224.0.0.6 where applicable.
5. LSA refresh and aging mechanisms.
6. OSPF routing table identification using route codes such as O and O IA.
7. Cisco default Administrative Distance of 110.
8. Cost-based path selection.
9. No fixed maximum hop-count limit like RIP.
10. Equal-Cost Multi-Path (ECMP) support.
11. Hierarchical network design using Areas.
12. Classless routing support, including CIDR and VLSM.
13. Authentication support.

## Key Values to Remember

| Parameter | Value |
|---|---:|
| OSPF Cisco Default Administrative Distance | 110 |
| Traditional Cisco Reference Bandwidth | 100 Mbps |
| LSA Refresh Time | 1800 seconds (30 minutes) |
| LSA MaxAge | 3600 seconds (60 minutes) |
| AllSPFRouters Multicast | 224.0.0.5 |
| AllDRouters Multicast | 224.0.0.6 |
| Common Cisco Default Maximum Paths | 4 |
| Common Cisco OSPF Cost Formula | Reference Bandwidth / Interface Bandwidth |

---

## What Comes Next?

After understanding the general characteristics of OSPF, the next chapter will explore its internal operation and architecture.

**Chapter 02: OSPF Architecture**

The following topics will be covered:

- OSPF Process and Router ID.
- Neighbor Discovery.
- Hello Protocol.
- Neighbor States.
- Adjacency Formation.
- LSDB Synchronization.
- SPF Calculation.
- OSPF Convergence.

The practical implementation will then begin with a basic Single-Area OSPF topology in GNS3, using Cisco routers to verify neighbor formation, routing table installation, and end-to-end connectivity.
