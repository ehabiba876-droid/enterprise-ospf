# Chapter 03 — OSPF Packet Types and Neighbor Adjacency

## 1. Overview

OSPF routers use five packet types to discover neighbors, establish adjacencies, synchronize Link-State Databases (LSDBs), and distribute link-state information.

A **neighbor** is an OSPF router discovered through Hello packets. An **adjacency** is a relationship between routers that exchange and synchronize LSDB information.

Not every neighbor becomes fully adjacent. The required adjacency relationships depend on the OSPF network type and, on multiaccess networks, the DR/BDR election.

## 2. The Five OSPF Packet Types

| Type | Packet name | Main purpose |
|---|---|---|
| 1 | Hello | Discover and maintain neighbors; elect DR/BDR where applicable. |
| 2 | Database Description (DBD/DD) | Summarize LSDB contents during database synchronization. |
| 3 | Link-State Request (LSR) | Request specific LSAs that are missing or newer. |
| 4 | Link-State Update (LSU) | Carry one or more LSAs. |
| 5 | Link-State Acknowledgment (LSAck) | Acknowledge received LSAs reliably. |

OSPF runs directly over IP using IP protocol number **89**. It does not use TCP or UDP.

## 3. Type 1 — Hello Packet

Hello packets are sent periodically through OSPF-enabled interfaces. They are used to:

- Discover OSPF routers on a shared network.
- Establish and maintain neighbor relationships.
- Confirm bidirectional communication.
- Advertise parameters that must be compatible.
- Support DR/BDR election on network types that use it.

Common multicast destinations include:

- `224.0.0.5` — AllSPFRouters.
- `224.0.0.6` — AllDRouters, used on multiaccess networks to reach the DR and BDR.

Hello packets contain information such as Router ID, Area ID, Hello and Dead intervals, options, interface priority, DR/BDR information, and the list of neighbors heard on the segment.

### 3.1 Important Neighbor Compatibility Checks

Common causes of neighbor formation problems include:

- Area ID mismatch.
- Hello or Dead interval mismatch.
- Authentication mismatch.
- Incompatible area options, such as stub-area settings.
- Incorrect subnet or network configuration for the network type.
- Duplicate Router IDs.

MTU is particularly important during database synchronization. An MTU mismatch may allow routers to discover each other but prevent them from completing adjacency formation.

## 4. OSPF Neighbor States

OSPF uses the following states to describe neighbor and adjacency formation.

| State | Meaning |
|---|---|
| Down | No valid Hello has been received recently. |
| Init | A Hello was received, but the local Router ID is not yet listed in the neighbor's Hello. |
| 2-Way | The local Router ID appears in the neighbor's Hello, confirming bidirectional communication. |
| ExStart | Routers negotiate the master/slave roles and initial sequence numbers for DBD exchange. |
| Exchange | Routers exchange DBD packets containing summaries of their LSDBs. |
| Loading | Routers request missing or newer LSAs using LSR packets and receive them in LSU packets. |
| Full | Relevant LSDB information is synchronized and the adjacency is fully established. |

Normal progression toward a full adjacency:

`Down → Init → 2-Way → ExStart → Exchange → Loading → Full`

A router can remain in **2-Way** when a full adjacency is not required. This is normal between DROther routers on a broadcast network.

## 5. Neighbor Relationship vs. Full Adjacency

- **Neighbor relationship:** Two routers have discovered each other and confirmed bidirectional communication.
- **Full adjacency:** The routers have completed the required LSDB synchronization.

On a point-to-point network, the two routers normally form a Full adjacency.

On a broadcast Ethernet segment, DROther routers normally form Full adjacencies with the DR and BDR, but remain 2-Way with other DROther routers.

## 6. Type 2 — Database Description (DBD) Packet

DBD packets are exchanged during the Exchange state.

They contain summaries of the LSAs in a router's LSDB, not the complete contents of every LSA. Each router compares the summaries with its own database to identify missing or newer information.

During ExStart, routers negotiate master/slave roles for the DBD exchange. The router with the higher Router ID becomes the master.

## 7. Type 3 — Link-State Request (LSR) Packet

After comparing DBD information, a router may discover that it needs a particular LSA or a newer instance of an LSA.

It sends an LSR packet to request that specific link-state information from its neighbor.

## 8. Type 4 — Link-State Update (LSU) Packet

An LSU packet carries one or more LSAs.

Routers use LSU packets to deliver requested LSAs and to flood new or changed link-state information through the appropriate OSPF flooding scope.

An LSU is the packet that carries LSAs; an LSA is the actual link-state advertisement contained inside it.

## 9. Type 5 — Link-State Acknowledgment (LSAck) Packet

OSPF uses acknowledgments to provide reliable flooding of LSAs.

An LSAck packet acknowledges received link-state information. Depending on the network and exchange, acknowledgments may be explicit or delayed.

## 10. Hello and Dead Intervals

The **Hello interval** determines how frequently Hello packets are sent.

The **Dead interval** determines how long a router waits without receiving a Hello before declaring the neighbor Down.

Common Cisco defaults on many broadcast and point-to-point interfaces are:

- Hello interval: **10 seconds**
- Dead interval: **40 seconds**

These are common defaults, not universal values. The relevant timers must match between routers on the same OSPF segment.

Check timers:

```text
show ip ospf interface
show ip ospf interface GigabitEthernet0/0
```

Configure them under the interface when required:

```text
interface GigabitEthernet0/0
 ip ospf hello-interval 10
 ip ospf dead-interval 40
```

## 11. Database Synchronization — Putting the Packets Together

A simplified adjacency synchronization sequence is:

1. **Hello:** Routers discover each other and establish bidirectional communication.
2. **DBD:** Routers exchange summaries of their LSDB contents.
3. **LSR:** Each router requests missing or newer LSAs.
4. **LSU:** Neighbors send the requested LSAs.
5. **LSAck:** Routers acknowledge received LSAs.

When synchronization is complete, the adjacency reaches Full.

## 12. Cisco Verification and Troubleshooting

Useful commands:

```text
show ip ospf neighbor
show ip ospf interface
show ip ospf
show ip interface brief
show running-config | section router ospf
```

Troubleshooting approach:

1. Confirm that interfaces are up/up.
2. Verify IP addressing and subnet configuration.
3. Confirm OSPF is enabled on the intended interfaces.
4. Check Area ID, Hello/Dead intervals, and authentication.
5. Check area options and OSPF network type.
6. Ensure Router IDs are unique.
7. If the neighbor is stuck at ExStart or Exchange, investigate MTU and DBD exchange.

Change one identified issue at a time, then verify the neighbor state again.

## 13. Key Takeaways

- OSPF has five packet types: Hello, DBD, LSR, LSU, and LSAck.
- Hello packets discover and maintain neighbors.
- DBD packets summarize LSDB contents.
- LSR packets request specific LSAs.
- LSU packets carry LSAs.
- LSAck packets acknowledge received LSAs.
- A neighbor does not always need to become Full.
- The 2-Way state between DROther routers on a broadcast segment is normally expected.

## 14. What Comes Next

**Chapter 04 — OSPF Network Types and DR/BDR Election**

The next chapter explains how OSPF behaves on point-to-point, broadcast, and other network types, and why DR/BDR election is needed on multiaccess networks.
