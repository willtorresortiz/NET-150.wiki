# NET-150 Final Exam Study Guide

**Course:** NET-150-01 Network Fundamentals, Champlain College, Fall 2026
**Scope:** The six topic areas in the instructor's *Final Exam Study Guide* assignment. Each one has its own numbered section below.
**Exam rule (Dec 1 correction):** during the final you may use only the Tech Journal and class materials, and no mind map. This guide is for studying and review *before* the exam.

> **Drafting note:** Claude drafted this page from my Tech Journal labs plus public RFCs and vendor documentation. I'm reviewing it and rewriting parts in my own words. All addresses, MACs and outputs are invented practice data using private or documentation ranges. Outputs marked *example* show the normal format and were not captured from a live device.

---

## 10-minute quick reference

### Symptom → next command

| I see… | Run / check next | Why |
|---|---|---|
| `169.254.x.x` in `ipconfig` | `ipconfig /all` → DHCP Enabled? DHCP Server? Then check the link, VLAN and DHCP pool | APIPA means no DHCP lease was received |
| Valid IP but no Default Gateway | `ipconfig /all`; DHCP `default-router` / static config | Local traffic works, but nothing can leave the subnet |
| `ping` gateway fails | Link lights, `show ip interface brief`, access VLAN, host mask | Problem is local (L1/L2/addressing) |
| Gateway OK, remote fails with `Request timed out` | `tracert`; `show ip route` on **each** router, **both directions** | Missing route, or a missing **return** route |
| `Reply from <my own IP>: Destination host unreachable` | `arp -a`; is the target on my subnet and powered up? | My own host couldn't ARP the target or gateway |
| `Reply from <router>: Destination net unreachable` | `show ip route` on that router | That router has no matching route |
| `ping 8.8.8.8` works, `ping name` fails | `nslookup name`; DNS server in `ipconfig /all` | IP works; name resolution is broken |
| Interface `administratively down` | `no shutdown` | It's shut down in the config |
| Interface `down/down` | Cable, far end, wrong cable type | L1 problem |
| Same-VLAN PCs on two switches can't ping | `show vlan brief`, `show interfaces trunk` on both | VLAN missing, or not allowed on the trunk |
| `show ip ospf neighbor` is empty | `network`/wildcard/area, interface up/up | Adjacency never formed |
| First ping drops 1 of 4 | Run it again | ARP resolution; normal on a cold path |

### Subnet and wildcard shortcuts

- **Block size** = 256 − (mask value in the "interesting" octet). Example: /20 → third octet mask 240 → block 16.
- **Network** = the largest multiple of the block size ≤ the address's value in that octet. **Broadcast** = next network − 1.
- **Usable hosts** = 2^(host bits) − 2. Exceptions: /31 (2 addresses, point-to-point only) and /32 (a single host).
- **Wildcard** = 255.255.255.255 − subnet mask. 0 bits mean *must match*; 1 bits mean *ignore*.
- **VLSM:** sort by largest requirement. Every block starts on a multiple of its own size. No overlaps. Count the gateway.

| Prefix | Mask | Wildcard | Usable |  | Prefix | Mask | Wildcard | Usable |
|---|---|---|---|---|---|---|---|---|
| /20 | 255.255.240.0 | 0.0.15.255 | 4094 |  | /26 | 255.255.255.192 | 0.0.0.63 | 62 |
| /21 | 255.255.248.0 | 0.0.7.255 | 2046 |  | /27 | 255.255.255.224 | 0.0.0.31 | 30 |
| /22 | 255.255.252.0 | 0.0.3.255 | 1022 |  | /28 | 255.255.255.240 | 0.0.0.15 | 14 |
| /23 | 255.255.254.0 | 0.0.1.255 | 510 |  | /29 | 255.255.255.248 | 0.0.0.7 | 6 |
| /24 | 255.255.255.0 | 0.0.0.255 | 254 |  | /30 | 255.255.255.252 | 0.0.0.3 | 2 |
| /25 | 255.255.255.128 | 0.0.0.127 | 126 |  | /32 | 255.255.255.255 | 0.0.0.0 | 1 host |

### Route codes, AD, ports

| Code | Meaning | Default AD |
|---|---|---|
| `C` | Connected network | 0 |
| `L` | Local: the router's own interface IP as a /32 | 0 |
| `S` | Static (`S*` = static default route) | 1 |
| `R` | RIP | 120 |
| `O` | OSPF | 110 |
| `[110/65]` | [administrative distance / metric] | |

| Protocol | Identifies as | Notes |
|---|---|---|
| ICMP | IPv4 **IP protocol 1**, no port | ping and tracert |
| ARP | EtherType 0x0806, **not IP, no port** | Local IPv4 → MAC |
| DHCPv4 | UDP **67** server / **68** client | DORA |
| DNS | UDP 53 (TCP 53 for large responses) | `nslookup` |
| HTTP | TCP **80** | HTTPS = TCP 443 (TLS) |
| RIPv2 | UDP **520**, multicast 224.0.0.9 | Hop count, 15 max, 16 = unreachable |
| OSPF | **IP protocol 89**, no port | Link-state, cost |
| BGP | TCP 179 | Example of an **EGP** |

### Top traps

1. The **source** MAC fills the switch's MAC table. The **destination** MAC is what gets looked up.
2. MACs change at every router hop. IPs stay the same end-to-end without NAT. TTL drops by 1 per router.
3. A trunk carries VLANs. It **does not route** between them.
4. A Wi-Fi "Connected" status means association, not a working lease and gateway.
5. Routes must exist in **both directions**.
6. RIP `network` takes a classful network with no wildcard. OSPF `network` takes a **wildcard** and an **area**.
7. On a CIDR problem, never infer the mask from the first octet.
8. Received TTL gives a hop count **only** if you know the starting TTL.
9. Windows counts `Destination host unreachable` replies as **Received**. Read the reply lines, not just the loss %.
10. "EGP" is a category (BGP is one); it is also the name of an old protocol. Don't mix them up.

---

## Table of contents

1. [OSI layers and addressing](#1-osi-layers-and-addressing)
2. [Switches, routers and wireless](#2-switches-routers-and-wireless)
3. [Commands: function and appearance](#3-commands-function-and-appearance)
4. [Protocols](#4-protocols)
5. [Security](#5-security)
6. [Packet Tracer and troubleshooting](#6-packet-tracer-and-troubleshooting)
7. [Practice problems](#7-practice-problems)
8. [Mock final](#8-mock-final)
9. [Corrections to my lab notes](#9-corrections-to-my-lab-notes)
10. [Sources](#10-sources)

---

## 1. OSI layers and addressing

### Layers 1–4 at a glance

| # | Layer | Job | PDU | Address / identifier | Example device |
|---|---|---|---|---|---|
| 4 | Transport | Process-to-process delivery; TCP adds reliability and ordering | Segment (TCP) / datagram (UDP) | **Port number** | (end hosts; firewalls inspect it) |
| 3 | Network | Logical addressing; routing between networks | Packet | **IP address** | Router, multilayer switch |
| 2 | Data Link | Delivery on one local link; framing, error detection (FCS) | Frame | **MAC address** | Switch, NIC, AP (bridges wireless↔wired) |
| 1 | Physical | Bits as signals: voltage, light, radio | Bits | None | Hub, cable, repeater |

Layers 5–7 (Session, Presentation, Application) are handled together by the application in most hosts. HTTP, DNS and DHCP are application-layer protocols.

**Encapsulation going down the stack:** data → segment (adds ports) → packet (adds IPs, TTL) → frame (adds MACs, FCS) → bits.

### Packet trace: what happens when PC-A browses to a server on another network

```
PC-A 192.168.100.10 --SW1-- R1 --link-- R2 --SW2-- Server 192.168.100.74
```

1. **L7:** The browser creates an HTTP GET request.
2. **L4:** TCP uses destination port 80 and a random high source port (e.g. 49712). The TCP three-way handshake happens before any data is sent.
3. **L3:** Source IP 192.168.100.10, destination IP 192.168.100.74. PC-A ANDs both IPs with its mask and finds the server is on a **different network**, so the packet goes to the **default gateway**.
4. **L2:** PC-A needs the **gateway's** MAC, not the server's. If it's not in the ARP cache, PC-A broadcasts an ARP request for it. The frame is sent with src = PC-A MAC, dst = R1 G0/0/0 MAC.
5. **SW1** learns PC-A's MAC from the source field, looks up the destination MAC, and forwards out the port toward R1.
6. **R1** removes the frame, reduces TTL by 1, looks up 192.168.100.74 (longest-prefix match), and builds a **new frame**: src = R1's outgoing MAC, dst = R2's MAC.
7. **R2** does the same thing, then delivers to the server on its connected LAN, ARPing for the server's MAC if needed.
8. The reply takes the reverse path. That requires routes **back** to 192.168.100.0/26.

### Hub vs switch vs multilayer switch vs router

| Device | Layer | Forwards based on | Collision / broadcast domains | Configured for ordinary operation |
|---|---|---|---|---|
| **Hub** | 1 | Nothing. Repeats bits out every port | One collision domain, one broadcast domain | Nothing |
| **Switch** (L2) | 2 | Destination **MAC** → MAC address table | One collision domain **per port**; one broadcast domain **per VLAN** | Nothing for basic switching. VLANs and trunks when used |
| **Multilayer switch** | 2 + 3 | MAC within a VLAN; **IP** between VLANs/subnets | Same as a switch; routes between broadcast domains | `ip routing` plus **SVIs** (`interface vlan 10`) or **routed ports** (`no switchport`) with IPs |
| **Router** | 3 | Destination **IP** → routing table | Each interface is a separate broadcast domain | Interface IP/mask, `no shutdown`, routes (static or dynamic) |

**Management IP is not required for switching.** A 2960 forwards frames out of the box with no IP. An IP on `interface vlan 1` (or a management VLAN) plus `ip default-gateway` exists only so you can SSH, Telnet or ping *the switch itself* ([Lab 10.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.2) showed a switch with no IP passing traffic).

**On a multilayer switch, choose:**
- **SVI** (`interface vlan 10` + IP) when many access ports share a VLAN and need one gateway. This is the usual inter-VLAN design.
- **Routed port** (`no switchport` + IP) when one port is its own subnet, such as a point-to-point uplink to a router. [Lab 10.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.1) used routed ports, one subnet per port.
- Either way, `ip routing` must be on or the switch won't route.

### MAC addresses

- **48 bits** = 12 hex digits = 6 bytes.
- **First 24 bits = OUI** (Organizationally Unique Identifier, the vendor). **Last 24 bits** = device-specific; the professor calls this the **UID**.
- The same address shown three common ways:

| Style | Example | Where you see it |
|---|---|---|
| Hyphen pairs | `00-00-5E-00-53-1A` | Windows `ipconfig /all`, `arp -a` |
| Colon pairs | `00:00:5e:00:53:1a` | Linux, Wireshark |
| Cisco dotted (3 groups of 4) | `0000.5e00.531a` | IOS `show mac address-table`, Packet Tracer |

**Complete example: `0000.5e00.531a`**

```
Cisco dotted:  0000.5e00.531a
Regrouped:     00-00-5E | 00-53-1A
               \_ OUI _/  \_ UID _/
OUI 00-00-5E  -> registered to IANA (look it up in the IEEE OUI registry)
UID 00-53-1A  -> assigned by the OUI owner to this interface
First byte 0x00 = 0000 0000
   bit 0 (I/G) = 0 -> unicast (1 = multicast/broadcast)
   bit 1 (U/L) = 0 -> universally administered (OUI is meaningful)
```

(`00-00-5E-00-53-00` through `-FF` is reserved for documentation by RFC 7042, so this example can't collide with a real device.)

**Locally administered and randomized MACs:** if the U/L bit is 1, the second hex digit is **2, 6, A or E** (for example `DA-A1-19-…` or `x2-…`). The first half is then *not* a vendor OUI. Phones and laptops randomize their Wi-Fi MAC per network for privacy, and VMs and admins can set MACs too, so an OUI lookup on those is unreliable. `FF-FF-FF-FF-FF-FF` is the broadcast MAC.

### IPv4 addressing

- **32 bits**, shown as four dotted-decimal octets (0–255).
- **CIDR** `/n` = the number of network bits. The rest are host bits.
- The **mask** marks network bits with 1s: /26 = `11111111.11111111.11111111.11000000` = 255.255.255.192.

**Worked binary AND: `192.168.100.74/26`**

```
IP      192.168.100.74   = 11000000.10101000.01100100.01 001010
Mask    255.255.255.192  = 11111111.11111111.11111111.11 000000
AND     -------------------------------------------------------
Network 192.168.100.64   = 11000000.10101000.01100100.01 000000
                            <------- 26 network bits ------><6 host>
Broadcast (host bits all 1) = ...01 111111 = 192.168.100.127
Usable: 192.168.100.65 - 192.168.100.126   Hosts = 2^6 - 2 = 62
```

That's why `.74` belongs to `.64/26`: the bit worth 64 is on in both, and every bit worth less than 64 is a host bit.

### Special IPv4 ranges

| Range | Name | Meaning / test trap |
|---|---|---|
| `10.0.0.0/8` | Private (RFC 1918) | Not routed on the Internet; NAT at the edge |
| `172.16.0.0/12` | Private | Covers **172.16.0.0 – 172.31.255.255**, not all of 172.x |
| `192.168.0.0/16` | Private | Home/lab default |
| `127.0.0.0/8` | Loopback | `127.0.0.1` tests the local IP stack only, not the NIC or the network |
| `169.254.0.0/16` | Link-local / **APIPA** | Windows assigns it when DHCP fails |
| `224.0.0.0/4` | Multicast | e.g. 224.0.0.9 (RIPv2), 224.0.0.5 (OSPF) |
| `255.255.255.255` | Limited broadcast | Never forwarded by routers (DHCP Discover uses it) |
| `0.0.0.0/0` | Default route | "Any destination"; the least specific match possible |
| `0.0.0.0` (as a source) | "This host, no address yet" | DHCP Discover source |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Documentation | Safe for examples |

**Classful A/B/C is historical.** Class A was 1–126, B 128–191, C 192–223 by first octet, with default masks /8, /16 and /24. The classes still show up in RIP's `network` command and in old textbooks. **On a CIDR problem, use only the given prefix.** `10.20.37.197/20` is a /20, not a /8.

### Choosing a mask for a host requirement

Find the smallest *h* where **2^h − 2 ≥ hosts needed** (count the gateway if it's not already included). The prefix is 32 − *h*.

| Hosts needed (incl. gateway) | Host bits | Prefix | Usable |
|---|---|---|---|
| 2 | 2 | /30 | 2 |
| 3–6 | 3 | /29 | 6 |
| 7–14 | 4 | /28 | 14 |
| 15–30 | 5 | /27 | 30 |
| 31–62 | 6 | /26 | 62 |
| 63–126 | 7 | /25 | 126 |
| 127–254 | 8 | /24 | 254 |
| 255–510 | 9 | /23 | 510 |
| 511–1022 | 10 | /22 | 1022 |
| 1023–2046 | 11 | /21 | 2046 |

Watch the boundary: **30 workstations + 1 gateway = 31 → /26**, not /27. [Lab 6.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-6.1) Engineering (31 hosts → /26) is this exact case.

### VLSM / subnet reference table

Block size is the increment in the **interesting octet**, the last octet whose mask isn't 255 or 0.

| Prefix | Subnet mask | Wildcard | Interesting octet | Block | Total addresses | Usable hosts | Boundary examples |
|---|---|---|---|---|---|---|---|
| /16 | 255.255.0.0 | 0.0.255.255 | 2nd | 1 | 65,536 | 65,534 | 172.16.0.0, 172.17.0.0 |
| /17 | 255.255.128.0 | 0.0.127.255 | 3rd | 128 | 32,768 | 32,766 | x.y.0.0, x.y.128.0 |
| /18 | 255.255.192.0 | 0.0.63.255 | 3rd | 64 | 16,384 | 16,382 | .0.0, .64.0, .128.0, .192.0 |
| /19 | 255.255.224.0 | 0.0.31.255 | 3rd | 32 | 8,192 | 8,190 | .0.0, .32.0, .64.0, .96.0 |
| /20 | 255.255.240.0 | 0.0.15.255 | 3rd | 16 | 4,096 | 4,094 | .0.0, .16.0, .32.0, .48.0 |
| /21 | 255.255.248.0 | 0.0.7.255 | 3rd | 8 | 2,048 | 2,046 | .0.0, .8.0, .16.0, .24.0 |
| /22 | 255.255.252.0 | 0.0.3.255 | 3rd | 4 | 1,024 | 1,022 | .0.0, .4.0, .8.0, .12.0 |
| /23 | 255.255.254.0 | 0.0.1.255 | 3rd | 2 | 512 | 510 | .0.0, .2.0, .4.0, .6.0 |
| /24 | 255.255.255.0 | 0.0.0.255 | 3rd | 1 | 256 | 254 | .0.0, .1.0, .2.0 |
| /25 | 255.255.255.128 | 0.0.0.127 | 4th | 128 | 128 | 126 | .0, .128 |
| /26 | 255.255.255.192 | 0.0.0.63 | 4th | 64 | 64 | 62 | .0, .64, .128, .192 |
| /27 | 255.255.255.224 | 0.0.0.31 | 4th | 32 | 32 | 30 | .0, .32, .64, .96 … .224 |
| /28 | 255.255.255.240 | 0.0.0.15 | 4th | 16 | 16 | 14 | .0, .16, .32 … .240 |
| /29 | 255.255.255.248 | 0.0.0.7 | 4th | 8 | 8 | 6 | .0, .8, .16 … .248 |
| /30 | 255.255.255.252 | 0.0.0.3 | 4th | 4 | 4 | 2 | .0, .4, .8 … .252 |
| **/31** ⚠ | 255.255.255.254 | 0.0.0.1 | 4th | 2 | 2 | **2, point-to-point only** (RFC 3021); no network/broadcast | .0, .2, .4 |
| **/32** ⚠ | 255.255.255.255 | 0.0.0.0 | — | 1 | 1 | **1 host route** (loopbacks, `L` routes) | any address |

The class labs use **/30 for router-to-router links**. Use /30 unless a question explicitly says /31.

### Equal-size subnetting (FLSM)

*Split 192.168.60.0/24 into at least 6 equal subnets.*
1. 2^s ≥ 6 → borrow **s = 3** bits → /24 + 3 = **/27**: 8 subnets, block 32, 30 usable each.
2. List them: .0, .32, .64, .96, .128, .160, .192, .224.
3. The 6th subnet (index 5) is **192.168.60.160/27**: usable .161–.190, broadcast .191.

### Variable-length subnetting (VLSM) worked example

*Given `192.168.50.0/24` and requirements of 60, 28, 12 and 2 **usable addresses**.*

**Method:** sort largest first → pick the smallest prefix that fits → place it at the next free address that's a multiple of the block size → next.

| Need | Prefix (usable) | Network | Mask | Wildcard | First usable | Last usable | Broadcast |
|---|---|---|---|---|---|---|---|
| 60 | /26 (62) | 192.168.50.0 | 255.255.255.192 | 0.0.0.63 | .1 | .62 | **.63** |
| 28 | /27 (30) | 192.168.50.64 | 255.255.255.224 | 0.0.0.31 | .65 | .94 | **.95** |
| 12 | /28 (14) | 192.168.50.96 | 255.255.255.240 | 0.0.0.15 | .97 | .110 | **.111** |
| 2 | /30 (2) | 192.168.50.112 | 255.255.255.252 | 0.0.0.3 | .113 | .114 | **.115** |

Free after allocation: `192.168.50.116 – .255` (the next aligned blocks are .116/30, .120/29, .128/25).

**Why largest-first matters:** if you placed the /28 at .0 first, the /26 could not start at .16, because a /26 must start on a multiple of 64. That leaves a gap or causes an overlap.

**Gateway check:** if the requirement were "28 workstations **plus** a gateway", that's 29 ≤ 30, so /27 still fits. "30 workstations plus a gateway" = 31 does **not** fit a /27 and moves up to /26. Read whether the number already includes the router.

### Crossing an octet boundary: `10.20.37.197/20`

```
/20 -> 255.255.240.0   interesting octet = 3rd, block = 256 - 240 = 16
3rd octet 37 -> multiples of 16: 0, 16, 32, 48 -> 37 falls in the 32 block
Network   = 10.20.32.0
Next net  = 10.20.48.0  -> Broadcast = 10.20.47.255
Usable    = 10.20.32.1 - 10.20.47.254   (2^12 - 2 = 4094)
Wildcard  = 255.255.255.255 - 255.255.240.0 = 0.0.15.255
```

Binary check on the 3rd octet: 37 = `0010 0101`. The mask 240 = `1111 0000` keeps `0010 0000` = 32. The 4th octet is all host bits, so it becomes 0 for the network and 255 for the broadcast.

### Wildcard masks

- For a contiguous subnet mask, **wildcard = inverse mask** (255 − each octet).
- In the wildcard, **0 = this bit must match**, **1 = ignore this bit**.
- `network 10.20.32.0 0.0.15.255 area 0` matches any interface IP from **10.20.32.0 to 10.20.47.255**.
- `0.0.0.0` = match exactly one address. `255.255.255.255` = match anything.
- Used in OSPF `network` statements (and ACLs, outside this course's scope). **Not** used in RIP `network` statements or `ip route`, which take a normal mask.

---

## 2. Switches, routers and wireless

### Network topologies

```
STAR                 BUS                         RING                 FULL MESH
    A                A    B    C                 A ---- B             A ------ B
    |                |    |    |                 |      |             | \    / |
B--[SW]--C       ====+====+====+====(term)       D ---- C             |  \  /  |
    |                                                                 |   \/   |
    D                                                                 |   /\   |
                                                                      C ------ D
```

| Topology | How to recognize it | Strength | Failure point / weakness |
|---|---|---|---|
| **Star** | Every node has its own cable to a central switch/hub | Easy to add nodes and isolate faults; one bad cable affects one host | The **central device** is a single point of failure |
| **Bus** | One shared backbone cable with terminators | Cheap, little cable (legacy coax Ethernet) | One break or missing terminator takes down the segment; collisions |
| **Ring** | Each node connects to two neighbors in a loop | Predictable access (token passing) | One break can stop a single ring (dual rings add redundancy) |
| **Mesh** | Multiple paths between nodes; **full** = every node to every other, n(n−1)/2 links | Redundancy; traffic reroutes around failures | Cost and cabling; full mesh grows fast (5 nodes = 10 links) |
| **Hybrid** | Mix (e.g., star-of-stars, partial-mesh WAN) | Fits real sites | Depends on the parts |

**Physical vs logical:** physical is how cables are laid out; logical is how data actually flows. A hub *looks* like a star but behaves logically like a bus, because every frame goes to every port. Modern switched Ethernet is a physical **and** logical star. Most WAN cores are **partial mesh**.

### MAC table vs routing table vs ARP cache

Example outputs from the [Section 6 lab topology](#lab-a-two-router-routed-network) (static routing version):

**SW1 – MAC address table** (Layer 2: *which port leads to this MAC?*)

```
SW1#show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0000.5e00.5301    DYNAMIC     Gi0/1     <- R1 G0/0/0 (learned on uplink)
   1    0000.5e00.5310    DYNAMIC     Fa0/1     <- PC-A
Total Mac Addresses for this criterion: 2
```

**R1 – routing table** (Layer 3: *which next hop/interface for this network?*)

```
R1#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       ... (codes trimmed)
Gateway of last resort is not set

     192.168.100.0/24 is variably subnetted, 5 subnets, 3 masks
C       192.168.100.0/26 is directly connected, GigabitEthernet0/0/0
L       192.168.100.1/32 is directly connected, GigabitEthernet0/0/0
S       192.168.100.64/26 [1/0] via 192.168.100.130
C       192.168.100.128/30 is directly connected, GigabitEthernet0/0/1
L       192.168.100.129/32 is directly connected, GigabitEthernet0/0/1
```

**ARP caches** (IP → MAC on the **local** link only)

```
R1#show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.100.1           -   0000.5e00.5301  ARPA   GigabitEthernet0/0/0
Internet  192.168.100.10          2   0000.5e00.5310  ARPA   GigabitEthernet0/0/0
Internet  192.168.100.129         -   0000.5e00.5302  ARPA   GigabitEthernet0/0/1
Internet  192.168.100.130         2   0000.5e00.5303  ARPA   GigabitEthernet0/0/1

C:\> arp -a          (on PC-A)
Interface: 192.168.100.10 --- 0x3
  Internet Address      Physical Address      Type
  192.168.100.1         00-00-5e-00-53-01     dynamic
```

(`Age -` = the router's own interface. PC-A has **no** entry for PC-B, which is remote; it only knows the gateway's MAC.)

| | MAC address table | Routing table | ARP cache |
|---|---|---|---|
| Lives on | Switch | Router / L3 switch / host | Every IPv4 host and router |
| Maps | MAC → port (per VLAN) | Network/prefix → next hop / exit interface | IPv4 → MAC (same subnet) |
| Learned from | **Source** MAC of incoming frames | Connected interfaces, static config, RIP/OSPF | ARP request/reply |
| Lookup key | Destination MAC | Destination IP (**longest prefix**) | Next-hop IP (gateway, or the host itself if local) |
| If no match | **Flood** within the VLAN (unknown unicast) | Use the default route, or **drop** + ICMP unreachable | Send an ARP request (broadcast) |
| Show | `show mac address-table` | `show ip route` / `route print` | `show ip arp` / `arp -a` |

### How a switch forwards

1. **Learn:** record the frame's **source** MAC with the incoming port and VLAN. (The switch never learns from the destination field.)
2. **Look up** the destination MAC:
   - **Known unicast** → forward out that one port.
   - **Unknown unicast**, **broadcast** (`ffff.ffff.ffff`) or multicast → **flood** out every port *in the same VLAN* except the incoming one.
   - Destination on the same port it arrived on → filter (drop).
3. Flooding **never crosses VLANs**. Each VLAN is a separate broadcast domain.

### How a router forwards

1. Receive the frame; accept it only if the destination MAC is its own (or broadcast). Remove the L2 header.
2. **Decrement TTL.** If TTL reaches 0, drop the packet and send **ICMP Time Exceeded** back to the source. That is exactly what `tracert` relies on.
3. **Longest-prefix match** against the routing table. The most specific matching route wins, regardless of AD or metric.
4. Find the next hop's MAC (ARP), build a **new frame** with src = its own outgoing MAC and dst = next-hop MAC, and send it.

**Default gateway vs default route**
- **Default gateway:** a *host* setting. The router IP on the host's own subnet that gets all off-subnet traffic.
- **Default route:** a *router* entry `0.0.0.0/0` (`S*` in IOS, shown as "Gateway of last resort is …"). It matches anything not more specific. Without it, unknown destinations are dropped.

**AD vs metric**
- **Administrative distance** compares *different sources* for the **same prefix**: connected 0 < static 1 < OSPF 110 < RIP 120. Lower is more trusted.
- **Metric** compares routes to the same prefix *within one protocol*: RIP hop count, OSPF cost. Lower is better.
- Order of decisions: **longest prefix first**, then AD (if the same prefix came from several sources), then metric (within one protocol).

### What changes hop to hop (no NAT)

PC-A → R1 → R2 → PC-B, with Windows hosts (initial TTL 128):

| Segment | Src MAC | Dst MAC | Src IP | Dst IP | TTL seen on this segment |
|---|---|---|---|---|---|
| PC-A → R1 | PC-A | R1 G0/0/0 | 192.168.100.10 | 192.168.100.74 | 128 |
| R1 → R2 | R1 G0/0/1 | R2 G0/0/1 | 192.168.100.10 | 192.168.100.74 | 127 |
| R2 → PC-B | R2 G0/0/0 | PC-B | 192.168.100.10 | 192.168.100.74 | 126 |

- **MACs change at each L3 hop** because Ethernet addressing only covers one link.
- **IPs stay the same** end-to-end (NAT would rewrite them at the edge).
- **TTL drops by 1 per router** so that routing loops can't circulate packets forever. Switches don't touch TTL.

### Static vs dynamic routing

| | Static | Dynamic (RIPv2, OSPF) |
|---|---|---|
| Configured | By hand on every router, for every remote network | Enable the protocol and advertise your connected networks; neighbors share the rest |
| Adapts to failure | No (unless you add a backup "floating" static with a higher AD) | Yes, reconverges automatically |
| Overhead | None on the wire | Hellos/updates use bandwidth and CPU |
| Best for | Small/stub networks, default route to an ISP | Larger or changing networks ([Lab 8.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.1): 25 subnets would be painful by hand) |

**Return paths:** a ping needs a route *to* the destination on every router on the way there **and** a route *back* to the source on every router on the way back. One-direction routing produces `Request timed out`: the echo request arrives, but the reply is dropped. Rule from [Lab 8.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.1): *every router needs a route to every network it isn't directly connected to* (or a default route that leads there).

### VLANs

- A **VLAN** is a separate **broadcast domain** on a switch. In practice, one VLAN = one IP subnet.
- **Same VLAN** (even on different switches, if the trunk carries it) → Layer 2 switching, no gateway needed.
- **Different VLANs** (even on the same switch) → need a **Layer 3** device: a router (router-on-a-stick) or a multilayer switch with SVIs.

| Port type | Carries | Tagging | Typical use |
|---|---|---|---|
| **Access** | One VLAN (`switchport access vlan 10`) | Untagged; host doesn't know about VLANs | PCs, printers, APs in simple setups |
| **Trunk (802.1Q)** | Many VLANs (`switchport mode trunk`) | Adds a 4-byte 802.1Q tag with the VLAN ID; the **native VLAN** (default 1) is untagged | Switch ↔ switch, switch ↔ router-on-a-stick |

- The **VLAN must exist** on each switch (`vlan 20`) **and** be **allowed on every trunk** along the path (`switchport trunk allowed vlan 10,20`). Otherwise traffic stops at that hop ([Lab 11.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-11.1)).
- **A trunk is not routing.** A trunk only keeps frames labeled with their VLAN as they cross between switches. VLAN 10 frames stay VLAN 10. To go from VLAN 10 to VLAN 20, a packet has to be routed: different subnet, gateway, TTL decremented.
- The `.1` gateways in Lab 11.1 were configured on the PCs, but no device owned them, so inter-VLAN pings failed. That's the expected result.

### Wireless: home wireless router roles

A typical "wireless router" is several devices in one box:

```
 Internet --[WAN port]--( ROUTER + NAT )--( SWITCH: LAN ports )
                              |                  |
                           DHCP server        ( AP: SSID / radio )
                              |                  |
                         hands out IP,      laptops/phones associate
                         mask, gateway, DNS     (Layer 2 bridge to LAN)
```

| Role | What it does |
|---|---|
| **Access point (AP)** | Radio; bridges Wi-Fi clients onto the wired LAN at **Layer 2** |
| **Switch** | The LAN ports; wired and wireless clients share one subnet/broadcast domain |
| **Router** | Routes between the LAN subnet and the WAN (ISP) |
| **DHCP server** | Leases IP/mask/default gateway/DNS to LAN clients |
| **NAT (usually)** | Translates private LAN IPs to the single public WAN IP |

"Wireless routing" in this course means the wireless router is a host's default gateway. The wireless link itself is Layer 2. Routing happens between the LAN and WAN interfaces.

### SSID, AP, channel, WPA2, DHCP

| Term | Controls | Exam point |
|---|---|---|
| **SSID** | The network name clients choose | Must match **exactly** (case-sensitive). Hiding the SSID is not security |
| **AP** | The radio that clients associate with | One AP can broadcast several SSIDs |
| **Channel** | Frequency the radio uses | 2.4 GHz: **1, 6, 11** are the usual non-overlapping choices for 20 MHz channels in the US. 5 GHz has many more channels |
| **WPA2** | Authentication + encryption (AES-CCMP) | **WPA2-Personal (PSK)** = shared passphrase; **WPA2-Enterprise** = 802.1X/RADIUS per-user login. Client security type **and** passphrase must match |
| **DHCP** | IP configuration after joining | Joining Wi-Fi ≠ having an IP |

**Join sequence:** scan → choose SSID → **associate** + authenticate (WPA2 handshake proves the PSK) → **DHCP DORA** → usable IP/mask/**gateway**/DNS → ping the gateway → reach other networks.

**Association vs usable lease:**
- "Connected" / strong signal = **Layer 2 association** worked.
- `ipconfig` showing `169.254.x.x` or no gateway = **DHCP failed** after association: pool exhausted, DHCP disabled, wrong VLAN, and so on.
- Wrong passphrase usually means association/authentication **fails**. You won't get an APIPA address, because you never got on the WLAN.

---

## 3. Commands: function and appearance

These are **Windows-style** host commands. The Packet Tracer PC Command Prompt imitates them. IOS router/switch commands are in [Section 6](#6-packet-tracer-and-troubleshooting). All outputs below are *example* outputs with invented addresses.

### `ipconfig`: quick IP view

```
C:\> ipconfig

Windows IP Configuration

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : home.arpa
   IPv4 Address. . . . . . . . . . . : 192.168.40.23     <- my IP
   Subnet Mask . . . . . . . . . . . : 255.255.255.0     <- /24
   Default Gateway . . . . . . . . . : 192.168.40.1      <- router on MY subnet
```

### `ipconfig /all`: good DHCP lease

```
C:\> ipconfig /all

Wireless LAN adapter Wi-Fi:

   Description . . . . . . . . . . . : Example 802.11ac Wireless Adapter
   Physical Address. . . . . . . . . : 00-00-5E-00-53-1A   <- MAC (OUI-UID)
   DHCP Enabled. . . . . . . . . . . : Yes                 <- client asks DHCP
   IPv4 Address. . . . . . . . . . . : 192.168.40.23(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Tuesday, December 8, 2026 9:02:11 AM
   Lease Expires . . . . . . . . . . : Wednesday, December 9, 2026 9:02:11 AM
   Default Gateway . . . . . . . . . : 192.168.40.1
   DHCP Server . . . . . . . . . . . : 192.168.40.1        <- who leased it
   DNS Servers . . . . . . . . . . . : 192.168.40.1        <- used by nslookup
```

`/all` adds the **MAC, DHCP status, lease times, DHCP server and DNS servers**. Those are the fields you need for DHCP and DNS problems.

### `ipconfig /all`: APIPA (DHCP failed)

```
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration IPv4 Address. . : 169.254.83.17(Preferred)   <- APIPA
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Default Gateway . . . . . . . . . :                            <- blank
```

**Meaning:** DHCP was enabled, but no DHCP server answered, so Windows picked a link-local address. It can reach other 169.254 hosts on the same link and nothing else. **Next:** check the link/Wi-Fi association, the switchport VLAN, whether the DHCP pool exists and has free addresses, then `ipconfig /release` and `ipconfig /renew`.

### `ping`: success

```
C:\> ping 192.168.40.1

Pinging 192.168.40.1 with 32 bytes of data:
Reply from 192.168.40.1: bytes=32 time=2ms TTL=64
Reply from 192.168.40.1: bytes=32 time=1ms TTL=64
Reply from 192.168.40.1: bytes=32 time=1ms TTL=64
Reply from 192.168.40.1: bytes=32 time=3ms TTL=64

Ping statistics for 192.168.40.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 3ms, Average = 1ms
```

| Field | Meaning |
|---|---|
| `bytes=32` | ICMP echo payload size (Windows default) |
| `time=` | Round-trip latency |
| `TTL=` | TTL of the **reply** when it arrived. Starting value depends on the replying OS: commonly 128 (Windows), 64 (Linux/many routers), 255 (Cisco IOS). Hops back = start − received, **only if you know the start** |
| Lost / % | Echo requests with no reply line |

### `ping`: failure types

```
Request timed out.
```
No reply came back before the timeout. Possible causes: the host is down, a firewall drops ICMP, **no route on the way there or back**, or ARP is still resolving on the first packet.

```
Reply from 192.168.40.23: Destination host unreachable.
```
The reply comes from **my own IP** (or the last router on the path). The target is on a directly attached subnet, but no ARP reply came back. **Trap:** Windows counts these lines as **Received**, so the summary can show `Lost = 0 (0% loss)` while nothing actually worked.

```
Reply from 10.0.0.1: Destination net unreachable.
```
A **router** (10.0.0.1) had no route to the destination network and sent back ICMP unreachable.

```
Reply from 10.0.0.1: TTL expired in transit.
```
The TTL hit 0 at 10.0.0.1. This usually means a **routing loop** (two routers pointing at each other).

```
PING: transmit failed. General failure.
```
The local stack couldn't send at all: no usable IP or route, adapter down, local firewall.

### `tracert`: hop-by-hop path

```
C:\> tracert 203.0.113.80

Tracing route to web.example.net [203.0.113.80]
over a maximum of 30 hops:

  1     1 ms    <1 ms    <1 ms  192.168.40.1        <- my default gateway
  2     9 ms     8 ms    10 ms  198.51.100.1        <- ISP edge
  3     *        *        *     Request timed out.  <- this hop didn't answer
  4    14 ms    13 ms    15 ms  198.51.100.77
  5    16 ms    15 ms    16 ms  203.0.113.80        <- destination reached

Trace complete.
```

**How it works:** Windows sends ICMP echo requests with TTL = 1, then 2, then 3, and so on, 3 probes per TTL. Each router that decrements TTL to 0 drops the probe and sends back **ICMP Time Exceeded**, which reveals its address. The destination answers with an echo reply, and the trace ends.

**What a `*` mid-trace can and can't tell you:**
- ✅ **Can:** that hop didn't send Time Exceeded back to you within the timeout.
- ❌ **Can't:** that the hop is down. Hops 4 and 5 answered, so packets **did** pass through hop 3. It's probably configured not to send or to rate-limit ICMP, or a filter dropped its replies.
- If **every** hop after N is `*` until hop 30 → suspect a break, filter or missing route **at or after hop N**. Confirm with `ping`, and with `show ip route` if you have access.
- Also: each line shows the reply path back to you, which can differ from the forward path.

### `nslookup`: DNS

```
C:\> nslookup web.example.net
Server:  router.home.arpa          <- DNS server used (from ipconfig /all)
Address:  192.168.40.1

Non-authoritative answer:          <- answer came from a cache, not the zone's own server
Name:    web.example.net
Address:  203.0.113.80             <- A record
```

**NXDOMAIN-style failure:**
```
C:\> nslookup nosuchhost.example.net
Server:  router.home.arpa
Address:  192.168.40.1

*** router.home.arpa can't find nosuchhost.example.net: Non-existent domain
```
The DNS server answered, and the answer is that the name doesn't exist. Check spelling/suffix.

**DNS server unreachable:**
```
DNS request timed out.
    timeout was 2 seconds.
*** Request to UnKnown timed out
```
No DNS answer at all. Check the DNS server IP in `ipconfig /all`, and `ping` it.

`nslookup` asks DNS directly and ignores the `hosts` file. A web browser uses the OS resolver (which checks the hosts file and caches first), so the two can disagree occasionally.

### Decision table: I see X → check Y next

| I see… | It means… | Check next |
|---|---|---|
| `169.254.x.x` | DHCP failed | Link/Wi-Fi association, VLAN, DHCP pool; `/renew` |
| IP OK, gateway blank | Static config incomplete, or DHCP missing `default-router` | Set the gateway / fix the DHCP pool |
| Gateway is on a different subnet from the host IP | Typo | Gateway must be inside the host's subnet |
| `ping 127.0.0.1` fails | Local TCP/IP stack broken | Reset the stack/driver (rare) |
| Ping gateway → `Destination host unreachable` from own IP | No ARP reply on the LAN | Cable, switchport, VLAN, gateway interface up/up |
| Gateway OK, remote `Request timed out` | Routing (either direction) or ICMP filter | `tracert`; `show ip route` on each router incl. return routes |
| `Destination net unreachable` from a router | That router lacks a route | Add a static route / fix the RIP/OSPF `network` |
| `TTL expired in transit` | Routing loop | Compare next hops on the routers in the loop |
| `tracert` stops at hop N, `*` to 30 | Break/filter after hop N | That router's routes / ACLs / next link |
| Ping IP works, ping name fails | DNS | `nslookup`; DNS server in `/all` |
| `nslookup` → `Non-existent domain` | Name doesn't exist | Spelling, DNS suffix, the record itself |
| `nslookup` → `request timed out` | DNS server unreachable | `ping` the DNS server; DHCP `dns-server` |
| 1 of 4 lost on the first try only | ARP warming up | Repeat; it should be 4/4 |

---

## 4. Protocols

### Recognition table

| Protocol | Layer | Carried in | Purpose | Recognition clue |
|---|---|---|---|---|
| **ICMP** | 3 (helper to IP) | IPv4, **IP protocol 1**, **no port** | Errors and diagnostics | Echo request type 8, echo reply type 0, destination unreachable 3, time exceeded 11 |
| **ARP** | 2/3 boundary | Ethernet frame, **EtherType 0x0806**, **not IP, not TCP/UDP** | Find a MAC for an IPv4 address on the **local** subnet | Request to `ffff.ffff.ffff` "Who has X? Tell Y"; reply is unicast |
| **DHCPv4** | 7 | **UDP 67 (server) / 68 (client)** | Lease IP/mask/gateway/DNS automatically | DORA; Discover sent from 0.0.0.0 to 255.255.255.255 |
| **DNS** | 7 | UDP 53 (TCP 53 for large/zone transfers) | Name → IP | `nslookup`, A records, NXDOMAIN |
| **HTTP** | 7 | **TCP 80** | Web requests/responses | GET/POST, status codes such as 200/404 |
| HTTPS (contrast) | 7 | TCP 443 (HTTP inside TLS) | Same as HTTP, but encrypted | A sniffer sees TLS, not readable HTTP headers |
| **RIPv2** | 7 (routing) | **UDP 520**, multicast 224.0.0.9 | Distance-vector IGP | Metric = **hop count**; 15 max usable, **16 = unreachable**; AD 120 |
| **OSPF** | 3 (routing) | **IP protocol 89**, **no port**, multicast 224.0.0.5/.6 | Link-state IGP | Metric = **cost** (bandwidth-based); AD 110; neighbors/areas |
| BGP | 7 (routing) | TCP 179 | Path-vector **EGP** between autonomous systems | Used between ISPs/organizations |

### TCP vs UDP (Layer 4)

| | TCP | UDP |
|---|---|---|
| Connection | Three-way handshake **SYN → SYN-ACK → ACK** | Connectionless |
| Reliability | Sequence numbers, ACKs, retransmission, ordering, flow control | Best effort; the app handles loss |
| Header | 20+ bytes | 8 bytes |
| Used by | HTTP (80), HTTPS (443), SSH (22), BGP (179) | DHCP (67/68), DNS queries (53), RIP (520), TFTP (69) |

Ports identify the **application/process**. A client uses a random **ephemeral** source port; [Lab 10.3](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.3) saw 1026 in Packet Tracer, and real Windows uses 49152–65535. The server listens on the well-known port.

### ICMP

- **Purpose:** report errors and run diagnostics for IP. It does not carry application data.
- **How:** an ICMP message sits directly inside an IP packet with protocol = 1. `ping` = echo request (8) → echo reply (0). `tracert` triggers **time exceeded (11)** from each router. A router with no route can send **destination unreachable (3)**.
- **Trap:** ICMP has **no port numbers**. "Ping uses port 7" is wrong; that's the old echo *service*, not ICMP.

### ARP

- **Purpose:** an IPv4 host knows the next-hop IP but needs its MAC to build a frame.
- **How:**
  1. Check the ARP cache.
  2. If there's no entry, broadcast an ARP **request** (dst MAC `ffff.ffff.ffff`): "Who has 192.168.100.1? Tell 192.168.100.10."
  3. The owner sends a unicast ARP **reply** with its MAC. Both sides cache the mapping.
- **Local only:** for a **remote** destination, the host ARPs for its **default gateway**, never for the remote host ([Lab 3.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-3.1) showed this when pinging 8.8.8.8). Broadcasts stop at routers.
- **Why the first ping drops:** the echo request waits, and sometimes gets dropped, while ARP resolves at each hop that has no cache entry ([Lab 8.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.1), [Lab 10.3](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.3)).
- IPv6 doesn't use ARP. It uses Neighbor Discovery, which runs over ICMPv6.

### DHCP (DHCPv4)

**DORA:**

| Step | Message | From → To | Notes |
|---|---|---|---|
| D | **Discover** | Client 0.0.0.0:68 → 255.255.255.255:67 | "Any DHCP servers?" (broadcast) |
| O | **Offer** | Server:67 → client:68 | Proposed IP, mask, gateway, DNS, lease time |
| R | **Request** | Client → broadcast:67 | "I'll take *that* server's offer" |
| A | **Ack** | Server → client | Lease confirmed; client configures the IP |

- Broadcast-based, so it stays on the local subnet unless a router relays it (`ip helper-address`, beyond this course).
- **Leases expire**. Clients renew at about 50% of the lease time. In [Lab 10.4](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.4), the leases didn't survive the router reboot (Leased = 0), but the saved pool config did.
- **Excluded addresses** keep static devices (gateway, servers, printers) out of the pool.

Cisco IOS router as DHCP server (pattern from [Lab 10.4](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.4)):

```
! global configuration mode
R1(config)# ip dhcp excluded-address 192.168.100.1 192.168.100.9
R1(config)# ip dhcp pool LAN-A
R1(dhcp-config)# network 192.168.100.0 255.255.255.192
R1(dhcp-config)# default-router 192.168.100.1
R1(dhcp-config)# dns-server 192.168.100.1
R1(dhcp-config)# end
R1# show ip dhcp pool
R1# show ip dhcp binding        ! which MAC got which IP
```

### DNS (supporting topic)

- Resolves **names → IPs**. Clients send queries (usually UDP 53) to the DNS server from their IP config.
- A records = IPv4, AAAA = IPv6, CNAME = alias.
- "Non-authoritative answer" = the reply came from a resolver's cache, not the zone owner. That's normal.
- **Symptom pattern:** `ping 203.0.113.80` works but `ping web.example.net` fails → DNS, not routing.

### HTTP

- **Purpose:** request/response protocol for web content. The client sends `GET /index.html`, and the server answers with a status (`200 OK`, `404 Not Found`) plus content.
- **How:** TCP handshake to port **80** → HTTP request → response. In [Lab 10.3](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.3), the PDU showed IP protocol 0x06 (TCP), dst port 80, and PSH+ACK flags carrying the request.
- **HTTPS** wraps HTTP in TLS on TCP 443. A sniffer sees the TLS handshake and encrypted data, not the HTTP headers. In [Lab 10.4](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.4), the sniffer showed TCP segments to port 80 but nothing decoded as HTTP, which shows that the port alone doesn't prove what the payload is.

### RIPv2

- **Type:** distance-vector **IGP**. "Routing by rumor": each router periodically sends its table to its neighbors (every 30 s) over **UDP 520** to **224.0.0.9**.
- **Metric:** **hop count**. 1–15 is usable; **16 = unreachable (infinity)**. That caps RIP networks at 15 hops.
- **AD 120.** Classless (sends subnet masks), unlike RIPv1.
- **Loop prevention:** split horizon (don't advertise a route back out the interface it was learned on; [Lab 9.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.1) saw this), route poisoning (metric 16), hold-down timers.

### OSPF

- **Type:** link-state **IGP**. Routers form **neighbor adjacencies** with Hellos, flood **LSAs** describing their links, build an identical link-state database, and each runs **SPF (Dijkstra)** to compute its own best paths.
- **Runs directly over IP protocol 89**, with no TCP/UDP port. Multicast 224.0.0.5 (all OSPF routers) and 224.0.0.6 (DR/BDR).
- **Metric = cost** = sum of the outgoing interface costs (Cisco default reference: 100 Mbps ÷ bandwidth). FastEthernet = 1, default serial (1.544 Mbps) = 64. In [Lab 9.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.2): 64 + 1 = 65 and 64 + 64 = 128. On Cisco's default, Fast Ethernet and Gigabit Ethernet **both** cost 1.
- **AD 110.** Converges fast, scales with **areas** (area 0 = backbone), and sends updates when something changes, not full tables on a timer.
- **Router ID:** manual `router-id` → else the highest loopback IP → else the highest active interface IP.
- **Process ID** (`router ospf 1`) is **local only**. Neighbors don't need matching IDs. **Area** numbers must match on a link.

### IGP vs EGP

| | IGP (Interior Gateway Protocol) | EGP (Exterior Gateway Protocol, the *category*) |
|---|---|---|
| Routes | **Inside** one autonomous system (one organization) | **Between** autonomous systems (ISPs, large orgs) |
| Examples | **RIPv2, OSPF**, EIGRP, IS-IS | **BGP** (the only EGP in practical use) |
| Priority | Fast convergence, best path by metric | Policy control, scale (the whole Internet) |

**Trap:** there was also an early protocol literally named **EGP** (RFC 904), replaced by BGP. When a question says "OSPF is an IGP, BGP is an EGP," it means the **category**.

### Cisco lab patterns

All examples use the [Section 6 Lab A](#lab-a-two-router-routed-network) addressing. Use **one** routing method at a time in a lab. If you leave static routes in place, they win over RIP/OSPF because AD 1 beats 110/120.

**Static routes (global config mode)**

```
! R1: reach LAN B via R2's link address
R1(config)# ip route 192.168.100.64 255.255.255.192 192.168.100.130
! R2: return route to LAN A via R1's link address
R2(config)# ip route 192.168.100.0 255.255.255.192 192.168.100.129
```

Syntax: `ip route <destination network> <subnet mask> <next-hop IP>`. Use the **subnet mask**, not a wildcard. The next hop is the **neighbor's** IP on the shared link.

**Default route (stub router pointing everything at one neighbor)**

```
R2(config)# ip route 0.0.0.0 0.0.0.0 192.168.100.129
R2# show ip route | include 0.0.0.0
S*    0.0.0.0/0 [1/0] via 192.168.100.129
```

**Floating static** (backup only, used if the dynamic route disappears): `ip route 192.168.100.64 255.255.255.192 192.168.100.130 130`. AD 130 is worse than RIP's 120.

**RIPv2 (router config mode)**

```
R1(config)# router rip
R1(config-router)# version 2           ! RIPv2: sends masks, uses multicast 224.0.0.9
R1(config-router)# no auto-summary     ! don't summarize to classful boundaries
R1(config-router)# network 192.168.100.0
R1(config-router)# end
```

**IOS `network` under RIP is classful and takes no mask or wildcard.** `network 192.168.100.0` enables RIP on **every** interface inside 192.168.100.0/24, so here one statement covers both LAN A and the R1–R2 link. If you type `network 10.10.20.0`, IOS stores it as `network 10.0.0.0`. Typing `network 192.168.100.0 0.0.0.63` (OSPF-style) is an error under RIP. Use `no auto-summary` so subnets of the same major network aren't collapsed into one classful route at a boundary. It doesn't matter in Lab A, but it's the safe habit.

**Single-area OSPF (router config mode)**

```
R1(config)# router ospf 1                                  ! 1 = local process ID
R1(config-router)# network 192.168.100.0 0.0.0.63 area 0     ! LAN A  (G0/0/0)
R1(config-router)# network 192.168.100.128 0.0.0.3 area 0    ! R1-R2 link (G0/0/1)
R1(config-router)# end

R2(config)# router ospf 1
R2(config-router)# network 192.168.100.64 0.0.0.63 area 0    ! LAN B  (G0/0/0)
R2(config-router)# network 192.168.100.128 0.0.0.3 area 0    ! link   (G0/0/1)
```

`network <address> <wildcard> area <n>` doesn't "advertise a network" directly. It **selects local interfaces** whose IPs fall in that range, enables OSPF on them, and advertises their connected subnets.

### Spotting routing problems

**Missing match (RIP/OSPF `network` doesn't cover an interface):**
```
R2# show ip protocols
Routing Protocol is "ospf 1"
  Router ID 192.168.100.130
  Routing for Networks:
    192.168.100.64 0.0.0.63 area 0
                                   <- link 192.168.100.128/30 missing!
```
→ No neighbor on G0/0/1 and no routes learned. Fix: add `network 192.168.100.128 0.0.0.3 area 0`.

**No OSPF neighbor:**
```
R1# show ip ospf neighbor
R1#                              <- empty: no adjacency
```
Check in order: link up/up (`show ip interface brief`) → both ends in the **same subnet** → a `network` statement matches the link on **both** routers → **same area** → not passive. A healthy adjacency looks like this:
```
Neighbor ID     Pri   State           Dead Time   Address         Interface
192.168.100.130   1   FULL/DR         00:00:35    192.168.100.130 GigabitEthernet0/0/1
```
(On Ethernet you see DR/BDR roles. On point-to-point serial links, like [Lab 9.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.2), it shows `FULL/ -`.)

**Missing return route:** PC-A → PC-B gives `Request timed out`, but R1's table has the `S`/`O` route to 192.168.100.64/26. Check **R2**: if it has no route to 192.168.100.0/26, the echo **reply** is dropped at R2. `tracert` from PC-B toward PC-A shows it: R2 answers hop 1, then `Destination net unreachable` or timeouts. Fix: add the route on R2 (or the missing `network` statement).

---

## 5. Security

### CIA triad

| Goal | Means | Clear example | Control | Common wrong answer |
|---|---|---|---|---|
| **Confidentiality** | Only authorized people can **read** it | Someone sniffs a plaintext HTTP login on the Wi-Fi | Encryption (HTTPS, WPA2), access control | Calling a backup a confidentiality control; backups serve **availability** |
| **Integrity** | Data isn't **changed** without detection | An attacker alters a bank transfer amount in transit | Hashes, digital signatures, TCP/TLS integrity checks | Saying encryption alone guarantees integrity; integrity is about **detecting change** |
| **Availability** | Authorized users can **reach** it when needed | A DoS flood makes the web server unreachable; a single switch fails in a star | Redundancy, backups, UPS, DoS protection | Labeling a DoS a confidentiality breach; nothing was disclosed |

Test tip: ask *what was harmed?* Read/seen → C. Altered → I. Blocked or down → A.

### Firewalls

- A **firewall enforces policy**: it **permits or denies** traffic by rules (source/destination IP, protocol, port; sometimes application). Its default posture is usually **implicit deny** for anything not permitted.
- **Stateless** (packet filter): judges each packet alone against the rules.
- **Stateful:** tracks connections, so return traffic for a session opened from inside is allowed automatically. Most modern firewalls are stateful.
- Lab-relevant note: [Lab 1.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-1.1) turned the Windows host firewall off to test pings. Windows Firewall blocks inbound ICMP echo by default, so a "Request timed out" can be policy, not a broken network. **Turn it back on afterward.**

### IDS vs IPS

| | IDS (Intrusion **Detection** System) | IPS (Intrusion **Prevention** System) |
|---|---|---|
| Typical placement | **Out of band**: watches a copy of traffic (SPAN/mirror port or tap) | **Inline**: traffic passes *through* it |
| Action | **Detects and alerts/logs** | **Detects and blocks/drops** in real time |
| Impact if it fails | Traffic still flows; you lose visibility | Can interrupt traffic (fail-open/closed choice) |
| Risk of false positive | An unnecessary alert | Legitimate traffic gets **blocked** |

**How to tell on a test:** "alerts the admin," "monitors a copy," "passive" → **IDS**. "Drops the packet," "inline," "stops the attack" → **IPS**. A firewall decides on **policy** (is this allowed?). IDS/IPS decide on **signatures/anomalies** (does this look malicious?).

The [Lab 10.4](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.4) sniffer reasons (troubleshooting, security monitoring, performance, compliance) are what an IDS sensor is used for.

---

## 6. Packet Tracer and troubleshooting

IOS prompts identify the mode: `R1>` user EXEC · `R1#` privileged EXEC (`enable`) · `R1(config)#` global config (`configure terminal`) · `R1(config-if)#` interface · `R1(config-router)#` routing protocol · `R1(config-vlan)#` VLAN · `R1(dhcp-config)#` DHCP pool. `show` commands run from `#`. From config mode, prefix them with `do`.

### Lab A: two-router routed network

**Sample hardware:** 2× ISR4331 routers (onboard GigabitEthernet0/0/0–0/0/2), 2× 2960-24TT switches (Fa0/1–24, Gig0/1–2), 2× PC-PT.

```
 PC-A                                                                  PC-B
 Fa0                                                                   Fa0
  |  straight-through                                 straight-through  |
 Fa0/1                                                                Fa0/1
 [SW1]Gi0/1 ---straight--- G0/0/0[R1]G0/0/1 ===cross-over=== G0/0/1[R2]G0/0/0 ---straight--- Gi0/1[SW2]
          LAN A 192.168.100.0/26      link 192.168.100.128/30      LAN B 192.168.100.64/26
```

**Addressing table**

| Device | Interface | IP address | Mask | Default gateway |
|---|---|---|---|---|
| R1 | G0/0/0 | 192.168.100.1 | 255.255.255.192 (/26) | — |
| R1 | G0/0/1 | 192.168.100.129 | 255.255.255.252 (/30) | — |
| R2 | G0/0/1 | 192.168.100.130 | 255.255.255.252 (/30) | — |
| R2 | G0/0/0 | 192.168.100.65 | 255.255.255.192 (/26) | — |
| PC-A | Fa0 | 192.168.100.10 | 255.255.255.192 | 192.168.100.1 |
| PC-B | Fa0 | 192.168.100.74 | 255.255.255.192 | 192.168.100.65 |
| SW1, SW2 | — | none needed (L2 only) | — | — |

**Cabling choices**
- **Straight-through:** PC ↔ switch, switch ↔ router. These are unlike devices.
- **Router ↔ router (Ethernet):** classic rule = **cross-over**, because they're like devices. Many modern Gigabit ports do Auto-MDI/MDIX and accept either cable. In Packet Tracer, choose copper cross-over. If a like-to-like link stays red with straight-through, the cable is the first suspect.
- **Serial variant (only if you choose serial):** power off each 4331, add a **NIM-2T** module, and power on. You get `Serial0/1/0`. Use a **Serial DCE** cable. On the router at the **DCE** end (the clock icon in PT; `show controllers Serial0/1/0` confirms), add `clock rate 64000`. Without a clock you get **up/down**. On a serial link, OSPF cost becomes 64 instead of 1.

**Step 1: PC IP settings.** PC-A → **Desktop** tab → **IP Configuration** → Static → IPv4 Address `192.168.100.10`, Subnet Mask `255.255.255.192`, Default Gateway `192.168.100.1`. Same for PC-B with its values. (Config tab → FastEthernet0 sets the same IP/mask; the gateway is under Config → Settings.)

**Step 2: router interfaces**

```
! R1 — from user EXEC to global config
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface GigabitEthernet0/0/0
R1(config-if)# description LAN-A
R1(config-if)# ip address 192.168.100.1 255.255.255.192
R1(config-if)# no shutdown
R1(config-if)# interface GigabitEthernet0/0/1
R1(config-if)# description Link-to-R2
R1(config-if)# ip address 192.168.100.129 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# end
```

```
! R2
Router> enable
Router# configure terminal
Router(config)# hostname R2
R2(config)# interface GigabitEthernet0/0/0
R2(config-if)# description LAN-B
R2(config-if)# ip address 192.168.100.65 255.255.255.192
R2(config-if)# no shutdown
R2(config-if)# interface GigabitEthernet0/0/1
R2(config-if)# description Link-to-R1
R2(config-if)# ip address 192.168.100.130 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# end
```

Router interfaces are **shut down by default**. Forgetting `no shutdown` = `administratively down`.

**Step 3: routes in BOTH directions** (static version; RIPv2/OSPF versions are in [Section 4](#cisco-lab-patterns))

```
R1# configure terminal
R1(config)# ip route 192.168.100.64 255.255.255.192 192.168.100.130   ! to LAN B
R1(config)# end

R2# configure terminal
R2(config)# ip route 192.168.100.0 255.255.255.192 192.168.100.129    ! back to LAN A
R2(config)# end
```

**Step 4: save (privileged EXEC)**

```
R1# copy running-config startup-config
Destination filename [startup-config]?     <- press Enter
[OK]
```

(`copy run start` and `write memory` do the same thing. PT's Config tab → **Save** button writes NVRAM too.) Unsaved changes are lost on reload, as the power-cycle steps in [Lab 9.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.1) showed.

**Step 5: verify in order** (stop at the first failure, fix it, then continue)

| # | Test | From | Command | Proves |
|---|---|---|---|---|
| 1 | Interfaces | R1, R2 | `show ip interface brief` | up/up and correct IPs |
| 2 | Local gateway | PC-A | `ping 192.168.100.1` | PC-A IP/mask, cable, SW1, R1 G0/0/0 |
| 3 | Router link | R1 | `ping 192.168.100.130` | R1–R2 link, cable type, link IPs |
| 4 | Routes | R1, R2 | `show ip route` | `S` (or `R`/`O`) for the far LAN on **both** |
| 5 | Remote gateway | PC-A | `ping 192.168.100.65` | R1's forward route + R2's return route |
| 6 | Remote PC | PC-A | `ping 192.168.100.74` | End-to-end; PC-B gateway correct |
| 7 | Path | PC-A | `tracert 192.168.100.74` | Expect hops .1 → .130 → .74 |

**Expected `show ip interface brief` on R1** (example)

```
R1# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0/0   192.168.100.1   YES manual up                    up
GigabitEthernet0/0/1   192.168.100.129 YES manual up                    up
GigabitEthernet0/0/2   unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

| Status / Protocol | Meaning | Usual fix |
|---|---|---|
| `up / up` | Working at L1 and L2 | — |
| `administratively down / down` | `shutdown` in config (router default) | `no shutdown` |
| `down / down` | No physical link: cable unplugged/wrong type, far end off or shut | Cable, far end |
| `up / down` | L1 OK, L2 not: e.g., serial with no clock rate or an encapsulation mismatch | `clock rate` on DCE, matching encapsulation |

**Expected PC-A ping to PC-B** (example; first-try ARP loss is possible)

```
C:\>ping 192.168.100.74

Pinging 192.168.100.74 with 32 bytes of data:

Request timed out.
Reply from 192.168.100.74: bytes=32 time<1ms TTL=126
Reply from 192.168.100.74: bytes=32 time<1ms TTL=126
Reply from 192.168.100.74: bytes=32 time<1ms TTL=126
```

TTL=126: PC-B's reply started at 128 (Packet Tracer PCs act like Windows) and crossed R2 and R1.

### Simple PDU vs ping

| | **Add Simple PDU** (closed envelope) | CLI `ping` on a PC |
|---|---|---|
| What it sends | One ICMP echo | 4 ICMP echoes (by default) |
| Where the result shows | **PDU list** (bottom right): Last Status *Successful/Failed* | Command Prompt text: replies, TTL, loss % |
| Shows TTL/latency | No | Yes |
| Best use | Quick reachability check; drive **Simulation** events | Exam-style output reading, repeat tests |

Both test ICMP reachability, but they are **different interfaces with different output**. Don't describe a PDU "Successful" line as ping output.

**See ARP + ICMP in Simulation mode:**
1. Click **Simulation** (bottom right). **Edit Filters** → show only **ARP** and **ICMP**.
2. Add a Simple PDU from PC-A to PC-B (or type `ping` on PC-A).
3. Click **Capture/Forward** one step at a time. First you see an **ARP** broadcast from PC-A for 192.168.100.1, flooded by SW1, and R1's unicast reply. Then ICMP moves to R1, then R1 may ARP for .130, and so on.
4. Click an event's colored box → **OSI Model** / **Inbound/Outbound PDU Details** to compare the MACs (they change) and IPs (they don't) at each hop.
5. In Realtime, a **first** PDU/ping can fail while ARP resolves. Check the events, then **retest** before assuming the config is wrong.

### Lab B: VLANs across two switches

```
  PC1 (VLAN10)  PC2 (VLAN20)                PC3 (VLAN10)  PC4 (VLAN20)
     Fa0/1        Fa0/2                        Fa0/1        Fa0/2
        \          /                              \          /
         [ SW-A ]Gi0/1 ======= 802.1Q trunk ======= Gi0/1[ SW-B ]
                      (copper cross-over, as in Lab 11.1)
```

| VLAN | Name | Subnet | Hosts |
|---|---|---|---|
| 10 | STAFF | 192.168.110.0/24 | PC1 .11, PC3 .12 |
| 20 | LAB | 192.168.120.0/24 | PC2 .11, PC4 .12 |

**Configure SW-A** (repeat on SW-B with the same VLANs/ports)

```
SW-A> enable
SW-A# configure terminal
SW-A(config)# vlan 10
SW-A(config-vlan)# name STAFF
SW-A(config-vlan)# vlan 20
SW-A(config-vlan)# name LAB
SW-A(config-vlan)# exit
SW-A(config)# interface FastEthernet0/1
SW-A(config-if)# switchport mode access
SW-A(config-if)# switchport access vlan 10
SW-A(config-if)# interface FastEthernet0/2
SW-A(config-if)# switchport mode access
SW-A(config-if)# switchport access vlan 20
SW-A(config-if)# interface GigabitEthernet0/1
SW-A(config-if)# switchport mode trunk
SW-A(config-if)# switchport trunk allowed vlan 10,20
SW-A(config-if)# end
SW-A# copy running-config startup-config
```

(A 2960 only supports 802.1Q, so no `encapsulation` command is needed. On a 3560 multilayer switch, set `switchport trunk encapsulation dot1q` **before** `switchport mode trunk`.)

**Verify** (examples)

```
SW-A# show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/3, Fa0/4, Fa0/5, Fa0/6
                                                ... Fa0/24, Gig0/2
10   STAFF                            active    Fa0/1
20   LAB                              active    Fa0/2
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```
Trunk ports (Gig0/1) **don't appear** in `show vlan brief`. That's normal. Use `show interfaces trunk` for them.

```
SW-A# show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      10,20

Port        Vlans allowed and active in management domain
Gig0/1      10,20

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      10,20
```

```
SW-A# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    0000.5e00.5311    DYNAMIC     Fa0/1      <- PC1
  10    0000.5e00.5313    DYNAMIC     Gig0/1     <- PC3, learned across the trunk
  20    0000.5e00.5312    DYNAMIC     Fa0/2      <- PC2
  20    0000.5e00.5314    DYNAMIC     Gig0/1     <- PC4, learned across the trunk
```

**Correct behavior:** PC1 ↔ PC3 ✅ and PC2 ↔ PC4 ✅ (same VLAN across the trunk). PC1 ↔ PC2 ❌ and PC1 ↔ PC4 ❌ (different VLANs/subnets, and no Layer 3 device).

**Broken example:** someone configured SW-B's trunk with `switchport trunk allowed vlan 10`.

```
SW-B# show interfaces trunk
Port        Vlans allowed on trunk
Gig0/1      10                        <- VLAN 20 missing
```

| Symptom | PC1 ↔ PC3 works; PC2 ↔ PC4 fails; both PCs' IPs and masks are correct |
|---|---|
| Next command | `show interfaces trunk` on **both** switches; compare the allowed lists |
| Expected | `10,20` on both ends |
| Fix | `SW-B(config-if)# switchport trunk allowed vlan add 20` |
| Retest | PC2 → PC4 ping; `show mac address-table vlan 20` shows PC2's MAC on Gig0/1 of SW-B |

**Trap:** `switchport trunk allowed vlan 20` *without* `add` **replaces** the list, so VLAN 10 breaks next.

**Another broken example:** PC4 can't reach PC2, and `show vlan brief` on SW-B shows Fa0/2 under **VLAN 1 default**. The access VLAN was never set. Fix: `switchport access vlan 20` on Fa0/2.

**Supplemental (beyond Lab 11.1): inter-VLAN routing.** Only if a question asks how VLAN 10 could reach VLAN 20.

```
! Router-on-a-stick: switch port to router = trunk; one subinterface per VLAN
R1(config)# interface GigabitEthernet0/0/0
R1(config-if)# no shutdown
R1(config-if)# interface GigabitEthernet0/0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.110.1 255.255.255.0
R1(config-subif)# interface GigabitEthernet0/0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.120.1 255.255.255.0

! Or a multilayer switch with SVIs
MLS(config)# ip routing
MLS(config)# interface vlan 10
MLS(config-if)# ip address 192.168.110.1 255.255.255.0
MLS(config-if)# no shutdown
MLS(config-if)# interface vlan 20
MLS(config-if)# ip address 192.168.120.1 255.255.255.0
MLS(config-if)# no shutdown
```

Then each PC's default gateway = its VLAN's `.1`.

### Lab C: wireless LAN

```
 Laptop-PT ))) ((( [Wireless router: WRT300N-style]  Internet/WAN port --- (optional upstream router)
 (WPC300N card)       LAN 192.168.130.0/24, gateway .1, DHCP .100+
                      SSID NET150-LAB, WPA2-PSK
```

**Device differences (don't treat these as one UI):**
- **Wireless router** (e.g., WRT300N): router + switch + AP + DHCP + NAT. Configured from its **GUI** tab (web-style pages). Changes need **Save Settings**.
- **AccessPoint-PT**: an AP only, with no routing or DHCP. Configured under Config → Port 1 (SSID, authentication). Needs a separate DHCP source.
- **Cisco ISR router**: DHCP is configured in **IOS CLI** (`ip dhcp pool`, Section 4). Different tool, same DORA.
- **Laptop-PT**: ships with a **wired** NIC. Menu labels vary by PT version and model, so match what's on your screen.

**Steps**
1. **Router LAN + DHCP** (wireless router GUI → Setup / Basic Setup): Router IP `192.168.130.1`, mask `255.255.255.0`. DHCP Server **Enabled**, start address `192.168.130.100`, maximum users e.g. 50. Save Settings.
2. **SSID + channel** (Wireless → Basic Wireless Settings): Network Name (SSID) `NET150-LAB`, channel e.g. 6. Save Settings.
3. **Security** (Wireless → Wireless Security): **WPA2 Personal**, encryption **AES**, passphrase (8+ characters). Save Settings.
4. **Laptop hardware:** Laptop → Physical tab → **power off** → drag out the wired module → drag in a compatible wireless module (e.g., **WPC300N** for a 2.4 GHz WRT300N) → **power on**. With no wireless card, the laptop has nothing to associate with.
5. **Join:** Desktop → **PC Wireless** → Connect → choose `NET150-LAB` → enter the passphrase. (Or Config → Wireless0: SSID, WPA2-PSK, passphrase, and IP Configuration = DHCP.) The dashed wireless line appears when associated.
6. **Verify:**

| Check | Where | Expect |
|---|---|---|
| Association | Wireless line in the workspace; PC Wireless link info | Connected to `NET150-LAB`, WPA2 |
| Lease | Desktop → Command Prompt → `ipconfig /all` | 192.168.130.100+, mask /24, gateway 192.168.130.1, **not** 169.254.x.x |
| Gateway | `ping 192.168.130.1` | Replies |
| Beyond the router (if a WAN/upstream network exists) | `ping <host on other network>` | Replies. Outbound works through NAT; unsolicited inbound to the laptop usually doesn't |

**Wireless troubleshooting**

| Symptom | Likely cause | Next check → fix → retest |
|---|---|---|
| No wireless line at all | No wireless NIC, SSID typo, wrong security type/passphrase | Laptop Physical tab; compare SSID/WPA2/AES/passphrase exactly → rejoin |
| Associated but `169.254.x.x` | DHCP off/out of addresses on the wireless router | Setup page: DHCP Enabled, start/max users → `ipconfig /renew` |
| Lease OK, gateway pings, other network fails | WAN side not configured; upstream router has no route | WAN settings; upstream `show ip route` |
| Works for one laptop, not the second | Second laptop not converted to wireless, or max users reached | Physical tab; DHCP max users |

### Troubleshooting flow

Work **bottom-up** and from your own host outward. Change **one** thing, then retest.

```
1. Link / cable / interface status   -> lights, cable type, show ip interface brief
2. Switchport / VLAN / trunk          -> show vlan brief, show interfaces trunk
3. Host address / mask / gateway      -> ipconfig /all (same subnet as gateway?)
4. ARP and routing / RETURN path      -> arp -a, show ip route on every router both ways,
                                         show ip ospf neighbor, show ip protocols
5. DNS / application                  -> nslookup, browser, service on/off
```

**Command kit (from my labs)**

| Command | Where | Look for |
|---|---|---|
| `show ip interface brief` | Router/switch `#` | IPs; up/up vs down/down vs administratively down |
| `show ip route` | Router `#` | `C/L/S/R/O` entries for every network; gateway of last resort |
| `show ip ospf neighbor` | Router `#` | One `FULL` neighbor per OSPF link |
| `show ip protocols` | Router `#` | Which networks RIP/OSPF is actually running on |
| `show ip dhcp pool` / `show ip dhcp binding` | Router `#` | Leased count, range, who has which IP |
| `show vlan brief` / `show interfaces trunk` | Switch `#` | Access port VLAN; allowed VLANs on trunks |
| `show mac address-table` | Switch `#` | MAC learned on the expected port/VLAN |
| `arp -a` | PC | Gateway MAC present? |
| `ipconfig /all`, `ping`, `tracert`, `nslookup` | PC | See [Section 3](#3-commands-function-and-appearance) |

### Failure stories

**1. Wrong mask**
- *Symptom:* PC-A (configured `192.168.100.10 / 255.255.255.0` by mistake) can reach R1 but not PC-B. Ping gives `Destination host unreachable` from its own IP.
- *Why:* With /24, PC-A thinks 192.168.100.74 is **local**, so it ARPs for it directly instead of sending to the gateway. No one answers, because PC-B is behind R2.
- *Next:* `ipconfig` → mask should be 255.255.255.192. *Fix:* correct the mask. *Retest:* ping .74 → replies with TTL 126.

**2. Wrong gateway**
- *Symptom:* PC-B can ping other hosts on LAN B but nothing remote. `ipconfig` shows gateway `192.168.100.1`.
- *Why:* That's R1's LAN A address. It's not on PC-B's subnet, so PC-B can't use it.
- *Fix:* set the gateway to `192.168.100.65`. *Retest:* `ping 192.168.100.65`, then PC-A.

**3. Access VLAN mismatch / trunk missing a VLAN**
- *Symptom:* PC2 ↔ PC4 fails, PC1 ↔ PC3 works ([Lab B](#lab-b-vlans-across-two-switches)).
- *Next:* `show vlan brief` (is each PC's port in VLAN 20?) → `show interfaces trunk` on both switches (is 20 allowed and active?).
- *Fix:* `switchport access vlan 20` / `switchport trunk allowed vlan add 20`. *Retest:* ping; check the MAC table in VLAN 20.

**4. Missing return route**
- *Symptom:* PC-A → PC-B `Request timed out`. R1 has `S 192.168.100.64/26`. PC-A can ping R2's link IP .130? That also times out.
- *Why:* The packets reach R2, but R2 has no route back to 192.168.100.0/26. (The ping to .130 fails too, because the reply's destination is PC-A's LAN.)
- *Next:* `show ip route` on **R2**. *Fix:* `ip route 192.168.100.0 255.255.255.192 192.168.100.129` (or the missing RIP/OSPF `network`). *Retest:* ping, `tracert`.

**5. "IP works, hostname doesn't"**
- *Symptom:* `ping 203.0.113.80` OK. `ping web.example.net` → `Ping request could not find host web.example.net.`
- *Next:* `ipconfig /all` → DNS Servers present/correct? `nslookup web.example.net` → timeout (server unreachable) or NXDOMAIN (name/record problem).
- *Fix:* correct the DNS server (static or DHCP `dns-server`), or the record/spelling. *Retest:* `nslookup`, then ping by name.

**6. Interface administratively down**
- *Symptom:* PC-A can't ping its gateway. `show ip interface brief` on R1: G0/0/0 `administratively down down`.
- *Fix:* `interface g0/0/0` → `no shutdown`. *Retest:* up/up, ping .1. Save the config.

**7. OSPF network statement misses the link**
- *Symptom:* `show ip ospf neighbor` is empty on both routers; only `C`/`L` routes appear.
- *Next:* `show ip protocols` → no statement covers 192.168.100.128/30 (or the wildcard is wrong, e.g. `0.0.0.255` from a different subnet, or the areas don't match).
- *Fix:* `network 192.168.100.128 0.0.0.3 area 0` on both. *Retest:* `FULL` neighbor; `O` routes appear.

---

## 7. Practice problems

Solve first, then open the answer. Show the block size and boundaries every time.

### P1: VLSM

You're given **172.16.40.0/23**. Each LAN number **already includes** the router's gateway address.
- Library LAN: 200 hosts
- Dorm LAN: 100 hosts
- Admin LAN: 50 hosts
- Two router-to-router links

Allocate largest first. Give network, prefix, usable range, broadcast and wildcard for each, and the first free address afterward.

<details>
<summary>Answer P1</summary>

| LAN | Fits in | Network | Usable | Broadcast | Wildcard |
|---|---|---|---|---|---|
| Library 200 | /24 (254) | 172.16.40.0/24 | .40.1 – .40.254 | 172.16.40.255 | 0.0.0.255 |
| Dorm 100 | /25 (126) | 172.16.41.0/25 | .41.1 – .41.126 | 172.16.41.127 | 0.0.0.127 |
| Admin 50 | /26 (62) | 172.16.41.128/26 | .41.129 – .41.190 | 172.16.41.191 | 0.0.0.63 |
| Link 1 | /30 (2) | 172.16.41.192/30 | .41.193 – .41.194 | 172.16.41.195 | 0.0.0.3 |
| Link 2 | /30 (2) | 172.16.41.196/30 | .41.197 – .41.198 | 172.16.41.199 | 0.0.0.3 |

First free: **172.16.41.200** (172.16.41.200 – .255 remain: an aligned /29 at .200, /28 at .208, /27 at .224).

Why /24 for 200: 2^7 − 2 = 126 is too small, and 2^8 − 2 = 254 fits. The /23 spans two third-octet values (40 and 41), so the Library /24 uses all of .40 and everything else packs into .41. Each block starts on a multiple of its size (.128 is a multiple of 64, .192 and .196 are multiples of 4).
</details>

### P2: Crossing an octet boundary

Host **172.18.77.130/21**. Find the mask, block size, network, broadcast, usable range, host count and wildcard.

<details>
<summary>Answer P2</summary>

- /21 → mask **255.255.248.0**. Interesting octet = 3rd, block = 256 − 248 = **8**.
- Multiples of 8 in the 3rd octet: …64, **72**, 80… → 77 falls in the 72 block.
- Network **172.18.72.0**, next network 172.18.80.0 → broadcast **172.18.79.255**.
- Usable **172.18.72.1 – 172.18.79.254**, 2^11 − 2 = **2046** hosts.
- Wildcard **0.0.7.255**.
- Binary check: 77 = `0100 1101`, 248 = `1111 1000`, AND = `0100 1000` = 72. ✔
</details>

### P3: Wildcard

(a) Write the OSPF `network` statement (area 0) that matches every interface in **10.6.64.0/19**.
(b) Which of these interface IPs does it match: 10.6.95.200, 10.6.96.1, 10.6.64.5?
(c) A classmate wrote `network 10.6.64.0 255.255.224.0 area 0`. What's wrong?

<details>
<summary>Answer P3</summary>

(a) /19 mask = 255.255.224.0 → wildcard = 255.255.255.255 − 255.255.224.0 = **0.0.31.255** → `network 10.6.64.0 0.0.31.255 area 0`.

(b) The range is 10.6.64.0 – 10.6.95.255 (3rd octet 64 + 31 = 95). **10.6.95.200 ✔, 10.6.64.5 ✔, 10.6.96.1 ✘.**

(c) They used the **subnet mask** where OSPF expects a **wildcard**. Read as a wildcard, 255.255.224.0 means "ignore the first two octets and most of the third," so it matches far more than intended. IOS accepts it without an error, which makes it easy to miss.
</details>

### P4: Same subnet?

For each pair, decide whether the hosts are on the same subnet and whether they need a router to talk.

(a) 192.168.7.100/27 and 192.168.7.130/27
(b) 10.20.37.197/20 and 10.20.40.10/20
(c) PC-1 is 192.168.7.100 **/24**, PC-2 is 192.168.7.130 **/27**, gateway .129 for PC-2.

<details>
<summary>Answer P4</summary>

(a) Block 32: .100 is in **.96/27** (.96–.127); .130 is in **.128/27** (.128–.159). **Different** → need a router.

(b) Block 16 in the 3rd octet: 37 and 40 both fall in **32–47** → both in **10.20.32.0/20**. **Same** subnet; no router needed.

(c) **Mask mismatch.** PC-1 (/24) thinks .130 is local and ARPs for it directly. PC-2 (/27) thinks .100 is remote and sends replies to its gateway .129. Traffic may work one way, partly, or not at all depending on the router. The fix is consistent masks. Always compute "same subnet" from **each host's own** mask.
</details>

### P5: Equal subnets

Split **192.168.60.0/24** so you have at least **6** equal subnets with as many hosts per subnet as possible. Give the prefix, hosts per subnet, and the range of the 6th subnet.

<details>
<summary>Answer P5</summary>

2^3 = 8 ≥ 6 → borrow 3 bits → **/27**, **30 usable** each, block 32. Subnets: .0, .32, .64, .96, .128, **.160**, .192, .224. 6th = **192.168.60.160/27**, usable **.161–.190**, broadcast **.191**.
</details>

### P6: Route lookup with overlapping prefixes (1)

```
R5# show ip route
Gateway of last resort is 10.255.0.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.255.0.1
O     172.20.0.0/16 [110/20] via 10.255.0.2, 00:04:11, GigabitEthernet0/0/1
S     172.20.16.0/20 [1/0] via 10.255.0.3
R     172.20.24.0/24 [120/2] via 10.255.0.4, 00:00:17, GigabitEthernet0/0/2
```

Which next hop does R5 use for: (a) 172.20.24.77 (b) 172.20.31.5 (c) 172.20.40.1 (d) 172.21.0.1?

<details>
<summary>Answer P6</summary>

| Destination | Matching routes | Longest match → next hop |
|---|---|---|
| (a) 172.20.24.77 | /0, /16, /20 (16–31), /24 | **/24 RIP → 10.255.0.4** |
| (b) 172.20.31.5 | /0, /16, /20 | **/20 static → 10.255.0.3** (31 is the last value in 16–31) |
| (c) 172.20.40.1 | /0, /16 | **/16 OSPF → 10.255.0.2** |
| (d) 172.21.0.1 | /0 only | **Default → 10.255.0.1** |

(a) is the key lesson: the RIP route has the **worst AD (120)** but the **longest prefix**, so it wins. AD only breaks ties between routes to the **same** prefix.
</details>

### P7: Route lookup with overlapping prefixes (2)

```
R6# show ip route
Gateway of last resort is not set

O     10.1.0.0/16 [110/30] via 10.255.1.1
S     10.1.4.0/22 [1/0] via 10.255.1.2
R     10.1.6.0/23 [120/3] via 10.255.1.3
```

(a) 10.1.7.200 (b) 10.1.5.9 (c) 10.1.9.9 (d) 10.2.0.1
(e) If OSPF **and** RIP both learned 10.1.6.0/23, which would appear in the table, and why?

<details>
<summary>Answer P7</summary>

- (a) /22 covers 10.1.4.0–10.1.7.255; /23 covers 10.1.6.0–10.1.7.255. Both match; **/23 wins → 10.255.1.3**.
- (b) 5 is in 4–7 (/22) but not in 6–7 (/23) → **/22 → 10.255.1.2**.
- (c) Only the /16 matches → **10.255.1.1**.
- (d) Nothing matches and there's **no gateway of last resort** → **dropped**; R6 can send ICMP *destination net unreachable* to the source.
- (e) Same prefix length, so compare **AD**: OSPF 110 < RIP 120 → only the **O** route is installed. The RIP route stays in RIP's database as a backup.
</details>

### P8: Output interpretation

Explain each output and give your next step.

```
(a)  Autoconfiguration IPv4 Address. . : 169.254.12.40(Preferred)
     Default Gateway . . . . . . . . . :

(b)  Reply from 192.168.100.10: Destination host unreachable.
     Reply from 192.168.100.10: Destination host unreachable.
     Packets: Sent = 2, Received = 2, Lost = 0 (0% loss)
     (run on PC-A 192.168.100.10, pinging 192.168.100.20)

(c)  1    <1 ms    <1 ms    <1 ms  192.168.100.1
     2     1 ms     1 ms     1 ms  192.168.100.130
     3     *        *        *     Request timed out.
     ...
    30     *        *        *     Request timed out.

(d)  GigabitEthernet0/0/1   192.168.100.129 YES manual down   down
```

<details>
<summary>Answer P8</summary>

- (a) **APIPA**: DHCP failed. Check the link/association, switchport VLAN, DHCP pool/exclusions; `ipconfig /renew`.
- (b) PC-A's **own** stack is reporting that it couldn't ARP for .20 (same subnet). "0% loss" is misleading: Windows counts these replies as received. Check that .20 exists/is powered, cabling, and that the VLAN is the same.
- (c) Reached R1 and R2, but nothing answers past R2. Since the destination never answers either, it's not just a quiet router. Suspect R2 has no route to the destination, the destination/its gateway is wrong, or there's no **return route** from the destination side. Run `show ip route` on R2 and check the far host's config.
- (d) `down/down` on R1's link: physical. Cable type (cross-over for router↔router in PT), far-end interface shut or powered off. Not `administratively down`, so it's not R1's own `shutdown`.
</details>

### P9: VLAN troubleshooting

On two switches, PC-A (VLAN 30, 192.168.130.10/24) can't ping PC-B (VLAN 30, 192.168.130.11/24) on the other switch. `show interfaces trunk` on SW1 shows:

```
Port        Vlans allowed on trunk
Gig0/1      1-4094
Port        Vlans allowed and active in management domain
Gig0/1      1,10,20
```

What's wrong, and what's the fix?

<details>
<summary>Answer P9</summary>

VLAN 30 is allowed on the trunk (1-4094), but it's **not active** on SW1. **VLAN 30 doesn't exist in SW1's VLAN database** (or PC-A's port isn't in VLAN 30, so SW1 never needed it). Check with `show vlan brief` on SW1. Fix: `vlan 30` (and `switchport access vlan 30` on PC-A's port). Check SW2 the same way. Retest the ping and `show mac address-table vlan 30`.
</details>

### P10: Wireless troubleshooting

A Packet Tracer laptop with a WPC300N card shows an association line to SSID `NET150-LAB`. `ipconfig` shows `192.168.130.104 / 255.255.255.0`, gateway `192.168.130.1`. It pings .1 but can't reach a server at 10.30.0.5 behind the wireless router's Internet port.

<details>
<summary>Answer P10</summary>

Association ✔ and DHCP ✔ (valid lease with gateway) and gateway ✔. The problem is **past** the wireless router: its WAN/Internet port isn't configured (no IP/gateway), or the upstream router has no route/the server lacks a gateway. Check the wireless router's Internet setup, then routes on the upstream router. Wi-Fi settings (SSID/WPA2) aren't the problem, because you couldn't have a lease without them.
</details>

---

## 8. Mock final

Original practice questions. They are not taken from the real exam and don't predict it.

### Conceptual

1. Which device creates separate **broadcast** domains: hub, Layer 2 switch with one VLAN, or router?
2. A switch receives a frame on Fa0/3 from MAC `0000.5e00.5301` to an unknown destination MAC. What two things does it do?
3. Name the IP protocol number for ICMP and for OSPF. Which of these has a TCP/UDP port?
4. A RIP update lists a route with metric 16. What does that mean?
5. Is 172.32.1.1 a private address? Is 172.31.255.254?
6. A sensor on a SPAN port emails an alert about a port scan but the scan continues. Is this an IDS or an IPS?
7. A laptop containing unencrypted student records is stolen. Which CIA element is violated?
8. Why does IP have a TTL field, and who decrements it?
9. Which `nslookup` output proves the DNS server **answered**, but the name doesn't exist?
10. A phone shows full Wi-Fi bars on `NET150-LAB` but has a 169.254.x.x address. Did association work? What failed?
11. Explain `S*  0.0.0.0/0 [1/0] via 10.0.0.1`.
12. R1 runs `router ospf 1` and R2 runs `router ospf 10` on the same link, area 0. Can they become neighbors?
13. Which device makes a physical star behave as a logical bus?
14. Wildcard for a /27? For a /22?
15. Name the field that tells you the vendor in `00-00-5E-00-53-1A`, and why that lookup fails on `DA-A1-19-00-53-1A`.

<details>
<summary>Answers 1–15</summary>

1. **Router** (each interface is its own broadcast domain). A single-VLAN switch is one broadcast domain.
2. **Learns** the source MAC on Fa0/3 (in that VLAN), then **floods** the frame out all other ports in the same VLAN (unknown unicast).
3. ICMP **1**, OSPF **89**. **Neither** uses a port; both ride directly on IP.
4. **Unreachable** (infinity). RIP's usable maximum is 15 hops.
5. 172.32.1.1 → **No** (private is 172.16.0.0–172.31.255.255). 172.31.255.254 → **Yes**.
6. **IDS**: out of band, alerts, doesn't block.
7. **Confidentiality**.
8. Prevents packets from looping forever. **Each router** decrements it by 1; at 0 the router drops the packet and sends ICMP Time Exceeded.
9. `*** <server> can't find <name>: Non-existent domain` (NXDOMAIN). A timeout means no answer at all.
10. Yes, association worked. **DHCP** failed (no lease) → APIPA.
11. A **static default route** (`S*`), AD 1, metric 0, next hop 10.0.0.1. It's used when no more specific route matches.
12. **Yes**. Process IDs are local. Area, subnet, timers and authentication must match.
13. A **hub**.
14. /27 → **0.0.0.31**. /22 → **0.0.3.255**.
15. The **OUI** (first 3 bytes, `00-00-5E`). In `DA-…`, the second hex digit A means the **locally administered** bit is set (likely randomized), so the first half isn't a registered OUI.
</details>

### Broken topology scenario

```
 PC-X ---- SWX ---- RA G0/0/0 [RA] G0/0/1 ==== G0/0/1 [RB] G0/0/0 ---- SWY ---- PC-Y
 192.168.200.0/27        link 192.168.200.32/30          192.168.200.64/26
 RA G0/0/0 .1   RA G0/0/1 .33   RB G0/0/1 .34   RB G0/0/0 .65
```

Both routers are supposed to run OSPF area 0. PC-X cannot ping PC-Y. You collect:

```
PC-X> ipconfig
   IPv4 Address. . . : 192.168.200.20
   Subnet Mask . . . : 255.255.255.224
   Default Gateway . : 192.168.200.1

PC-Y> ipconfig
   IPv4 Address. . . : 192.168.200.70
   Subnet Mask . . . : 255.255.255.192
   Default Gateway . : 192.168.200.1

RA# show ip ospf neighbor
RA#

RA# show ip protocols   (excerpt)
  Routing for Networks:
    192.168.200.0 0.0.0.31 area 0
    192.168.200.32 0.0.0.3 area 0

RB# show ip protocols   (excerpt)
  Routing for Networks:
    192.168.200.64 0.0.0.63 area 0
    192.168.200.32 0.0.0.3 area 1

RB# show ip interface brief
GigabitEthernet0/0/0   192.168.200.65  YES manual up    up
GigabitEthernet0/0/1   192.168.200.34  YES manual up    up
```

**Tasks:** (1) Identify every fault. (2) Give each fix with the IOS mode. (3) List the retest commands in order, with the expected result.

<details>
<summary>Answer: broken topology</summary>

**Fault 1: OSPF area mismatch on the link.** RA puts 192.168.200.32/30 in area 0, RB puts it in **area 1** → no adjacency (empty neighbor table) → no `O` routes.
Fix on RB (router config mode):
```
RB(config)# router ospf 1
RB(config-router)# no network 192.168.200.32 0.0.0.3 area 1
RB(config-router)# network 192.168.200.32 0.0.0.3 area 0
RB(config-router)# end
RB# copy running-config startup-config
```

**Fault 2: PC-Y's default gateway is wrong.** 192.168.200.1 is RA's LAN X interface, not on PC-Y's /26 (.64–.127). Fix: PC-Y Desktop → IP Configuration → gateway **192.168.200.65**.

**Not faults (checked):** PC-X's IP/mask/gateway are consistent (.20 is in .0/27 with .1). RB's interfaces are up/up. Both `network` wildcards match their subnets.

**Retest in order:**
1. `RA# show ip ospf neighbor` → RB's router ID, state **FULL**.
2. `RA# show ip route ospf` → `O 192.168.200.64/26 [110/2] via 192.168.200.34` (cost 1+1 on Gigabit links with the default reference).
3. `RB# show ip route ospf` → `O 192.168.200.0/27 via 192.168.200.33` (the return route).
4. PC-Y `ping 192.168.200.65` → replies.
5. PC-X `ping 192.168.200.70` → replies (TTL 126 if PC-Y starts at 128; possibly one early timeout from ARP).
6. PC-X `tracert 192.168.200.70` → .1, .34, .70.
</details>

---

## 9. Corrections to my lab notes

My Tech Journal is mostly solid. These are the places where a shortcut or detail could cost points:

| Lab | Note said | More precise |
|---|---|---|
| [Lab 8.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.1), [Lab 8.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.2), [Lab 10.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.1), [Lab 10.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.2) | "TTL shows how many routers the packet crossed"; "TTL 128 = no router hop" | The received TTL belongs to the **reply** and describes the **return** path. It equals hops only if you **know the replier's starting TTL** (PT PCs/Windows 128, Linux 64, Cisco IOS 255; [Lab 10.4](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.4)'s TTL=255 came from the router itself). Use `tracert` for hop counts. |
| [Lab 8.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.1), [Lab 8.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.2) | "first packet is used up resolving addresses (ARP)" | Close. The first echo can time out while ARP resolves at **any** hop without a cache entry, so more than one can drop on a longer path. Retest before changing config. |
| [Lab 2.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-2.2) | MAC is "burned into the physical motherboard" | It's assigned to the **network interface** (NIC, often built into the motherboard). It can be overridden or **randomized** in software. Its parts are the **OUI** (vendor) + the device-specific **UID**. |
| [Lab 2.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-2.1) | Cross-over between switches; ping PC1 from PC0 | Cross-over is the classic like-to-like rule; many ports auto-MDIX. The PCs also need IPs in the **same subnet** before a ping can work. |
| [Lab 9.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.1) | `network 10.10.20.0` under RIP | IOS RIP `network` is **classful**: it's stored as `network 10.0.0.0` and enables RIP on every 10.x interface. Add **`no auto-summary`** with `version 2`. It worked in the lab because all the 10.x links are contiguous. |
| [Lab 10.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.1) | Frame leaving the switch: dst MAC `00E0.A3EB.0E02` | That is **PC0's** MAC. A request leaving toward PC1 should carry **PC1's** MAC as destination. The row probably came from the reply or was copied wrong. Recheck the capture. The concept in the answer (the router rewrites L2, IPs unchanged) is right. |
| [Lab 10.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.2) | `show mac-address-table` | Older syntax (accepted on the 2950). Current IOS uses **`show mac address-table`**. |
| [Lab 9.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.2) | Router ID = highest active interface IP | Full order: manual `router-id` → highest **loopback** → highest active physical interface. The lab note is correct for the no-loopback case. |
| [Lab 10.4](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.4) | "Clients get the lowest address not excluded" | True in that PT lab; don't rely on it in general. Servers may choose any free address in the pool. |
| [Lab 1.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-1.1) | Firewall off for testing | Fine for the lab. On the exam, remember that a host firewall dropping ICMP looks like `Request timed out`. |

---

## 10. Sources

**My Tech Journal** (public): [Home](https://github.com/willtorresortiz/NET-150/wiki) · [Lab 1.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-1.1) · [Lab 2.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-2.1) · [Lab 2.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-2.2) · [Lab 3.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-3.1) · [Lab 3.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-3.2) · [Lab 4.2](https://github.com/willtorresortiz/NET-150/wiki/lab-4.2) · [Lab 5.1](https://github.com/willtorresortiz/NET-150/wiki/lab-5.1) · [Lab 6.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-6.1) · [Lab 8.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.1) · [Lab 8.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-8.2) · [Lab 9.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.1) · [Lab 9.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-9.2) · [Lab 10.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.1) · [Lab 10.2](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.2) · [Lab 10.3](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.3) · [Lab 10.4](https://github.com/willtorresortiz/NET-150/wiki/Lab-10.4) · [Lab 11.1](https://github.com/willtorresortiz/NET-150/wiki/Lab-11.1)

**Instructor material** (Canvas, sign-in required; review these directly): [Final Exam Study Guide assignment](https://champlain.instructure.com/courses/2682962/assignments/41709702) · [Dec 1 exam correction](https://champlain.instructure.com/courses/2682962/discussion_topics/19210374) · [Intro Packet Tracer](https://champlain.instructure.com/courses/2682962/modules/items/126375475) · [Traceroute](https://champlain.instructure.com/courses/2682962/modules/items/126375585) · [VLSM table](https://champlain.instructure.com/courses/2682962/modules/items/126375521) · [VLSM lab parts 2–3](https://champlain.instructure.com/courses/2682962/modules/items/126375567) · [Static routing lab](https://champlain.instructure.com/courses/2682962/modules/items/126375605) · [Dynamic Routing Review](https://champlain.instructure.com/courses/2682962/modules/items/126375627) · [VLAN lab](https://champlain.instructure.com/courses/2682962/modules/items/126375657) · [Wireless notes](https://champlain.instructure.com/courses/2682962/modules/items/126375669) · [WLAN Packet Tracer lab](https://champlain.instructure.com/courses/2682962/modules/items/126375673)

**Standards and vendor references**
- IPv4 and addressing: [RFC 791](https://www.rfc-editor.org/rfc/rfc791) (IP) · [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) (CIDR) · [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) (private) · [RFC 3927](https://www.rfc-editor.org/rfc/rfc3927) (link-local/APIPA) · [RFC 6890](https://www.rfc-editor.org/rfc/rfc6890) (special-purpose) · [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) (documentation ranges) · [RFC 3021](https://www.rfc-editor.org/rfc/rfc3021) (/31 links)
- MAC: [RFC 7042](https://www.rfc-editor.org/rfc/rfc7042) (IANA OUI, documentation MACs) · [IEEE Registration Authority](https://standards.ieee.org/products-programs/regauth/) (OUI lookup)
- Protocols: [RFC 792](https://www.rfc-editor.org/rfc/rfc792) (ICMP) · [RFC 826](https://www.rfc-editor.org/rfc/rfc826) (ARP) · [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) (DHCP) · [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) (DNS) · [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) (HTTP semantics) · [RFC 2453](https://www.rfc-editor.org/rfc/rfc2453) (RIPv2) · [RFC 2328](https://www.rfc-editor.org/rfc/rfc2328) (OSPFv2) · [RFC 4271](https://www.rfc-editor.org/rfc/rfc4271) (BGP-4) · [RFC 904](https://www.rfc-editor.org/rfc/rfc904) (historical EGP)
- Numbers: [IANA protocol numbers](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml) · [IANA service names and port numbers](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
- Windows commands (Microsoft Learn): [ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig) · [ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping) · [tracert](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert) · [nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)
- Cisco: [Understand Administrative Distance](https://www.cisco.com/c/en/us/support/docs/ip/border-gateway-protocol-bgp/15986-admin-distance.html) · [Cisco Packet Tracer (Networking Academy)](https://www.netacad.com/cisco-packet-tracer)
