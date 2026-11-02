# Lab 10.4 - DHCP and Sniffing HTTP Traffic

lab was done in Packet Tracer. Network built from scratch (no starter file).

**Objective:** Build a 2-network topology, run DHCP on the Cisco router for the workstation network, and use sniffers to watch ping and web traffic.

## Network Map

Topology: PC0 and PC1 - Switch0 - Router0 - Switch1 - Server0

| Router | Interface | IP Address | Connects to |
|---|---|---|---|
| Router0 (ISR4331) | GigabitEthernet0/0/0 | 192.168.10.1/24 | Switch0 Fa0/1 (2960-24TT) |
| Router0 (ISR4331) | GigabitEthernet0/0/1 | 192.168.20.1/24 | Switch1 Fa0/1 (2960-24TT) |

## Part 1 - Static Network and Gateway Ping

**Build the topology and test the server side before touching DHCP**

### Network plan

| Network | Used by | Addressing | Mask | Network Address | Usable Range | Broadcast | Gateway |
|---|---|---|---|---|---|---|---|
| 192.168.10.0/24 | PC0, PC1 | DHCP | 255.255.255.0 | 192.168.10.0 | 192.168.10.1 - 192.168.10.254 | 192.168.10.255 | 192.168.10.1 (Gig0/0/0) |
| 192.168.20.0/24 | Server0 | Static | 255.255.255.0 | 192.168.20.0 | 192.168.20.1 - 192.168.20.254 | 192.168.20.255 | 192.168.20.1 (Gig0/0/1) |

### Device addressing

| Device | Connects to | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC0 | Switch0 Fa0/2 | none until DHCP | n/a | n/a |
| PC1 | Switch0 Fa0/3 | none until DHCP | n/a | n/a |
| Server0 | Switch1 Fa0/2 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |

- PCs get no IP info at build time, DHCP gives it later
- Server0 is the only static host

### Ping default gateway from server

```
C:\>ping 192.168.20.1

Pinging 192.168.20.1 with 32 bytes of data:

Reply from 192.168.20.1: bytes=32 time<1ms TTL=255
Reply from 192.168.20.1: bytes=32 time<1ms TTL=255
Reply from 192.168.20.1: bytes=32 time<1ms TTL=255
Reply from 192.168.20.1: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.20.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

- 4 of 4 replies, 0% loss
- TTL=255: reply came from the router itself, no hop in between

## Part 2 - DHCP on the Router

**Exclude addresses, build the pool, verify, then switch the PCs to DHCP**

### Configure the pool

```
Router>enable
Router#configure terminal
Router(config)#ip dhcp excluded-address 192.168.10.1
Router(config)#ip dhcp excluded-address 192.168.10.3 192.168.10.11
Router(config)#ip dhcp pool Workstation_Network
Router(dhcp-config)#network 192.168.10.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.10.1
Router(dhcp-config)#exit
Router(config)#exit
Router#show ip dhcp pool
```

| Command | What it does |
|---|---|
| `ip dhcp excluded-address 192.168.10.1` | Keeps the gateway out of the pool |
| `ip dhcp excluded-address 192.168.10.3 192.168.10.11` | Keeps 192.168.10.3 - .11 out of the pool (9 addresses) |
| `ip dhcp pool Workstation_Network` | Creates the pool, drops into dhcp-config mode |
| `network 192.168.10.0 255.255.255.0` | Network the pool hands out addresses from |
| `default-router 192.168.10.1` | Gateway given to clients |

- Exclusions go in before the pool
- `dns-server [ip address]` would go in dhcp-config too, not used here
- 10 addresses excluded total, so 244 left to lease (.2 and .12 - .254)

### Verify the pool

```
Router#show ip dhcp pool

Pool Workstation_Network :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0
 Total addresses                : 254
 Leased addresses               : 0
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.10.1         192.168.10.1     - 192.168.10.254    0    / 2     / 254
Router#
```

### Reading the table

| Field | Value | Meaning |
|---|---|---|
| Pool | Workstation_Network | Pool name |
| Total addresses | 254 | Usable hosts in 192.168.10.0/24 |
| Leased addresses | 0 | Nothing handed out yet (captured before the PCs went to DHCP) |
| Excluded addresses | 2 | Matches the 2 exclude commands entered (.1 and the .3 - .11 range) |
| IP address range | 192.168.10.1 - 192.168.10.254 | Range the pool covers |
| Leased/Excluded/Total | 0 / 2 / 254 | Same counts per subnet |

### PCs switched to DHCP

IP Configuration on each PC: Static changed to DHCP.

| PC MAC Address | IP Config | IPv4 Address | Subnet Mask |
|---|---|---|---|
| 0002.4A15.6152 | DHCP | 192.168.10.12 | 255.255.255.0 |
| 00E0.F9EC.685C | DHCP | 192.168.10.2 | 255.255.255.0 |

- One PC got .2 (first address not excluded), the other got .12 (first one after the excluded .3 - .11)
- Both inside 192.168.10.0/24, none of the excluded addresses used

## Part 3 - Traffic Sniffing in Packet Tracer

**Put two sniffers inline between Switch0 and Router0 and capture ping + web traffic**

### Setup

1. End Devices > End Devices, add 2 Sniffers
2. Delete the cable between Router0 and Switch0 (192.168.10.0 network)
3. Connect the switch to one sniffer (Sniffer0) and the router to the other (Sniffer1)
4. Connect the two sniffers together with a copper cross-over cable
5. On each sniffer, GUI tab, pick the port the switch / router is cabled to (cabled to Eth0 = Port0)
6. On each sniffer: Edit Filter > Show All/None, then reselect ARP, DHCP, ICMP (IPv4 tab) and HTTP (Misc tab)
7. Click Clear to remove extra packets already sniffed

Path: Switch0 Fa0/1 - Sniffer0 - Sniffer1 - Router0 Gig0/0/0

### Sniffer GUI settings

| Sniffer | Service | Incoming Packets | Buffer Size |
|---|---|---|---|
| Sniffer0 | On | Port1 | 256 |
| Sniffer1 | On | Port1 | 256 |

### Generate traffic

1. PC0 Command Prompt: ping Server0 (192.168.20.20)
2. PC1 Web Browser: enter Server0's IP, click Go

### What the sniffer saw

| Protocol | Seen | Notes |
|---|---|---|
| ICMP | about 4 | All requests |
| TCP | 30+ | Server port 80, client port 1025 |
| ARP | none | |
| HTTP | none | Only TCP segments to port 80 showed up |
| DHCP | none | Nothing on the switch sniffer |

## Part 4 - Practice Saving Router Config

**Save to NVRAM, power cycle the router, confirm the DHCP pool survived**

### Steps

1. Router > Config tab > Save NVRAM
2. Router > Physical tab > power button to turn router off
3. Click the power button again to turn it back on
4. Fast Forward Time to get links back
5. Check the router to make sure the DHCP pool is still there

### Verify after reboot

```
Router>enable
Router#show ip dhcp pool

Pool Workstation_Network :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0
 Total addresses                : 254
 Leased addresses               : 0
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.10.1         192.168.10.1     - 192.168.10.254    0    / 2     / 254
Router#
```

- Pool name, range, and exclusions all still there, so the saved config loaded
- Leased = 0 again: leases are not saved, PCs have to request again

## Questions to consider

Q: How many packets of each protocol type were present?  
A: About 4 ICMP and 30+ TCP. No ARP, DHCP, or HTTP-labeled packets. The 4 ICMP match the 4 echo requests from the ping.

Q: Were the ICMP packets requests or replies?  
A: All requests. Each sniffer shows incoming packets on one port only (Port1), so it sees one direction, and the replies travel the other way.

Q: If there were ARP packets, what MAC address was being requested and for what IP address?  
A: No ARP packets were sniffed, so n/a.

Q: For the HTTP packets, what port numbers were used for client and server, and what was in the HTTP header?  
A: Server port 80, client port 1025. No packets decoded as HTTP, only TCP segments, so there was no HTTP header to read.

Q: If there were DHCP packets, what stage(s) of DORA were sniffed?  
A: None. No DHCP packets on the switch sniffer. The PCs already had their leases before the sniffers were added, so no Discover, Offer, Request, or Acknowledge went by.

Q: What are legitimate reasons a company may set up a sniffer on its organization?  
A: Troubleshooting (find why a connection is slow or failing by looking at what is on the wire). Security monitoring (spot intrusions, malware, or unusual traffic). Performance analysis (see which protocols and hosts use the bandwidth). Compliance and auditing (verify what traffic is allowed and that policy is followed).

## Quick Reference: DHCP pool and sniffers

```
Router>enable
Router#configure terminal
Router(config)#ip dhcp excluded-address <gateway ip>
Router(config)#ip dhcp excluded-address <start ip> <end ip>
Router(config)#ip dhcp pool <pool name>
Router(dhcp-config)#network <network address> <subnet mask>
Router(dhcp-config)#default-router <gateway ip>
Router(dhcp-config)#dns-server <dns ip>
Router(dhcp-config)#exit
Router(config)#exit
Router#show ip dhcp pool
```

- `dns-server` is optional
- Exclude addresses first (gateway, static devices), then build the pool
- Clients get the lowest address not excluded
- Leased / Excluded / Total in `show ip dhcp pool` is the quick health check
- Reboot clears leases, pool config stays if saved to NVRAM
- Sniffer goes inline between two devices (cross-over cable between sniffers), port on GUI tab must match the cabling
- Set the filter (ARP, DHCP, ICMP, HTTP) then Clear before generating traffic
- Each incoming port shows one direction only