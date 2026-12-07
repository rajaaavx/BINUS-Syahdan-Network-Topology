# BINUS Syahdan Campus Network Design

A 3-tier campus network for BINUS University's Syahdan campus (ground floor, 1st and 2nd floor), designed and simulated in **Cisco Packet Tracer**. Built as the Computer Networks final project (AOL) by a 6-person team, 2025/2026.

## Highlights

- **3-tier hierarchy**: edge router → Layer 3 core switch → Layer 2 access switches
- **5 building zones × 3 floors**, each room grouped by function (Lab, Staff, Class, General)
- **9 VLANs** with inter-VLAN routing on the core switch
- **VLSM addressing** on private `192.168.x.x` ranges behind **NAT**
- Edge router sized for **~1,750 concurrent users**
- DHCP, web server and end-to-end connectivity tested in the simulation

## Topology

```
Internet
   │
Edge router (Cisco ISR 4461, NAT gateway)
   │
Core switch, Layer 3 (Catalyst 3650-48 PoE+, inter-VLAN routing)
   │
   ├── Building zone A ─┬─ Floor switch ── room-function switches (Lab / Staff / Class / General)
   ├── Building zone B  ├─ Floor switch ── ...
   ├── Building zone C  └─ Floor switch ── ...
   ├── Building zone D
   └── Building zone E
```

Traffic path: `PC → floor switch (L2) → building switch (L2) → core switch (L3) → router → Internet`

## VLAN plan

| VLAN | Purpose |
|---|---|
| 90 / 110 / 130 / 150 / 170 | Building zones A / B / C / D / E |
| 10 | Staff rooms |
| 20 | Labs |
| 30 | General rooms |
| 40 | Classrooms |

## Addressing (VLSM)

| Room type | Subnet per room | Address block |
|---|---|---|
| Lab | `/27` | `192.168.20.0/24` |
| Staff | `/28` | `192.168.10.0/24`, `192.168.11.0/24` |
| General | `/28` | `192.168.30.0/24` |
| Classroom | `/29` | `192.168.40.0/24`, `192.168.41.0/24` |

The full per-room table (network, broadcast, usable range, gateway) is in the report PDF.

## Hardware

| Role | Device |
|---|---|
| Edge router | Cisco ISR 4461 (with Boost License for ~7 Gbps aggregate throughput) |
| Core switch (L3) | Cisco Catalyst 3650 48-port PoE+ |
| Access switches (L2) | Cisco Catalyst 9200L-24P-4G-E / 9200L-48P-4G-E |
| Wireless | Cisco Catalyst 9115AXI (Wi-Fi 6) |
| Cabling | Multimode fiber (OM3/OM4) backbone, Cat6a to end devices and APs |

**Capacity:** ~7 Gbps at 4 Mbps per user (attendance and light browsing) gives about 1,750 concurrent users for the whole building from a single edge router.

## Files

| File | What it is |
|---|---|
| `CISCO_AOL_KELOMPOK 10.pkt` | Packet Tracer simulation (open with Cisco Packet Tracer 8.x) |
| `AOL Computer Networks  - Laporan Kelompok 10.pdf` | Full report (Indonesian): design rationale, addressing tables, test results |
| `Projek AOL Computer Network PPT_compressed.pdf` | Presentation slides |

## Possible improvements

- Add a redundant core switch to remove the single point of failure
- 802.1X authentication (Cisco ISE) so only registered devices join the network
- Central monitoring with Cisco DNA Center
