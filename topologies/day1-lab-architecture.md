# Corporate Networking Lab — Architecture & Component Guide (Day 1)

> [!NOTE]
> **Day 1 Baseline Documentation**  
> This document captures the Day 1 baseline architecture for your 3-VM VirtualBox enterprise lab (`opnsense-gw`, `rocky-corp-srv`, `corp-client`), built as part of your [corporate_networking_90_day_plan.md](file:///C:/Users/ngori/.gemini/antigravity/brain/120dd9b4-01b7-43c1-a85a-4e1aa912635e/corporate_networking_90_day_plan.md). You can copy this directly into `~/corp-net-notes/topologies/day1-lab-architecture.md` as your first repo commit.

---

## 1. Day 1 Lab Architecture

```mermaid
flowchart LR
  Host["[HOST] Windows PC (VirtualBox)"] --> NAT["Adapter 1: NAT (WAN / Promiscuous: Deny)"]
  NAT --> FW["[FW] opnsense-gw (em0 WAN / em1 LAN 10.10.99.1/24)"]
  FW --> IntNet["Internal Network: intnet-corp (Promiscuous: Allow VMs)"]
  IntNet --> SRV["[SRV] rocky-corp-srv (Static 10.10.99.10/24)"]
  IntNet --> CLIENT["[CLIENT] corp-client (DHCP 10.10.99.100-200)"]
```

---

## 2. Lab Node Quick Reference

| Node Tag | VM Name | OS | Network Adapter(s) | Day 1 IP / Role | Corporate Real-World Equivalent |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`[FW]`** | `opnsense-gw` | OPNsense 26.7 (FreeBSD) | **Adapter 1:** `NAT` (`Deny`)<br>**Adapter 2:** `intnet-corp` (`Allow VMs`) | `em0`: NAT WAN<br>`em1`: `10.10.99.1/24` (Gateway, DHCP, DNS) | Edge Perimeter Firewall & Core Layer-3 Router (FortiGate / Palo Alto / pfSense) |
| **`[SRV]`** | `rocky-corp-srv` | Rocky Linux Minimal | **Adapter 1:** `intnet-corp` (`Allow VMs`) | `10.10.99.10/24` (Static Mgmt IP) | On-Premises Corporate Core Infrastructure & Application Server |
| **`[CLIENT]`** | `corp-client` | Linux Desktop (Kali / Ubuntu) | **Adapter 1:** `intnet-corp` (`Allow VMs`) | `10.10.99.100–200` (DHCP from `[FW]`) | Employee Workstation + Network Admin / Wireshark / Automation Jumpbox |

---

## 3. Uses of Each VM (Day 1 vs. Days 2–90)

### `[FW]` `opnsense-gw` — Edge Firewall, Router & Gateway
- **Day 1 (Today):**
  - Acts as the **single chokepoint** between the virtual corporate LAN (`intnet-corp`) and the outside world (`NAT`).
  - Provides **NAT/PAT** (masquerading `10.10.99.0/24` outbound), **DHCP** (`10.10.99.100–200`), and **Unbound DNS** resolution for both internal VMs.
- **Days 2–90 (What You Will Build On It):**
  - **Week 3–4:** 802.1Q **VLAN trunking** (`VLAN 10` Staff, `VLAN 20` Servers/Kalahari, `VLAN 30` Guest, `VLAN 99` Mgmt), **DNAT / Hairpin NAT**, and a **Zero-Trust inter-VLAN firewall matrix**.
  - **Week 5:** DHCP Relay (`ip helper` equivalent) and split-horizon DNS forwarding to `[SRV]`.
  - **Week 7–8:** **WireGuard** remote-access VPN, **Site-to-Site IPsec (IKEv2)** with TCP MSS clamping, **Dual-WAN failover**, and **FQ-CoDel / DSCP QoS** traffic shaping.
  - **Week 9–10:** **SNMPv3**, **NetFlow/IPFIX**, remote **Syslog** streaming, and automated XML config backups via the **OPNsense REST API**.

### `[SRV]` `rocky-corp-srv` — Corporate Services & Infrastructure Server
- **Day 1 (Today):**
  - Clean, minimal RHEL-compatible server on a static management address (`10.10.99.10/24`), routing all outbound package updates (`dnf`) strictly through `[FW]`.
- **Days 2–90 (What You Will Build On It):**
  - **Week 5:** **Kea DHCP** + **BIND9** split-horizon internal DNS (`corp.kalahari.internal`, forward/reverse PTR zones) + **Internal Corporate CA (`step-ca`)** issuing trusted TLS certificates.
  - **Week 6:** **FreeIPA / Samba Active Directory Domain Controller** (Kerberos + LDAP + NTP + DNS) and **FreeRADIUS** for 802.1X Network Access Control.
  - **Week 9:** **NetBox** (Source-of-Truth IPAM/DCIM) + **Prometheus, `snmp_exporter`, and Grafana** + NetFlow collector.
  - **Week 11:** **HAProxy / Nginx** L4/L7 reverse proxy with **mTLS**, plus an egress-restricted **Kalahari Compute** enterprise enclave simulation and **`tc netem`** degraded-WAN testing.

### `[CLIENT]` `corp-client` — Workstation, Packet Analyst & Automation Controller
- **Day 1 (Today):**
  - Manages `[FW]` via its HTTPS Web GUI (`https://10.10.99.1`), SSHs into `[SRV]` (`10.10.99.10`), and verifies DHCP, DNS, and internet reachability through `[FW]`.
- **Days 2–90 (What You Will Build On It):**
  - **Week 1–4:** Live **Wireshark / `tcpdump`** packet inspection (`ARP`, `ICMP Fragmentation Needed`, 802.1Q tags) and multi-VLAN firewall/isolation auditing (`nmap`, `nc`, `curl`).
  - **Week 5–7:** Corporate Root CA trust testing, Kerberos/RADIUS client auth (`kinit`, `eapol_test`), and **WireGuard** split-tunnel vs. full-tunnel testing.
  - **Week 10:** NetDevOps control station running **Python (`Netmiko`, `requests`, `pytest`)** and **Ansible** playbooks against `[FW]`, `[SRV]`, and simulated `[SW]` devices.

---

## 4. Why This Setup? (5 Key Architectural Decisions)

1. **Why `Internal Network` (`intnet-corp`) instead of `Bridged` or `Host-Only`?**
   - **Never leak lab services onto real networks:** Corporate networking requires running your own DHCP server, DNS resolver, and later Spanning Tree / VLANs. Using `Bridged` risks handing out `10.10.x.x` DHCP leases to neighbors or classmates on your physical Wi-Fi, breaking their internet.
   - **No NAT bypass:** Putting `[SRV]` and `[CLIENT]` strictly on `intnet-corp` (with no direct `NAT` adapter) guarantees **100% of east-west and north-south traffic flows through `[FW]`**, accurately modeling a real corporate perimeter.
2. **Why `Promiscuous Mode: Allow VMs` on `intnet-corp` (and `Deny` on WAN)?**
   - VirtualBox drops frames with unfamiliar MACs or 802.1Q VLAN tags by default. Setting `Allow VMs` on `intnet-corp` lets **VLAN trunking** and **Wireshark captures** work cleanly between VMs while staying isolated from your Windows host (keeping `NAT` on `Deny` preserves host boundary hygiene).
3. **Why Real VMs + Cisco Packet Tracer (Hybrid Lab)?**
   - **Cisco Packet Tracer (`[SW]`)** gives instant multi-switch/multi-router IOS CLI drills (STP root election, LACP, OSPF areas, HSRP) without burning 16 GB of RAM on virtual switches.
   - **Real VMs (`[FW]`, `[SRV]`, `[CLIENT]`)** let you build the production protocols simulators cannot fake: real **TLS/PKI**, **Kerberos/AD**, **WireGuard/IPsec**, **Wireshark PCAPs**, **NetBox**, **Grafana**, and **Python/Ansible** automation.
4. **Why `10.10.99.0/24` as the Day 1 Management Subnet?**
   - Starting in `10.10.99.0/24` (carved cleanly out of a `10.10.0.0/16` corporate supernet) avoids colliding with common home subnets (`192.168.0.0/16`) and leaves `10.10.10.0/24` (Staff), `10.10.20.0/24` (Servers/Kalahari), and `10.10.30.0/24` (Guest) open for Week 4—so you won't have to re-address your management network later.
5. **Why `clean-baseline` Snapshots + OPNsense XML Backup on Day 1?**
   - Networking labs intentionally break things (firewall lockouts, broken VLAN trunks, bad DNS/Kerberos configs). Having a verified `clean-baseline` snapshot on all 3 VMs plus an exported `config-clean-baseline.xml` from `[FW]` gives you a **5-second rollback** at any point in the 90-day sprint.

---

## 5. Day 1 Completion Checklist & What's Next (Day 2)

- [ ] Shut down all 3 VMs and verify a **`clean-baseline`** snapshot exists on `opnsense-gw`, `rocky-corp-srv`, and `corp-client`.
- [ ] Save a copy of `[FW]`'s `config-clean-baseline.xml` (**System → Configuration → Backups**) into `~/corp-net-notes/configs/`.
- [ ] Initialize `~/corp-net-notes` with Git and make your Day 1 commit.

> [!TIP]
> **Up Next — Day 2:** Open `subnettingpractice.com` for 25+ timed IPv4 CIDR/VLSM drills, then map out your master `10.10.0.0/16` corporate IPAM table (`VLAN 10`, `20`, `30`, `99`, `/30` & `/31` point-to-point links, and `/32` loopbacks) before moving to IPv6 and live ARP/MTU packet captures.
