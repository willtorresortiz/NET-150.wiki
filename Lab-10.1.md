# Lab 10.1 - Simple Routing Lab
lab was done in Packet Tracer (new starter file from the assignment: lab10-1-starter.pkt, not reused from an earlier lab)

**Objective:** Configure a simple routed network and observe how the Layer 2 header changes as a packet crosses the multilayer switch.

## Network Map

| Device | Interface | IP Address | Connects to |
|---|---|---|---|
| Multilayer Switch (3560) | Fa0/1 | 192.168.1.1/24 | PC0 Fa0 |
| Multilayer Switch (3560) | Fa0/2 | 192.168.2.1/24 | PC1 Fa0 |
| Multilayer Switch (3560) | Fa0/3 | 192.168.3.1/24 | PC2 Fa0 |
| PC0 | Fa0 | 192.168.1.10/24 | Switch Fa0/1 |
| PC1 | Fa0 | 192.168.2.20/24 | Switch Fa0/2 |
| PC2 | Fa0 | 192.168.3.30/24 | Switch Fa0/3 |

- switch is the default gateway for all three PCs (it has layer 3 routing)
- each port is its own subnet, so each port gets its own IP

## Part 1 - Configuring the Network

**Assign PC addresses, set the gateway IPs on the switch interfaces, test pings**

### PC addressing

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.2.20 | 255.255.255.0 | 192.168.2.1 |
| PC2 | 192.168.3.30 | 255.255.255.0 | 192.168.3.1 |

### Subnet plan

| Subnet | Mask | Usable Range | Broadcast | Gateway (Switch) | Host |
|---|---|---|---|---|---|
| 192.168.1.0/24 | 255.255.255.0 | 192.168.1.1 - 192.168.1.254 | 192.168.1.255 | 192.168.1.1 (Fa0/1) | PC0 |
| 192.168.2.0/24 | 255.255.255.0 | 192.168.2.1 - 192.168.2.254 | 192.168.2.255 | 192.168.2.1 (Fa0/2) | PC1 |
| 192.168.3.0/24 | 255.255.255.0 | 192.168.3.1 - 192.168.3.254 | 192.168.3.255 | 192.168.3.1 (Fa0/3) | PC2 |

### Switch interface config

```
Switch>enable
Switch#configure terminal
Switch(config)#ip routing
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#no switchport
Switch(config-if)#ip address 192.168.1.1 255.255.255.0
Switch(config-if)#no shutdown
Switch(config-if)#exit
Switch(config)#interface fastEthernet 0/2
Switch(config-if)#no switchport
Switch(config-if)#ip address 192.168.2.1 255.255.255.0
Switch(config-if)#no shutdown
Switch(config-if)#exit
Switch(config)#interface fastEthernet 0/3
Switch(config-if)#no switchport
Switch(config-if)#ip address 192.168.3.1 255.255.255.0
Switch(config-if)#no shutdown
Switch(config-if)#end
```

- `ip routing` turns on layer 3 routing on the multilayer switch
- `no switchport` makes the port a routed port so it can take an IP

### Ping test (from PC0)

```
C:\>ping 192.168.2.20
C:\>ping 192.168.3.30
```

- PC0 -> PC1: 4 sent, 4 received, 0% loss
- PC0 -> PC2: 4 sent, 4 received, 0% loss
- TTL=127 on every reply: PC starts at 128, the switch (router hop) subtracts 1

## Part 2 - Packet Tracer Simulation Mode

**Watch a ping cross the switch and compare the Layer 2 headers**

### Setup

- click **Simulation** (bottom-right corner of Packet Tracer)
- in the Simulation Panel: **Show All/None** -> **Edit Filters**
- IPv4 tab -> check **ICMP** only
- ping PC1 from PC0
- click the play/forward button until the packet reaches PC1
- click the packet at the Multilayer Switch -> OSI Model tab, Inbound PDU Details / Outbound PDU Details

### Event list

| Time (sec) | Last Device | At Device | Type |
|---|---|---|---|
| 0.000 | - | PC0 | ICMP |
| 0.001 | PC0 | Multilayer Switch | ICMP |
| 0.002 | Multilayer Switch | PC1 | ICMP |

### Layer 2 (Ethernet II) at the switch

| Packet | Source MAC | Destination MAC | Type |
|---|---|---|---|
| Arriving at switch | 00E0.A3EB.0E02 | 0060.3E0D.65A0 | 0x0800 (IPv4) |
| Leaving switch | 0060.3E0D.65A0 | 00E0.A3EB.0E02 | 0x0800 (IPv4) |

### Reading the table

| Field | Meaning |
|---|---|
| Source MAC | device that just sent the frame on this link |
| Destination MAC | next device on this link (the gateway for traffic leaving the subnet) |
| Type 0x0800 | payload is IPv4 |

- Layer 3 (source/dest IP) stays the same end to end
- Layer 2 header is rewritten at every hop

## Part 3 - Saving the Config

**Save to NVRAM and confirm the interface IPs are still there**

```
Switch#copy running-config startup-config
Switch#show ip interface brief
```

```
Switch>show ip interface brief
Interface              IP-Address      OK? Method Status    Protocol
FastEthernet0/1        192.168.1.1     YES manual up        up
FastEthernet0/2        192.168.2.1     YES manual up        up
FastEthernet0/3        192.168.3.1     YES manual up        up
```

| Column | Meaning |
|---|---|
| IP-Address | IP set on that interface |
| OK? YES | address is valid |
| Method manual | configured by hand in the CLI |
| Status / Protocol up / up | port is on and line protocol is working |

## Questions to consider

Q: What is the Source and Destination MAC address of the packet as it arrives at the switch?  
A: Source: 00E0.A3EB.0E02 (PC0). Destination: 0060.3E0D.65A0 (the switch, PC0's default gateway).

Q: What is the Source and Destination MAC address of the packet as it leaves the switch?  
A: Source: 0060.3E0D.65A0 (the switch). Destination: 00E0.A3EB.0E02.

Q: Why does the Destination MAC of the packet arriving at the switch match the Source MAC of the packet leaving the switch?  
A: The switch is routing, not just switching. PC0 sends to its default gateway, so the arriving destination MAC is the switch's own MAC. The switch drops the old Layer 2 header, routes on the destination IP, and builds a new Layer 2 header with its own MAC as the source. Same device on both sides, so the MACs match. IPs don't change, only the Layer 2 header.

## Quick Reference: Multilayer Switch Routed Interfaces and Simulation Mode

```
Switch(config)#ip routing
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#no switchport
Switch(config-if)#ip address 192.168.1.1 255.255.255.0
Switch(config-if)#no shutdown
Switch#show ip interface brief
Switch#copy running-config startup-config
```

- set IP + mask per interface, every port is its own subnet and needs its own address
- interface IP = the default gateway IP the PC points to
- `no switchport` first if the port won't take an IP
- `ip routing` has to be on or the switch won't route between subnets
- enter Simulation Mode: Simulation button, bottom-right corner
- pick packet types: Show All/None -> Edit Filters -> check the protocol (ICMP under IPv4)
- click a packet event at a device to see Inbound/Outbound PDU details and the L2 MACs
- ping TTL 127 from a PC = crossed one router hop