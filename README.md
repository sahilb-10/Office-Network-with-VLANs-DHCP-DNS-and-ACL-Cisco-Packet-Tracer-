# Office Network with VLANs, DHCP, DNS and ACL (Cisco Packet Tracer)

A small office network simulated in Cisco Packet Tracer. Sales, HR and Engineering sit in separate VLANs, a central server hands out IP addresses (DHCP) and resolves internal names (DNS), and an access control list (ACL) on the router stops the Sales department from reaching the Engineering network.

## Business scenario

The office needs:

1. Departments separated into their own networks
2. Automatic IP assignment instead of manual configuration
3. Internal hostnames such as `www.office.local`
4. Sales blocked from the Engineering network, while everything else stays reachable

## Topology

![Topology](screenshots/topology.png)

| Device | Model | Hostname | Role |
|---|---|---|---|
| Router | Cisco 2911 | R1 | Inter-VLAN routing, DHCP relay, ACL |
| Switch | Cisco 2960-24TT | SW1 | VLANs, access ports, trunk to router |
| Server | Server-PT | SRV-DHCP-DNS | DHCP and DNS services |
| PC-Sales | PC-PT | - | VLAN 10 host (DHCP) |
| PC-HR | PC-PT | - | VLAN 20 host (DHCP) |
| PC-Eng | PC-PT | - | VLAN 30 host (DHCP) |

## Addressing plan

| VLAN | Name | Subnet | Gateway (R1 sub-interface) | Switch port |
|---|---|---|---|---|
| 10 | Sales | 192.168.10.0/24 | 192.168.10.1 (Gig0/0.10) | Fa0/1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 (Gig0/0.20) | Fa0/2 |
| 30 | Engineering | 192.168.30.0/24 | 192.168.30.1 (Gig0/0.30) | Fa0/3 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 (Gig0/0.40) | Fa0/4 |

- Server static IP: 192.168.40.10/24, gateway 192.168.40.1, DNS 192.168.40.10
- Router Gig0/0 connects to switch Fa0/24 (802.1Q trunk)

## Services

### DHCP pools (on the server)

| Pool | Default Gateway | DNS Server | Start IP | Mask | Max Users |
|---|---|---|---|---|---|
| Sales | 192.168.10.1 | 192.168.40.10 | 192.168.10.100 | 255.255.255.0 | 100 |
| HR | 192.168.20.1 | 192.168.40.10 | 192.168.20.100 | 255.255.255.0 | 100 |
| Engineering | 192.168.30.1 | 192.168.40.10 | 192.168.30.100 | 255.255.255.0 | 100 |

DHCP requests from VLANs 10, 20 and 30 reach the server in VLAN 40 through `ip helper-address 192.168.40.10` on the router sub-interfaces.

### DNS records (on the server)

| Name | Type | Address |
|---|---|---|
| www.office.local | A | 192.168.40.10 |
| intranet.office.local | A | 192.168.40.10 |

## Configuration

### Switch (SW1)

```
enable
configure terminal
hostname SW1
vlan 10
name Sales
vlan 20
name HR
vlan 30
name Engineering
vlan 40
name Servers
exit
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10
exit
interface fastEthernet 0/2
switchport mode access
switchport access vlan 20
exit
interface fastEthernet 0/3
switchport mode access
switchport access vlan 30
exit
interface fastEthernet 0/4
switchport mode access
switchport access vlan 40
exit
interface fastEthernet 0/24
switchport mode trunk
end
write memory
```

### Router (R1)

```
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
ip helper-address 192.168.40.10
exit
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
ip helper-address 192.168.40.10
exit
interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
ip helper-address 192.168.40.10
exit
interface gigabitEthernet 0/0.40
encapsulation dot1Q 40
ip address 192.168.40.1 255.255.255.0
end
write memory
```

### Access control list (R1)

```
enable
configure terminal
ip access-list extended SALES-IN
deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
permit ip any any
exit
interface gigabitEthernet 0/0.10
ip access-group SALES-IN in
end
write memory
```

The ACL denies traffic from the Sales subnet to the Engineering subnet and permits everything else. It is applied inbound on the Sales sub-interface.

## Verification

| Test | Where | Expected result |
|---|---|---|
| `ipconfig` | Each PC | Address from the correct DHCP pool (e.g. 192.168.10.x for Sales) |
| `ping 192.168.40.10` | PC-Sales | Reply from the server |
| `ping www.office.local` | PC-Sales | Name resolves to 192.168.40.10, reply received |
| Open `www.office.local` in the Web Browser | PC-Sales | Server web page loads |
| `ping` PC-Eng address, **before** ACL | PC-Sales | Reply received |
| `ping` PC-Eng address, **after** ACL | PC-Sales | Destination host unreachable |
| `ping` PC-HR address, after ACL | PC-Sales | Reply received (not affected by ACL) |
| `show access-lists` | R1 | SALES-IN rules with match counters |
| `show vlan brief`, `show interfaces trunk` | SW1 | VLANs 10/20/30/40 present, Fa0/24 trunking |

> Note: the first ping in Packet Tracer can time out while ARP resolves. Repeat it to get the real result.

Screenshots of each test are in the `screenshots/` folder.

## What this project demonstrates

- VLAN segmentation with an 802.1Q trunk and router sub-interfaces
- Centralized DHCP with a DHCP relay (`ip helper-address`) across VLANs
- Internal DNS name resolution
- Extended ACL to restrict traffic between departments
- Verification and troubleshooting with `ipconfig`, `ping`, and `show` commands

## Repository contents

```
.
├── README.md
├── Office_DHCP_DNS_ACL.pkt     # Packet Tracer file
└── screenshots/
    ├── topology.png
    ├── ipconfig-dhcp.png
    ├── ping-dns.png
    ├── web-browser.png
    ├── ping-before-acl.png
    ├── ping-blocked-by-acl.png
    ├── show-access-lists.png
    ├── show-vlan-brief.png
    └── show-interfaces-trunk.png
```

## Tools

Cisco Packet Tracer

## Author

Sahil Bhandari
