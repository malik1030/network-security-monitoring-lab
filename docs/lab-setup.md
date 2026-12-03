# Lab build guide

> **Status:** outline. Exact steps, versions and screenshots will be added in Phase 3 as I build it, so that every command here is one I actually ran.

## Part A: Packet Tracer
1. Install Cisco Packet Tracer from Cisco Networking Academy (free account).
2. Build the topology in [architecture.md](architecture.md#1-corporate-design-cisco-packet-tracer).
3. Device configs will be saved in [`../packet-tracer/`](../packet-tracer/) as `show running-config` output, with comments.

## Part B: VirtualBox + pfSense
| VM | RAM | Adapters |
|---|---|---|
| pfSense CE (current 2.x release) | 1 GB | 1: NAT (WAN) · 2: intnet-staff · 3: intnet-servers · 4: intnet-guest |
| staff-pc (Kali) | 2 GB | intnet-staff |
| srv-01 (Ubuntu Server) | 1 GB | intnet-servers |
| guest-pc (Ubuntu) | 1 GB | intnet-guest |

**Why internal networks?** A VirtualBox "internal network" is a private virtual switch that only the VMs attached to it can see. The host can't see it, and neither can the internet. pfSense becomes the only way in or out, just like a real firewall.

Steps to be written during the build:
1. Install pfSense and assign the four interfaces
2. Address each interface to match the plan
3. Build the firewall rules from [design-decisions.md](design-decisions.md#4-draft-firewall-policy)
4. Enable DNS Resolver query logging
5. Install the Suricata package and enable it on STAFF
6. Snapshot everything as `clean-baseline`

**RAM note:** don't run this lab and the SOC lab at full size at the same time on 16 GB.
