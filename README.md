# Cisco CCNA 200-301 Superlab 1

> Enterprise-style network simulation | Cisco Packet Tracer | Routing, Switching & Network Services

## 1. Project Overview

This project documents a multi-VLAN network lab based on **Cisco CCNA 200-301 Superlab 1 by AgunaCourse**. The lab combines Layer 2 switching, Layer 3 routing, dynamic IP addressing, centralized DNS and web services, and traffic filtering using an extended Access Control List (ACL).

The network consists of three Cisco 2811 routers, two Cisco Catalyst 3560 multilayer switches, four Cisco Catalyst 2960 access switches, client PCs, and two servers. Nine VLANs separate clients and server resources. Inter-VLAN routing uses both Switch Virtual Interfaces (SVIs) and Router-on-a-Stick, while OSPF provides dynamic routing between network segments.

This README focuses on representative configuration examples rather than duplicating the configuration of every device.

## 2. Network Topology

![Cisco CCNA Superlab 1 topology](topology.png)

*Reference topology from the lab instructions; link indicators in this image are not evidence of the final operational state.*

| Network segment | Devices | VLANs | Routing method |
|---|---|---|---|
| Client network A | Core-SW2, SW4 | 10, 20, 30 | SVI |
| Client network B | Core-SW1, SW1, SW2 | 40, 50, 60, 70 | SVI |
| Client and server network | Core-RTR3, SW3 | 80, 90 | Router-on-a-Stick |
| Routed backbone | Core-RTR1, Core-RTR2, Core-RTR3, Core-SW1, Core-SW2 | — | OSPF |

## 3. Technologies and Skills

- Cisco IOS CLI and basic device configuration
- VLAN segmentation, access ports and IEEE 802.1Q trunking
- STP PortFast on end-device ports
- Inter-VLAN routing using SVIs and Router-on-a-Stick
- IPv4 subnetting and point-to-point addressing
- DHCP server configuration
- OSPF dynamic routing
- DNS A and CNAME records, HTTP web services
- Extended IPv4 ACLs and network troubleshooting

## 4. IP Addressing Plan

### VLAN addressing

| VLAN | Network | Subnet mask | Default gateway | Address assignment |
|---|---|---|---|---|
| 10 | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | DHCP |
| 20 | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | DHCP |
| 30 | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | DHCP |
| 40 | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 | DHCP |
| 50 | 192.168.50.0/24 | 255.255.255.0 | 192.168.50.1 | DHCP |
| 60 | 192.168.60.0/24 | 255.255.255.0 | 192.168.60.1 | DHCP |
| 70 | 192.168.70.0/24 | 255.255.255.0 | 192.168.70.1 | DHCP |
| 80 | 192.168.80.0/24 | 255.255.255.0 | 192.168.80.1 | DHCP |
| 90 | 192.168.90.0/24 | 255.255.255.0 | 192.168.90.1 | Static |

### Point-to-point addressing

All backbone links use `/30` (255.255.255.252), providing two usable IPv4 addresses per link.

| Network | Device / IP | Device / IP |
|---|---|---|
| 10.10.10.0/30 | Core-RTR1 — 10.10.10.1 | Core-RTR2 — 10.10.10.2 |
| 10.10.10.4/30 | Core-RTR1 — 10.10.10.5 | Core-RTR3 — 10.10.10.6 |
| 10.10.10.8/30 | Core-RTR2 — 10.10.10.9 | Core-SW2 — 10.10.10.10 |
| 10.10.10.12/30 | Core-RTR2 — 10.10.10.13 | Core-SW1 — 10.10.10.14 |

### Server addressing

| Device | Role | IP address | Default gateway |
|---|---|---|---|
| SVR1 | DNS | 192.168.90.2/24 | 192.168.90.1 |
| SVR2 | Web (HTTP) | 192.168.90.3/24 | 192.168.90.1 |

All DHCP pools distribute `192.168.90.2` as the DNS server.

## 5. Configuration Walkthrough

The examples below use interface labels from the reference topology where readable. Repeated configurations follow the same pattern with the corresponding VLAN IDs, IP addresses and interfaces. OSPF process 1 and area 0 are used as example settings because the supplied image does not specify an area number or process ID.

### Task 1 — Basic Device Configuration

Set the hostname according to the topology and configure privileged EXEC authentication on each router and switch.

**Example: Core-RTR1**

```cisco
enable
configure terminal
hostname Core-RTR1
enable secret cisco
end
copy running-config startup-config
```

The password `cisco` is required by the training lab and is not suitable for production devices.

### Task 2 — VLANs, Trunking, PortFast, SVI and DHCP (Core-SW2 & SW4)

#### VLAN creation and access port configuration

**Example: SW4**

```cisco
configure terminal
vlan 10
 name VLAN10
vlan 20
 name VLAN20
vlan 30
 name VLAN30
exit
interface fastEthernet0/3
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit
interface fastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
```

Access ports connect end devices to a single VLAN. PortFast allows edge ports to enter forwarding state quickly and is not enabled on inter-switch trunks.

#### Trunk configuration on the multilayer switch

**Example: Core-SW2**

```cisco
configure terminal
vlan 10
 name VLAN10
vlan 20
 name VLAN20
vlan 30
 name VLAN30
exit
interface fastEthernet0/6
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
exit
```

The trunk carries traffic for multiple VLANs between SW4 and Core-SW2. The encapsulation command is needed on models supporting multiple trunk encapsulations; fixed 802.1Q switches do not require it.

#### Inter-VLAN routing using SVI

```cisco
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
```

Each SVI acts as the default gateway for its VLAN. The `ip routing` command enables Layer 3 forwarding between the VLANs. Each VLAN must have an operational member port or trunk for its SVI to become operational.

#### DHCP server configuration

**Example: VLAN10 on Core-SW2**

```cisco
ip dhcp excluded-address 192.168.10.1
ip dhcp pool VLAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.90.2
exit
end
```

Repeat the DHCP pool configuration for VLAN20 and VLAN30 using the addressing table. Configure the remaining PC-facing access ports, including those on Core-SW2, with their assigned VLANs and PortFast. On each PC, select **Desktop > IP Configuration > DHCP**.

**Verification:**

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show ip dhcp binding
```

Expected outcome: clients receive their respective IP settings and can communicate across VLAN10, VLAN20 and VLAN30.

### Task 3 — VLANs, Trunking, SVI and DHCP (Core-SW1, SW1 & SW2)

This segment uses the same architecture as Task 2, with VLAN40, VLAN50, VLAN60 and VLAN70. The following example highlights the changes needed for Core-SW1 rather than repeating all access-switch configurations.

**Example: Core-SW1**

```cisco
configure terminal
vlan 40
 name VLAN40
vlan 50
 name VLAN50
vlan 60
 name VLAN60
vlan 70
 name VLAN70
exit
interface fastEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 40,50,60
exit
interface fastEthernet0/3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 60,70
exit
ip routing
interface vlan 40
 ip address 192.168.40.1 255.255.255.0
 no shutdown
exit
ip dhcp excluded-address 192.168.40.1
ip dhcp pool VLAN40
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
 dns-server 192.168.90.2
exit
end
```

Apply the SVI and DHCP configuration pattern to VLAN50, VLAN60 and VLAN70. On SW1 and SW2, create the relevant VLANs, configure matching trunk allowed lists, assign access ports, and enable PortFast on PC-facing interfaces.

**Verification:** use the same commands as Task 2 and test connectivity across VLAN40–VLAN70.

### Task 4 — Router-on-a-Stick and DHCP (Core-RTR3 & SW3)

Unlike the previous segments, VLAN80 and VLAN90 use an external router for inter-VLAN routing.

#### Layer 2 switch configuration

**Example: SW3**

```cisco
configure terminal
vlan 80
 name VLAN80
vlan 90
 name VLAN90
exit
interface fastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 80,90
exit
interface range fastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 90
 spanning-tree portfast
exit
interface range fastEthernet0/4 - 6
 switchport mode access
 switchport access vlan 80
 spanning-tree portfast
exit
end
```

#### Router subinterfaces and DHCP

**Example: Core-RTR3**

```cisco
configure terminal
interface fastEthernet0/1
 no ip address
 no shutdown
exit
interface fastEthernet0/1.80
 encapsulation dot1Q 80
 ip address 192.168.80.1 255.255.255.0
exit
interface fastEthernet0/1.90
 encapsulation dot1Q 90
 ip address 192.168.90.1 255.255.255.0
exit
ip dhcp excluded-address 192.168.80.1
ip dhcp pool VLAN80
 network 192.168.80.0 255.255.255.0
 default-router 192.168.80.1
 dns-server 192.168.90.2
exit
end
```

Each subinterface handles traffic tagged with its respective VLAN ID. VLAN80 uses DHCP, while the DNS and web servers in VLAN90 use the static settings in Section 4 (Desktop > IP Configuration > Static).

**Verification:**

```cisco
show ip interface brief
show ip dhcp binding
```

Expected outcome: VLAN80 clients can reach both servers using their IP addresses.

### Task 5 — Point-to-Point Addressing

Configure routed links between the backbone devices using the `/30` addressing plan.

**Example: Core-RTR1**

```cisco
configure terminal
interface fastEthernet0/0
 ip address 10.10.10.1 255.255.255.252
 no shutdown
exit
interface fastEthernet0/1
 ip address 10.10.10.5 255.255.255.252
 no shutdown
exit
end
```

**Example: Core-SW1 (Layer 3 routed port)**

```cisco
configure terminal
ip routing
interface fastEthernet0/1
 no switchport
 ip address 10.10.10.14 255.255.255.252
 no shutdown
exit
end
```

The `no switchport` command converts a multilayer switch interface into a routed port rather than a Layer 2 switchport. Repeat for Core-SW2's routed uplink and configure the remaining router interfaces according to the point-to-point addressing table.

**Verification:**

```cisco
show ip interface brief
ping 10.10.10.2
ping 10.10.10.6
```

The ping examples are run on Core-RTR1. Directly connected neighbors should be reachable before OSPF is configured; non-adjacent devices require routing.

### Task 6 — Dynamic Routing with OSPF

OSPF exchanges network reachability information between Layer 3 devices. In this representative single-area design, every backbone link participates in area 0, and client/server networks are advertised by their respective gateways.

**Example: Core-RTR2 (three backbone links)**

```cisco
configure terminal
router ospf 1
 network 10.10.10.0 0.0.0.3 area 0
 network 10.10.10.8 0.0.0.3 area 0
 network 10.10.10.12 0.0.0.3 area 0
exit
end
```

**Example: Core-SW2 (advertising VLAN networks)**

```cisco
configure terminal
router ospf 1
 network 10.10.10.8 0.0.0.3 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 passive-interface vlan 10
 passive-interface vlan 20
 passive-interface vlan 30
exit
end
```

Passive interfaces advertise the connected client networks without sending OSPF Hello packets toward end devices. Apply the same principle to Core-SW1 and Core-RTR3 (using their SVIs or router subinterfaces). The network statements for all Layer 3 devices are summarized below:

| Device | Backbone networks (/30) | LAN networks (/24) |
|---|---|---|
| Core-RTR1 | 10.10.10.0, 10.10.10.4 | — |
| Core-RTR2 | 10.10.10.0, 10.10.10.8, 10.10.10.12 | — |
| Core-RTR3 | 10.10.10.4 | VLAN80, VLAN90 |
| Core-SW1 | 10.10.10.12 | VLAN40, VLAN50, VLAN60, VLAN70 |
| Core-SW2 | 10.10.10.8 | VLAN10, VLAN20, VLAN30 |

Wildcard masks: `0.0.0.3` for `/30` and `0.0.0.255` for `/24`.

**Verification:**

```cisco
show ip ospf neighbor
show ip route ospf
show ip protocols
```

Expected outcome: adjacent OSPF devices reach FULL adjacency, remote networks appear as OSPF routes, and clients in different segments can communicate before ACL enforcement.

### Task 7 — DNS and Web Server

#### DNS configuration (SVR1)

In Cisco Packet Tracer, open **SVR1 > Services > DNS**, turn the service on, and add these records:

| Name | Record type | Value |
|---|---|---|
| agunacourse.com | A | 192.168.90.3 |
| www.agunacourse.com | CNAME | agunacourse.com |

#### Web server configuration (SVR2)

Open **SVR2 > Services > HTTP**, turn HTTP on, and edit `index.html` to display the required welcome message:

```html
<!DOCTYPE html>
<html>
<head>
    <title>AgunaCourse</title>
</head>
<body>
    <h1>Welcome to AgunaCourse.com</h1>
</body>
</html>
```

**Verification (from a client before applying the ACL):**

```text
ping 192.168.90.2
ping 192.168.90.3
ping agunacourse.com
```

Open `http://agunacourse.com` and `http://www.agunacourse.com` in the Packet Tracer web browser. The domain names should resolve to the web server and display the welcome page. These names are used within the simulated DNS environment.

### Task 8 — Extended Access Control List (ACL)

The security requirement is to prevent clients in VLAN10 and VLAN60 from accessing the servers in VLAN90, while allowing other permitted traffic.

**Example: Core-RTR3**

```cisco
configure terminal
access-list 101 deny ip 192.168.10.0 0.0.0.255 192.168.90.0 0.0.0.255
access-list 101 deny ip 192.168.60.0 0.0.0.255 192.168.90.0 0.0.0.255
access-list 101 permit ip any any
interface fastEthernet0/1.90
 ip access-group 101 out
exit
end
copy running-config startup-config
```

ACL 101 filters traffic leaving Core-RTR3 toward VLAN90. The first two rules block IP traffic from VLAN10 and VLAN60 to the server subnet. The final permit rule preserves other traffic that would otherwise be blocked by the implicit deny.

Because the DNS server is also located in VLAN90, these two restricted VLANs cannot query that DNS server directly after the ACL is applied. They should still be able to communicate with other non-server client VLANs.

**Verification:**

```cisco
show access-lists 101
show ip interface fastEthernet0/1.90
```

Test both servers from restricted and unrestricted VLANs to verify the policy.

## 6. End-to-End Traffic Flow

Example: a VLAN40 client accessing the web server using `http://agunacourse.com`.

1. The client receives its IPv4 address, default gateway, and DNS server address from DHCP on Core-SW1.
2. The client sends a DNS query to SVR1 (`192.168.90.2`) through its default gateway (`192.168.40.1`).
3. OSPF-learned routes forward the traffic through Core-SW1 → Core-RTR2 → Core-RTR1 → Core-RTR3.
4. Core-RTR3 forwards the query to VLAN90 through its 802.1Q subinterface. ACL 101 permits the source VLAN40.
5. SVR1 resolves `agunacourse.com` to `192.168.90.3` and returns the DNS response.
6. The client establishes a TCP connection to SVR2 on port 80 and requests the web page using HTTP.
7. SVR2 returns the web page over the routed network to the client.

The same request from VLAN10 or VLAN60 is denied when traffic reaches the outbound ACL on the VLAN90 subinterface.

## 7. Testing and Verification

The table documents the intended acceptance criteria. Actual pass/fail results should be recorded after testing the completed Packet Tracer project; no CLI output or test results were supplied with the reference topology.

| Test scenario | Expected result | Status |
|---|---|---|
| Clients obtain DHCP addresses and DNS settings | Correct network settings | Not recorded |
| Same-VLAN and inter-VLAN connectivity | Successful ping | Not recorded |
| Directly connected backbone links | Successful ping | Not recorded |
| OSPF neighbor relationships | FULL | Not recorded |
| Remote VLAN routes | Present in routing tables | Not recorded |
| All clients reach both servers before ACL | Allowed | Not recorded |
| DNS resolution and HTTP before ACL | Successful | Not recorded |
| VLAN10 → DNS and web servers after ACL | Denied | Not recorded |
| VLAN60 → DNS and web servers after ACL | Denied | Not recorded |
| Other client VLANs → DNS and web servers | Allowed | Not recorded |
| VLAN10 and VLAN60 → other client VLANs | Allowed | Not recorded |

Useful troubleshooting commands:

| Command | Purpose |
|---|---|
| `show vlan brief` | Check VLAN membership |
| `show interfaces trunk` | Verify trunk operation and allowed VLANs |
| `show spanning-tree` | Inspect STP port state |
| `show ip interface brief` | Check IP addresses and interface state |
| `show ip dhcp binding` | Inspect assigned DHCP leases |
| `show ip ospf neighbor` | Verify OSPF adjacency |
| `show ip route` | Inspect routing table |
| `show access-lists` | Review ACL rules and match counters |
| `ping` / `tracert` (PC) | Test reachability and routed path |

Save the configuration on every router and switch using `copy running-config startup-config`, then save the Packet Tracer project.

## 8. Project Takeaways

This lab brings together the major components of a routed and switched network: logical segmentation, automated IP addressing, Layer 3 forwarding, dynamic routing, application services and network access policies. It also provides a structured opportunity to troubleshoot connectivity from the access layer through the routed backbone to the application layer.

## 9. Credits

- **Lab scenario and reference topology:** AgunaCourse — Cisco CCNA 200-301 Superlab 1.
- **Documentation:** Representative implementation and verification plan for Cisco Packet Tracer.
- **Technical reference:** [Cisco Catalyst 3560 VLAN Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swvlan.html), [Cisco Catalyst 3560 Interface Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3560/software/release/15-0_2_se/configuration/guide/scg3560/swint.html).
