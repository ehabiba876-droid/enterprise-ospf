# Chapter 02: OSPF Architecture

## 1. Introduction

OSPF is a Link-State Interior Gateway Protocol (IGP). To understand how it operates, it is important to understand the components that work together inside an OSPF router.

At a high level, an OSPF router:

1. Runs an OSPF process.
2. Identifies itself using a Router ID.
3. Discovers neighboring OSPF routers.
4. Establishes neighbor relationships and, when required, adjacencies.
5. Exchanges and synchronizes link-state information.
6. Maintains a Link-State Database (LSDB).
7. Runs the Shortest Path First (SPF) algorithm.
8. Installs selected routes in the routing table.

This chapter introduces the OSPF process, Router ID, and the main architectural components. Neighbor discovery, adjacency formation, packet types, network types, and LSA operation are covered in their dedicated chapters.

---

## 2. OSPF Process

An OSPF process is the local instance of OSPF running on a router. On Cisco IOS, an OSPF process is started from global configuration mode.

Example:

```cisco
Router(config)# router ospf 1
Router(config-router)#
```

In this example, `1` is the **OSPF Process ID**.

### 2.1 Process ID

The Process ID identifies an OSPF process locally on the router.

Important characteristics:

- It is locally significant on the router.
- It is used to enter and configure the corresponding OSPF process.
- It does not have to match the Process ID configured on neighboring routers.
- It is different from the Router ID and the Area ID.

For example, the following configuration is valid:

```cisco
R1(config)# router ospf 1
R2(config)# router ospf 10
```

R1 and R2 can form an OSPF neighbor relationship even though their Process IDs are different, provided the other OSPF requirements are satisfied.

**Do not confuse these identifiers:**

| Identifier | Purpose |
|---|---|
| Process ID | Identifies the local OSPF process on a Cisco router. |
| Router ID | Uniquely identifies the OSPF router within the routing domain. |
| Area ID | Identifies the OSPF area to which an OSPF interface belongs. |

---

## 3. OSPF Router ID

The **Router ID (RID)** is a 32-bit identifier used to identify an OSPF router.

It is written in dotted-decimal format, similar to an IPv4 address. For example:

```text
1.1.1.1
2.2.2.2
3.3.3.3
```

A Router ID is an identifier; it does not have to be an IP address configured on an operational interface.

Each OSPF router in the same routing domain should have a unique Router ID. Duplicate Router IDs can cause OSPF operation and database synchronization problems.

### 3.1 Router ID Selection on Cisco IOS

If a Router ID is not manually configured, Cisco IOS selects one when the OSPF process initializes.

The selection order is:

1. The highest IP address on an operational Loopback interface.
2. If no operational Loopback interface has an IP address, the highest IP address on an operational interface.

A manually configured Router ID takes precedence over automatic selection.

### 3.2 Example of Automatic Router ID Selection

Assume a router has the following interfaces:

| Interface | IP Address |
|---|---|
| Loopback0 | 1.1.1.1 |
| Loopback1 | 2.2.2.2 |
| GigabitEthernet0/0 | 192.168.1.1 |
| GigabitEthernet0/1 | 10.0.0.1 |

Because the router has operational Loopback interfaces, Cisco IOS selects the highest IP address among those Loopbacks.

The selected Router ID is:

```text
2.2.2.2
```

The physical interface addresses are not considered because an operational Loopback interface with an IP address is available.

### 3.3 Manually Configuring the Router ID

For predictable network operation, it is common practice to configure the Router ID manually.

Example:

```cisco
Router(config)# router ospf 1
Router(config-router)# router-id 1.1.1.1
```

This assigns `1.1.1.1` as the Router ID for OSPF Process 1.

Use a unique and consistently planned Router ID for each router.

### 3.4 Verifying the Router ID

The following commands can be used on Cisco IOS:

```cisco
Router# show ip ospf
```

This command displays general OSPF process information, including the Router ID.

Another useful command is:

```cisco
Router# show ip protocols
```

It displays routing protocol information, including the OSPF process and Router ID.

### 3.5 Changing the Router ID

The Router ID is selected when the OSPF process initializes. If it is changed while the process is already running, the new value may not take effect immediately.

On Cisco IOS, the OSPF process can be reset to apply the new Router ID:

```cisco
Router# clear ip ospf process
```

The router asks for confirmation before resetting the process.

**Operational warning:** Resetting the OSPF process interrupts OSPF neighbor relationships while they are re-established. Use this command carefully, especially in production networks.

---

## 4. Main Components of OSPF Architecture

The OSPF process coordinates several components that work together to calculate and install routes.

### 4.1 Neighbor Table

The neighbor table contains information about OSPF routers discovered on directly connected links.

It helps the router track its OSPF neighbors and their relationship states.

The neighbor table can be inspected on Cisco IOS using:

```cisco
Router# show ip ospf neighbor
```

Neighbor discovery and the neighbor state machine are explained in the Neighbor Relationships and Adjacency Formation chapter.

### 4.2 Link-State Database (LSDB)

The LSDB stores the link-state information received through OSPF.

It represents the topology information known by the router for a particular OSPF area.

Routers within the same area maintain synchronized LSDB information, subject to the OSPF protocol's flooding and database synchronization rules.

The LSDB is not the routing table. It contains topology information from which the router calculates routes.

A Cisco IOS verification command is:

```cisco
Router# show ip ospf database
```

LSA structures, types, and flooding behavior are explained in the LSAs and LSDB chapter.

### 4.3 Shortest Path First (SPF) Algorithm

After the LSDB contains the required topology information, OSPF uses the **Shortest Path First (SPF) algorithm**, based on Dijkstra's algorithm, to calculate the shortest paths.

OSPF uses interface cost as its metric. The algorithm calculates paths based on the accumulated cost through the topology.

The calculation is performed by each router independently using its LSDB.

### 4.4 Routing Table

After OSPF calculates candidate paths, the selected routes can be installed in the router's IP routing table.

The routing table is used by the router's forwarding process to determine where packets should be sent.

On Cisco IOS, use:

```cisco
Router# show ip route ospf
```

This command displays routes learned through OSPF.

---

## 5. How the OSPF Components Work Together

The following sequence summarizes the relationship between the main components:

1. The OSPF process starts.
2. The router uses its Router ID to identify itself.
3. OSPF discovers neighboring routers using Hello packets.
4. Routers establish the required neighbor relationships and adjacencies.
5. OSPF routers exchange link-state information.
6. The router builds and maintains its LSDB.
7. The SPF algorithm calculates the best paths using the LSDB.
8. Selected OSPF routes are installed in the routing table.

This is a conceptual overview. The exact packet exchange and neighbor state transitions are covered in the following chapters.

---

## 6. Useful Cisco IOS Verification Commands

| Command | Purpose |
|---|---|
| `show ip ospf` | Displays OSPF process information and Router ID. |
| `show ip protocols` | Displays active routing protocol information. |
| `show ip ospf neighbor` | Displays discovered OSPF neighbors and their states. |
| `show ip ospf database` | Displays the OSPF LSDB. |
| `show ip route ospf` | Displays routes learned through OSPF. |

---

## 7. Key Points

- The OSPF Process ID is locally significant on a Cisco router; neighboring routers do not need to use the same Process ID.
- The Router ID identifies the OSPF router and should be unique within the OSPF routing domain.
- A Router ID can be manually configured or selected automatically by Cisco IOS.
- The neighbor table tracks discovered OSPF neighbors.
- The LSDB stores OSPF topology information.
- The SPF algorithm calculates paths using the LSDB and OSPF cost.
- Selected routes are installed in the routing table.
- The LSDB, SPF calculation, and routing table have different roles.

---

## 8. Next Chapter

**Chapter 03: OSPF Neighbor Relationships and Adjacency Formation**

The next chapter will explain how OSPF routers discover each other and establish relationships, including:

- Hello Protocol.
- Neighbor discovery requirements.
- Hello and Dead intervals.
- OSPF neighbor states.
- Two-Way state.
- Adjacency formation.
- Full adjacency and LSDB synchronization.
- Conditions that prevent neighbor relationships from forming.
