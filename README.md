# Cisco CCNA Mastery Course --- Arman-Data Lab

> **A hands-on, scenario-based Cisco CCNA training program.**  
> Taught in Persian, practiced in Cisco Packet Tracer.

---

## Instructor

**Mohammad Mehdi Ganji**

---

## Course Progress

- [x] **L00 --- Start:** Installation, Packet Tracer Basics, Entry Assessment
- [x] **L01 --- Network Components, Topology, and Architecture:** Star topology lab, standard naming convention
- [x] **L02 --- OSI Model & Encapsulation:** Understanding network layers
- [x] **L03 --- Cisco IOS Command-Line Language:** CLI rooms, navigation, shortcuts, and error messages
- [x] **L04 --- Cisco IOS Command-Line Language (2):** Basic configuration, saving, reverting, and comparing running/startup configs
- [x] **L05 --- Physical Layer, Cables, and Interface Status:** Straight-through and crossover cables, fiber, speed and duplex, four interface states, reading show command output
- [x] **L06 --- IPv4 Addressing:** Binary conversion, network/host portions, subnet masks and prefixes, private/public/APIPA/loopback addresses, unicast/broadcast/multicast, default gateway, interface addressing, connected routes, two-network routing lab, and systematic troubleshooting
- [x] **L07 --- Subnetting (1):** Splitting a block into equal subnets, prefix-to-mask conversion, magic number, network/broadcast/first-host/last-host calculation, host capacity and subnet count formulas, off-by-one errors, two-subnet routing lab in Packet Tracer
- [x] **L08 --- Subnetting (2): VLSM and Summarization:** Variable-length subnet masks, point-to-point /30 links, address plan documentation, route summarization, overlap errors, and three-router lab implementation in Packet Tracer
- [x] **L10 --- TCP, UDP, Ports, and Troubleshooting Tools:** Three-way handshake, window concept, UDP vs TCP, port categories and exam list, ICMP, ping and traceroute mechanics, web server lab setup, simulation mode, and systematic troubleshooting (local, return-path, or service).
- [x] **L11 --- Layer 2 Switching: Frames, MAC Table, ARP:** Ethernet frame structure, MAC address anatomy (OUI, group bit), switch decision logic (learning, flooding, forwarding, filtering), MAC address table and aging, collision and broadcast domains, ARP request/reply mechanics, switch management IP and default gateway, simulation mode event list, and systematic troubleshooting of empty/stale MAC tables.
- [x] **L12 --- VLAN and Trunking:** VLAN concepts and benefits, access ports vs. trunk ports, 802.1Q tagging, native VLAN, voice VLAN, allowed VLAN list, switchport configuration, saving and verifying the lab, and systematic troubleshooting of "same VLAN but no connectivity" issues.
- [x] **L13 --- Inter-VLAN Routing:** Router-on-a-stick (subinterfaces, dot1q encapsulation), Layer 3 switch (SVI, `ip routing`), comparison of both methods (cost, performance, scalability), packet-path analysis in simulation mode, four common faults (trunk, wrong tag, PC gateway, shutdown port), and security note on inter-VLAN access.
- [x] **L14 --- CDP and LLDP (with DTP/VTP Awareness):** Neighbor discovery concepts, CDP vs LLDP comparison (proprietary vs open standard), reading `show cdp neighbors` and `show cdp neighbors detail` output, rebuilding network topology from neighbor tables, global and per-interface enable/disable (`no cdp run`, `no cdp enable`, `lldp run`), LLDP partial Packet Tracer support, information leakage risk on outward-facing ports, `switchport nonegotiate`, and DTP/VTP conceptual warnings.

---

## Repository Structure

```text
.
├── .gitignore
├── README.md
├── labs/                           # Cisco Packet Tracer lab files (.pkt)
│   ├── L00-intro-v1.pkt
│   ├── L01-star-v1.pkt
│   ├── L02-lab-01-encapsulation.pkt
│   ├── L03-cli-rooms-v1.pkt
│   ├── L04-save-v1.pkt
│   ├── L05-physical-v1.pkt
│   ├── L06-ipv4-v1.pkt
│   ├── L07-subnet-v1.pkt
│   ├── L08-vlsm-v1.pkt
│   ├── L10-tcp-udp-v1.pkt
│   ├── L11-switching-v1.pkt
│   ├── L12-vlan-v1.pkt
│   ├── L13-intervlan-router-v1.pkt
│   ├── L13-intervlan-l3switch-v2.pkt
│   └── L14-cdp-lldp-v1.pkt
└── lessons/                        # Lesson materials for students
    ├── L00-start/
    │   └── lesson.md
    ├── L01-components/
    │   ├── lesson.md
    │   └── lab-notes.md
    ├── L02-osi/
    │   └── lesson.md
    ├── L03-cli-navigation/
    │   └── lesson.md
    ├── L04-cli-save-reset/
    │   └── lesson.md
    ├── L05-physical-layer/
    │   └── lesson.md
    ├── L06-ipv4-addressing/
    │   └── lesson.md
    ├── L07-subnetting/
    │   └── lesson.md
    ├── L08-vlsm-summarization/
    │   └── lesson.md
    ├── L10-tcp-udp-ports-troubleshooting/
    │   └── lesson.md
    ├── L11-L2-Switching-MAC-ARP/
    │   └── lesson.md
    ├── L12-VLAN-Trunking/
    │   └── lesson.md
    ├── L13-intervlan-routing/
    │   └── lesson.md
    └── L14-cdp-lldp-discovery/
        └── lesson.md