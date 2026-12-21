# segmented_branch_office_LAN
### Redesigning a flat 60-person office network into five VLANs with Layer 3 inter-VLAN routing, per-VLAN DHCP, Rapid PVST+ redundancy, and baseline hardening.

 ---
 
## Background
 
Harlow & Pierce Accounting LLP is a 60-person accounting firm operating out of a single office. It prepares taxes, keeps books, and runs payroll for about 200 small-business clients, with an intense seasonal peak every tax season.
 
The firm has no full-time IT staff: a contractor visits one day a week, and purchasing decisions go through a managing partner. The office network was set up a couple of years ago and has grown organically since, with no redesign along the way. It carries everything the business depends on: client financial records on a shared file server, network printers, and Wi-Fi for visiting clients.

The firm plans to add about ten staff and a small second office, its cyber insurance renewal is approaching, and clients are starting to ask how their records are protected.
 
> **Note:** Harlow & Pierce is a fictional case study based on a typical small-office environment. All work, configurations, and testing are real and were performed in Cisco Packet Tracer.
