# 🌐 Complete Computer Networks Guide — Zero to Master

> **The ultimate Computer Networks sheet — none to advanced.**
> If you study only this, you'll go from "never thought about networks" to confidently answering every interview question, debugging real-world network issues, and understanding modern internet architecture.

---

## 📑 Table of Contents

**PART 1 — FOUNDATIONS (1–10)**
1. What is a Network? Why We Need Them
2. Network Types — LAN, WAN, MAN, PAN, CAN
3. Network Topologies
4. Network Devices — Hub, Switch, Router, Gateway, Firewall
5. Transmission Media — Wired & Wireless
6. Bandwidth, Throughput, Latency, Jitter
7. Bits, Bytes, Encoding
8. Half-Duplex vs Full-Duplex
9. Circuit vs Packet Switching
10. Unicast vs Broadcast vs Multicast vs Anycast

**PART 2 — OSI & TCP/IP MODELS (11–18)**
11. The OSI 7-Layer Model
12. TCP/IP 4-Layer Model
13. OSI vs TCP/IP — Side by Side
14. Physical Layer (L1)
15. Data Link Layer (L2)
16. Network Layer (L3)
17. Transport Layer (L4)
18. Application Layer (L7)

**PART 3 — PHYSICAL & DATA LINK (19–28)**
19. Ethernet — The Dominant LAN Tech
20. MAC Addresses
21. Ethernet Frame Format
22. ARP — Address Resolution Protocol
23. Switching — How Switches Learn
24. VLANs (Virtual LANs)
25. Spanning Tree Protocol (STP)
26. Wi-Fi (802.11 Family)
27. Bluetooth & Other Short-Range
28. Common L2 Attacks

**PART 4 — IP & NETWORK LAYER (29–42)**
29. IPv4 Addresses
30. IPv4 Packet Format
31. Subnetting & CIDR
32. Private vs Public IPs
33. NAT — Network Address Translation
34. IPv6 Addresses
35. IPv6 Features & Migration
36. ICMP — Ping, Traceroute
37. Routing — Static vs Dynamic
38. Routing Algorithms — Distance Vector, Link State
39. Common Routing Protocols (RIP, OSPF, BGP)
40. BGP & The Internet Backbone
41. DHCP — Dynamic Host Configuration
42. Common L3 Attacks

**PART 5 — TRANSPORT LAYER (43–54)**
43. Ports & Sockets
44. TCP — Transmission Control Protocol
45. TCP 3-Way Handshake
46. TCP Connection Termination
47. TCP States (TIME_WAIT, etc.)
48. TCP Flow Control — Sliding Window
49. TCP Congestion Control
50. TCP Retransmission & RTT
51. TCP Header in Detail
52. UDP — User Datagram Protocol
53. TCP vs UDP — When to Use Which
54. QUIC — Modern Transport over UDP

**PART 6 — APPLICATION LAYER (55–66)**
55. DNS — Domain Name System
56. DNS Record Types (A, AAAA, MX, CNAME, TXT, NS, PTR, SRV)
57. DNS Resolution Process
58. DNS Caching & TTL
59. HTTP — The Web's Foundation
60. HTTP Methods, Status Codes, Headers
61. HTTP/1.1 vs HTTP/2 vs HTTP/3
62. HTTPS & TLS Handshake
63. Cookies, Sessions, JWT
64. SMTP, IMAP, POP3 — Email
65. FTP, SFTP, SSH
66. WebSockets

**PART 7 — SECURITY (67–76)**
67. CIA Triad — Confidentiality, Integrity, Availability
68. Symmetric vs Asymmetric Encryption
69. Hashing & Digital Signatures
70. TLS/SSL Deep Dive
71. Certificates, CAs, PKI
72. Common Attacks (MITM, DDoS, Replay, ARP Spoofing, DNS Poisoning)
73. Firewalls — Types & Rules
74. VPN — How They Work
75. IDS & IPS
76. Zero Trust Architecture

**PART 8 — MODERN INTERNET ARCHITECTURE (77–88)**
77. CDN — Content Delivery Networks
78. Load Balancers (L4 vs L7)
79. Reverse Proxies & API Gateways
80. Caching Layers
81. DNS-Based Traffic Management
82. Anycast & GeoDNS
83. NAT Traversal — STUN, TURN, ICE
84. WebRTC
85. Service Mesh — Istio, Linkerd
86. Microservices Networking
87. Kubernetes Networking
88. Cloud Networking — VPCs, Subnets, Routes

**PART 9 — TOOLS & DEBUGGING (89–94)**
89. ping, traceroute, mtr
90. dig, nslookup, host
91. netstat, ss, lsof
92. tcpdump & Wireshark
93. curl, httpie, postman
94. Network Performance Troubleshooting

**PART 10 — INTERVIEW PREP & EXAM TOPICS (95–100)**
95. Common Interview Questions
96. Subnetting Worked Examples
97. Real Scenarios — Debugging Network Issues
98. Common Network Diagrams to Recognize
99. Cheat Sheets (Protocols, Ports, Status Codes)
100. Final Roadmap & Resources

---

## ⚡ The Big Picture — At a Glance

```
You type: https://example.com
        ↓
1. Browser checks cache; DNS resolves example.com → 93.184.216.34 (DNS / UDP / port 53)
2. Browser opens TCP connection to 93.184.216.34:443 (3-way handshake)
3. TLS handshake — agree on encryption, exchange certs, derive keys
4. Browser sends HTTP GET / Host: example.com (encrypted under TLS)
5. Server processes, sends HTTP response
6. TCP closes connection (or reuses for HTTP/2)
        ↓
You see the page.
```

This single page touches: **DNS, ARP, IP, TCP, TLS, HTTP, HTML, CSS, JS** — all layered.

---

## 🎯 The Layers — One-Line Summary

| Layer | Job | Examples |
|-------|-----|----------|
| **Application** | "What does the user want?" | HTTP, DNS, SMTP, SSH |
| **Transport** | "Reliable end-to-end delivery." | TCP, UDP, QUIC |
| **Network** | "Get packets across networks." | IP, ICMP, BGP |
| **Data Link** | "Get frames across one link." | Ethernet, Wi-Fi, ARP |
| **Physical** | "Bits on the wire/air." | Cables, radio, fiber |

---

# 1️⃣ FOUNDATIONS

---

## 1. What is a Network? Why We Need Them

**A network is two or more devices connected to share resources or data.**

**Why we need them:**
- **Resource sharing** — printers, storage, computing power
- **Communication** — email, video calls, chat
- **Information access** — web, cloud services
- **Distributed computing** — workloads spread across machines
- **Centralized management** — one config, many devices

**Two computers can communicate when they share:**
1. A physical medium (cable / radio)
2. A common language (protocol)
3. Identification (addresses)

---

## 2. Network Types — LAN, WAN, MAN, PAN, CAN

| Type | Scope | Example | Typical Speed |
|------|-------|---------|---------------|
| **PAN** (Personal Area Network) | ~10m | Bluetooth phone to earbuds | 1-3 Mbps |
| **LAN** (Local Area Network) | Building / campus | Office, home Wi-Fi | 100 Mbps - 10 Gbps |
| **CAN** (Campus Area Network) | Multi-building | University campus | 1-10 Gbps |
| **MAN** (Metropolitan Area Network) | City | City Wi-Fi mesh | Varies |
| **WAN** (Wide Area Network) | Country / global | The Internet | Varies |
| **SAN** (Storage Area Network) | Data center | iSCSI, Fibre Channel | 10-100 Gbps |

**The Internet = a WAN of WANs.** It's a *network of networks*.

---

## 3. Network Topologies

```
Bus:        ─────┬────┬────┬────┬─────
                 A    B    C    D       (one wire, single failure breaks all)

Star:           A
                │
            ────┼────
           B    │    D
                C                       (central hub/switch; modern Ethernet)

Ring:       A ── B
            │    │
            D ── C                      (token passing; rare today)

Mesh:       A ── B
            │ ╳  │
            D ── C                      (every node to every node; resilient, expensive)

Tree:           A
              / | \
             B  C  D                    (hierarchical; common in enterprises)
            /|
           E F

Hybrid: combination of above
```

**Modern reality:** most LANs are **star topology** (devices → switch). The Internet at large is **mesh** of routers.

---

## 4. Network Devices

| Device | Layer | Purpose |
|--------|-------|---------|
| **Hub** | L1 (Physical) | Dumb repeater. Sends everything to everyone. Obsolete. |
| **Switch** | L2 (Data Link) | Smart: learns MAC addresses, forwards only to the right port. |
| **Router** | L3 (Network) | Forwards packets between networks based on IP. |
| **Gateway** | L3+ | Generic term — usually a router connecting to the Internet. |
| **Firewall** | L3-L7 | Filters traffic based on rules. |
| **Load Balancer** | L4/L7 | Distributes traffic across many servers. |
| **Access Point (AP)** | L2 | Wi-Fi base station; bridges wireless to wired. |
| **Modem** | L1 | Modulates/demodulates signal between digital and analog (e.g., DSL, cable). |
| **NIC** (Network Interface Card) | L1/L2 | Hardware in a device that connects to the network. Has a MAC. |
| **Bridge** | L2 | Connects two LAN segments. (Switches are multi-port bridges.) |
| **Repeater** | L1 | Boosts signal for distance. |
| **Proxy** | L7 | Sits between client and server (forward or reverse). |

---

## 5. Transmission Media

**Wired:**
- **Twisted Pair (Cat5e, Cat6, Cat6a, Cat8)** — most common Ethernet cable, RJ45 connectors
- **Coaxial** — older cable Internet, Ethernet over coax (10Base2)
- **Fiber Optic** — light through glass; longer distances, higher speeds, immune to EM interference
  - **Single-mode** — long-haul, narrow core, lasers
  - **Multi-mode** — shorter, wider core, LEDs

**Wireless:**
- **Wi-Fi** (2.4 GHz / 5 GHz / 6 GHz bands)
- **Bluetooth** (~2.4 GHz, short-range)
- **Cellular** (4G/5G)
- **Satellite** (Starlink, GEO)
- **Infrared** (rare; remote controls, IrDA)

**Speed reference (Ethernet over copper):**

| Standard | Speed | Cable |
|----------|-------|-------|
| Fast Ethernet (100BASE-TX) | 100 Mbps | Cat5+ |
| Gigabit Ethernet (1000BASE-T) | 1 Gbps | Cat5e+ |
| 2.5GBASE-T | 2.5 Gbps | Cat5e+ |
| 5GBASE-T | 5 Gbps | Cat6 |
| 10GBASE-T | 10 Gbps | Cat6a+ |
| 25/40/100GbE (fiber/DAC) | 25–100 Gbps | Fiber / SFP+ |

---

## 6. Bandwidth, Throughput, Latency, Jitter

| Term | Definition | Unit |
|------|------------|------|
| **Bandwidth** | Maximum capacity of a link | bps (bits per second) |
| **Throughput** | Actual data transferred | bps |
| **Latency** | Time for one packet to travel from A to B | ms |
| **RTT** | Round-trip time (A→B→A) | ms (= 2× one-way latency ideally) |
| **Jitter** | Variation in latency | ms |
| **Goodput** | Useful data throughput (excludes overhead, retransmissions) | bps |

**Bandwidth ≠ throughput.** A 1 Gbps link may only achieve 800 Mbps due to overhead/congestion.

**Typical latencies:**
- LAN: 0.1–1 ms
- Continent: 30–80 ms
- Inter-continent: 100–300 ms
- Satellite (GEO): 600 ms
- Starlink (LEO): 30–60 ms

**Why latency matters:** every TCP handshake, TLS exchange, HTTP request — each adds RTTs. A page with 50 resources × 4 RTTs to a distant server can take **seconds** before the first byte renders.

---

## 7. Bits, Bytes, Encoding

```
1 bit  = 0 or 1
1 byte = 8 bits
1 KB   = 1024 bytes (binary) / 1000 bytes (network, decimal!)
1 Kb   = 1000 bits  (note: lowercase b vs uppercase B)

100 Mbps = 100 megabits per second
        = 12.5 megabytes per second
        (ALWAYS divide by 8 to get bytes)
```

**Network speeds are in BITS. File sizes are in BYTES.** This trips up beginners constantly.

**Encoding:** how bits become signals on the wire (Manchester encoding, NRZ, PAM, etc.). Not usually deeply tested in interviews unless networking-specialized roles.

---

## 8. Half-Duplex vs Full-Duplex

- **Simplex** — one direction only (broadcast TV)
- **Half-Duplex** — both directions, one at a time (walkie-talkie, old hubs)
- **Full-Duplex** — both directions simultaneously (modern Ethernet, phone call)

**Modern switched Ethernet is always full-duplex.** Hubs were half-duplex; that's why they're gone.

---

## 9. Circuit vs Packet Switching

**Circuit switching** — a dedicated path is reserved end-to-end for the whole conversation.
- Example: classic telephone network
- Pros: predictable bandwidth/latency
- Cons: wasteful when idle, slow setup

**Packet switching** — data is broken into packets, each routed independently. Path can change.
- Example: the Internet
- Pros: efficient use of bandwidth, resilient, scalable
- Cons: variable latency, packet loss possible

> **Internet = packet switching** is the foundation of everything modern.

---

## 10. Unicast vs Broadcast vs Multicast vs Anycast

| Mode | Receivers | Use case |
|------|-----------|----------|
| **Unicast** | One specific device | Most traffic (HTTP, SSH) |
| **Broadcast** | All on network segment | ARP requests, DHCP discovery |
| **Multicast** | A subscribed group | Video streams, routing protocols |
| **Anycast** | Nearest of many | DNS root servers, CDNs |

**Anycast in action:** when you ping `8.8.8.8` (Google DNS), you're hitting whichever Google DNS server is geographically closest — they all share the same IP.

---

# 2️⃣ OSI & TCP/IP MODELS

---

## 11. The OSI 7-Layer Model

```
┌────────────────────────────────────────────────┐
│ 7. APPLICATION  — HTTP, DNS, SMTP, SSH         │  what the user does
├────────────────────────────────────────────────┤
│ 6. PRESENTATION — encryption, compression       │  format / encrypt
├────────────────────────────────────────────────┤
│ 5. SESSION     — sessions, sync, checkpoints    │  conversation mgmt
├────────────────────────────────────────────────┤
│ 4. TRANSPORT   — TCP, UDP, QUIC                 │  reliable delivery
├────────────────────────────────────────────────┤
│ 3. NETWORK     — IP, ICMP, BGP, OSPF            │  routing between networks
├────────────────────────────────────────────────┤
│ 2. DATA LINK   — Ethernet, Wi-Fi, ARP           │  one-hop delivery
├────────────────────────────────────────────────┤
│ 1. PHYSICAL    — cables, voltages, radio        │  raw bits
└────────────────────────────────────────────────┘
```

**Mnemonic (top-down):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing
**Mnemonic (bottom-up):** **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way

**OSI is the theoretical reference.** Real-world Internet uses the simpler TCP/IP model.

---

## 12. TCP/IP 4-Layer Model

```
┌─────────────────────────────────────────┐
│ APPLICATION  — HTTP, DNS, SMTP, SSH...  │  (OSI 5-7 combined)
├─────────────────────────────────────────┤
│ TRANSPORT    — TCP, UDP                  │  (OSI 4)
├─────────────────────────────────────────┤
│ INTERNET     — IP, ICMP                  │  (OSI 3)
├─────────────────────────────────────────┤
│ LINK         — Ethernet, Wi-Fi           │  (OSI 1+2)
└─────────────────────────────────────────┘
```

This is the model used to design and discuss the actual Internet.

---

## 13. OSI vs TCP/IP — Side by Side

| OSI Layer | TCP/IP Layer | Protocols |
|-----------|--------------|-----------|
| 7 Application | Application | HTTP, DNS, SMTP, SSH, FTP, MQTT |
| 6 Presentation | Application | TLS (sort of), encoding/compression |
| 5 Session | Application | (often handled by app or transport) |
| 4 Transport | Transport | TCP, UDP, QUIC |
| 3 Network | Internet | IP, ICMP, ARP*, BGP, OSPF |
| 2 Data Link | Link | Ethernet, Wi-Fi (802.11), PPP |
| 1 Physical | Link | Cables, NICs, radio |

*ARP is technically L2/L3 — bridges both.

**Encapsulation** — at each descending layer, a header is added; at each ascending layer, it's stripped.

```
HTTP request
  ↓ + TCP header → TCP segment
    ↓ + IP header → IP packet
      ↓ + Ethernet header + FCS → Ethernet frame
        ↓ on the wire as bits

[Eth header | IP header | TCP header | HTTP data | Eth trailer]
```

---

## 14. Physical Layer (L1)

- Bits → signals (voltage, light, radio)
- Concerned with: cables, connectors, voltage levels, frequencies, signal encoding, repeaters, hubs
- Examples: Cat6 cable, fiber optics, RJ45, 802.11 radio spec

---

## 15. Data Link Layer (L2)

- Frames bits into structured packets ("frames")
- Local addressing — **MAC addresses**
- One-hop delivery (across a single physical link)
- Error detection (CRC)
- Devices: switches, NICs
- Protocols: Ethernet, Wi-Fi (802.11), PPP, ARP

---

## 16. Network Layer (L3)

- Routes packets across networks
- Logical addressing — **IP addresses**
- Devices: routers
- Protocols: **IP** (v4/v6), **ICMP**, routing protocols (RIP, OSPF, BGP)
- This is where the **Internet** lives

---

## 17. Transport Layer (L4)

- End-to-end reliable (TCP) or unreliable (UDP) delivery
- **Port numbers** identify processes within a host
- Flow control, congestion control, multiplexing
- Protocols: **TCP**, **UDP**, **QUIC**, SCTP

---

## 18. Application Layer (L7)

- Where applications live
- Protocols define the conversation format
- Examples: HTTP/HTTPS, DNS, SMTP, IMAP, FTP, SSH, MQTT, gRPC, WebSockets

---

# 3️⃣ PHYSICAL & DATA LINK

---

## 19. Ethernet — The Dominant LAN Tech

**Ethernet** is the most widely deployed wired LAN technology.

- Frame-based, packet-switched
- Originally CSMA/CD (Carrier Sense Multiple Access / Collision Detection) — relevant only on old hubs
- Modern Ethernet on switches = full-duplex, no collisions

**Common Ethernet standards:**

| Name | Speed | Cable | Year |
|------|-------|-------|------|
| 10BASE-T | 10 Mbps | Cat3 | 1990 |
| 100BASE-TX | 100 Mbps | Cat5 | 1995 |
| 1000BASE-T | 1 Gbps | Cat5e | 1999 |
| 10GBASE-T | 10 Gbps | Cat6a | 2006 |
| 25/40/100GbE | 25/40/100 Gbps | Fiber/DAC | 2014+ |

---

## 20. MAC Addresses

**MAC = Media Access Control address.** 48 bits, written in hex, separated by `:` or `-`.

```
00:1A:2B:3C:4D:5E
```

- **Unique** per NIC (mostly — burned in by manufacturer, can be spoofed)
- **First 24 bits** = OUI (Organizationally Unique Identifier — Apple, Cisco, etc.)
- **Last 24 bits** = device serial
- **Layer 2** address — only meaningful on the local network segment

**Special MACs:**
- `FF:FF:FF:FF:FF:FF` — broadcast
- First bit = 1 → multicast

```bash
# View on Linux
ip link
# Or
ifconfig | grep ether

# Spoof (for testing only)
sudo ip link set dev eth0 address 00:11:22:33:44:55
```

---

## 21. Ethernet Frame Format

```
┌─────────────┬─────────────┬──────────┬──────────────┬───────┐
│ Dest MAC    │ Src MAC     │  Type    │  Payload     │  FCS  │
│ (6 bytes)   │ (6 bytes)   │ (2 bytes)│ (46–1500B)   │ (4B)  │
└─────────────┴─────────────┴──────────┴──────────────┴───────┘

Type:    0x0800 = IPv4
         0x86DD = IPv6
         0x0806 = ARP

MTU = Maximum Transmission Unit = 1500 bytes (typical)
"Jumbo frames" = up to 9000 bytes (data center networks)
FCS = Frame Check Sequence (CRC-32) — error detection
```

---

## 22. ARP — Address Resolution Protocol

**Problem:** You know the destination's IP. But to send a frame, you need its **MAC**. How do you map IP → MAC?

**Solution:** ARP.

```
1. Host A wants to send to 192.168.1.50
2. Host A broadcasts ARP request to FF:FF:FF:FF:FF:FF:
   "Who has 192.168.1.50? Tell 192.168.1.10"
3. Host B (which has that IP) replies (unicast):
   "192.168.1.50 is at 00:1A:2B:3C:4D:5E"
4. Host A caches the mapping in its ARP table.
```

```bash
# View ARP cache
arp -a            # Linux/Mac/Windows
ip neigh          # Linux modern

# Clear (Linux)
sudo ip -s -s neigh flush all
```

**ARP works only on the local subnet.** For different subnets, you ARP for the **gateway** MAC.

---

## 23. Switching — How Switches Learn

A switch is essentially a **MAC address table**.

```
Initial state: switch knows nothing.

Frame arrives on port 1 from MAC A:
  → Switch records: "MAC A is on port 1"
  → Forwards frame to all other ports (flood, since destination unknown)

Frame arrives on port 3 from MAC B for MAC A:
  → Switch records: "MAC B is on port 3"
  → Forwards frame only to port 1 (knows MAC A is there)
```

This is called **MAC learning** + **frame forwarding/flooding**.

**CAM table** (Content Addressable Memory) stores these mappings.

---

## 24. VLANs (Virtual LANs)

A VLAN logically separates devices on the same physical switch into different broadcast domains.

```
Physical switch:
  Port 1, 2, 3 → VLAN 10 (Engineering)
  Port 4, 5, 6 → VLAN 20 (Sales)
  Port 7       → trunk port → carries multiple VLANs to another switch
```

**Tagging:** **802.1Q** adds a 4-byte VLAN tag to Ethernet frames.

**Benefits:** security separation, traffic management, scalability.

---

## 25. Spanning Tree Protocol (STP)

**Problem:** Connecting switches in loops creates broadcast storms. But loops are good for redundancy.

**Solution:** STP elects a "root bridge" and disables redundant paths until needed.

- IEEE 802.1D
- Modern variants: RSTP (Rapid STP), MSTP (Multiple STP)

**Rarely deeply tested** in junior interviews; know it exists.

---

## 26. Wi-Fi (802.11 Family)

| Standard | Year | Max Speed | Band |
|----------|------|-----------|------|
| 802.11b | 1999 | 11 Mbps | 2.4 GHz |
| 802.11a | 1999 | 54 Mbps | 5 GHz |
| 802.11g | 2003 | 54 Mbps | 2.4 GHz |
| 802.11n (Wi-Fi 4) | 2009 | 600 Mbps | 2.4/5 GHz |
| 802.11ac (Wi-Fi 5) | 2013 | 6.9 Gbps | 5 GHz |
| 802.11ax (Wi-Fi 6) | 2019 | 9.6 Gbps | 2.4/5/6 GHz |
| 802.11be (Wi-Fi 7) | 2024 | 46 Gbps | 2.4/5/6 GHz |

**Wi-Fi security:**
- **WEP** — broken, do NOT use
- **WPA** — broken
- **WPA2** — standard for last decade (AES-CCMP)
- **WPA3** — modern, mandatory in Wi-Fi 6E+

**SSID** = network name. **BSSID** = MAC of the AP.

**2.4 GHz** = longer range, slower, more congested.
**5 GHz** = shorter range, faster, less congested.
**6 GHz** = Wi-Fi 6E+, clean spectrum, fastest.

---

## 27. Bluetooth & Other Short-Range

- **Bluetooth Classic** — phones, headsets (audio)
- **Bluetooth Low Energy (BLE)** — IoT, beacons, fitness trackers
- **Zigbee, Z-Wave** — home automation (low power, mesh)
- **NFC** — payments, pairing (~10 cm)
- **UWB (Ultra-WideBand)** — precise positioning (AirTags, car keys)

---

## 28. Common L2 Attacks

- **MAC flooding** — overwhelm switch CAM table, force flooding (eavesdropping)
- **ARP spoofing** — claim to be the gateway → MITM
- **VLAN hopping** — escape your VLAN via tagging tricks
- **DHCP starvation** — exhaust the DHCP pool

**Mitigations:** port security, DHCP snooping, dynamic ARP inspection.

---

# 4️⃣ IP & NETWORK LAYER

---

## 29. IPv4 Addresses

**32-bit address**, written as 4 decimal octets:

```
192.168.1.10
└─────┘ └─────┘
network  host
```

Total address space: **2³² ≈ 4.3 billion** (exhausted!).

**Classes (historical, mostly obsolete; CIDR replaced this):**

| Class | Range | Default mask |
|-------|-------|--------------|
| A | 1.0.0.0 – 126.255.255.255 | /8 |
| B | 128.0.0.0 – 191.255.255.255 | /16 |
| C | 192.0.0.0 – 223.255.255.255 | /24 |
| D | 224.0.0.0 – 239.255.255.255 | Multicast |
| E | 240.0.0.0 – 255.255.255.255 | Reserved |

**Special addresses:**
- `127.0.0.1` = loopback (this machine)
- `0.0.0.0` = "any" or "this network"
- `255.255.255.255` = broadcast
- `169.254.x.x` = link-local (APIPA — when DHCP fails)

---

## 30. IPv4 Packet Format

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |Type of Service|          Total Length          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Identification        |Flags|     Fragment Offset      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Time To Live |    Protocol   |        Header Checksum         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Source IP Address                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Destination IP Address                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options                    |   Padding      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

Key fields:
- **Version** — 4 (IPv4) or 6 (IPv6)
- **TTL** (Time To Live) — decremented at each hop; 0 → dropped (prevents loops)
- **Protocol** — 1 = ICMP, 6 = TCP, 17 = UDP
- **Fragmentation** — split if too large; reassembled at destination

---

## 31. Subnetting & CIDR

**CIDR (Classless Inter-Domain Routing)** replaces classes. Notation: `IP/prefix-length`.

```
192.168.1.0/24
└────────┘  └┘
  network    prefix length = 24 bits for network, 8 for host
```

**Subnet mask:** `/24` = `255.255.255.0` = `11111111.11111111.11111111.00000000`

**Network capacity:**
| Prefix | Total IPs | Usable hosts (–2) |
|--------|-----------|-------------------|
| /30 | 4 | 2 |
| /29 | 8 | 6 |
| /28 | 16 | 14 |
| /24 | 256 | 254 |
| /16 | 65,536 | 65,534 |
| /8 | 16,777,216 | 16,777,214 |

The `-2` accounts for the **network address** (host bits all 0) and **broadcast address** (host bits all 1) — both reserved.

### Subnetting Example

```
Network:  192.168.1.0/24
Mask:     255.255.255.0
Range:    192.168.1.0  to  192.168.1.255
Network:  192.168.1.0
Broadcast: 192.168.1.255
Usable:   192.168.1.1  to  192.168.1.254  (254 hosts)
```

### Splitting a /24 into smaller subnets

```
192.168.1.0/26  =  192.168.1.0   to 192.168.1.63    (64 IPs, 62 hosts)
192.168.1.64/26 =  192.168.1.64  to 192.168.1.127
192.168.1.128/26 = 192.168.1.128 to 192.168.1.191
192.168.1.192/26 = 192.168.1.192 to 192.168.1.255
```

> **Subnetting trick:** /26 means 26 network bits → 6 host bits → 2⁶ = 64 IPs per subnet.

---

## 32. Private vs Public IPs

**Private IP ranges** (RFC 1918) — not routable on the Internet:

```
10.0.0.0/8         (10.0.0.0       — 10.255.255.255)    16M addresses
172.16.0.0/12      (172.16.0.0     — 172.31.255.255)    1M addresses
192.168.0.0/16     (192.168.0.0    — 192.168.255.255)   65K addresses
```

**Other reserved:**
- `127.0.0.0/8` — loopback
- `169.254.0.0/16` — link-local (DHCP failure)
- `100.64.0.0/10` — carrier-grade NAT (CGNAT)
- `224.0.0.0/4` — multicast

**Public IPs** = everything else, assigned by **IANA** through **RIRs** (ARIN, RIPE, APNIC, LACNIC, AFRINIC).

---

## 33. NAT — Network Address Translation

**Why:** IPv4 exhaustion. Multiple devices share one public IP.

```
Inside (LAN):                Outside (Internet):
192.168.1.10:5000  ─NAT─►   203.0.113.1:54321
192.168.1.11:5000  ─NAT─►   203.0.113.1:54322
192.168.1.12:5000  ─NAT─►   203.0.113.1:54323
                              (one public IP shared)
```

**Types:**
- **SNAT** (Source NAT) — rewrite source IP (typical home router)
- **DNAT** (Destination NAT) — rewrite destination IP (port forwarding to internal server)
- **PAT** (Port Address Translation) — many private IPs share one public IP via different ports. Same as NAPT. What home routers do.
- **CGNAT** (Carrier-Grade NAT) — ISP-level NAT for multiple customers behind one IP

**NAT downsides:**
- Breaks end-to-end principle
- Complicates protocols like SIP, FTP, P2P
- Hard to host servers behind NAT (need port forwarding)
- IPv6 was supposed to eliminate the need for NAT.

---

## 34. IPv6 Addresses

**128-bit** address → 2¹²⁸ ≈ 3.4 × 10³⁸ — effectively infinite.

Written as 8 groups of 4 hex digits separated by `:`:

```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

**Shortcuts:**
- Leading zeros omitted: `2001:db8:85a3:0:0:8a2e:370:7334`
- Single `::` replaces longest run of zeros (only once): `2001:db8:85a3::8a2e:370:7334`

**Special addresses:**
- `::1` — loopback (= 127.0.0.1)
- `::` — unspecified
- `fe80::/10` — link-local
- `ff00::/8` — multicast
- `2000::/3` — global unicast (the public Internet)

**No broadcast in IPv6** — use multicast.

---

## 35. IPv6 Features & Migration

**Improvements over IPv4:**
- Vastly larger address space
- No NAT needed
- Simpler header (faster routing)
- Built-in IPSec (originally; now optional)
- Auto-configuration (SLAAC)
- Better multicast

**Migration mechanisms:**
- **Dual-stack** — run both IPv4 and IPv6 (most common)
- **Tunneling** — encapsulate IPv6 in IPv4 (6to4, Teredo)
- **Translation** — NAT64, DNS64

> As of 2026, **~45% of the Internet uses IPv6.** Major content providers (Google, Facebook, Netflix) are IPv6-ready.

---

## 36. ICMP — Ping & Traceroute

**ICMP** = Internet Control Message Protocol. Used for diagnostics.

**ping** — measures round-trip time:
```bash
ping google.com

PING google.com (142.250.190.78) 56(84) bytes of data.
64 bytes from ...: icmp_seq=1 ttl=115 time=12.3 ms
```

How it works: sends ICMP Echo Request, expects ICMP Echo Reply.

**traceroute** — discovers the path:
```bash
traceroute google.com

 1  192.168.1.1   1.0 ms     # local gateway
 2  10.0.0.1      5.0 ms     # ISP
 3  ...
 8  142.250.x.x  20.0 ms     # Google
```

How it works: sends packets with increasing TTL (1, 2, 3, ...). Each router decrements TTL and when it hits 0, sends ICMP Time Exceeded → reveals identity.

**ICMP types:**
- Type 0 — Echo Reply
- Type 3 — Destination Unreachable
- Type 8 — Echo Request
- Type 11 — Time Exceeded (TTL=0)
- Type 5 — Redirect

---

## 37. Routing — Static vs Dynamic

**Static routing** — manually configured routes. Simple, secure, no overhead. Doesn't scale.

**Dynamic routing** — routers learn routes from each other via protocols.

**Routing table:** every router has one. Lists "to reach X, send via Y".

```
Destination          Gateway          Interface
192.168.1.0/24       0.0.0.0          eth0       (directly connected)
10.0.0.0/8           192.168.1.1      eth0       (via gateway)
0.0.0.0/0            192.168.1.1      eth0       (default route)
```

**Longest prefix match** — when multiple routes match, the most specific (longest prefix) wins.

---

## 38. Routing Algorithms

**Distance Vector** (e.g., RIP):
- Each router knows neighbors' distance to destinations
- Periodically shares its whole table with neighbors
- Slow convergence; count-to-infinity problem

**Link State** (e.g., OSPF):
- Each router knows the entire topology (graph)
- Floods info about its links to all routers
- Each runs Dijkstra to compute shortest paths
- Faster, more reliable, more CPU/memory

**Path Vector** (e.g., BGP):
- Like distance vector but advertises full path
- Used between organizations (the Internet)

---

## 39. Common Routing Protocols

| Protocol | Type | Scope | Notes |
|----------|------|-------|-------|
| **RIP** | Distance vector | Small LAN | Obsolete, hop count |
| **OSPF** | Link state | Within an organization (IGP) | Open standard, fast |
| **IS-IS** | Link state | ISPs | Similar to OSPF |
| **EIGRP** | Hybrid | Cisco | Proprietary (was) |
| **BGP** | Path vector | Between organizations (EGP) | The Internet's protocol |

**IGP** (Interior Gateway Protocol) — within an autonomous system.
**EGP** (Exterior Gateway Protocol) — between autonomous systems.

---

## 40. BGP & The Internet Backbone

**BGP = Border Gateway Protocol.** Glue that holds the Internet together.

**Autonomous System (AS)** — a network operated by a single entity (ISP, big company). Each has an **ASN** (number).

```
Comcast (AS7922) ←BGP→ Cogent (AS174) ←BGP→ Google (AS15169)
```

**BGP announces:** "I can reach prefix `203.0.113.0/24` via AS path `[15169, 174, 7922]`."

**Routing decisions** based on policies (not just shortest path): peering agreements, cost, performance.

**BGP hijacking** — a notorious risk. An AS announces it owns IPs it doesn't, redirecting traffic. Mitigated by **RPKI** (Resource Public Key Infrastructure).

**Famous BGP outages:** Facebook 2021 (lost BGP routes for hours), Pakistan Telecom 2008 (hijacked YouTube routes).

---

## 41. DHCP — Dynamic Host Configuration Protocol

**Auto-assigns IPs and config to clients.**

**DORA process:**
1. **D**iscover — client broadcasts "any DHCP server?"
2. **O**ffer — server replies "here's an IP for you"
3. **R**equest — client says "I'll take it"
4. **A**ck — server confirms

Server hands out: IP, subnet mask, default gateway, DNS servers, lease duration.

```bash
# Renew DHCP lease (Linux)
sudo dhclient -r eth0   # release
sudo dhclient eth0      # request

# Windows
ipconfig /release
ipconfig /renew
```

**Lease times** typically hours to days.

---

## 42. Common L3 Attacks

- **IP spoofing** — fake source IP (used in DDoS amplification)
- **DDoS** — flood victim with traffic (often from botnet, via amplification of DNS/NTP)
- **Smurf attack** — send ICMP echo to broadcast with victim's IP as source (ancient)
- **Routing attacks** — BGP hijacking, route leaks
- **Fragmentation attacks** — exploit reassembly bugs

---

# 5️⃣ TRANSPORT LAYER

---

## 43. Ports & Sockets

**Port** = 16-bit number (0–65535) identifying a process/service on a host.

**Socket** = (IP, port, protocol) — uniquely identifies a network endpoint.

**Port ranges:**
- **Well-known** (0–1023) — reserved for system services (HTTP=80, SSH=22)
- **Registered** (1024–49151) — assigned to applications
- **Ephemeral / dynamic** (49152–65535) — client-side temporary

**Common well-known ports:**

| Port | Protocol | Service |
|------|----------|---------|
| 20, 21 | TCP | FTP (data, control) |
| 22 | TCP | SSH |
| 23 | TCP | Telnet (insecure) |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67, 68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161 | UDP | SNMP |
| 389 | TCP | LDAP |
| 443 | TCP/UDP | HTTPS / HTTP/3 (QUIC) |
| 465 | TCP | SMTPS |
| 587 | TCP | SMTP (submission) |
| 636 | TCP | LDAPS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |
| 1433 | TCP | SQL Server |
| 1521 | TCP | Oracle |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP |
| 5432 | TCP | PostgreSQL |
| 5672 | TCP | RabbitMQ |
| 6379 | TCP | Redis |
| 8080 | TCP | HTTP (alt) |
| 9092 | TCP | Kafka |
| 27017 | TCP | MongoDB |

---

## 44. TCP — Transmission Control Protocol

**Connection-oriented, reliable, ordered, byte-stream protocol.**

**Features:**
- **Reliability** — retransmits lost packets
- **Ordering** — packets reassembled in order
- **Flow control** — sender slows for slow receiver (sliding window)
- **Congestion control** — sender slows for congested network
- **Full-duplex** — both sides can send simultaneously
- **Connection state** — handshake, established, teardown

---

## 45. TCP 3-Way Handshake

```
Client                                Server
  │                                      │
  │── SYN (seq=x) ──────────────────────►│
  │                                      │
  │◄──── SYN-ACK (seq=y, ack=x+1) ──────│
  │                                      │
  │── ACK (ack=y+1) ────────────────────►│
  │                                      │
  ▼      [Connection established]        ▼
```

Three packets, ~1.5 RTTs before any data flows. This is why **connection reuse** (HTTP keep-alive, connection pools) matters so much for performance.

---

## 46. TCP Connection Termination

**Graceful 4-way handshake:**

```
Client                                Server
  │── FIN ─────────────────────────────►│
  │◄─── ACK ────────────────────────────│
  │                                      │
  │     [server finishes any data]       │
  │                                      │
  │◄─── FIN ────────────────────────────│
  │── ACK ─────────────────────────────►│
  ▼                                      ▼
  [TIME_WAIT — keep socket reserved]
```

**Each direction is closed separately** — TCP is bidirectional and each side can close their direction.

---

## 47. TCP States

```
                       LISTEN
                          │
                       (SYN received → send SYN-ACK)
                          ↓
                       SYN_RCVD
                          │ (ACK)
                          ↓
                     ESTABLISHED ──────► data transfer
                          │
                          ↓
                     FIN_WAIT_1 / CLOSE_WAIT (depends on who sent FIN)
                          ...
                       TIME_WAIT       (2 * MSL — 60–240s typically)
                          │
                          ↓
                       CLOSED
```

**TIME_WAIT** = "keep socket reserved long enough to handle stragglers". Why servers may run out of ephemeral ports under high churn.

```bash
# View TCP states
netstat -tan      # or
ss -tan
```

---

## 48. TCP Flow Control — Sliding Window

**Receiver advertises its receive window** in each ACK: "I can accept up to N more bytes".

Sender keeps that many bytes unacknowledged "in flight".

```
[ACK'd][in flight..........|new bytes |....not yet sent]
       └───── window ──────┘
```

Window slides forward as ACKs arrive. **Prevents overflowing slow receivers.**

---

## 49. TCP Congestion Control

**Goal:** don't overwhelm the network. Sender maintains a **congestion window** (cwnd) on top of the receive window.

**Famous algorithms:**
- **Slow Start** — exponential growth at first (cwnd doubles each RTT)
- **Congestion Avoidance** — linear growth after threshold
- **Fast Retransmit** — duplicate ACKs trigger fast resend
- **Fast Recovery** — halve cwnd, don't restart slow start

**TCP variants:**
- **Tahoe** — original
- **Reno** — adds fast recovery
- **NewReno** — refinement
- **CUBIC** — Linux default since 2006
- **BBR** — Google, models bandwidth/RTT directly (much better on long-fat networks)

> Modern Linux servers often use **BBR** for better long-distance performance.

---

## 50. TCP Retransmission & RTT

**Sender sets a timeout (RTO).** If no ACK by then, retransmit.

**RTT (Round-Trip Time)** is measured continuously; RTO ≈ RTT + 4·variance.

**Selective Acknowledgement (SACK)** — receiver tells sender exactly which bytes were received, not just "up to here". Avoids retransmitting bytes that did arrive.

---

## 51. TCP Header

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Offset| Rsv |U|A|P|R|S|F|             Window                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options  + Padding                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Flags:**
- **SYN** — synchronize (handshake)
- **ACK** — acknowledge
- **FIN** — finish (close)
- **RST** — reset (abort)
- **PSH** — push (deliver immediately)
- **URG** — urgent

---

## 52. UDP — User Datagram Protocol

**Connectionless, unreliable, fast.**

```
 0                   1                   2                   3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     Source Port          |        Destination Port             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       Length             |             Checksum                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        DATA                                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

Only 8-byte header. No retransmissions, ordering, or congestion control. App is responsible.

---

## 53. TCP vs UDP — When to Use Which

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Yes (handshake) | No |
| Reliable | Yes (retransmit) | No |
| Ordered | Yes | No |
| Flow / congestion control | Yes | No |
| Header | 20+ bytes | 8 bytes |
| Speed | Slower (overhead) | Faster |
| Use cases | HTTP, SSH, email, files | DNS, VoIP, video streaming, gaming, DHCP |

**Use TCP** when you need correctness and order (most things).
**Use UDP** when you need speed and can tolerate loss (real-time media, queries).

---

## 54. QUIC — Modern Transport over UDP

**QUIC** = "Quick UDP Internet Connections", developed by Google, now IETF standard.

**Built on UDP** but provides:
- Reliable, ordered streams (multiple, independent)
- Built-in encryption (TLS 1.3 mandatory)
- Connection migration (laptop switches Wi-Fi → 4G → keeps connection)
- 0-RTT handshake (resume connections without full setup)
- No head-of-line blocking between streams

**Foundation of HTTP/3.** Why on UDP? Because middleboxes (NAT, firewalls) handle UDP fine but couldn't be upgraded to support new TCP features fast enough.

---

# 6️⃣ APPLICATION LAYER

---

## 55. DNS — Domain Name System

**The phone book of the Internet.** Resolves `example.com` → `93.184.216.34`.

**Hierarchical structure:**

```
                       . (root)
                  /    |    \
              .com  .org  .net  ...
              /
        example.com
         /
     www.example.com
     mail.example.com
```

**Resolution flow (recursive):**

```
1. Browser checks local cache.
2. OS checks its cache.
3. OS asks the configured DNS resolver (e.g., 8.8.8.8 or your ISP's).
4. Resolver checks its cache.
5. Cache miss → recursive lookup:
   a. Resolver → root server: "where is .com?"
   b. Resolver → .com TLD server: "where is example.com?"
   c. Resolver → example.com authoritative server: "what's the A record for www?"
   d. Returns 93.184.216.34.
6. Resolver caches result with TTL, returns to OS.
7. OS returns to browser.
```

**Port 53** (UDP for short queries, TCP for large responses, zone transfers, or DNS-over-TCP).

---

## 56. DNS Record Types

| Type | Purpose |
|------|---------|
| **A** | Hostname → IPv4 |
| **AAAA** | Hostname → IPv6 |
| **CNAME** | Alias for another hostname |
| **MX** | Mail exchange server (with priority) |
| **TXT** | Arbitrary text (SPF, DKIM, domain verification) |
| **NS** | Authoritative name server for a domain |
| **PTR** | Reverse DNS (IP → hostname) |
| **SRV** | Service location (port + host) |
| **SOA** | Start of Authority — zone metadata |
| **CAA** | Which CAs can issue certs for this domain |
| **ALIAS / ANAME** | Vendor-specific apex domain alias |

```bash
dig example.com                      # A record (default)
dig example.com AAAA                  # IPv6
dig example.com MX
dig example.com TXT
dig example.com NS
dig +short example.com               # concise
dig +trace example.com               # full delegation walk
dig @8.8.8.8 example.com             # query specific server
```

---

## 57. DNS Resolution Process (Detailed)

**Iterative vs recursive:**
- **Recursive query** — client asks resolver "give me final answer". Resolver does all the work.
- **Iterative query** — server gives best info it has ("ask this other server").

**Typical setup:** clients send recursive queries to a resolver, which iterates through the hierarchy.

**Public resolvers:**
- `8.8.8.8` / `8.8.4.4` — Google
- `1.1.1.1` / `1.0.0.1` — Cloudflare (privacy-focused)
- `9.9.9.9` — Quad9 (security filtering)
- `208.67.222.222` — OpenDNS

---

## 58. DNS Caching & TTL

**Every DNS record has a TTL** (Time To Live) in seconds. Tells caches how long to keep it.

```
example.com.   3600   IN   A   93.184.216.34
                ^
              TTL (1 hour)
```

**Why TTL matters:**
- Short TTL (60s) = fast failover, more queries
- Long TTL (24h) = fewer queries, slower changes propagate

**When migrating a server:** lower TTL 24h in advance, then change IP, then raise TTL back.

```bash
# View OS cache (varies by system)
# Linux: usually no system-wide cache unless systemd-resolved
resolvectl statistics
# Windows
ipconfig /displaydns
# Flush
ipconfig /flushdns
sudo dscacheutil -flushcache               # macOS
sudo systemd-resolve --flush-caches        # Linux
```

---

## 59. HTTP — The Web's Foundation

**HTTP** = HyperText Transfer Protocol.

**Stateless** — each request independent. State maintained via cookies/sessions/tokens.

**Request structure:**

```
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive

(optional body for POST/PUT)
```

**Response:**

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 1256
Server: nginx
Date: Mon, 24 Feb 2026 10:00:00 GMT

<!doctype html><html>...
```

---

## 60. HTTP Methods, Status Codes, Headers

**Methods:**
- **GET** — retrieve (safe, idempotent)
- **POST** — submit data, create resource
- **PUT** — replace resource (idempotent)
- **PATCH** — partial update
- **DELETE** — remove (idempotent)
- **HEAD** — like GET but headers only
- **OPTIONS** — what methods are allowed (CORS preflight)
- **TRACE, CONNECT** — niche

**Status code categories:**

| Range | Meaning |
|-------|---------|
| 1xx | Informational (e.g., 100 Continue, 101 Switching Protocols) |
| 2xx | Success (200 OK, 201 Created, 204 No Content) |
| 3xx | Redirection (301 Permanent, 302 Found, 304 Not Modified) |
| 4xx | Client error (400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests) |
| 5xx | Server error (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout) |

**Common headers:**

| Header | Purpose |
|--------|---------|
| `Host` | Target server (required HTTP/1.1+) |
| `User-Agent` | Client identifier |
| `Accept` | Acceptable content types |
| `Accept-Encoding` | Accepted compressions (gzip, br) |
| `Authorization` | Credentials (Bearer, Basic) |
| `Cookie` / `Set-Cookie` | Session state |
| `Content-Type` | Body media type |
| `Content-Length` | Body size in bytes |
| `Cache-Control` | Caching directives |
| `ETag` | Resource version identifier |
| `Location` | Redirect target |
| `Referer` | Where the request came from |
| `X-Forwarded-For` | Original client IP (behind proxies) |
| `Origin` | CORS — request source |

---

## 61. HTTP/1.1 vs HTTP/2 vs HTTP/3

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---------|----------|--------|--------|
| Transport | TCP | TCP | **QUIC over UDP** |
| Format | Text | Binary | Binary |
| Multiplexing | No (1 request per connection) | Yes (multiple streams) | Yes |
| Head-of-line blocking | Yes | TCP-level | **Eliminated** |
| Header compression | No | HPACK | QPACK |
| Server push | No | Yes (rarely used) | Yes |
| Encryption | Optional | Mostly required | Mandatory (TLS 1.3 built-in) |
| Connection setup | 3 RTTs (TCP + TLS) | 3 RTTs (TCP + TLS) | **1 RTT or 0-RTT (resume)** |

**Why HTTP/2 was great** — solved the "many small requests" problem of HTTP/1.1.
**Why HTTP/3 is better** — TCP's head-of-line blocking still hurt HTTP/2 on lossy networks. QUIC fixes this.

---

## 62. HTTPS & TLS Handshake

**HTTPS = HTTP + TLS.**

**TLS 1.3 handshake** (current standard, 1 RTT):

```
Client                                      Server
  │                                            │
  │── ClientHello (offered ciphers, keyshare) ►│
  │                                            │
  │◄── ServerHello (chosen cipher, keyshare,   │
  │     certificate, Finished) ────────────────│
  │                                            │
  │── ClientFinished ─────────────────────────►│
  │                                            │
  │── Encrypted application data ─────────────►│
  │◄── Encrypted application data ─────────────│
```

**TLS 1.2** = 2 RTT.
**TLS 1.3** = 1 RTT, or 0-RTT for session resumption.

**What TLS provides:**
- **Authentication** — server proves identity via certificate
- **Confidentiality** — encryption (AES-GCM, ChaCha20-Poly1305)
- **Integrity** — MAC ensures data not tampered

---

## 63. Cookies, Sessions, JWT

**Stateful auth options for stateless HTTP:**

### Cookies

```
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Strict; Max-Age=3600; Path=/
```

Sent automatically on subsequent requests to same domain.

**Attributes:**
- `HttpOnly` — JS can't read (XSS protection)
- `Secure` — only over HTTPS
- `SameSite=Strict/Lax/None` — CSRF protection
- `Domain`, `Path` — scope
- `Max-Age` / `Expires` — lifetime

### Sessions

Server stores session data (Redis, DB). Cookie holds only opaque session ID. Stateful.

### JWT (JSON Web Token)

Stateless. All claims encoded in the token, signed by server.

```
header.payload.signature

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4ifQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Client sends in `Authorization: Bearer <token>`. Server verifies signature, trusts claims (no DB lookup).

**JWT trade-offs:** stateless (good for scaling) but **hard to revoke** before expiration.

---

## 64. SMTP, IMAP, POP3 — Email

| Protocol | Purpose | Port |
|----------|---------|------|
| **SMTP** | Send/relay mail | 25 (relay), 587 (submit), 465 (SMTPS) |
| **POP3** | Download mail from server | 110, 995 (POP3S) |
| **IMAP** | Sync mail with server (modern) | 143, 993 (IMAPS) |

```
You → SMTP → your provider → SMTP → recipient's provider → IMAP/POP3 → recipient
```

**Auth & spam protection:**
- **SPF** (Sender Policy Framework) — TXT record listing authorized sending IPs
- **DKIM** (DomainKeys Identified Mail) — emails signed with private key, public key in DNS
- **DMARC** — policy combining SPF + DKIM

---

## 65. FTP, SFTP, SSH

- **FTP** (port 21 control, 20 data) — file transfer, unencrypted, obsolete for sensitive data
- **SFTP** — FTP-like over SSH (port 22), secure
- **FTPS** — FTP over TLS (alternative)
- **SSH** (port 22) — secure remote shell + tunneling

```bash
ssh user@host
scp file.txt user@host:/path/
rsync -avz src/ user@host:/dst/
sftp user@host
```

**SSH key auth:**
```bash
ssh-keygen -t ed25519        # generate keypair
ssh-copy-id user@host        # copy public key to server
# Now you can log in without password
```

---

## 66. WebSockets

**Full-duplex, persistent connection** over a single TCP connection.

Upgrade from HTTP:

```
Client:                                Server:
GET /chat HTTP/1.1                     HTTP/1.1 101 Switching Protocols
Host: example.com                      Upgrade: websocket
Upgrade: websocket                     Connection: Upgrade
Connection: Upgrade                    Sec-WebSocket-Accept: ...
Sec-WebSocket-Key: ...
```

After upgrade, both client and server can send messages anytime. Used for chat, real-time dashboards, multiplayer games, live notifications.

**Modern alternatives:**
- **SSE** (Server-Sent Events) — server → client only, simpler, over HTTP
- **WebRTC** — peer-to-peer for media
- **gRPC streaming** — for RPC use cases

---

# 7️⃣ SECURITY

---

## 67. CIA Triad

**Foundation of information security:**

- **Confidentiality** — only authorized parties can read it (encryption)
- **Integrity** — data wasn't tampered with (hashing, signatures)
- **Availability** — accessible when needed (DDoS protection, redundancy)

Other principles often added:
- **Authentication** — proving identity
- **Authorization** — what you can do
- **Non-repudiation** — can't deny action (signatures)
- **Accountability** — auditing/logging

---

## 68. Symmetric vs Asymmetric Encryption

### Symmetric (single shared key)

- Same key encrypts and decrypts
- **Fast** — used for bulk data
- Examples: **AES** (128/256-bit), ChaCha20
- Problem: how do you share the key securely?

### Asymmetric (public/private key pair)

- **Public key** encrypts; only **private key** decrypts (or vice versa for signing)
- **Slow** — used for small operations (key exchange, signatures)
- Examples: **RSA** (2048/4096-bit), **ECDSA** (elliptic curves), **Ed25519**

**Hybrid (real-world):**
- Use asymmetric to securely exchange a one-time symmetric key
- Use symmetric for the bulk data
- This is what **TLS** does

---

## 69. Hashing & Digital Signatures

**Hash function** — one-way, fixed-length fingerprint of any data.

- **SHA-256, SHA-3** — standard
- **MD5, SHA-1** — broken, don't use for security
- **bcrypt, scrypt, Argon2** — for passwords (slow on purpose, salted)

```
SHA-256("hello") = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
SHA-256("hellp") = 4537ea50f...    (completely different — avalanche effect)
```

**Digital signature:**
1. Sender hashes message
2. Sender encrypts hash with their **private** key → signature
3. Receiver decrypts with sender's **public** key
4. Receiver hashes message; if matches → authentic + unchanged

---

## 70. TLS/SSL Deep Dive

**TLS versions:**
- SSL 2.0, 3.0 — broken, deprecated
- TLS 1.0, 1.1 — deprecated (2020)
- **TLS 1.2** — still widely used
- **TLS 1.3** — current standard, faster, more secure

**TLS 1.3 process (simplified):**

```
1. ClientHello — "I support these cipher suites; here's my key share for ECDHE"
2. ServerHello — "Let's use this cipher; here's my key share; here's my cert; here's my Finished"
3. Client verifies cert
4. Both derive the same shared key from key shares (ECDHE — Diffie-Hellman)
5. Encrypted data flows
```

**Cipher suite example:** `TLS_AES_256_GCM_SHA384`
- Key exchange: implicit ECDHE
- Symmetric cipher: AES-256-GCM
- Hash: SHA-384

**Perfect Forward Secrecy (PFS)** — past sessions can't be decrypted even if long-term key is compromised. TLS 1.3 mandates this.

---

## 71. Certificates, CAs, PKI

**X.509 certificate** binds a public key to an identity (domain).

**Chain of trust:**

```
Root CA (DigiCert Root)
    └─ Intermediate CA (DigiCert TLS RSA)
            └─ End-entity cert (example.com)
```

**Browser ships with trusted Root CAs.** It trusts certificates signed by them.

**Cert validation:**
1. Domain matches
2. Not expired
3. Signature valid up the chain
4. Not revoked (CRL or OCSP)

**Let's Encrypt** — free CA. Most modern sites use it.

```bash
# Inspect a site's cert
openssl s_client -connect example.com:443 -servername example.com
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -text
```

---

## 72. Common Attacks

| Attack | Layer | Description |
|--------|-------|-------------|
| **MITM** (Man-In-The-Middle) | Various | Attacker intercepts/modifies traffic between two parties |
| **ARP spoofing** | L2 | Claim to be the gateway → MITM |
| **DNS poisoning / cache poisoning** | L7 | Inject fake DNS records |
| **DDoS** | L3-L7 | Flood victim with traffic; volumetric, protocol, or app-layer |
| **DNS amplification** | L7/L3 | Send small queries with spoofed source → DNS replies flood victim |
| **SYN flood** | L4 | Open half-connections to exhaust server's connection table |
| **Replay attack** | L7 | Capture and resend a valid message |
| **Session hijacking** | L7 | Steal session cookie/token |
| **CSRF** | L7 | Trick user's browser into making authenticated request |
| **XSS** | L7 | Inject malicious JS into a trusted page |
| **SQL injection** | L7 | Malicious input into queries |
| **Phishing** | L8 (human) | Trick user into giving credentials |
| **Smurf attack** | L3 | Ping broadcast with victim's source IP (ancient) |
| **TLS downgrade** | L7 | Force connection to weaker TLS version |

---

## 73. Firewalls — Types & Rules

**Firewall** = filters traffic based on rules.

**Types:**
- **Packet filter** — simple, looks at IP/port/protocol (L3/L4)
- **Stateful** — tracks connection state (knows ESTABLISHED vs new)
- **Application-layer** — understands HTTP, can filter by URL, headers (WAF)
- **Next-Gen (NGFW)** — combines stateful + DPI + IDS/IPS

**Rule example (Linux iptables):**

```bash
# Allow SSH from specific IP
iptables -A INPUT -p tcp -s 1.2.3.4 --dport 22 -j ACCEPT

# Allow established connections back in
iptables -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT

# Drop everything else
iptables -A INPUT -j DROP
```

**Modern Linux:** `nftables` or `ufw` (simpler).

**Cloud equivalents:** AWS Security Groups, GCP Firewall Rules, Azure NSGs.

---

## 74. VPN — How They Work

**VPN = Virtual Private Network.** Encrypted tunnel over an untrusted network (usually the Internet).

```
Your laptop ──TLS/IPSec tunnel──> VPN server ──> Internet
            (encrypted)           (decrypted, appears to come from VPN's IP)
```

**Protocols:**
- **OpenVPN** — open source, TLS-based, very flexible
- **WireGuard** — modern, fast, simple (now in Linux kernel)
- **IPSec / IKEv2** — site-to-site, mobile-friendly
- **L2TP/IPSec** — legacy
- **PPTP** — broken, don't use

**Use cases:**
- Access private corporate networks remotely
- Hide your IP / bypass geo-restrictions
- Encrypt traffic on untrusted Wi-Fi
- Site-to-site connections between offices

---

## 75. IDS & IPS

- **IDS** (Intrusion Detection System) — alerts on suspicious traffic
- **IPS** (Intrusion Prevention System) — also blocks

**Detection methods:**
- **Signature-based** — match known attack patterns (like antivirus)
- **Anomaly-based** — flag unusual behavior (ML, baselines)

**Examples:** Snort, Suricata, Zeek (formerly Bro).

---

## 76. Zero Trust Architecture

**Old model:** trust the inside network, defend the perimeter ("castle and moat").
**Reality:** breaches happen; attackers move laterally; remote work erodes "inside".

**Zero Trust:** "**never trust, always verify**". Every request is authenticated and authorized, regardless of network location.

**Principles:**
- Strong identity (MFA)
- Least privilege access
- Micro-segmentation
- Continuous verification
- Encrypt everywhere (no plain text inside, either)

**Tools:** BeyondCorp, Cloudflare Access, Tailscale, Twingate.

---

# 8️⃣ MODERN INTERNET ARCHITECTURE

---

## 77. CDN — Content Delivery Networks

**Problem:** serving large content to global users with low latency.
**Solution:** copies of content at "edge" servers around the world.

```
User in Tokyo → nearest CDN edge in Tokyo → cached content served instantly
                       ↑
                If cache miss → CDN fetches from origin server
```

**Examples:** Cloudflare, Akamai, Fastly, AWS CloudFront, Google Cloud CDN.

**What gets cached:** static assets (images, JS, CSS, video chunks). HTML often not cached (or short TTL).

**Benefits:** low latency, less origin load, DDoS absorption, sometimes WAF/security.

---

## 78. Load Balancers (L4 vs L7)

**Distributes incoming traffic across multiple backend servers.**

### L4 Load Balancer

- Operates at transport layer (TCP/UDP)
- Forwards by IP and port
- Fast, doesn't inspect content
- Examples: AWS NLB, HAProxy (TCP mode), nginx (stream)

### L7 Load Balancer

- Operates at application layer (HTTP)
- Can route by URL, header, cookie
- Can terminate TLS, modify headers, do compression
- Examples: AWS ALB, nginx, HAProxy (HTTP mode), Envoy, Traefik

**Algorithms:**
- **Round Robin** — alternate
- **Least Connections** — to server with fewest active connections
- **Weighted** — assign capacity weights
- **IP Hash** — same client always to same server (sticky sessions)
- **Latency-based**

---

## 79. Reverse Proxies & API Gateways

- **Forward proxy** — sits in front of clients (corporate proxy, VPN)
- **Reverse proxy** — sits in front of servers (nginx, Caddy)

**Reverse proxy can:**
- Terminate TLS (offload encryption from app servers)
- Cache responses
- Load balance
- Rate limit, auth, header manipulation
- Compression
- WAF rules

**API Gateway** = reverse proxy specialized for APIs. Adds:
- Authentication (API keys, JWT)
- Rate limiting per consumer
- Request/response transformation
- API versioning
- Logging and analytics

Examples: Kong, Tyk, AWS API Gateway, Azure API Management, Apigee, Envoy.

---

## 80. Caching Layers

```
User → Browser cache → CDN → Reverse proxy cache → App → Database cache → DB
```

**Cache headers:**
- `Cache-Control: max-age=3600, public, must-revalidate`
- `ETag: "abc123"` + `If-None-Match` → 304 Not Modified if unchanged
- `Last-Modified` + `If-Modified-Since` → similar

**Cache invalidation patterns:**
- **TTL** — expires after time
- **Cache-Control: max-age**
- **Surrogate-Key / cache tags** — invalidate groups
- **Stale-while-revalidate** — serve stale, refresh in background

**App-level caches:** Redis, Memcached.

---

## 81. DNS-Based Traffic Management

**GeoDNS / GSLB (Global Server Load Balancing)** — return different IPs based on client location.

```
User in US queries example.com  → returns 10.1.1.1 (US server)
User in EU queries example.com  → returns 10.2.2.2 (EU server)
```

**Health checks** — DNS provider monitors backends; removes unhealthy from rotation.

**Multi-region failover** — if region A down, DNS points to region B.

Used by AWS Route 53, Cloudflare, NS1, etc.

---

## 82. Anycast & GeoDNS

**Anycast** — multiple servers share the same IP. BGP routes traffic to nearest.

**Used by:**
- DNS root servers
- Cloudflare, Google DNS
- CDN edges

**vs GeoDNS:** anycast operates at IP/routing layer (faster failover, no DNS TTL). GeoDNS at DNS layer.

---

## 83. NAT Traversal — STUN, TURN, ICE

**Problem:** P2P connections between devices both behind NAT.

- **STUN** (Session Traversal Utilities for NAT) — server tells client its public IP/port
- **TURN** (Traversal Using Relays around NAT) — relay server forwards traffic when direct connection impossible
- **ICE** (Interactive Connectivity Establishment) — framework that uses STUN/TURN to find best path

**Used by:** WebRTC, VoIP, multiplayer games.

---

## 84. WebRTC

**Real-time peer-to-peer media in the browser.**

```
Browser A ←──signaling server (text)──→ Browser B
   ↓ ICE + STUN/TURN                          ↓
   └──────── direct media stream ─────────────┘
                 (SRTP — encrypted)
```

Used for: video calls (Zoom, Meet), live streaming, P2P file transfer.

**Components:**
- **Signaling** — your app's responsibility (often WebSocket)
- **Media** — SRTP (Secure RTP)
- **Data** — SCTP over DTLS

---

## 85. Service Mesh

**Problem:** in microservices, every service needs: retries, timeouts, mTLS, observability, traffic splitting, circuit breakers.

**Service mesh** moves this from app code to a sidecar proxy next to each service.

```
[App A] ←─→ [Sidecar A] ←mTLS─→ [Sidecar B] ←─→ [App B]
```

**Examples:** Istio, Linkerd, Consul Connect, AWS App Mesh.

**Features:**
- Automatic mTLS between services
- Traffic splitting / canaries
- Retries with backoff
- Circuit breaking
- Distributed tracing
- Rate limiting

---

## 86. Microservices Networking

**Key concerns:**
- **Service discovery** — how do services find each other? (DNS, Consul, etcd, K8s Service)
- **Load balancing** — usually client-side via sidecar
- **Inter-service auth** — mTLS, JWT
- **Resilience** — retries, timeouts, circuit breakers
- **Tracing** — correlation IDs propagated across calls

**Protocols:**
- **REST/HTTP** — simple, universal
- **gRPC** — efficient binary RPC, streaming
- **GraphQL** — flexible queries
- **Message queues** — Kafka, RabbitMQ for async

---

## 87. Kubernetes Networking

**4 networking concepts:**

1. **Container-to-container** in a Pod — same network namespace, talk via localhost
2. **Pod-to-Pod** — every pod has a unique IP, can talk directly (no NAT)
3. **Service** — stable IP/DNS name for a set of pods (load-balanced)
4. **External access** — NodePort, LoadBalancer, Ingress

**Service types:**
- **ClusterIP** — internal only (default)
- **NodePort** — exposes on each node's port (rarely used directly)
- **LoadBalancer** — provisions cloud LB (AWS ELB, etc.)
- **ExternalName** — DNS CNAME

**Ingress** — L7 routing (host/path) into the cluster. Backed by an ingress controller (nginx, Traefik).

**Network policies** — firewall rules for pod-to-pod traffic.

**CNI** (Container Network Interface) plugins handle the actual networking — Calico, Cilium, Flannel.

---

## 88. Cloud Networking — VPCs, Subnets, Routes

**VPC** (Virtual Private Cloud) — your isolated network in the cloud.

**Components:**
- **CIDR block** — `10.0.0.0/16`
- **Subnets** — divide VPC; public (with route to internet gateway) vs private
- **Internet Gateway (IGW)** — connects VPC to the internet
- **NAT Gateway** — outbound internet from private subnets
- **Route Tables** — direct traffic
- **Security Groups** — instance-level stateful firewall
- **NACLs** (Network ACLs) — subnet-level stateless firewall
- **VPC Peering** — connect two VPCs
- **Transit Gateway** — hub-and-spoke connectivity
- **VPN Gateway / Direct Connect** — to on-prem

**Typical layout:**
```
VPC 10.0.0.0/16
├── Public Subnet  10.0.1.0/24   (load balancer here)
├── Private Subnet 10.0.2.0/24   (app servers)
└── DB Subnet      10.0.3.0/24   (databases — no public route)
```

---

# 9️⃣ TOOLS & DEBUGGING

---

## 89. ping, traceroute, mtr

```bash
# Test reachability
ping google.com
ping -c 5 google.com           # 5 packets then stop

# Trace the path
traceroute google.com           # Linux/Mac
tracert google.com              # Windows

# MTR = traceroute + ping continuously (best for diagnosing intermittent issues)
mtr google.com
```

---

## 90. dig, nslookup, host

```bash
dig example.com                  # A record
dig example.com AAAA
dig example.com MX
dig example.com +short
dig +trace example.com           # walk the delegation
dig @1.1.1.1 example.com         # query specific resolver
dig -x 8.8.8.8                   # reverse lookup

nslookup example.com             # older, but ubiquitous
host example.com                 # simple
```

---

## 91. netstat, ss, lsof

```bash
# All listening ports
ss -tlnp                         # Linux modern (replaces netstat)
netstat -tlnp                    # older

# All connections
ss -tan
netstat -tan

# Connections to/from a port
ss -tan sport = :443

# Which process is listening on port 8080?
sudo lsof -i :8080
sudo ss -tlnp | grep 8080
fuser 8080/tcp                   # alternative
```

**Common output filters:**
- `-t` TCP, `-u` UDP
- `-l` listening only
- `-n` numeric (no DNS resolution)
- `-p` process info

---

## 92. tcpdump & Wireshark

**tcpdump** — CLI packet capture.

```bash
# Capture on interface
sudo tcpdump -i eth0

# Specific port
sudo tcpdump -i any port 443

# Specific host
sudo tcpdump -i any host 1.2.3.4

# Save to file (for Wireshark later)
sudo tcpdump -i eth0 -w capture.pcap

# Read file
tcpdump -r capture.pcap

# Filter expressions
'tcp port 80 and host google.com'
'icmp or arp'
'tcp[tcpflags] & tcp-syn != 0'   # SYN packets
```

**Wireshark** — graphical packet analyzer. Opens .pcap files. Best tool for deep network debugging.

---

## 93. curl, httpie, postman

```bash
# Basic GET
curl https://api.example.com/users

# With headers
curl -H "Authorization: Bearer xyz" https://api.example.com/

# POST JSON
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice"}'

# Show response headers + body
curl -i https://example.com

# Just headers
curl -I https://example.com

# Follow redirects
curl -L https://bit.ly/short

# Verbose
curl -v https://example.com

# Save to file
curl -o page.html https://example.com

# Test connection only (no body)
curl --connect-timeout 5 -I https://example.com

# Time breakdown
curl -w "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTotal: %{time_total}s\n" \
     -o /dev/null -s https://example.com
```

**HTTPie** — friendlier alternative:
```bash
http GET https://api.example.com/users
http POST https://api.example.com/users name=Alice age:=30
http -h GET https://example.com    # headers only
```

---

## 94. Network Performance Troubleshooting

**Symptoms → likely causes:**

| Symptom | Possible Cause |
|---------|----------------|
| High latency, low loss | Distance, routing, congestion |
| Packet loss | Bad cable, congestion, faulty router |
| Slow DNS | Bad resolver, slow upstream |
| Intermittent failures | Wi-Fi interference, dying hardware, MTU mismatch |
| Fast LAN, slow WAN | Upstream ISP issue, peering, MTU |
| Slow HTTPS only | TLS issue, cert validation, OCSP |
| Connection resets | Firewall, idle timeouts, server crash |

**Tools to use:**
- `mtr` — find which hop is dropping/lagging
- `iperf3` — measure raw throughput between two hosts
- `dig` — verify DNS
- `curl -w` — break down request timing
- `tcpdump`/Wireshark — see actual packets
- `ethtool eth0` — check link speed, errors

```bash
# Bandwidth test (run iperf3 -s on server, then:)
iperf3 -c server_ip -t 30        # 30-second test

# Check NIC stats
ethtool -S eth0 | grep -i error
ip -s link show eth0
```

---

# 🔟 INTERVIEW PREP & EXAM TOPICS

---

## 95. Common Interview Questions

> **Q: What happens when you type a URL into a browser?**
> A: (1) Browser checks cache, (2) DNS resolves to IP, (3) TCP handshake (or QUIC for HTTP/3), (4) TLS handshake, (5) HTTP request sent, (6) Server responds with HTML, (7) Browser parses and fetches more resources (CSS/JS/images), (8) Renders page.

> **Q: TCP vs UDP — when use which?**
> A: TCP for correctness/order (HTTP, SSH, email). UDP for speed and tolerating loss (DNS, VoIP, gaming, video).

> **Q: Explain the TCP 3-way handshake.**
> A: Client sends SYN with sequence x. Server replies SYN-ACK with seq y, ack x+1. Client sends ACK y+1. Now connection established.

> **Q: What's the difference between a switch and a router?**
> A: Switch operates at L2 (MAC addresses) within a network. Router operates at L3 (IP addresses) between networks.

> **Q: What's NAT?**
> A: Network Address Translation — many private IPs share a public IP, mapped via port numbers. Lets multiple devices share one Internet connection; conserves IPv4.

> **Q: Explain HTTP/1.1 vs HTTP/2 vs HTTP/3.**
> A: HTTP/1.1 = text, one request per connection. HTTP/2 = binary, multiplexed over one TCP connection (still TCP head-of-line blocking). HTTP/3 = over QUIC (UDP), no HOL blocking, faster handshakes.

> **Q: How does HTTPS work?**
> A: HTTP over TLS. TLS uses asymmetric crypto to verify server identity and exchange a symmetric key, then encrypts traffic with the symmetric key.

> **Q: What's DNS and how does resolution work?**
> A: Maps domain names to IPs. Resolver asks: root → TLD → authoritative servers, recursively, until it gets the IP. Cached at each level by TTL.

> **Q: What's a CDN and how does it help?**
> A: Network of edge servers caching content geographically near users. Reduces latency, offloads origin, absorbs DDoS, improves availability.

> **Q: Explain subnetting and CIDR.**
> A: CIDR like `192.168.1.0/24` says first 24 bits are network, last 8 are host. Subnetting splits a block into smaller ones for hierarchical addressing and routing.

> **Q: What's the difference between L4 and L7 load balancers?**
> A: L4 routes by IP/port (TCP/UDP), fast, no content inspection. L7 routes by HTTP attributes (URL, headers), can terminate TLS and do smart routing.

> **Q: What's a firewall and how does stateful inspection work?**
> A: Filters traffic by rules. Stateful firewalls track connection state — if you initiated outbound, responses are allowed back automatically.

> **Q: How does a VPN work?**
> A: Creates an encrypted tunnel over an untrusted network. Your traffic goes through the VPN server, appearing to come from its IP.

> **Q: What's BGP and why is it important?**
> A: Border Gateway Protocol — used between ISPs / autonomous systems to advertise routes. It's how the Internet's backbone learns how to reach every network.

> **Q: TIME_WAIT — what is it and why?**
> A: After closing, a TCP socket stays in TIME_WAIT (~60s) to handle any straggling packets and prevent old packets from being mistakenly accepted in a new connection.

> **Q: What is ARP?**
> A: Resolves IP addresses to MAC addresses on a local network. Required because L3 sends to an IP but L2 delivers by MAC.

> **Q: How do cookies work?**
> A: Server sets a cookie in `Set-Cookie`. Browser stores it and sends back in `Cookie` header on subsequent requests to that domain. Used for sessions, preferences.

> **Q: What's CORS?**
> A: Cross-Origin Resource Sharing. Browser security feature — JS can only call APIs on the same origin unless the server sends `Access-Control-Allow-Origin`. Prevents malicious scripts from accessing your bank API.

> **Q: What's a public vs private IP?**
> A: Private IPs (10.x, 172.16-31.x, 192.168.x) are not routable on the Internet — only usable inside private networks. Public IPs are globally unique.

> **Q: Explain DDoS and how to mitigate it.**
> A: Distributed Denial of Service — flood victim with traffic from many sources (often botnet). Mitigation: CDN absorption, rate limiting, scrubbing services (Cloudflare, AWS Shield), upstream filtering.

> **Q: How do you debug "user can't reach my server"?**
> A: 1) Verify user can reach internet at all. 2) `ping` to server — works? 3) `mtr` — where does it fail? 4) `curl -v` to server — TLS? HTTP? 5) Check server: firewall, port open, app running. 6) DNS resolves correctly?

---

## 96. Subnetting Worked Examples

### Q1: How many usable hosts in `192.168.1.0/26`?

`/26` → 32-26 = 6 host bits → 2⁶ = 64 IPs → 64 - 2 = **62 usable hosts**.

### Q2: List subnets of `10.0.0.0/24` split into 4 equal parts.

4 subnets = 2 extra bits → /26. Each has 64 IPs.

- `10.0.0.0/26`   → .0  – .63
- `10.0.0.64/26`  → .64 – .127
- `10.0.0.128/26` → .128 – .191
- `10.0.0.192/26` → .192 – .255

### Q3: Is `192.168.1.50` in the network `192.168.1.0/27`?

`/27` → host bits = 5, block size = 32. Networks: .0, .32, .64, .96, ...

50 is between 32 and 63 → it's in `192.168.1.32/27`, NOT `/27` starting at .0.

So: **No**.

### Q4: What's the broadcast address of `172.16.5.20/22`?

`/22` → 10 host bits, network bits in first 22.

Mask = `255.255.252.0`. Network = take AND of IP and mask:

`172.16.5.20` in binary 3rd octet: `00000101` AND `11111100` = `00000100` = 4 → network is `172.16.4.0/22`.

Broadcast = all host bits 1 → `172.16.7.255`.

### Q5: How would you split a `/24` to allocate 30 / 14 / 14 / 2 hosts?

- Largest first: 30 hosts → need 5 host bits → `/27` (32 IPs)
- 14 hosts → `/28` (16 IPs), need 2 of these
- 2 hosts → `/30` (4 IPs)

Allocate:
- `.0/27` (30 hosts) — covers .0–.31
- `.32/28` (14 hosts) — covers .32–.47
- `.48/28` (14 hosts) — covers .48–.63
- `.64/30` (2 hosts) — covers .64–.67

---

## 97. Real Scenarios — Debugging Network Issues

### Scenario: "My website is slow"

1. `dig site.com +noall +stats` — DNS resolution time?
2. `curl -w "..." https://site.com -o /dev/null -s` — break down DNS, connect, TLS, TTFB, total
3. `mtr site.com` — any lossy hops?
4. Check server logs — slow query? high load?
5. Browser dev tools → Network tab → which resources are slow?
6. CDN cache hit ratio?
7. TLS issues? Cert OCSP slow?

### Scenario: "Connections randomly drop"

1. `ip -s link show` — error counts climbing?
2. `dmesg | grep -i network` — kernel messages?
3. Wi-Fi interference (different channel)?
4. Idle timeouts on firewall / NAT / LB?
5. Look at packet captures for RST packets

### Scenario: "Can ping IP but not domain"

DNS issue.
1. `cat /etc/resolv.conf` — what resolver?
2. `dig @8.8.8.8 site.com` — does Google's DNS work?
3. If yes — your configured resolver is broken.

### Scenario: "Working over HTTP, not HTTPS"

1. `openssl s_client -connect site.com:443` — cert valid?
2. Cert expired?
3. Hostname mismatch?
4. SNI required and not sent (old client)?

---

## 98. Common Network Diagrams to Recognize

```
Home network:
Internet ── Modem ── Router/WiFi-AP ── { laptop, phone, smart TV, ... }
                          (does NAT + DHCP + DNS forwarding + firewall)

Small business:
Internet ── Firewall ── Router ── Switch ── { workstations, server, printer, ... }

3-tier web app:
Internet ── CDN ── Load Balancer ── Web servers ── App servers ── Database
                              (TLS termination here)

Microservices:
                ┌── Auth Service
API Gateway ─── ├── User Service ── PostgreSQL
                ├── Order Service ─ PostgreSQL
                └── Notification ── Kafka ── Email/SMS workers

Kubernetes:
Ingress Controller ── Service ── { Pod, Pod, Pod }
                                       │
                                  ConfigMaps, Secrets, Storage

Multi-region with failover:
Route 53 (DNS health checks)
   ├── us-east-1: { LB, App, DB-Primary }
   └── eu-west-1: { LB, App, DB-Replica (or Aurora Global) }
```

---

## 99. Cheat Sheets

### Protocols by Layer

```
L7 Application: HTTP, HTTPS, DNS, SMTP, IMAP, POP3, FTP, SSH, SFTP, gRPC, MQTT, AMQP, WebSocket
L4 Transport:   TCP, UDP, QUIC, SCTP
L3 Network:     IP, ICMP, IGMP, IPsec, BGP, OSPF, RIP
L2 Data Link:   Ethernet, Wi-Fi (802.11), PPP, ARP, STP, VLAN (802.1Q)
L1 Physical:    Cables, NICs, hubs, radio
```

### Memorize-These Ports

```
20/21  FTP    |   80   HTTP   |   587  SMTP-submit
22    SSH/SFTP |  110  POP3   |   636  LDAPS
23    Telnet  |  123  NTP    |   993  IMAPS
25    SMTP    |  143  IMAP   |   995  POP3S
53    DNS     |  161  SNMP   |  3306  MySQL
67/68 DHCP    |  389  LDAP   |  3389  RDP
443   HTTPS   |  465  SMTPS  |  5432  PostgreSQL
                              |  6379  Redis
                              |  27017 MongoDB
```

### HTTP Status Codes Quick Ref

```
200 OK              | 401 Unauthorized       | 500 Internal Server Error
201 Created         | 403 Forbidden          | 502 Bad Gateway
204 No Content      | 404 Not Found          | 503 Service Unavailable
301 Moved (perm)    | 405 Method Not Allowed | 504 Gateway Timeout
302 Found (temp)    | 409 Conflict
304 Not Modified    | 422 Unprocessable Entity
                    | 429 Too Many Requests
```

### Subnetting Quick Reference

```
/30 = 4 IPs (2 hosts)       /24 = 256 IPs (254 hosts)
/29 = 8 IPs (6 hosts)       /23 = 512 IPs
/28 = 16 IPs (14 hosts)     /22 = 1024 IPs
/27 = 32 IPs (30 hosts)     /16 = 65,536 IPs
/26 = 64 IPs (62 hosts)     /8  = 16M IPs
/25 = 128 IPs (126 hosts)
```

### Network Tools Cheat Sheet

```
ping        — reachability
traceroute  — path
mtr         — continuous traceroute
dig         — DNS lookup
nslookup    — DNS (older)
ss          — sockets
netstat     — sockets (older)
lsof        — open files/sockets
tcpdump     — packet capture
wireshark   — packet analysis (GUI)
curl        — HTTP testing
wget        — HTTP download
iperf3      — bandwidth test
nmap        — port scanning
openssl     — TLS testing
ip          — Linux netconfig (replaces ifconfig)
```

---

## 100. Final Roadmap & Resources

### Roadmap to Mastery

| Phase | Goal | Time |
|-------|------|------|
| 1 | OSI/TCP-IP models, IP addressing, subnetting | 1 week |
| 2 | TCP/UDP, ports, sockets, handshake | 1 week |
| 3 | DNS, HTTP, HTTPS, TLS | 1-2 weeks |
| 4 | Routing, NAT, switching, ARP | 1 week |
| 5 | Tools: ping, dig, tcpdump, curl, Wireshark | 1 week |
| 6 | Security: encryption, certs, firewalls, common attacks | 1-2 weeks |
| 7 | Modern arch: CDN, LB, proxies, service mesh | 1 week |
| 8 | Cloud networking: VPCs, K8s networking | 1 week |
| 9 | Debug real issues: capture, analyze, fix | ongoing |
| 10 | Build something: home lab, raw socket programming, mini proxy | ongoing |

### Recommended Resources

**Books:**
- *Computer Networking: A Top-Down Approach* — Kurose & Ross (the textbook)
- *TCP/IP Illustrated* — W. Richard Stevens (deep dive)
- *Network Programming with Go / Python* — practical
- *High Performance Browser Networking* — Ilya Grigorik (FREE online: hpbn.co)

**Courses:**
- Stanford CS144 (Computer Networking) — free on YouTube
- Coursera "Computer Networks" (University of Washington)
- Cloudflare Learning Center — modern web infra
- Cisco Networking Academy (for cert prep)

**Practice:**
- **Wireshark** — capture your own traffic, dissect it
- **Build a home lab** — small switch, router, VLANs
- **Cloud free tier** — set up a VPC, route tables, ALB
- **CTF challenges** — TryHackMe, HackTheBox (networking modules)
- **PacketTracer** — Cisco's network simulator (free)

**Certifications (if interested):**
- CompTIA Network+ — vendor-neutral basics
- Cisco CCNA — practical, industry-recognized
- AWS Advanced Networking - Specialty
- CKA / CKAD — Kubernetes (includes networking)

---

# 💪 NETWORKING MASTER MINDSET

> **Final advice for going from zero to mastery:**
>
> 1. **Build a mental model of layers.** Every problem lives at some layer — solve at the right one.
> 2. **Capture packets.** Theoretical knowledge is fine; seeing actual bytes is transformative.
> 3. **Learn the tools cold.** `dig`, `tcpdump`, `curl -v`, `mtr` — fluency saves hours.
> 4. **Subnetting is muscle memory.** Practice until you can split /24s in your head.
> 5. **Understand TCP states.** Half-open, TIME_WAIT, congestion windows — interviewers love these.
> 6. **Don't trust the cache.** When things break, flush DNS, restart sockets, clear ARP.
> 7. **Always check from multiple angles.** Server-side, client-side, in-between.
> 8. **Network programming changes everything.** Write a simple HTTP server / TCP echo server / DNS resolver. You'll never see networks the same.
> 9. **Read RFCs.** The actual protocols are well-documented. RFC 9110 (HTTP), RFC 9000 (QUIC), RFC 8446 (TLS 1.3) — gold.
> 10. **Run a service in production.** Nothing teaches networks like a 3am page about packet loss.
> 11. **The Internet is messier than the model.** NAT, middleboxes, ISPs, BGP — reality is glorious chaos.
> 12. **Curiosity wins.** Every weird network behavior has an explanation. Find it.
>
> **Networks underpin every distributed system. Master them and you understand how the modern world works.**
> **Now go capture some packets.** 🌐🚀
