# Lab 9.2 - OSPF

lab was done in Packet Tracer, same starter file and network as the Static Routing and RIP labs (Lab 8.1 / Lab 9.1)

**Objective:** configure OSPFv2 so the routers share their networks with each other, then inspect the neighbors, the routing table (and route costs), and the OSPF process details

## Network Map

Same as Lab 8.1 and 9.1, no static routes and no RIP

| Router | Interface | IP Address | Connects to |
|--------|-----------|------------|-------------|
| R1 | Fa0/1 | 192.168.20.1 | LAN 192.168.20.0/24 |
| R1 | Se0/0/0 | 10.10.20.1 | R2 |
| R1 | Se0/0/1 | 10.10.10.1 | R3 |
| R2 | Fa0/0 | 192.168.30.1 | LAN 192.168.30.0/24 |
| R2 | Se0/0/0 | 10.10.20.2 | R1 |
| R3 | Fa0/0 | 192.168.10.1 | LAN 192.168.10.0/24 |
| R3 | Se0/0/0 | 10.10.10.2 | R1 |

## Part 1

**Configure OSPFv2**

Configuring OSPF is two things:
- enable it on the router
- declare which **directly connected** networks should be advertised, and in which area (area 0 because this is a small network)

### Steps (R2 example)

```
R2(config)#router ospf 1
R2(config-router)#network 192.168.30.0 0.0.0.255 area 0
R2(config-router)#network 10.10.20.0 0.0.0.255 area 0
```

- `router ospf 1` puts me in router config mode (1 = the process ID)
- `network <network> <wildcard-mask> area 0` = a directly connected network to advertise
- the mask is a **wildcard mask** (the inverse of the subnet mask): 255.255.255.0 -> `0.0.0.255`

### R1

```
R1(config)#router ospf 1
R1(config-router)#network 192.168.20.0 0.0.0.255 area 0
R1(config-router)#network 10.10.20.0 0.0.0.255 area 0
R1(config-router)#network 10.10.10.0 0.0.0.255 area 0
```

### R3

```
R3(config)#router ospf 1
R3(config-router)#network 192.168.10.0 0.0.0.255 area 0
R3(config-router)#network 10.10.10.0 0.0.0.255 area 0
```

- make sure the `network` statements match the networks for **that** router
- once it is working, all PCs can ping each other

## Part 2

**Check the OSPF neighbors**

- `show ip ospf neighbor` on each router (admin mode, `enable` first)
- shows the devices directly connected that this router has an OSPF relationship with

```
R1#show ip ospf neighbor
```

Expected neighbors (the Neighbor ID is the neighbor's router ID):

| Router | Neighbor ID | State | Neighbor address | Interface |
|--------|-------------|-------|------------------|-----------|
| R1 | 192.168.30.1 (R2) | FULL/ - | 10.10.20.2 | Se0/0/0 |
| R1 | 192.168.10.1 (R3) | FULL/ - | 10.10.10.2 | Se0/0/1 |
| R2 | 192.168.20.1 (R1) | FULL/ - | 10.10.20.1 | Se0/0/0 |
| R3 | 192.168.20.1 (R1) | FULL/ - | 10.10.10.1 | Se0/0/0 |

- `FULL` = routing info fully exchanged with that neighbor
- the `-` after FULL = no DR/BDR election, because these are point-to-point serial links
- R1 sits in the middle so it has two neighbors, R2 and R3 only have one

## Part 3

**Inspect the OSPF routing table**

- Exited config mode (`end`) on R2 and ran `show ip route ospf` - only the OSPF routes are listed (no C routes)

```
R2#show ip route ospf
```

### R2 output

| Code | Network | Via | Out interface | [AD/Cost] |
|------|---------|-----|---------------|-----------|
| O | 10.10.10.0/24 | 10.10.20.1 | Se0/0/0 | [110/128] |
| O | 192.168.10.0/24 | 10.10.20.1 | Se0/0/0 | [110/129] |
| O | 192.168.20.0/24 | 10.10.20.1 | Se0/0/0 | [110/65] |

- `O` = route learned through OSPF
- `110` = administrative distance of OSPF
- the **second number** in the brackets is the OSPF **cost**
- all three go through R1 (10.10.20.1) out Se0/0/0
- if there are multiple routes to a destination OSPF only adds the fastest (lowest cost) one, if two or more are equal cost it adds all of them (load balancing)

### Cost for each route

Cost = the **sum of the cost of every outgoing interface** along the path

- Fast Ethernet (100 Mbps) = 1
- Serial link (default 1.544 Mbps) = 64

| Network | Path from R2 | Cost |
|---------|--------------|------|
| 192.168.20.0 | R2 -> R1 serial (64) + R1 LAN (1) | **65** |
| 10.10.10.0 | R2 -> R1 serial (64) + R1 -> R3 serial (64) | **128** |
| 192.168.10.0 | 64 + 64 + R3 LAN (1) | **129** |

- **lowest-cost network on R2: 192.168.20.0, cost 65**

## Part 4

**Detailed OSPF info with `show ip ospf 1`**

- 1 = the process ID
- screenshot with the important parts highlighted: the RID, number of areas, number of interfaces, number of LSAs

```
R2#show ip ospf 1
```

### R2 output

| Item | Value |
|------|-------|
| Router ID (RID) | 192.168.30.1 |
| Number of areas | 1 (1 normal, 0 stub, 0 nssa) |
| Area | BACKBONE (0) |
| Interfaces in this area | 2 |
| Number of LSAs in the area | 3 |
| SPF algorithm executed | 5 times |
| Authentication | none |
| External LSAs | 0 |

- the router ID is the highest IP address on an active interface (no loopback or manual ID set) - R2: 192.168.30.1 beats 10.10.20.2
- 2 interfaces in area 0 = the two `network` statements (Fa0/0 and Se0/0/0)
- 3 LSAs = one router LSA from each router in the area (R1, R2, R3)

## Part 5

**Practice saving router config**

- Saved the running config to NVRAM on each router (`copy run start`)
- Turned each router off and back on
- Fast Forward to get the links back
- Checked each router to make sure the interface IPs are still there (`show ip interface brief`)

```
R1#copy run start
R1#show ip interface brief
```

- the config is still there because it was saved to NVRAM (startup-config)
- the OSPF neighbors come back up on their own after the restart (log message: `Nbr ... from LOADING to FULL, Loading Done`)

## Questions to consider

Q: What does configuring OSPF involve?  
A: Enabling it on the router (`router ospf 1`) and declaring which directly connected networks should be advertised, and in which area (area 0 for a small network).

Q: What is the cost for each route on R2, and what is the lowest-cost network?  
A: 10.10.10.0 = 128, 192.168.10.0 = 129, 192.168.20.0 = 65. 192.168.20.0 is the lowest-cost destination network on R2, with an OSPF cost of 65.

Q: How does OSPF calculate cost?  
A: It adds up the cost of each outgoing interface on the path. Cost is based on bandwidth, so faster links cost less (Fast Ethernet 1, default serial 64).

Q: What is the router ID?  
A: The highest IP address on an active interface unless one is set manually. R2's RID is 192.168.30.1.

Q: OSPF vs RIP?  
A: Both learn routes automatically from neighbors. RIP uses hop count as the metric (AD 120), OSPF uses a cost based on link bandwidth (AD 110), so it picks the fastest path, not just the fewest routers.

## Troubleshooting checklist

If something isn't working:

- no neighbors in `show ip ospf neighbor` -> check the interfaces are up/up (`show ip interface brief`)
- the `network` statements must cover the interface IPs on **this** router (right network + wildcard mask)
- both sides must be in the same area (area 0 here)
- routes missing from `show ip route ospf` -> check `show ip protocols` to see which networks OSPF is actually advertising
- the process ID (the `1`) only has to make sense on the router itself, it doesn't have to match on the other routers
- config gone after a restart -> forgot `copy run start`

## Quick Reference: OSPFv2

```
Router>enable
Router#configure terminal
Router(config)#router ospf <process-id>
Router(config-router)#network <network> <wildcard-mask> area 0
Router(config-router)#end
Router#show ip ospf neighbor
Router#show ip route ospf
Router#show ip ospf <process-id>
Router#copy run start
```

- only `network` the networks directly connected to **this** router
- wildcard mask = 255.255.255.255 minus the subnet mask (/24 -> `0.0.0.255`)
- `show ip route`: `O` = OSPF, `[110/x]` = AD 110, cost x
- cost = sum of the outgoing interface costs along the path (lower is better)