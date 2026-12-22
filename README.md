<div align="center">

<!-- Blue · Violet · Black gradient header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:050816,45:312E81,100:6366F1&height=220&section=header&text=NETWORKING%20PRACTICALS&fontSize=38&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Wireshark%20%7C%20Cisco%20Packet%20Tracer&descAlignY=60&descSize=17" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2800&pause=900&color=A5B4FC&center=true&vCenter=true&width=650&lines=Exploring+the+language+of+networks;Capturing+packets.+Configuring+topologies.;Learning+networking+one+practical+at+a+time." alt="Typing animation" />

<br/>

<img src="https://img.shields.io/badge/FOCUS-Computer%20Networking-6366F1?style=for-the-badge&labelColor=0B1020" />
<img src="https://img.shields.io/badge/TOOLS-Wireshark%20%7C%20Packet%20Tracer-8B5CF6?style=for-the-badge&labelColor=0B1020" />
<img src="https://img.shields.io/badge/LEARNING-HANDS--ON-4F46E5?style=for-the-badge&labelColor=0B1020" />

<br/><br/>

**A practical collection of network traffic analysis and network configuration exercises.**

[Wireshark Practicals](#-wireshark-network-traffic-analysis) · [Packet Tracer Practicals](#-cisco-packet-tracer-networking-practicals) · [Learning Outcomes](#-key-learning-outcomes)

</div>

---

## `01` · About this repository

This repository documents hands-on computer networking practicals using **Wireshark** and **Cisco Packet Tracer**.

It brings together two complementary sides of networking:

- **Traffic analysis:** capturing packets and examining how common protocols communicate.
- **Network configuration:** building simulated topologies and configuring connectivity, VLANs, DHCP, NAT, ACLs and routing.

The goal is to connect networking concepts with practical observation, configuration and testing.

## `02` · Tools & technologies

<div align="center">

<img src="https://skillicons.dev/icons?i=windows,git,github&theme=dark" alt="Tools" />

<br/><br/>

<img src="https://img.shields.io/badge/Wireshark-Packet%20Analysis-1679A7?style=flat-square&logo=wireshark&logoColor=white" />
<img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white" />
<img src="https://img.shields.io/badge/IPv4-Networking-6366F1?style=flat-square" />
<img src="https://img.shields.io/badge/TCP%2FIP-Protocols-8B5CF6?style=flat-square" />

</div>

**Wireshark and command-line tools**
- Wireshark
- Windows Command Prompt
- `ping`
- `nslookup`
- `curl`

**Cisco Packet Tracer environment**
- Cisco Packet Tracer
- Cisco 4331 routers
- Cisco Catalyst 2960 switches
- PCs and servers
- IPv4 addressing, VLANs, DHCP, NAT, ACLs
- Static and default routing

---

# 🔎 Wireshark Network Traffic Analysis

Practical exercises focused on capturing, filtering and inspecting network packets to understand commonly used protocols.

| Practical | Focus | What was explored |
|---|---|---|
| 02 | TCP traffic analysis | Three-way handshake, TCP flags, ports, sequence and acknowledgement numbers |
| 03 | HTTP traffic analysis | HTTP GET requests, Host field and Request URI |
| 04 | ICMP traffic analysis | Echo Request, Echo Reply and ICMP message types |
| 05 | ARP traffic analysis | ARP Request/Reply and IP-to-MAC resolution |
| 06 | UDP traffic analysis | UDP ports, datagram length and DNS-related traffic |

### Practical 02 — TCP Traffic Analysis (Three-Way Handshake)

Captured and analysed TCP packets to understand connection establishment and common TCP flags.

- Observed SYN, SYN-ACK and ACK flags.
- Inspected source and destination ports.
- Examined sequence and acknowledgement numbers.

### Practical 03 — HTTP Traffic Analysis

Captured HTTP traffic by visiting a plain-HTTP website.

- Identified HTTP GET requests.
- Inspected the Host field and Request URI.
- Examined basic HTTP request information.

### Practical 04 — ICMP Traffic Analysis

Used the `ping` command to generate and capture ICMP packets.

- Observed Echo Request and Echo Reply messages.
- Identified ICMP message types.
- Understood basic network connectivity testing.

### Practical 05 — ARP Traffic Analysis

Captured ARP packets to understand IP-to-MAC address resolution on a local network.

- Observed ARP Request and ARP Reply packets.
- Identified sender and target IP addresses.
- Examined MAC addresses.

### Practical 06 — UDP Traffic Analysis

Generated UDP traffic using DNS lookup commands and analysed UDP packets.

- Identified source and destination ports.
- Inspected UDP datagram length.
- Used the `udp.port == 53` display filter to examine DNS-related UDP traffic.

### Wireshark learning outcomes

- Packet capture and network traffic inspection.
- Identification of TCP, UDP, HTTP, ICMP and ARP.
- TCP connection establishment.
- DNS-related network communication.
- Wireshark display filters to isolate specific traffic.

---

# 🌐 Cisco Packet Tracer Networking Practicals

Simulated networking exercises covering connectivity, network segmentation, address allocation, traffic control and routing.

## Practicals at a glance

| Practical | Topic |
|---|---|
| 01 | Basic connectivity between two PCs |
| 02 | Connecting multiple PCs using a switch |
| 03 | Inter-network communication using a router |
| 04 | Inter-VLAN routing |
| 05 | Inter-VLAN routing with ACL |
| 06 | DHCP configuration without VLAN |
| 07 | DHCP configuration with VLAN |
| 08 | Network Address Translation (NAT) |
| 09 | Static NAT |
| 10 | Static routing and default routing |
| 11 | Static routing between two routers without a switch |

## Practical details

### Practical 01 — Basic Connectivity Between Two PCs

**Problem statement:** An office has two computers that need to communicate. Configure both computers with IP addresses belonging to the same network and verify connectivity.

**Topology**
- 2 PCs

**Configuration**
- Assign IP addresses to both PCs.
- PC0: `10.10.10.1`
- PC1: `10.10.10.2`
- Verify connectivity using the command prompt.

**Commands:** `ipconfig` · `ipconfig /all` · `ping`

**Conclusion:** Established communication between two PCs using IP addressing within the same network.

**File:** `start of cisco.pkt`

---

### Practical 02 — Connecting Multiple PCs Using a Switch

**Problem statement:** Connect four computers using a switch and configure them to communicate within the same network.

**Topology**
- 1 Cisco 2960 switch
- 4 PCs
- Copper Straight-Through cables

**Configuration**
- Connect all four PCs to the switch.
- Assign IPv4 addresses within the same network.
- Verify connectivity between PCs using ping commands.

**Conclusion:** Configured a basic LAN using a switch and verified communication between connected computers.

**File:** `start of cisco.pkt`

---

### Practical 03 — Inter-Network Communication Using a Router

**Problem statement:** An organisation has two departments, HR and IT, operating on separate networks. Configure a router to allow communication between both departments.

**Configuration**
- Configure separate IP networks for HR and IT.
- Configure the router interfaces with appropriate IP addresses.
- Connect the departmental networks to the router.
- Verify communication between both networks using ping.

**Conclusion:** Configured routing between two different networks and established inter-network communication.

**File:** `start of cisco.pkt`

---

### Practical 04 — Inter-VLAN Routing

**Problem statement:** Configure inter-VLAN routing to allow devices belonging to different VLANs to communicate.

**Topology**
- Cisco 4331 router(s)
- 4 Cisco 2960 switches
- 2 PCs per switch
- GLC-T module where required

**Configuration**
- Configure separate VLANs.
- Assign switch ports to the appropriate VLANs.
- Configure trunk links and router interfaces for inter-VLAN communication.
- Configure the necessary IP addresses and gateways.
- Verify connectivity between VLANs.

**Conclusion:** Implemented inter-VLAN routing to enable communication between devices belonging to different VLANs.

**File:** `inter vlan.pkt`

---

### Practical 05 — Inter-VLAN Routing with ACL

**Problem statement:** Configure inter-VLAN routing with Access Control Lists (ACLs) to control communication between different VLANs.

**Configuration**
- Create and configure VLANs.
- Configure inter-VLAN routing.
- Apply ACL rules to control permitted and restricted traffic.
- Test communication between VLANs according to the configured access rules.

**Conclusion:** Implemented inter-VLAN routing with ACL-based traffic filtering to control communication between network segments.

**File:** `Inter vlan +acl.pkt`

---

### Practical 06 — DHCP Configuration Without VLAN

**Problem statement:** A small organisation has four PCs connected to a switch. Configure a Cisco router as a DHCP server to automatically assign IP addresses to all PCs without using VLANs.

**Topology**
- 1 router
- 1 switch
- 4 PCs

**Configuration**
- Configure the router as a DHCP server.
- Define the DHCP address pool.
- Configure the network and default gateway.
- Connect all PCs to the switch.
- Enable DHCP on each PC and verify automatic IP allocation.

**Conclusion:** Configured DHCP without VLANs to automatically assign IP addresses to connected PCs.

**File:** `dhcp with and without vlan.pkt`

---

### Practical 07 — DHCP Configuration With VLAN

**Problem statement:** A company has two departments, HR and IT, operating on separate VLANs. Configure a Cisco router to provide automatic IP address allocation to both departments using DHCP.

**Topology**
- 1 router
- 1 switch
- 4 PCs
- 2 VLANs: HR and IT

**Configuration**
- Create separate VLANs for HR and IT.
- Assign PCs to their respective VLANs.
- Configure inter-VLAN routing.
- Configure separate DHCP pools for both VLANs.
- Configure the appropriate default gateways.
- Verify automatic IP allocation on all PCs.

**Conclusion:** Configured DHCP for multiple VLANs, allowing PCs in both HR and IT departments to receive IP addresses automatically.

**File:** `dhcp with and without vlan.pkt`

---

### Practical 08 — Network Address Translation (NAT)

**Problem statement:** Configure Network Address Translation in Cisco Packet Tracer to enable communication between an internal network and an external network.

**Configuration**
- Configure internal and external network interfaces.
- Assign appropriate IP addresses.
- Configure NAT translation rules.
- Verify communication between the networks.

**Conclusion:** Implemented NAT to facilitate communication between private and external network addresses.

**File:** `nat.pkt`

---

### Practical 09 — Static NAT

**Problem statement:** A small company has an internal web server that needs to be accessible from an external network. Configure Static NAT in Cisco Packet Tracer to map the server's private IP address to a public IP address.

**Topology**
- 1 router
- 2 switches
- 1 PC (Internal Network)
- 1 server (External Network)

**Configuration**
- Configure the internal and external network interfaces.
- Assign a private IP address to the internal web server.
- Configure a static one-to-one NAT mapping between the private and public IP addresses.
- Verify accessibility from the external network.

**Conclusion:** Implemented Static NAT to map a private IP address to a public IP address, enabling external access to the configured server.

**File:** `snat.pkt`

---

### Practical 10 — Static Routing and Default Routing

**Problem statement:** Configure static routing and default routing to enable communication between different networks through routers.

**Configuration**
- Assign IP addresses to router interfaces.
- Configure static routes for specific destination networks.
- Configure a default route for forwarding traffic to an appropriate next hop.
- Verify connectivity between networks using ping and routing table commands.

**Commands:** `ip route` · `show ip route` · `ping`

**Conclusion:** Configured static and default routes to establish communication between different networks.

**File:** `static  + default routing.pkt`

---

### Practical 11 — Static Routing Between Two Routers Without a Switch

**Problem statement:** Establish communication between two different networks using only two routers, without connecting any switches.

**Topology**
- 2 routers
- Direct router-to-router connection
- End-device interfaces or PCs as required by the topology

**Configuration**
- Configure IP addresses on the router interfaces.
- Establish a direct connection between the two routers.
- Configure static routes on both routers.
- Verify connectivity between the networks using ping.
- Inspect routing tables to confirm the configured routes.

**Conclusion:** Established communication between two routers using static routing without requiring an intermediate switch.

**File:** `router to router.pkt`

---

## 📚 Key Learning Outcomes

Through these practicals, I explored:

- Basic LAN configuration and device connectivity.
- IPv4 addressing and subnet communication.
- VLAN creation and segmentation.
- Inter-VLAN routing.
- Access Control Lists (ACLs).
- DHCP configuration with and without VLANs.
- Network Address Translation (NAT).
- Static NAT for server accessibility.
- Static routing and default routing.
- Router-to-router communication.
- Packet capture and protocol inspection.
- TCP, UDP, HTTP, ICMP and ARP traffic analysis.

## 🧠 What this repository represents

These exercises helped me connect theoretical networking concepts with hands-on implementation. From inspecting individual packets in Wireshark to configuring network topologies in Cisco Packet Tracer, each practical added to my understanding of how devices communicate across networks.

## 🗂️ Repository organization

```text
networking-practicals/
│
├── Wireshark/
│   ├── captures/             # Add packet captures here, if available
│   └── screenshots/          # Add analysis screenshots here
│
├── Cisco-Packet-Tracer/
│   ├── topologies/           # .pkt practical files
│   └── screenshots/          # Add topology screenshots here
│
└── README.md
```

*This is a suggested organization. Keep your existing folders and file paths if your repository is already structured differently, and update this tree to match the actual files.*

## ⭐ Support

If this repository is useful for your networking learning journey, consider giving it a star!

<div align="center">

**Thanks for exploring my networking practicals.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050816,45:312E81,100:6366F1&height=120&section=footer" alt="Blue violet footer banner" />

</div>
