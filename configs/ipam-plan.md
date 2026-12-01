# Master Corporate IPAM Plan (`10.10.0.0/16`)

> **Status:** Day 2 Deliverable — Active addressing blueprint for `corp-net-lab` (`opnsense-gw`, `rocky-corp-srv`, `corp-client`).

---

## 1. Subnet Allocation Table

| Zone / VLAN | VLAN ID | Network / CIDR | Subnet Mask | Gateway (`[FW]`) | Usable Host Range | Broadcast | Purpose / Notes |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **Staff** | `10` | `10.10.10.0/24` | `255.255.255.0` | `10.10.10.1` | `10.10.10.2 – 10.10.10.254` | `10.10.10.255` | Employee workstations (`corp-client` in Week 2) |
| **Servers / Kalahari** | `20` | `10.10.20.0/24` | `255.255.255.0` | `10.10.20.1` | `10.10.20.2 – 10.10.20.254` | `10.10.20.255` | Core corporate services (DNS, AD, CA, NetBox) & **Kalahari Compute** enclave |
| **Guest Wi-Fi** | `30` | `10.10.30.0/23` | `255.255.254.0` | `10.10.30.1` | `10.10.30.2 – 10.10.31.254` | `10.10.31.255` | Isolated internet-only zone (510 usable hosts) |
| **Management** | `99` | `10.10.99.0/24` | `255.255.255.0` | `10.10.99.1` | `10.10.99.2 – 10.10.99.254` | `10.10.99.255` | Infrastructure management & admin jump access |
| **WireGuard VPN** | `—` | `10.10.250.0/24` | `255.255.255.0` | `10.10.250.1` | `10.10.250.2 – 10.10.250.254` | `10.10.250.255` | Remote-access VPN client tunnel pool |
| **P2P Transit Links** | `—` | `10.10.254.0/24` *(carved into `/30`s)* | `255.255.255.252` *(per `/30`)* | `—` | `.1/.2`, `.5/.6`, `.9/.10`… | `.3`, `.7`, `.11`… | HQ ↔ Branch IPsec VTI & OSPF/BGP router links |
| **Router Loopbacks** | `—` | `10.10.255.0/24` *(carved into `/32`s)* | `255.255.255.255` *(per `/32`)* | `—` | `10.10.255.1`, `.2`, `.3`… | `—` | OSPF / BGP Router IDs & stable loopback targets |

---

## 2. Static Infrastructure Reservations

| Hostname | Role | VLAN | Assigned IP | Status |
| :--- | :--- | :---: | :--- | :--- |
| `opnsense-gw` | Edge Firewall & Core Gateway (Mgmt) | `99` | `10.10.99.1/24` | Active (Day 1) |
| `rocky-corp-srv` | Corporate Services Server (Mgmt) | `99` | `10.10.99.10/24` | Active (Day 1) |
| `opnsense-gw` (VLAN Gateways) | Inter-VLAN L3 Gateways | `10, 20, 30` | `10.10.10.1`, `10.10.20.1`, `10.10.30.1` | Planned (Week 2) |
| `rocky-corp-srv` (Services) | DNS / AD / CA / NetBox / Grafana | `20` | `10.10.20.10/24` | Planned (Week 2) |
| `branch-gw` (IPsec VTI) | Branch Site-to-Site Tunnel Endpoint | `—` | `10.10.254.2/30` *(HQ: `.1`)* | Planned (Week 3) |

---

## 3. Addressing Conventions & VLSM Notes

1. **Predictable Third Octet:** Each primary zone uses `10.10.<VLAN_ID>.0` (`VLAN 10` → `.10.x`, `VLAN 20` → `.20.x`, `VLAN 99` → `.99.x`) so packet captures and firewall logs are immediately readable.
2. **Gateway Always `.1`:** Every subnet reserves `.1` for the OPNsense SVI/gateway and `.2–.49` for static infrastructure servers before DHCP pools begin (e.g., `.100–.200`).
3. **Why `10.10.0.0/16` (RFC 1918)?** Avoids overlap with standard `192.168.x.x` home/office Wi-Fi subnets when testing WireGuard and Site-to-Site IPsec VPNs.
4. **VLSM Order:** Guest Wi-Fi (`10.10.30.0/23`) is aligned on an even 3rd-octet boundary (`30–31`) so it cleanly spans 510 usable host addresses without colliding with `VLAN 20` or `VLAN 99`.
