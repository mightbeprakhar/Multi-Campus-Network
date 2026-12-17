# Multi-Campus University Network – Cisco Packet Tracer

A simulated network for a university with **six campuses**, built in Cisco Packet Tracer.
Campus A (the head office) is the hub, and the five regional campuses connect to it over serial WAN links.
Inside every campus, Students, Faculty and Admin are separated into their own VLANs, and each department
has its own server for DHCP, DNS and web.

![Full topology in Packet Tracer](images/packet-tracer-topology.png)

---

## At a glance

| | |
|---|---|
| **Campuses** | A – Head Office (hub), B – Northern, C – Southern, D – Eastern, E – Western, F – Central |
| **Devices** | 6 Cisco 2911 routers · 24 Cisco 2960-24TT switches · 18 servers · 90 PCs · 30 laptops · 6 wireless access points |
| **WAN** | Hub-and-spoke over serial point-to-point links |
| **Addressing** | IPv4 with VLSM (Variable Length Subnet Masking) |
| **Switching** | VLANs 10 / 20 / 30, 802.1Q trunks, PVST+ |
| **Routing** | Router-on-a-stick inside each campus, static routes between campuses |
| **Services** | DHCP, DNS, HTTP and FTP on every department server |
| **Wireless** | One WPA2-PSK network per campus |

---

## WAN topology

![WAN topology](images/wan-topology.png)

- Campus A's router has a direct serial link to every other campus.
- Each link is a `/30` subnet from `200.100.0.0/24` – exactly the two addresses a point-to-point link needs.
- Every router has **15 static routes** (3 subnets × 5 other campuses).
- Traffic between two regional campuses (for example B → D) always passes through Campus A.

| Link | Subnet | Campus A side | Other side |
|---|---|---|---|
| A ↔ B | 200.100.0.12/30 | S0/0/0 – .13 | S0/0/1 – .14 |
| A ↔ C | 200.100.0.0/30 | S0/3/1 – .2 | S0/3/0 – .1 |
| A ↔ D | 200.100.0.4/30 | S0/0/1 – .5 | S0/0/1 – .6 |
| A ↔ E | 200.100.0.8/30 | S0/2/0 – .9 | S0/0/0 – .10 |
| A ↔ F | 200.100.0.16/30 | S0/2/1 – .17 | S0/0/0 – .18 |

---

## Inside a campus

All six campuses use the same layout.

![Campus layout](images/campus-layout.png)

- **Access layer** – one switch per department (Student, Faculty, Admin), each with 5 PCs and a server.
- **Distribution layer** – a central switch (`SW0`) that connects the department switches, the router and the access point.
- **Core / WAN edge** – a Cisco 2911 router that routes between the VLANs and connects to the other campuses.
- The access point plugs into `SW0` port `Fa0/5`, which is in the Student VLAN, so laptops get Student addresses.

---

## IP addressing (VLSM)

Each campus gets the block **`10.X.0.0/21`**, where **X is the campus number** (A = 1, B = 2 … F = 6).
That block is split by size, largest first:

| VLAN | Department | Subnet | Usable hosts | Gateway | Server |
|---|---|---|---|---|---|
| 10 | Student | `10.X.0.0/22` | 1022 | `10.X.0.1` | `10.X.0.2` |
| 20 | Faculty | `10.X.4.0/25` | 126 | `10.X.4.1` | `10.X.4.2` |
| 30 | Admin | `10.X.4.128/26` | 62 | `10.X.4.129` | `10.X.4.130` |

The subnets are sized for up to 1000 students, 100 faculty and 40 admin staff per campus
(the simulation places 5 PCs in each department as a sample).
Giving every department an equal `/22` instead would have used about 1,850 more addresses per campus.

---

## Configuration overview

### VLANs and trunks (switches)

```
interface FastEthernet0/1
 switchport trunk allowed vlan 10,20,30
 switchport mode trunk
!
interface FastEthernet0/5
 switchport access vlan 10
 switchport mode access
```

### Router-on-a-stick (Campus A router)

One physical port carries all three VLANs; each sub-interface is the gateway for one VLAN.

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.1.0.1 255.255.252.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.1.4.1 255.255.255.128
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 10.1.4.129 255.255.255.192
```

### Static routing (Campus B router, a few of its 15 routes)

Everything leaves through the hub at `200.100.0.13`.

```
ip route 10.1.0.0   255.255.252.0   200.100.0.13
ip route 10.1.4.0   255.255.255.128 200.100.0.13
ip route 10.1.4.128 255.255.255.192 200.100.0.13
```

### Services

- **DHCP** – each department server hands out addresses for its own VLAN, so no DHCP relay is needed.
- **DNS** – every server resolves `student.com`, `faculty.com` and `admin.com` to its campus's three servers.
- **HTTP** – each server hosts a web page.
- **Wi-Fi** – SSIDs `UNI-CAMPUS-A` to `UNI-CAMPUS-F`, secured with WPA2-PSK.

---

## Device naming

Names follow **type – department – campus**:

| Prefix | Meaning | Example |
|---|---|---|
| `R` | Router | `R-CampusA` |
| `SW0` | Central switch | `SW0-CampusB` |
| `SW` | Department switch | `SW-Student-C` |
| `SRV` | Server | `SRV-Faculty-D` |
| `AP` | Access point | `AP-CampusE` |
| `PC` | Desktop PC | `PC-Admin-F3` (3rd Admin PC in Campus F) |
| `Laptop` | Wireless laptop | `Laptop-A1` |

---

## How to open and test it

**Requires:** Cisco Packet Tracer 9.0 or later.

1. Open `multi-campus-network.pkt`.
2. Click **Fast Forward Time** (bottom-left, next to the clock) a few times until all links are green.
3. On any PC: **Desktop → IP Configuration → DHCP**. It should say *DHCP request successful*.
   (If a PC shows `0.0.0.0`, click **Static** and then **DHCP** again – the first request can be lost while the switch ports start up.)
4. Try these from **Desktop → Command Prompt**:

| Test | Command (from `PC-Student-A1`) | Expected |
|---|---|---|
| Same campus, other VLAN | `ping 10.1.4.2` | Replies, TTL = 127 (1 router) |
| Another campus | `ping 10.4.4.2` | Replies, TTL = 126 (2 routers) |
| Path through the hub | `tracert 10.4.4.2` | 10.1.0.1 → 200.100.0.6 → 10.4.4.2 |
| DNS | `nslookup faculty.com` | 10.1.4.2 |

5. Open **Desktop → Web Browser** and go to `student.com`, `faculty.com` or `admin.com`.

The first ping to a new destination may show one *Request timed out* while ARP resolves MAC addresses.

---

## Results

| | |
|---|---|
| ![DHCP](images/result-dhcp.png) | ![Wi-Fi DHCP](images/result-wifi-dhcp.png) |
| **DHCP** – a Student PC in Campus D gets `10.4.0.9/22` | **Wi-Fi** – a laptop in Campus A gets `10.1.0.9/22` |
| ![Inter-VLAN ping](images/result-inter-vlan-ping.png) | ![Inter-campus ping](images/result-inter-campus-ping.png) |
| **Inter-VLAN** – Student PC → Faculty server, TTL 127 | **Inter-campus** – Campus D → Campus A, TTL 126 |

![DNS and web](images/result-dns-web.png)

**DNS + HTTP** – `faculty.com` resolves and the page loads.

---

## Limitations and possible improvements

- **Campus A is a single point of failure.** If its router or a WAN link goes down, the affected campuses lose contact with each other. Backup links between campuses with a dynamic routing protocol such as OSPF would fix this.
- **No traffic filtering between VLANs.** ACLs could restrict access to the Admin VLAN.
- **No device hardening.** Passwords and SSH could be added for router and switch management.
- **One router per campus.** HSRP with a second router would add gateway redundancy.
