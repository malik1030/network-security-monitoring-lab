# Roadmap

Each item is ticked only after it works in my lab and the evidence is saved.

## Phase 1: Design
- [x] Addressing plan and VLSM workings
- [x] VLAN design
- [x] Draft firewall policy with reasoning
- [x] Lab topology

## Phase 3: Build
### Packet Tracer
- [ ] Switches: VLANs, trunks, native VLAN 999, unused ports shut down
- [ ] R1: router-on-a-stick subinterfaces, DHCP, NAT
- [ ] Extended ACLs matching the firewall policy
- [ ] SSH-only management from VLAN 10
- [ ] Connectivity test matrix: what should and shouldn't work, tested
- [ ] Telnet vs SSH capture comparison

### VirtualBox + pfSense
- [ ] pfSense CE installed with WAN + STAFF + SERVERS + GUEST
- [ ] Firewall rules built from the policy table and exported
- [ ] DNS Resolver query logging on
- [ ] Suricata (ET Open) on STAFF
- [ ] N1 Port scan detection, tested with Nmap from staff-pc
- [ ] N2/N3 DNS monitoring and anomaly script
- [ ] N4 Blocked inter-segment traffic visible in logs
- [ ] N6 Wireshark walkthroughs

## Later
- [ ] Forward pfSense and Suricata logs into the Wazuh server from the SOC lab
