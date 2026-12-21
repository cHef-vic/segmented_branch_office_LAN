# segmented_branch_office_LAN
### Redesigning a flat 60-person office network into five VLANs with Layer 3 inter-VLAN routing, per-VLAN DHCP, Rapid PVST+ redundancy, and baseline hardening.

 
## Background
 
Harlow & Pierce Accounting LLP is a 60-person accounting firm operating out of a single office. It prepares taxes, keeps books, and runs payroll for about 200 small-business clients, with an intense seasonal peak every tax season.
 
The firm has no full-time IT staff: a contractor visits one day a week, and purchasing decisions go through a managing partner. The office network was set up a couple of years ago and has grown organically since, with no redesign along the way. It carries everything the business depends on: client financial records on a shared file server, network printers, and Wi-Fi for visiting clients.

The firm plans to add about ten staff and a small second office, its cyber insurance renewal is approaching, and clients are starting to ask how their records are protected.
 
> **Note:** Harlow & Pierce is a fictional case study based on a typical small-office environment. All work, configurations, and testing are real and were performed in Cisco Packet Tracer.

 Harlow & Pierce <img width="2800" height="1400" alt="Banner 2 Medium cover" src="https://github.com/user-attachments/assets/356fe8f2-fac4-465e-b81f-f857d5fabf31" />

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
