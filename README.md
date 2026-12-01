# corp-net-lab

Reproducible virtualized corporate network built with **OPNsense**, **Rocky Linux**, **Cisco Packet Tracer**, **NetBox**, **Prometheus/Grafana**, and **Python/Ansible NetDevOps** automation.

## What This Repo Demonstrates
- **IPAM & Segmentation:** `10.10.0.0/16` VLSM design (`configs/ipam-plan.md`) with 802.1Q VLANs (`10` Staff, `20` Servers, `30` Guest, `99` Mgmt) and a zero-trust inter-VLAN firewall matrix.
- **Core Corporate Services:** Kea DHCP + Relay, BIND9 split-horizon DNS, `step-ca` internal PKI, FreeIPA/Samba AD, and FreeRADIUS (802.1X).
- **Encrypted WAN & HA:** WireGuard remote-access VPN, Site-to-Site IPsec (IKEv2) with TCP MSS clamping, BGP/OSPF routing, and Dual-WAN/FQ-CoDel QoS.
- **Observability & NetDevOps:** SNMPv3, Syslog, NetFlow, NetBox Source-of-Truth IPAM, Python (`Netmiko` + OPNsense REST API), Ansible, and a `pytest` network compliance suite.

## Current Progress
- [x] Day 1: 3-VM VirtualBox architecture (`topologies/day1-lab-architecture.md`)
- [x] Day 2: Master `10.10.0.0/16` IPAM plan (`configs/ipam-plan.md`)
- [ ] Weeks 1–4: Switching/OSPF, VLAN firewalling, DNS/PKI/AD, VPNs, NetDevOps & `pytest` suite
