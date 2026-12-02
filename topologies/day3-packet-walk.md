# Day 3: Live Packet-Walk, ARP & MTU Fragmentation Lab Notes

> **Capture File (Local Private Archive):** `/home/kali/cybersec-notes/captures/arp-walk.pcapng` (captured on `corp-client`)

## Lab Observations & Packet-Level Explanations

1. **Endpoints & Vendor OUI (`08:00:27`):** `corp-client` (`10.10.99.180`, MAC `08:00:27:c3:fb:76`) communicated with `rocky-corp-srv` (`10.10.99.10`) and `opnsense-gw` (`10.10.99.1`). Wireshark resolves the `08:00:27` OUI prefix to `PCSystemtec` (VirtualBox's virtual NIC vendor ID).
2. **ARP Resolution on `intnet-corp`:** Running `sudo ip neigh flush all` cleared the local ARP cache; pinging `10.10.99.10` triggered a Layer 2 broadcast ARP Request (`ff:ff:ff:ff:ff:ff`) followed immediately by a unicast ARP Reply from Rocky before ICMP Echo frames were sent.
3. **Unfragmented Max Ethernet Frame (`-M do -s 1472`):** Succeeded as a single **`1514`-byte** frame on the wire (`14` Ethernet + `20` IPv4 + `8` ICMP + `1472` payload = `1500`-byte IP MTU + `14`-byte Ethernet header).
4. **Don't Fragment (DF) Violation (`-M do -s 1473`):** Failed locally (`Message too long`) because `20 + 8 + 1473 = 1501` IP bytes exceeds the `1500`-byte link MTU while the `DF` bit forbids fragmentation.
5. **IPv4 Fragmentation (`-M dont -s 1473`):** Clearing the `DF` bit allowed Linux to split the `1501`-byte packet into two frames:
   - **Fragment 1:** `1514` bytes (`More Fragments = 1`, `Fragment Offset = 0`), displayed in Wireshark as `IPv4` rather than `ICMP`.
   - **Fragment 2:** **`35` bytes** outgoing (`14` Ethernet + `20` IPv4 + `1` leftover byte) before NIC padding, and **`60` bytes** on Rocky's incoming reply after Rocky's NIC appended `25` zero-padding bytes to meet Ethernet's `60`-byte minimum frame rule.
6. **End-to-End Packet Walk (`corp-client` → `1.1.1.1`):** Because `1.1.1.1` lies outside `10.10.99.0/24`, `corp-client` ARPs for its Default Gateway (`10.10.99.1`), never `1.1.1.1`.
7. **Router & NAT Boundary (`opnsense-gw`):** At `opnsense-gw`, the `intnet-corp` Layer 2 Ethernet header is stripped and replaced with a WAN L2 header toward VirtualBox NAT (`10.0.2.2`), `TTL` is decremented by `1`, and Outbound NAT rewrites `Src IP` (`10.10.99.180` → WAN IP) while `Dst IP` (`1.1.1.1`) stays unchanged.
8. **Traceroute Mechanics:** `traceroute -n 1.1.1.1` (`30 hops max, 60 byte packets`) increments `TTL` from `1` upward to map intermediate routers; using `sudo traceroute -I -n 1.1.1.1` switches from UDP probes to ICMP Echo when edge NAT/firewalls drop UDP probes.
