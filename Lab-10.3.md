# Lab 10.3 - Simple 2-Network Packet Tracer Lab
lab was done in Packet Tracer in dorm. Network built from scratch (no starter file).

**Objective:** Build a simple 2-network topology, test connectivity across the router, and trace an HTTP packet hop-by-hop in Simulation Mode.

## Network Map

Topology: Foster laptop - Foster Switch - CNCS Router - Skiff Switch - Skiff Server

| Router | Interface | IP Address | Connects to |
|---|---|---|---|
| CNCS Router (1841) | FastEthernet0/0 | 192.168.3.1/24 | Foster Switch (2960-24TT) |
| CNCS Router (1841) | FastEthernet0/1 | 192.168.1.1/24 | Skiff Switch (2960-24TT) |

## Part 1 - Addressing and Ping Test

**Configure both networks and verify end-to-end connectivity**

### Subnet plan

| Network | Mask | Network Address | Usable Range | Broadcast | Gateway (router) |
|---|---|---|---|---|---|
| Foster | 255.255.255.0 (/24) | 192.168.3.0 | 192.168.3.1 - 192.168.3.254 | 192.168.3.255 | 192.168.3.1 (Fa0/0) |
| Skiff | 255.255.255.0 (/24) | 192.168.1.0 | 192.168.1.1 - 192.168.1.254 | 192.168.1.255 | 192.168.1.1 (Fa0/1) |

- 254 usable hosts per network
- Each network is its own broadcast domain (router sits between them)

### Device addressing

| Device | Network | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Foster laptop | Foster | 192.168.3.2 | 255.255.255.0 | 192.168.3.1 |
| Skiff Server | Skiff | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| CNCS Router Fa0/0 | Foster | 192.168.3.1 | 255.255.255.0 | n/a |
| CNCS Router Fa0/1 | Skiff | 192.168.1.1 | 255.255.255.0 | n/a |

- Default gateway = router interface on the host's own network
- Both networks are directly connected to the router, so no static routes needed

### Ping from laptop to server

```
C:\>ping 192.168.1.2

Pinging 192.168.1.2 with 32 bytes of data:

Request timed out.
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127
Reply from 192.168.1.2: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.1.2:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

- 3 of 4 replies, first request timed out (normal on first ping, see Questions)
- TTL=127: server sends at 128, router subtracts 1 (one router hop)
- Reply came back, so routing works in both directions

## Part 2 - Traffic Analysis in Simulation Mode

**Follow an HTTP packet from the laptop to the server**

### Steps

1. Switch to Simulation Mode (stopwatch, lower right)
2. Foster laptop > Desktop > Web Browser
3. Enter server IP (192.168.1.2), click Go
4. Use Capture/Forward to move packets hop-by-hop
5. Keep going until HTTP packets show in the Simulation Panel
6. Click an HTTP packet and review the PDU details

### HTTP packet details

| Layer | Field | Value |
|---|---|---|
| Ethernet II | Dest MAC | 0040.0BB6.9801 |
| Ethernet II | Src MAC | 0040.0BC0.2AD9 |
| Ethernet II | Type | 0x0800 (IPv4) |
| IP | Src IP | 192.168.3.2 |
| IP | Dst IP | 192.168.1.2 |
| IP | Version / IHL | 4 / 5 |
| IP | Total Length | 120 |
| IP | ID | 0x000a |
| IP | Flags | 0x2 (Don't Fragment) |
| IP | TTL | 128 |
| IP | Protocol | 0x06 (TCP) |
| TCP | Src Port | 1026 |
| TCP | Dst Port | 80 (HTTP) |
| TCP | Seq / Ack | 1 / 1 |
| TCP | Flags | 0b00011000 (ACK + PSH) |
| TCP | Window | 65535 |

### Reading the packet

| Field | What it tells me |
|---|---|
| Src MAC 0040.0BC0.2AD9 | Foster laptop (sender) |
| Dest MAC 0040.0BB6.9801 | Router Fa0/0 (default gateway), not the server |
| Src IP 192.168.3.2 | Foster laptop |
| Dst IP 192.168.1.2 | Skiff Server |
| TTL 128 | Packet is still on the Foster side, router hasn't touched it yet |
| Dst Port 80 | HTTP (web server) |
| Src Port 1026 | Random client port from the laptop |

- IPs stay the same end-to-end
- MACs change at each hop: at the router, src MAC becomes Fa0/1 and dest MAC becomes the server
- Router also drops TTL by 1 (128 to 127)

## Part 3 - Practice Saving Router Config

**Save to NVRAM, power cycle the router, confirm the interface IPs survived**

### Steps

1. Back to Realtime mode (clock)
2. Router > Config tab > Save NVRAM
3. Router > Physical tab > click power button to turn router off
4. Click power button again to turn it back on
5. Use Fast Forward Time to bring the links back
6. Check router interfaces to confirm the IPs are still there

### Verify interface IPs

```
Router>show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
FastEthernet0/0        192.168.3.1     YES NVRAM  up                    up
FastEthernet0/1        192.168.1.1     YES NVRAM  up                    up
Vlan1                  unassigned      YES NVRAM  administratively down down
Router>
```

### Reading the table

| Column | Meaning |
|---|---|
| Interface | Port name |
| IP-Address | IP on that interface (unassigned = none set) |
| OK? | Whether the address is valid |
| Method | How the IP was set. NVRAM = loaded from the saved startup config |
| Status | Layer 1 (link) state |
| Protocol | Layer 2 (line protocol) state |

- Fa0/0 = 192.168.3.1, up/up (Foster side)
- Fa0/1 = 192.168.1.1, up/up (Skiff side)
- Vlan1 unassigned and administratively down, not used here
- Method = NVRAM on all rows, so the saved config loaded after the power cycle

## Questions to consider

Q: How many broadcast domains are in this network?  
A: Two. Foster (192.168.3.0/24) and Skiff (192.168.1.0/24). The router separates them, one domain per router interface. The switches don't split anything, everything on a switch is in the same domain.

Q: What happens to a broadcast sent from the Foster laptop?  
A: Foster switch floods it out all its ports. The router receives it on Fa0/0 but does not forward it, so nothing on the Skiff side ever sees it.

Q: Why did the first ping time out but the other three work?  
A: Most likely ARP. The first packet triggers ARP resolution (laptop for the gateway MAC, router for the server MAC), so the first echo request gets dropped while that finishes. Once the ARP tables are filled the replies come back normally.

Q: What does the HTTP packet look like top-down?  
A: Application: HTTP request from the web browser. Transport: TCP, src port 1026 to dst port 80. Network: IP 192.168.3.2 to 192.168.1.2. Data link: Ethernet II, src MAC laptop, dest MAC router Fa0/0.

Q: Why is the destination MAC the router and not the server?  
A: The server is on a different network. The laptop can't ARP for it directly, so it sends the frame to the default gateway (router Fa0/0). Dest IP stays 192.168.1.2 so the router knows where to send it next.

Q: Why is TTL 128 in the HTTP packet but 127 in the ping replies?  
A: HTTP packet was captured on the Foster side before the router, so TTL is still the starting 128. The ping replies came from the server and crossed the router once, so 128 - 1 = 127.

## Quick Reference: Two networks over one router

```
! verify (from my deliverables)
C:\>ping 192.168.1.2
Router>show ip interface brief

! CLI equivalent of the router setup (not from my deliverables)
Router>enable
Router#configure terminal
Router(config)#interface FastEthernet0/0
Router(config-if)#ip address 192.168.3.1 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#exit
Router(config)#interface FastEthernet0/1
Router(config-if)#ip address 192.168.1.1 255.255.255.0
Router(config-if)#no shutdown
Router(config-if)#end
Router#copy running-config startup-config
```

- Host default gateway = router interface IP on the host's own network
- Directly connected networks need no static routes
- First ping often drops (ARP), run it again
- TTL drops by 1 per router hop
- Simulation Mode: Capture/Forward hop-by-hop, click the packet for PDU details
- Save the config before a power cycle or it's lost. Method = NVRAM in `show ip interface brief` confirms it loaded from saved config