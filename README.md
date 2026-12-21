# segmented_branch_office_LAN
### Redesigning a flat 60-person office network into five VLANs with Layer 3 inter-VLAN routing, per-VLAN DHCP, Rapid PVST+ redundancy, and baseline hardening.

 
## Background
 
Harlow & Pierce Accounting LLP is a 60-person accounting firm operating out of a single office. It prepares taxes, keeps books, and runs payroll for about 200 small-business clients, with an intense seasonal peak every tax season.
 
The firm has no full-time IT staff: a contractor visits one day a week, and purchasing decisions go through a managing partner. The office network was set up a couple of years ago and has grown organically since, with no redesign along the way. It carries everything the business depends on: client financial records on a shared file server, network printers, and Wi-Fi for visiting clients.

The firm plans to add about ten staff and a small second office, its cyber insurance renewal is approaching, and clients are starting to ask how their records are protected.
 
> **Note:** Harlow & Pierce is a fictional case study based on a typical small-office environment. All work, configurations, and testing are real and were performed in Cisco Packet Tracer.

 <img width="2800" height="1400" alt="Banner 2 Medium cover" src="https://github.com/user-attachments/assets/356fe8f2-fac4-465e-b81f-f857d5fabf31" />
Harlow & Pierce

## Problem Statement
 
The firm's network was one flat subnet and one broadcast domain: finance PCs, staff PCs, printers, the file server, and guest Wi-Fi all shared it.
 
An infected visitor laptop on the guest Wi-Fi scanned the entire network, flooded it with broadcast traffic during peak season, and forced two finance workstations offline. The firm could not tell its cyber insurer or a client which systems had been exposed.
 
| # | Issue | Impact |
|---|---|---|
| 1 | Single broadcast domain | One noisy or infected device degrades everyone |
| 2 | Guests share the staff network | Untrusted devices can see sensitive systems |
| 3 | Finance not separated from general staff | Client financial data broadly exposed |
| 4 | Printers/IoT beside workstations | Weak devices act as stepping stones |
| 5 | Open, unlabeled switch ports | Physical access gives network access |
| 6 | Weak, shared management access | One leaked credential controls the network |
| 7 | No IP plan or documentation | Slow troubleshooting, unanswerable audits |
| 8 | No switch redundancy | A single failure can isolate part of the office |
 
**Objective:** deliver a segmented, documented, resilient LAN using equipment a small firm could realistically buy.
 
**Current scope:** VLANs, 802.1Q trunking, inter-VLAN routing, DHCP, Spanning Tree, basic hardening, documentation.

**Out of scope (deferred to later phases):** ACLs, NAT, port security, DHCP snooping, firewall, and IDS.

## Solution Overview
 
- Five purpose-built VLANs: Finance, Staff, Guest, Printers/IoT, Management
- Layer 3 distribution switch performing inter-VLAN routing with SVIs
- Routed point-to-point link to an edge router, with a simulated ISP and internet host for outbound testing
- Per-VLAN DHCP with reserved static ranges
- Redundant uplinks controlled by Rapid PVST+ with a deliberately chosen root and blocked port
- Baseline hardening: unused ports disabled, SSHv2-only management, empty default VLAN 1

## Architecture

<img width="2332" height="1176" alt="topology-diagram" src="https://github.com/user-attachments/assets/494b6864-aec3-42ea-a707-0e75ad198055" />

Topology Diagram
 
**Devices:** 1 edge router, 1 ISP router, 1 L3 switch, 2 access switches, 1 access point, 14 endpoints (4 Finance PCs, 4 Staff PCs, 2 guest laptops, 2 printers, 1 server, 1 admin PC) plus 1 internet server.
 
### VLAN and IP plan

| VLAN | Colour | Segment | Subnet | Addressing |
|---|---|---|---|---|
| 10 | Green | Finance | 10.10.10.0/24 | DHCP |
| 20 | Brown | Staff | 10.10.20.0/24 | DHCP |
| 30 | Yellow | Guest | 10.10.30.0/24 | DHCP (short leases) |
| 40 | Red | Printers / IoT | 10.10.40.0/24 | Static |
| 50 | Blue | Management | 10.10.50.0/24 | Static |
| 99 | - | Native (unused) | none | Trunk native VLAN |
| 999 | - | Parking | none | Disabled ports |



 
| Link | Subnet |
|---|---|
| DS1 to R1 | 10.10.255.0/30 |
| R1 to ISP | 203.0.113.0/30 (documentation range) |
| ISP to internet server | 198.51.100.0/24 (documentation range) |


<img width="977" height="1132" alt="vlan-config across switches" src="https://github.com/user-attachments/assets/ae709d8e-7c55-4925-a4da-60b1028b63a1" />
VLAN config across switches
 
## Implementation Summary
 
| Area | What was configured | Why |
|---|---|---|
| **Layer 2** | VLANs on all switches; 802.1Q trunks with pruned allowed-VLAN lists and native VLAN 99; consistent access-port layout on both access switches | Segmentation, plus predictable troubleshooting |
| **Inter-VLAN routing** | `ip routing` and one SVI per VLAN on DS1 as default gateways | Hardware routing in the core; avoids a single router-on-a-stick bottleneck |
| **Edge routing** | Routed port DS1 to R1; default route on DS1 toward R1; default route on R1 toward ISP; summary route 10.10.0.0/16 on R1 back to DS1 | Keeps the edge out of every VLAN; one summary covers all internal subnets |
| **Management** | VLAN 50 SVIs on all switches; default gateway on access switches | Switches reachable from other subnets |
| **DHCP** | Pools on DS1 for VLANs 10, 20, 30; exclusions for gateways and static devices; guests on a separate DNS server | Automatic addressing without collisions; guests never learn internal DNS |
| **Wireless** | AP1 with WPA2-PSK, wired port in VLAN 30 | AP bridges clients into the VLAN of its wired port |
| **Spanning Tree** | Rapid PVST+; DS1 priority 4096, AS1 28672, AS2 default; PortFast on host ports | Sub-second-to-seconds convergence; deterministic root and blocked port |
| **Hardening** | Unused ports shut down and parked in VLAN 999; VLAN 1 empty; SSHv2 only, local auth, encrypted passwords, idle timeouts, login banners | Removes free network jacks and insecure management protocols |


<img width="1130" height="1542" alt="span-tree-across-switches" src="https://github.com/user-attachments/assets/7aaff2e6-c3ff-4d63-b8d9-88be366e1641" />
STP configuration on switches DS1, AS1 and AS2
<hr>

<img width="1017" height="1195" alt="ip-route-on-ds1" src="https://github.com/user-attachments/assets/a24f174c-7e5a-4a4c-924f-2538b8de693d" />
Route table on DS1
<hr>


<img width="1022" height="1196" alt="dhcp-pool-on-ds1" src="https://github.com/user-attachments/assets/b9b7bb7b-3036-4d6a-93c6-68aed1ece37a" />
DHCP pool on DS1

### Design decisions
 
- **SVIs over router-on-a-stick** for performance and scalability.
- **Explicit STP root and secondary priorities** so the blocked port is a design choice, not MAC-address dependent.
- **Dedicated unused native VLAN (99)** on trunks, and a parking VLAN (999) for disabled ports.
- **/24 per VLAN** for simplicity; VLSM is a noted alternative.
- **DHCP on the L3 switch** (no relay required)
 
### Redundancy test
 
A continuous ping across access switches was run while the DS1-AS1 uplink was shut down. AS1 re-selected its root port through the cross-link, the blocked port on AS2 moved to forwarding, and traffic recovered after 5 lost pings. Restoring the link returned the original topology.
 
<img width="1306" height="1141" alt="continuous-ping-running-successfully" src="https://github.com/user-attachments/assets/bad0d86a-47cc-471c-a004-6042c7f07f9e" />
Continuous ping before link disruption
<hr>
<img width="2557" height="1127" alt="ping-continues-after-replacing-link" src="https://github.com/user-attachments/assets/bba9ce23-fd51-468b-b3cf-1022655cce67" />
Continuous ping continues after stp enables alt link

## Limitations and Next Steps
 
**Current state: separated but not restricted.** Routed traffic between VLANs is still permitted, so a guest device can reach Finance and the server through DS1. This is documented as test T11.
 
**Known gaps (planned for later phases):**
- No ACLs between VLANs, and SSH not limited to the Management VLAN
- No NAT; the ISP has a lab-only return route to the private range
- No port security or DHCP snooping
- No firewall or IDS
 
## Skills Demonstrated
 
- VLAN design and 802.1Q trunking
- Layer 3 switching and SVIs
- Static routing and summarization
- DHCP design
- Rapid PVST+, PortFast
- Device hardening (SSHv2, port hygiene)
- Network documentation and test planning 
