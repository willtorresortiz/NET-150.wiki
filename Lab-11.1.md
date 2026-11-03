# Lab 11.1 - VLANs in Packet Tracer

Lab was done in Packet Tracer using the starter file from the assignment.

**Objective:** Show how VLANs separate traffic on a switched network by configuring access ports and trunk ports across three floor switches.

## Network Map

No router is configured in this lab. Three floor switches, three VLANs.

**VLAN plan**

| VLAN | Name | Network | Default Gateway | Usable Hosts | Access Port (each switch) |
|------|------|---------|-----------------|--------------|---------------------------|
| 10 | ENG | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.1 - .254 (broadcast .255) | Fa0/1 |
| 20 | MKT | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.1 - .254 (broadcast .255) | Fa0/2 |
| 30 | ACT | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.1 - .254 (broadcast .255) | Fa0/3 |

- Mask for all three: 255.255.255.0
- Gateway uses .1, so PCs get unique hosts from .2 - .254

**Switch ports**

| Switch | Interface | Mode | Connects to |
|--------|-----------|------|-------------|
| 1st Floor | Fa0/1 | Access, VLAN 10 | ENG PC |
| 1st Floor | Fa0/2 | Access, VLAN 20 | MKT PC |
| 1st Floor | Fa0/3 | Access, VLAN 30 | ACT PC |
| 1st Floor | Gig0/1 | Trunk (10, 20, 30) | 2nd Floor switch |
| 2nd Floor | Fa0/1 - Fa0/3 | Access, VLANs 10 / 20 / 30 | PCs |
| 2nd Floor | Gig0/1 | Trunk (10, 20, 30) | 1st Floor switch |
| 2nd Floor | Gig0/2 | Trunk (10, 20, 30) | 3rd Floor switch |
| 3rd Floor | Fa0/1 - Fa0/3 | Access, VLANs 10 / 20 / 30 | PCs |
| 3rd Floor | Gig0/1 | Trunk (10, 20, 30) | 2nd Floor switch |

## Part 1 - Configure Switchports for VLANs

**Done from the Config tab on each switch (GUI, no CLI)**

### 1st Floor Switch
- Config > VLAN Database, add:
  - VLAN 10, name ENG
  - VLAN 20, name MKT
  - VLAN 30, name ACT
- Config > each interface, set Access Port VLAN number:
  - FastEthernet0/1 = VLAN 10 (ENG)
  - FastEthernet0/2 = VLAN 20 (MKT)
  - FastEthernet0/3 = VLAN 30 (ACT)
- GigabitEthernet0/1 = Trunk, add VLANs 10, 20, 30 (other default VLANs left checked)

### 2nd Floor Switch
- Same VLAN database and access ports as 1st Floor
- Two trunks, since it connects to two switches:
  - GigabitEthernet0/1 = Trunk (10, 20, 30)
  - GigabitEthernet0/2 = Trunk (10, 20, 30)

### 3rd Floor Switch
- Same VLAN database and access ports as 1st Floor
- GigabitEthernet0/1 = Trunk (10, 20, 30)

## Part 2 - Connect Devices

**Addressing the PCs and cabling the floors**

### IP Configuration
- Every PC gets a unique address in its VLAN's network
- Default gateway is the .1 address of that network

| VLAN | PC Network | Mask | Default Gateway |
|------|------------|------|-----------------|
| 10 ENG | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 |
| 20 MKT | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 |
| 30 ACT | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 |

### Cabling
- PCs connect to the switch on their floor
- Plug each PC into the port that is in its VLAN (Fa0/1 ENG, Fa0/2 MKT, Fa0/3 ACT)
- Switches connect to each other with crossover cables on the trunk ports
  - 1st Floor Gig0/1 <-> 2nd Floor Gig0/1
  - 2nd Floor Gig0/2 <-> 3rd Floor Gig0/1

## Part 3 - Verify

**Pings between PCs in the same VLAN**

### Packet Tracer PDU list

```
Last Status   Source    Destination   Type
Successful    ENG-PC1   ENG-PC2       ICMP
Successful    MKT-PC2   MKT-PC3       ICMP
Successful    ACT-PC1   ACT-PC3       ICMP
```

### Reading the table

| Column | Meaning |
|--------|---------|
| Last Status | Result of the last ping. Successful = reply came back |
| Source | PC that sent the ping |
| Destination | PC being pinged |
| Type | ICMP = ping (echo request / reply) |

- All three pings are within one VLAN, and they work across the trunks
- PCs on different VLANs (even on the same switch) should not be able to ping each other

## Questions to consider

Q: Why can't PCs on different VLANs ping one another?  
A: Each VLAN is its own broadcast domain and its own subnet (192.168.10.0/24, .20.0/24, .30.0/24). A switch only forwards frames between ports in the same VLAN, even on the same switch. Getting from one subnet to another takes a layer 3 device (router or layer 3 switch), and this lab has none. The .1 gateways are set on the PCs but no device owns those addresses, so nothing routes between VLANs.

## Quick Reference: VLANs

CLI equivalent of the GUI steps above (default prompt shown, swap in the switch's hostname):

```
Switch(config)#vlan 10
Switch(config-vlan)#name ENG
Switch(config-vlan)#vlan 20
Switch(config-vlan)#name MKT
Switch(config-vlan)#vlan 30
Switch(config-vlan)#name ACT
Switch(config-vlan)#exit
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#switchport mode access
Switch(config-if)#switchport access vlan 10
Switch(config-if)#interface gigabitEthernet 0/1
Switch(config-if)#switchport mode trunk
Switch(config-if)#end
Switch#show vlan brief
Switch#show interfaces trunk
```

- Access port = one VLAN, for end devices (PCs)
- Trunk port = carries multiple VLANs between switches
- VLAN has to exist on every switch and be allowed on the trunk, or traffic stops at that hop
- One VLAN = one subnet = one broadcast domain
- Inter-VLAN traffic needs layer 3 (router-on-a-stick or layer 3 switch)
- Check with `show vlan brief` (port to VLAN) and `show interfaces trunk` (allowed VLANs)