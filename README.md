# Network Security Monitoring Lab

A simulated corporate network for **Kumasi Logistics Ltd**, a made-up company (any resemblance to a real business is accidental). I designed it from the ground up: IP addressing, VLANs, firewall policy and monitoring. Then I built it two ways:

1. **Cisco Packet Tracer**: the full design with switches, VLANs, inter-VLAN routing and ACLs. This shows I can design and configure a segmented network.
2. **pfSense + Suricata on VirtualBox**: a smaller, working version where real traffic flows. I use it to monitor DNS, detect port scans and analyse traffic in Wireshark.

Every security decision is written down with the reasoning behind it in [docs/design-decisions.md](docs/design-decisions.md). In an interview I want to be able to explain why, not just what.

> **Status: Phase 1, design and structure.** The addressing plan, VLAN design and draft firewall policy are written. Nothing has been built or tested yet. Items move to done in [ROADMAP.md](ROADMAP.md) only once they work in my lab.

## The network at a glance

| VLAN | Name | Subnet | Usable hosts | Gateway | Who's on it |
|---|---|---|---|---|---|
| 10 | MGMT | 10.20.2.96/28 | 14 | 10.20.2.97 | Switch and firewall management, admin workstation |
| 20 | STAFF | 10.20.0.0/24 | 254 | 10.20.0.1 | Employee laptops and desktops |
| 30 | FINANCE | 10.20.2.0/26 | 62 | 10.20.2.1 | Finance team. Separated because they handle payments |
| 40 | SERVERS | 10.20.2.64/27 | 30 | 10.20.2.65 | Internal DNS, file server, intranet web server |
| 50 | GUEST | 10.20.1.0/24 | 254 | 10.20.1.1 | Visitor Wi-Fi: internet access only |
| 999 | BLACKHOLE | (none) | (none) | (none) | Unused switch ports are parked here and shut down |

Full diagrams and subnetting workings: [docs/architecture.md](docs/architecture.md).

## Monitoring plan

| # | What | How | ATT&CK | Status |
|---|---|---|---|---|
| N1 | Port scan detection | Suricata rules + a Python script that flags one source hitting many ports | T1046 | Planned |
| N2 | DNS monitoring | pfSense DNS Resolver query logs + Suricata DNS events | T1071.004 | Planned |
| N3 | Suspicious DNS: very long or random-looking domains, high NXDOMAIN rates | Python analysis of DNS logs | T1568.002, T1071.004 | Planned |
| N4 | Blocked traffic between segments | pfSense firewall logs. Guest→internal and Staff→Finance attempts | T1021 (lateral movement attempts) | Planned |
| N5 | Network intrusion detection | Suricata with the ET Open ruleset on the STAFF interface | Various | Planned |
| N6 | Traffic analysis walkthroughs | Wireshark captures from the lab, annotated | n/a | Planned |

## Tools and why I use them

| Tool | What it does | Why it's here |
|---|---|---|
| **Cisco Packet Tracer** | Network simulator for Cisco devices | Lets me design and configure VLANs, trunking, routing and ACLs without buying hardware |
| **pfSense CE** | Open-source firewall and router | Many small businesses use it. It gives me a real firewall to write rules on and real logs to analyse |
| **Suricata** | Network IDS (available as a pfSense package) | Inspects packets and alerts on known attack patterns |
| **Wireshark** | Packet analyser | To check what an alert actually saw, packet by packet |
| **Python** | Scripting | Scan and DNS anomaly detection on exported logs |

## Repository layout

```
docs/           architecture, subnetting, design decisions, build guide
packet-tracer/  .pkt file and device configs (show running-config output)
pfsense/        firewall rule exports and explanations (sanitised)
suricata/       custom rules and tuning notes
scripts/        Python detection scripts with tests
captures/       sanitised lab packet captures and walkthroughs
screenshots/    real screenshots only
```

## Related repositories

- [soc-analyst-homelab](https://github.com/malik1030/soc-analyst-homelab): endpoint monitoring with Wazuh and Sysmon
- [incident-response-casebook](https://github.com/malik1030/incident-response-casebook): investigations built on alerts from both labs

## Honesty note

Kumasi Logistics Ltd is made up. Every device, address and alert in this repository comes from my own lab.
