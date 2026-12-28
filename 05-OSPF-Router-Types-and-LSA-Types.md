# Chapter 05 — OSPF Router Types and Link-State Advertisement (LSA) Types

## 1. Overview

OSPF routers have different roles depending on the areas and routing domains to which they connect.

OSPF also uses Link-State Advertisements (LSAs) to describe network topology and advertise routing information. LSAs are stored in the Link-State Database (LSDB) and are carried inside Link-State Update (LSU) packets.

This chapter introduces the main OSPF router roles and LSA types. Detailed multi-area behavior and area restrictions are covered in the next chapter.

## 2. OSPF Router Types

### 2.1 Internal Router

An Internal Router has all its OSPF-enabled interfaces in the same area.

- It maintains an LSDB for that area.
- It runs the SPF calculation for its area.
- It may have multiple interfaces, but all of its OSPF interfaces belong to one area.

Example configuration:

```text
router ospf 1
 network 10.1.1.0 0.0.0.255 area 0
```

### 2.2 Area Border Router (ABR)

An ABR connects OSPF areas.

- It has interfaces in more than one OSPF area.
- In a conventional OSPF design, it connects a non-backbone area to Area 0.
- It maintains a separate LSDB for each area to which it belongs.
- It advertises inter-area reachability information between areas using Type 3 and, when required, Type 4 LSAs.

An ABR does not merge all area LSDBs into one database. Each area has its own LSDB.

### 2.3 Autonomous System Boundary Router (ASBR)

An ASBR injects routing information from outside the OSPF domain into OSPF.

Examples include routes learned from:

- Another routing protocol, such as EIGRP or BGP.
- Static routes.
- Connected routes, when redistributed.

The ASBR performs route redistribution into OSPF and normally originates Type 5 LSAs. Inside an NSSA, an ASBR originates Type 7 LSAs instead.

An ASBR does not have to connect directly to another autonomous system; it can redistribute routes from another source.

### 2.4 Backbone Router

A Backbone Router has at least one OSPF interface in Area 0.

A router can be:

- An Internal Router in Area 0.
- An ABR connected to Area 0 and another area.
- An ASBR that also has an interface in Area 0.

These roles are not mutually exclusive. One router can perform more than one role.

## 3. Link-State Advertisements (LSAs)

An LSA is a data structure that describes link-state or reachability information.

Important points:

- LSAs are carried inside LSU packets.
- LSAs are stored in the LSDB.
- Each LSA has identifying and control information, including Link State ID, Advertising Router, age, sequence number, and checksum.
- Different LSA types have different purposes and flooding scopes.

The following sections describe the main LSA types.

## 4. Type 1 — Router LSA

**Originated by:** Every OSPF router, for each area to which it belongs.

**Flooding scope:** Within the originating area.

**Purpose:** Describes the originating router's OSPF links and their characteristics.

A Router LSA can describe:

- Point-to-point links to other routers.
- Transit network connections.
- Stub networks.
- Link metrics (cost).
- Router capabilities and flags, including whether the router is an ABR or ASBR.

**Link State ID:** The Router ID of the originating router.

Type 1 LSAs are used by routers in the same area to build a consistent topology database and run SPF.

## 5. Type 2 — Network LSA

**Originated by:** The Designated Router (DR) on a multiaccess transit network.

**Flooding scope:** Within the originating area.

**Purpose:** Describes the routers attached to that transit network.

A Network LSA includes:

- The subnet mask for the network.
- The Router IDs of the routers attached to the segment, including the DR.

**Link State ID:** The interface IP address of the DR on that network.

A Type 2 LSA is not originated for every Ethernet interface. It is generated for an eligible transit network where a DR is elected.

## 6. Type 3 — Summary LSA (Network)

**Originated by:** An ABR.

**Flooding scope:** Between areas, subject to area rules.

**Purpose:** Advertises reachability to an IP network from one area into another area.

A Type 3 LSA describes a destination network and its associated metric. It allows routers in another area to learn inter-area routes.

**Link State ID:** The destination network address.

Important clarification: An ABR does not simply convert each Type 1 and Type 2 LSA into a Type 3 LSA. It originates Type 3 LSAs to advertise inter-area network reachability. Route summarization can be configured at an ABR.

Type 3 routes commonly appear as `O IA` in the routing table.

## 7. Type 4 — ASBR Summary LSA

**Originated by:** An ABR.

**Flooding scope:** Between areas.

**Purpose:** Advertises how routers in another area can reach an ASBR.

The Type 4 LSA identifies the ASBR and provides the inter-area cost to reach it. It is used with external route information when the ASBR is not in the local area.

**Link State ID:** The Router ID of the ASBR.

Type 4 LSAs are not needed to describe the external destination network itself; that information is carried by Type 5 LSAs.

## 8. Type 5 — AS External LSA

**Originated by:** An ASBR.

**Flooding scope:** Throughout the OSPF autonomous system, except areas that do not accept Type 5 LSAs, such as stub areas.

**Purpose:** Advertises routes redistributed into OSPF from external sources.

Type 5 LSAs describe external destination networks and their external metrics.

Two external metric types are commonly used:

- **E1:** The external metric plus the internal OSPF cost to reach the ASBR is considered.
- **E2:** The external metric is considered independently of the internal cost to reach the ASBR for the primary metric comparison. This is the common default on Cisco IOS.

Routing table codes:

- `O E1` — OSPF external type 1.
- `O E2` — OSPF external type 2.

## 9. Type 6 — Multicast OSPF LSA

Type 6 is associated with Multicast OSPF (MOSPF), an extension for multicast routing.

It is not used by standard OSPF unicast routing and is not supported by Cisco IOS OSPF implementations commonly used in enterprise labs.

## 10. Type 7 — NSSA External LSA

**Originated by:** An ASBR inside a Not-So-Stubby Area (NSSA).

**Flooding scope:** Within the NSSA.

**Purpose:** Allows an NSSA to contain an ASBR and advertise external routes without allowing Type 5 LSAs directly into the NSSA.

An ABR can translate Type 7 LSAs into Type 5 LSAs when advertising the external routes outside the NSSA, subject to translation rules and configuration.

Type 7 LSAs are associated with NSSA external routes. Cisco routing tables commonly show these as `O N1` or `O N2`.

NSSA behavior and the translation process are covered in detail in the OSPF Area Types chapter.

## 11. LSA Summary Table

| LSA type | Name | Originator | Main purpose |
|---|---|---|---|
| Type 1 | Router LSA | Every router | Describes router links within an area. |
| Type 2 | Network LSA | DR | Describes routers attached to a transit network. |
| Type 3 | Summary LSA | ABR | Advertises inter-area network reachability. |
| Type 4 | ASBR Summary LSA | ABR | Advertises how to reach an ASBR in another area. |
| Type 5 | AS External LSA | ASBR | Advertises external routes throughout eligible areas. |
| Type 6 | MOSPF LSA | MOSPF | Multicast OSPF information; not used by standard unicast OSPF. |
| Type 7 | NSSA External LSA | NSSA ASBR | Advertises external routes inside an NSSA. |

## 12. Interpreting the OSPF Database

Use the following command to inspect the LSDB:

```text
show ip ospf database
```

The output is organized by LSA category and area. Common headings include:

- Router Link States — Type 1.
- Net Link States — Type 2.
- Summary Net Link States — Type 3.
- Summary ASB Link States — Type 4.
- Type-5 AS External Link States — Type 5.
- Type-7 AS External Link States — Type 7, when applicable.

Important fields:

| Field | Meaning |
|---|---|
| Link ID | Identifies the LSA according to its type. |
| ADV Router | Router ID of the LSA originator. |
| Age | Time elapsed since the LSA was originated or refreshed. |
| Seq# | Sequence number used to identify newer LSA instances. |
| Checksum | Used to detect corruption of the LSA. |
| Link count | Number of links described in a Type 1 Router LSA. |

### 12.1 Link Count

The Link count field is shown for Router LSAs.

It represents the number of link descriptions in that Router LSA. It is not a count of all physical cables in the entire OSPF network. The way links are represented depends on the OSPF network type and topology.

## 13. Cisco Verification Commands

```text
show ip ospf
show ip ospf neighbor
show ip ospf database
show ip ospf database router
show ip ospf database network
show ip route ospf
```

Use the detailed database commands to inspect individual LSAs and their fields.

## 14. Key Takeaways

- Internal Routers have all OSPF interfaces in one area.
- ABRs connect OSPF areas and maintain a separate LSDB for each area.
- ASBRs redistribute external routing information into OSPF.
- Backbone Routers have at least one OSPF interface in Area 0.
- Type 1 and Type 2 LSAs describe intra-area topology.
- Type 3 and Type 4 LSAs support inter-area reachability.
- Type 5 LSAs advertise external routes.
- Type 7 LSAs advertise external routes inside an NSSA.
- LSAs are carried inside LSU packets and stored in the LSDB.

## 15. What Comes Next

**Chapter 06 — OSPF Area Types and Multi-Area Design**

The next chapter builds on ABRs and LSA behavior to explain Area 0, Standard Areas, Stub Areas, Totally Stubby Areas, NSSA, and Totally NSSA, including the LSA restrictions and default-route behavior of each area type.
