# Lab 9.1 - RIP
lab was done in Packet Tracer, same starter file and network as the Static Routing lab (Lab 8.1)

**Objective:** configure RIP so the routers learn about neighboring routers and networks on their own instead of using hand-entered static routes, then inspect the RIP packets

## Network Map

Same as Lab 8.1, with no static routes this time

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

**Configure RIP**

Configuring RIP is two things:
- enable it on the router
- declare which **directly connected** networks should be advertised

### Steps (R2 example)

```
R2(config)#router rip
R2(config-router)#version 2
R2(config-router)#network 192.168.30.0
R2(config-router)#network 10.10.20.0
```

- `router rip` puts me in router config mode
- `version 2` = RIPv2
- `network` = only list the networks **directly connected** to this router (RIP finds the rest from its neighbors)

### R1

```
R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#network 192.168.20.0
R1(config-router)#network 10.10.20.0
R1(config-router)#network 10.10.10.0
```

### R3

```
R3(config)#router rip
R3(config-router)#version 2
R3(config-router)#network 192.168.10.0
R3(config-router)#network 10.10.10.0
```

- make sure the `network` statements match the networks for **that** router
- once it is working, all PCs can ping each other

## Part 2

**Check the routing tables**

- Exited config mode (`end`) and ran `show ip route` on R2, R1 and R3
- every network is in every table now, without a single static route

### Routing tables

**R2**

| Code | Network | Via | Out interface | [AD/Metric] |
|------|---------|-----|---------------|-------------|
| R | 10.10.10.0/24 | 10.10.20.1 | Se0/0/0 | [120/1] |
| C | 10.10.20.0/24 | directly connected | Se0/0/0 | |
| R | 192.168.10.0/24 | 10.10.20.1 | Se0/0/0 | [120/2] |
| R | 192.168.20.0/24 | 10.10.20.1 | Se0/0/0 | [120/1] |
| C | 192.168.30.0/24 | directly connected | Fa0/0 | |

**R1**

| Code | Network | Via | Out interface | [AD/Metric] |
|------|---------|-----|---------------|-------------|
| C | 10.10.10.0/24 | directly connected | Se0/0/1 | |
| C | 10.10.20.0/24 | directly connected | Se0/0/0 | |
| R | 192.168.10.0/24 | 10.10.10.2 | Se0/0/1 | [120/1] |
| C | 192.168.20.0/24 | directly connected | Fa0/1 | |
| R | 192.168.30.0/24 | 10.10.20.2 | Se0/0/0 | [120/1] |

**R3**

| Code | Network | Via | Out interface | [AD/Metric] |
|------|---------|-----|---------------|-------------|
| C | 10.10.10.0/24 | directly connected | Se0/0/0 | |
| R | 10.10.20.0/24 | 10.10.10.1 | Se0/0/0 | [120/1] |
| C | 192.168.10.0/24 | directly connected | Fa0/0 | |
| R | 192.168.20.0/24 | 10.10.10.1 | Se0/0/0 | [120/1] |
| R | 192.168.30.0/24 | 10.10.10.1 | Se0/0/0 | [120/2] |

### Reading the table

| Part | Meaning |
|------|---------|
| C | directly connected network |
| R | route learned through RIP |
| 120 | administrative distance of RIP (how trusted the route source is) |
| 1, 2 | metric = hop count, the number of routers to get there |
| via | next hop router to send the packet to |
| 00:00:xx | how long since this route was last updated |
| Se0/0/0 | interface the packet leaves out of |

- `Gateway of last resort is not set` = no default route

## Part 3

**Inspect RIP activity in Simulation Mode**

- Packet Tracer -> switched to **Simulation Mode** (stopwatch icon)
- Event List Filters -> Visible Events -> **Show All/None**
- **Edit Filters** -> selected only **RIP**
- clicked **Capture/Forward** repeatedly until RIP packets move across the network
- in the Event List, found a RIPv2 packet **R1 -> R2**
- clicked the colored **info** box in the Type column
- opened the **Inbound PDU Details** tab and scrolled to the **RIP Route Packet** section
- repeated for a RIP packet **R3 -> R1**

### R1 -> R2

- CMD `0x02` (response) and VER `0x02` (RIP version 2)
- three RIP Route Packet entries (address family 2 = IP, route tag 0), all with mask 255.255.255.0 and next hop 10.10.20.1 (R1):

| Network | Next Hop | Metric |
|---------|----------|--------|
| 10.10.10.0 | 10.10.20.1 | 1 |
| 192.168.10.0 | 10.10.20.1 | 2 |
| 192.168.20.0 | 10.10.20.1 | 1 |

- this is R1 telling R2 which networks it can reach, which next hop to use, and the advertised cost of each
- R2 adds each one to its routing table as an `R` route via 10.10.20.1 with that metric - matches R2's `show ip route` above (`[120/1]`, `[120/2]`, `[120/1]`)

### R3 -> R1

- one entry: network 192.168.10.0, mask 255.255.255.0, next hop 10.10.10.2, metric 1
- R3 is telling R1: "I can reach 192.168.10.0/24 with an advertised metric of 1. Use 10.10.10.2 as the next hop."
- matches R1's table: `R 192.168.10.0/24 [120/1] via 10.10.10.2`

Note: the packets only list some of the networks (3 from R1 to R2, 1 from R3 to R1) - a router doesn't send a neighbor the routes it already got from that neighbor (split horizon)

## Part 4

**Practice saving router config**

- Saved the running config to NVRAM on each router (`copy run start`)
- Turned each router off and back on
- Fast Forward to get the links back
- Checked each router to make sure the interface IPs are still there

```
R1#copy run start
R1#show ip interface brief
```

- the config is still there because it was saved to NVRAM (startup-config), anything not saved is lost on restart

## Questions to consider

Q: What does configuring RIP involve?  
A: Enabling it on the router (`router rip`) and declaring which directly connected networks should be advertised (`network`).

Q: Explain what details are being given to R2 from R1, and what R2 will do with each RIP Route Packet section.  
A: R1 is sending a routing update - three reachable networks, their subnet masks, the next-hop address to use (10.10.20.1), and each route's advertised cost. R2 adds each one to its routing table as a RIP route through R1.

Q: What is R3 telling R1?  
A: "I can reach 192.168.10.0/24 with an advertised metric of 1. Use 10.10.10.2 as the next hop."

Q: Static routes vs RIP?  
A: Static routes are typed in by hand on every router for every remote network and don't change on their own. With RIP each router only declares its directly connected networks and learns the rest from its neighbors.

## Quick Reference: RIP

```
Router>enable
Router#configure terminal
Router(config)#router rip
Router(config-router)#version 2
Router(config-router)#network <directly-connected-network>
Router(config-router)#end
Router#show ip route
Router#copy run start
```

- only `network` the networks directly connected to **this** router
- `show ip route`: `C` = connected, `R` = RIP, `[120/x]` = AD 120, metric x hops
- RIP metric = hop count
- Simulation Mode -> filter on RIP -> Capture/Forward -> info box -> Inbound PDU Details to see the RIP Route Packets