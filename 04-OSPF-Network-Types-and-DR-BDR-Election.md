# Chapter 04 — OSPF Network Types and DR/BDR Election

## 1. Overview

OSPF supports different network types. The network type affects neighbor discovery, Hello and Dead timers, multicast behavior, and whether a Designated Router (DR) and Backup Designated Router (BDR) are elected.

The most common network types discussed in Cisco OSPF environments are:

- Broadcast
- Point-to-point
- Non-broadcast multiaccess (NBMA)
- Point-to-multipoint

The configured OSPF network type should match the actual network design.

## 2. Broadcast Network Type

Broadcast networks, such as a typical Ethernet LAN, support multicast and can have multiple routers on the same segment.

Key characteristics:

- DR and BDR election takes place.
- Routers discover neighbors using multicast Hello packets.
- `224.0.0.5` is used for AllSPFRouters.
- `224.0.0.6` is used to reach the DR and BDR.
- DROther routers normally form Full adjacencies with the DR and BDR, not with every other DROther.

Common Cisco default timers are Hello 10 seconds and Dead 40 seconds.

## 3. Point-to-Point Network Type

A point-to-point network connects two OSPF routers across a link.

Key characteristics:

- No DR/BDR election is required.
- The two routers normally form a Full adjacency.
- Multicast Hello packets are used on supported point-to-point media.
- Common Cisco default timers are Hello 10 seconds and Dead 40 seconds.

This network type is commonly used on direct router-to-router links.

## 4. Non-Broadcast Multiaccess (NBMA)

An NBMA network can connect multiple routers but does not support normal Layer 2 broadcast or multicast delivery in the same way as Ethernet.

Key characteristics:

- DR/BDR election is used in the traditional NBMA mode.
- Neighbor relationships may need to be configured manually.
- Hello and Dead timers commonly differ from broadcast defaults.
- The exact behavior depends on the platform and OSPF configuration.

Traditional Cisco NBMA defaults are commonly Hello 30 seconds and Dead 120 seconds.

## 5. Point-to-Multipoint Network Type

Point-to-multipoint treats a collection of connections as multiple point-to-point relationships.

Key characteristics:

- No DR/BDR election is required.
- The router forms separate neighbor relationships with reachable routers.
- It can be useful for hub-and-spoke designs.
- Timer behavior depends on the platform and configuration; verify it rather than assuming a universal default.

## 6. Network Type Comparison

| Network type | DR/BDR election | Typical use |
|---|---|---|
| Broadcast | Yes | Ethernet multiaccess LAN |
| Point-to-point | No | Direct router-to-router link |
| NBMA | Yes in traditional NBMA mode | Non-broadcast multiaccess networks |
| Point-to-multipoint | No | Hub-and-spoke or multiple logical point-to-point links |

Cisco interface defaults and timer behavior can vary by platform and configuration. Always verify the actual interface settings.

## 7. Why Are DR and BDR Needed?

On a broadcast multiaccess segment, if every router formed a Full adjacency with every other router, the number of adjacencies and the amount of LSDB synchronization traffic would increase as routers are added.

OSPF elects:

- **DR — Designated Router:** Coordinates the exchange and flooding of LSAs on the multiaccess segment.
- **BDR — Backup Designated Router:** Stands by to take over if the DR becomes unavailable.
- **DROther:** A router on the segment that is neither the DR nor the BDR.

The DR/BDR mechanism reduces the number of required Full adjacencies on the segment.

## 8. DR/BDR Election

The election is based on OSPF interface priority and Router ID.

1. A higher interface priority is preferred.
2. If priorities are equal, the higher Router ID is preferred.
3. An interface priority of **0** makes the router ineligible to become DR or BDR.
4. The election is non-preemptive: a newly appearing router with a higher priority does not automatically replace the existing DR.

The election is performed per multiaccess segment, not once for the entire OSPF process.

### 8.1 Example

Assume three routers share an Ethernet segment:

| Router | OSPF priority | Router ID |
|---|---:|---|
| R1 | 100 | 1.1.1.1 |
| R2 | 50 | 2.2.2.2 |
| R3 | 1 | 3.3.3.3 |

R1 is preferred for DR because it has the highest priority. R2 is preferred for BDR among the remaining eligible routers.

If priorities are equal, the higher Router ID wins.

## 9. Adjacencies on a Broadcast Segment

For a segment with one DR, one BDR, and multiple DROther routers:

- DR and BDR form a Full adjacency.
- Each DROther forms a Full adjacency with the DR.
- Each DROther forms a Full adjacency with the BDR.
- DROther routers normally remain 2-Way with one another.

This is expected behavior, not a neighbor failure.

## 10. Configuring OSPF Interface Priority

Example:

```text
interface GigabitEthernet0/0
 ip ospf priority 100
```

To prevent an interface from becoming DR or BDR:

```text
interface GigabitEthernet0/0
 ip ospf priority 0
```

Changing priority does not automatically preempt an existing DR. An election event is needed for the new priority to affect the roles.

## 11. Verification Commands

Check the OSPF network type, timers, priority, and DR/BDR information:

```text
show ip ospf interface
show ip ospf interface GigabitEthernet0/0
```

Check neighbor roles and states:

```text
show ip ospf neighbor
```

Check interface status and addressing:

```text
show ip interface brief
```

## 12. Troubleshooting

If the expected DR/BDR roles or neighbor states do not appear:

1. Confirm that the interfaces are on the same Layer 2 segment.
2. Verify that OSPF is enabled on the correct interfaces.
3. Check the OSPF network type on both sides.
4. Verify Hello and Dead intervals.
5. Check interface priorities.
6. Confirm Router IDs are unique.
7. Remember that DR/BDR election is non-preemptive.
8. Confirm that a 2-Way state between DROther routers is normal.

## 13. Key Takeaways

- OSPF network type affects adjacency behavior and DR/BDR election.
- Broadcast and traditional NBMA networks use DR/BDR election.
- Point-to-point and point-to-multipoint do not require DR/BDR election.
- Higher interface priority wins; Router ID breaks a tie.
- Priority 0 makes an interface ineligible for DR/BDR.
- DR/BDR election is non-preemptive and occurs per multiaccess segment.

## 14. What Comes Next

**Chapter 05 — OSPF Router Types and Link-State Advertisement (LSA) Types**

The next chapter introduces Internal Routers, ABRs, ASBRs, Backbone Routers, and the main LSA types used by OSPF.
