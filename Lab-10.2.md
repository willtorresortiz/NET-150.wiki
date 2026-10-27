# Lab 10.2 - ARP Packet Tracer Lab
lab was done in Packet Tracer (built from scratch: 4 generic PCs + a 2950-24 switch, no starter file; saved the .pkt to reuse next week)

**Objective:** Build a small switched network and look at how ARP and the switch's MAC address table work together.

## Network Map

| Device | Interface | IP Address | Connects to |
|---|---|---|---|
| Switch0 (2950-24) | Fa0/1 | none (Layer 2) | PC0 Fa0 |
| Switch0 (2950-24) | Fa0/2 | none (Layer 2) | PC1 Fa0 |
| Switch0 (2950-24) | Fa0/3 | none (Layer 2) | PC2 Fa0 |
| Switch0 (2950-24) | Fa0/4 | none (Layer 2) | PC3 Fa0 |
| PC0 | Fa0 | 10.10.10.100/24 | Switch Fa0/1 |
| PC1 | Fa0 | 10.10.10.101/24 | Switch Fa0/2 |
| PC2 | Fa0 | 10.10.10.102/24 | Switch Fa0/3 |
| PC3 | Fa0 | 10.10.10.103/24 | Switch Fa0/4 |

- all four PCs and the switch are one flat network, no router

## Part 1 - Build and Inspect

**Place the devices (not cabled yet) and check the default state**

### Build

- 4 generic PCs + 1 switch from the Devices section (lower left), drag into the workspace
- don't connect anything yet

### Inspect (hover over devices)

- PC0 Ethernet adapter MAC: 0050.0F34.05D9
- PC0 has no IP address yet
- switch has no IP addresses assigned

### ARP table (PC0)

```
C:\>arp -a
```

- run from PC0 Desktop -> Command Prompt
- checks for any ARP entries before IPs are set

## Part 2 - IP Addressing

**Give each PC an address on the same network**

- select PC -> Config tab -> FastEthernet0
- mask on all PCs: 255.255.255.0

| PC | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 10.10.10.100 | 255.255.255.0 |
| PC1 | 10.10.10.101 | 255.255.255.0 |
| PC2 | 10.10.10.102 | 255.255.255.0 |
| PC3 | 10.10.10.103 | 255.255.255.0 |

### Subnet plan

| Network | Mask | Usable Range | Broadcast | Hosts |
|---|---|---|---|---|
| 10.10.10.0/24 | 255.255.255.0 | 10.10.10.1 - 10.10.10.254 | 10.10.10.255 | PC0-PC3 (.100 - .103) |

- no default gateway needed, every PC is in the same subnet
- check the ARP table on the PCs again after setting the IPs (`arp -a`)

## Part 3 - Connect and Test

**Cable the PCs to the switch and ping across it**

### Cabling

- Lightning Bolt (connections) in the lower left -> straight-through (black) cable
- PC0 -> Fa0/1, PC1 -> Fa0/2, PC2 -> Fa0/3, PC3 -> Fa0/4

### Ping test (from PC0)

```
C:\>ping 10.10.10.103
```

- 4 sent, 4 received, 0% loss
- replies under 1 ms (one at 1 ms), avg 0 ms
- TTL=128: no router in the path, so TTL isn't decremented (compare Lab 10.1, TTL=127 across the multilayer switch)

## Part 4 - Switch MAC Address Table

**Check what the switch learned**

```
Switch>enable
Switch#show mac-address-table
```

| MAC Address | Port | Device |
|---|---|---|
| 0050.0f34.05d9 | Fa0/1 | PC0 |
| 0002.4a87.17c9 | Fa0/2 | PC1 |
| 000a.41d1.dc92 | Fa0/3 | PC2 |
| 00d0.bab4.e614 | Fa0/4 | PC3 |

### Reading the table

| Column | Meaning |
|---|---|
| MAC Address | MAC of the device the switch learned |
| Port | switch port that MAC was seen on |

- Fa0/1 entry matches PC0's MAC from Part 1
- switch learns MAC -> port from the source MAC of frames coming in

## Questions to consider

Q: What is the MAC address of the Ethernet adapter on PC0?  
A: 0050.0F34.05D9

Q: Is there an IP address on PC0 before configuring it?  
A: No.

Q: Are there IP addresses assigned on the switch?  
A: No. It's a Layer 2 switch, it forwards on MAC addresses so it doesn't need one for this lab.

Q: What does it mean for PCs to be "on the same network"?  
A: They are in the same subnet (here 10.10.10.0/24), so they can talk to each other directly through the switch without a router or default gateway. They use ARP to find each other's MAC addresses.

## Troubleshooting checklist

generic checklist for when the PCs can't ping each other

- cables in the right ports, link lights green on both ends
- every PC has an IP and mask set (Config tab -> FastEthernet0)
- all IPs in the same subnet (10.10.10.x, 255.255.255.0)
- no duplicate IPs
- `arp -a` to see if the PC resolved the other PC's MAC
- `show mac-address-table` on the switch to see if it learned each PC's MAC on the right port
- first ping can time out, run it again

## Quick Reference: ARP and the MAC Address Table

```
C:\>arp -a
C:\>ping 10.10.10.103
Switch>enable
Switch#show mac-address-table
```

- ARP maps an IP address to a MAC address, `arp -a` shows the PC's table
- switch MAC table maps MAC address to port
- PCs on the same subnet talk directly, no gateway needed
- Layer 2 switch has no IP by default
- TTL 128 on a ping = no router hop