# corp-net-lab

**Reproducible Zero-Trust Enterprise Campus, Identity, VPN & NetDevOps Lab**

A virtualized corporate network built from scratch on a **\$0** budget using **OPNsense**, **Rocky Linux**, **Cisco Packet Tracer**, **NetBox**, **Prometheus/Grafana**, and **Python/Ansible NetDevOps** automation. Every configuration, firewall rule, and routing change is verified on the wire with Wireshark, `tcpdump`, `dig`, and an automated `pytest` compliance suite.

---

## Architecture Overview

```mermaid
flowchart LR
  Host["[HOST] Windows PC (VirtualBox)"] --> NAT["Adapter 1: NAT (WAN)"]
  NAT --> FW["[FW] opnsense-gw (Firewall / Router / VLANs)"]
  FW --> IntNet["Internal Network: intnet-corp"]
  IntNet --> V10["VLAN 10: Staff (10.10.10.0/24)"]
  IntNet --> V20["VLAN 20: Servers (10.10.20.0/24)"]
  IntNet --> V30["VLAN 30: Guest (10.10.30.0/23)"]
  IntNet --> V99["VLAN 99: Mgmt (10.10.99.0/24)"]
  V10 --> CLIENT["[CLIENT] corp-client (Workstation + Wireshark + Ansible)"]
  V20 --> SRV["[SRV] rocky-corp-srv (DNS / AD / CA / NetBox / Grafana)"]
```

- **IPAM Blueprint (`10.10.0.0/16`):** [configs/ipam-plan.md](configs/ipam-plan.md)
- **Day 1 Baseline Topology:** [topologies/day1-lab-architecture.md](topologies/day1-lab-architecture.md)

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Edge Firewall & Routing** | OPNsense 26.7 (FreeBSD), 802.1Q VLANs, Zero-Trust Zone Matrix, NAT/Hairpin NAT, Dual-WAN, FQ-CoDel QoS |
| **Switching & WAN Routing** | Cisco Packet Tracer (STP/RSTP, LACP, SVIs, OSPF, HSRP), FRRouting (`FRR` eBGP/iBGP) |
| **Core Services & Identity** | Kea DHCP + Relay, BIND9 Split-Horizon DNS + DNSSEC, `step-ca` Internal PKI, FreeIPA / Samba AD DC, FreeRADIUS (802.1X) |
| **VPN & Secure Edge** | WireGuard (Split & Full Tunnel), Site-to-Site IPsec (IKEv2 VTI + TCP MSS Clamping), HAProxy / Nginx + mTLS |
| **Observability & NetDevOps** | SNMPv3, Syslog, NetFlow/IPFIX, NetBox IPAM, Prometheus + Grafana, Python (`Netmiko` + REST API), Ansible, `pytest` |

---

## Repository Structure

```text
corp-net-lab/
├── configs/        # Master IPAM plan, sanitized firewall & DNS/DHCP templates
├── topologies/     # Lab architecture diagrams & Packet Tracer (.pkt) topologies
├── services/       # Container manifests & configs (BIND9, step-ca, NetBox, Grafana)
├── automation/     # Python (Netmiko/OPNsense API), Ansible playbooks & pytest compliance tests
└── writeups/       # Technical architecture & postmortem reports
```

---

## 30-Day Build Progress

- [x] **Day 1:** 3-VM isolated VirtualBox lab (`opnsense-gw`, `rocky-corp-srv`, `corp-client`) + `clean-baseline` snapshots
- [x] **Day 2:** Master `10.10.0.0/16` VLSM IPAM design ([configs/ipam-plan.md](configs/ipam-plan.md))
- [ ] **Week 1:** ARP/PMTUD packet walks, Packet Tracer VLANs/STP/LACP, OSPF routing
- [ ] **Week 2:** Real 802.1Q VLANs on OPNsense, Zero-Trust firewall matrix, Kea DHCP Relay, BIND9 split-DNS, `step-ca` PKI
- [ ] **Week 3:** FreeIPA/AD directory, FreeRADIUS 802.1X NAC, WireGuard + IPsec IKEv2 VPNs, BGP, HA & QoS
- [ ] **Week 4:** SNMPv3/NetFlow/Prometheus/Grafana, NetBox IPAM, Python/Ansible/`pytest` NetDevOps suite & HAProxy mTLS
