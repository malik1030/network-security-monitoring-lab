# Security design decisions

Each decision has three parts: what I did, why, and what it costs. The last part matters. Every security control has a trade-off, and being able to name it is part of understanding the control.

## 1. Segment the network by trust level

**What:** Five VLANs: MGMT, STAFF, FINANCE, SERVERS and GUEST.
**Why:** In a flat network, one infected laptop can reach every other device. Segmentation limits how far an attacker can move (lateral movement, ATT&CK tactic TA0008) and gives me boundaries where traffic can be logged.
**Cost:** More configuration, and someone has to maintain the rules between segments.

## 2. Route between VLANs through the firewall

**What:** Inter-VLAN traffic goes through R1 (router-on-a-stick), not a layer-3 switch.
**Why:** If a layer-3 switch routed between VLANs, staff-to-finance traffic would never reach a device that enforces policy or logs it. Routing through the firewall means every cross-segment connection is filtered and can be logged.
**Cost:** All inter-VLAN traffic shares one trunk link and one device. That's fine for a small office. A large network would use a dedicated internal firewall or ACLs on a core switch.

## 3. Default deny between segments

**What:** Nothing crosses a segment boundary unless a rule allows it. Denied traffic is logged.
**Why:** It's safer to list what's allowed (a short list) than to list what's forbidden (an endless list). Logged denies are also useful detection data: a staff PC suddenly trying to reach Finance is worth a look.
**Cost:** A new application needs a rule before it works. Users notice when a rule is missing.

## 4. Draft firewall policy

| # | Source | Destination | Service | Action | Reason |
|---|---|---|---|---|---|
| 1 | MGMT | Any internal | SSH, HTTPS | Allow | Admins manage devices only from the management VLAN |
| 2 | STAFF | DNS server | 53 TCP/UDP | Allow | Internal DNS only (see decision 6) |
| 3 | STAFF | Web server | 443 | Allow | Intranet |
| 4 | STAFF | Internet | 80, 443 | Allow | Web browsing |
| 5 | FINANCE | DNS server | 53 | Allow | |
| 6 | FINANCE | Internet | 443 | Allow | Banking portals only need HTTPS |
| 7 | STAFF | FINANCE | Any | **Deny + log** | Staff don't need to reach finance PCs |
| 8 | GUEST | RFC 1918 (10/8, 172.16/12, 192.168/16) | Any | **Deny + log** | Guests get internet only |
| 9 | GUEST | Internet | 80, 443 | Allow | |
| 10 | SERVERS | Internet | 80, 443 | Allow | Updates only |
| 11 | Any except DNS server | Internet | 53, 853 | **Deny + log** | Stops devices bypassing internal DNS |
| 12 | Any | Any | Any | **Deny + log** | Default deny |

This table will be checked against the real pfSense configuration and updated as the lab is built.

## 5. Isolate Finance

**What:** FINANCE gets its own VLAN that STAFF can't reach.
**Why:** Finance PCs handle payments and are a common target for business email compromise and fraud. If a staff laptop is compromised, the attacker shouldn't be able to reach them directly.
**Cost:** Shared resources (printers, file shares) need explicit rules.

## 6. Force all DNS through the internal resolver

**What:** Only the DNS server may send DNS queries to the internet. Everyone else must use it.
**Why:** DNS is one of the best data sources in a SOC. Almost all malware looks up a domain before connecting. You can only monitor DNS that goes through you. Blocking outbound port 53 and 853 (DNS-over-TLS) closes the easy bypass.
**Cost and limits:** DNS-over-HTTPS (DoH) uses port 443 and looks like normal web traffic, so port blocking can't stop it. Defences include blocking known DoH provider domains and setting browser policy. I'll note this as a known gap rather than pretend it's solved.

## 7. Guest network: internet only

**What:** GUEST can reach the internet but no private address range.
**Why:** Visitor devices are unmanaged and untrusted.
**Cost:** None for guests. They only ever needed the internet.

## 8. Management plane separation

**What:** Switch and firewall admin interfaces only accept connections from MGMT. SSH is used, never Telnet.
**Why:** If an attacker on STAFF can't even reach the login page, they can't brute-force it. Telnet sends passwords in clear text. I'll demonstrate that with a Wireshark capture in Packet Tracer.
**Cost:** Admins must be on the MGMT VLAN (or VPN into it) to make changes.

## 9. Switch hardening

| Control | What it stops |
|---|---|
| Unused ports shut down and moved to VLAN 999 | Someone plugging into a spare wall socket and getting on the network |
| Native VLAN changed from 1 to 999 (unused) | VLAN hopping by double-tagging, which relies on the native VLAN |
| DTP disabled (`switchport nonegotiate`), trunks set manually | Switch spoofing: an attacker negotiating a trunk |
| Port security (max 2 MACs, sticky) on access ports | Unauthorised devices and simple MAC flooding |

## 10. Centralised logging

**What:** Routers, switches and pfSense send logs to a syslog server on SERVERS. In the lab, pfSense logs go into the analysis scripts.
**Why:** Logs stored only on the device can be lost on reboot or deleted by an attacker who gets in.
