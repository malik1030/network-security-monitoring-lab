# Architecture

There are two builds. The **Packet Tracer design** is the complete corporate network. The **VirtualBox lab** is a working slice of it, using the same address ranges so the two match up.

## 1. Corporate design (Cisco Packet Tracer)

```mermaid
flowchart TB
    INET(("Internet<br/>(simulated ISP router)"))
    R1["R1-EDGE · ISR router<br/>NAT + ACLs + inter-VLAN routing<br/>WAN 203.0.113.2/30"]
    CORE["SW-CORE · 2960<br/>802.1Q trunks"]
    A1["SW-ACCESS-1"]
    A2["SW-ACCESS-2"]

    INET --- R1
    R1 == "trunk: VLANs 10,20,30,40,50" ==> CORE
    CORE == trunk ==> A1
    CORE == trunk ==> A2

    A1 --- STAFF["VLAN 20 STAFF<br/>10.20.0.0/24"]
    A1 --- FIN["VLAN 30 FINANCE<br/>10.20.2.0/26"]
    A2 --- SRV["VLAN 40 SERVERS<br/>10.20.2.64/27<br/>DNS .66 · Web .67 · Syslog .68"]
    A2 --- MGMT["VLAN 10 MGMT<br/>10.20.2.96/28<br/>Admin PC .98"]
    A2 --- GUEST["VLAN 50 GUEST<br/>10.20.1.0/24<br/>Wireless AP"]
```

All traffic between VLANs is routed through **R1**, so it all passes the ACLs. The reasons are in [design-decisions.md](design-decisions.md#2-route-between-vlans-through-the-firewall).

The WAN link uses **203.0.113.0/30**. That range is reserved for documentation (RFC 5737), so it can never be confused with a real public IP.

## 2. Working lab (VirtualBox + pfSense)

```mermaid
flowchart LR
    NET(("Internet<br/>via VirtualBox NAT"))
    PF["pfSense CE<br/>firewall + DNS Resolver + Suricata"]
    NET --- PF

    PF -- "intnet-staff<br/>10.20.0.1/24" --- KALI["staff-pc (Kali)<br/>10.20.0.50<br/>plays a compromised laptop"]
    PF -- "intnet-servers<br/>10.20.2.65/27" --- SRV["srv-01 (Ubuntu)<br/>10.20.2.66<br/>intranet web server"]
    PF -- "intnet-guest<br/>10.20.1.1/24" --- GST["guest-pc (Ubuntu)<br/>10.20.1.50"]
```

How the lab differs from the design:

| Design | Lab | Why |
|---|---|---|
| 802.1Q VLANs on switches | One VirtualBox **internal network** per segment, each on its own pfSense network card | VirtualBox has no managed switch. A separate internal network per segment behaves the same at layer 3 |
| Separate internal DNS server | pfSense's built-in DNS Resolver (Unbound) | One less VM. It still gives me a single point where every DNS query is logged |
| MGMT VLAN | Admin access from one allowed IP on STAFF | VirtualBox allows 4 network cards per VM in the GUI, and they're used for WAN + 3 segments |
| FINANCE VLAN | Not built in the lab | Same reason. Finance rules are covered in Packet Tracer |

## 3. Subnetting workings

The company gets **10.20.0.0/16** (private, RFC 1918). I used **VLSM**, giving each segment a subnet sized for its needs and allocating the largest first so the blocks don't overlap.

| Segment | Hosts needed | Prefix | Mask | Network | First usable | Last usable | Broadcast |
|---|---|---|---|---|---|---|---|
| STAFF | ~200 | /24 | 255.255.255.0 | 10.20.0.0 | 10.20.0.1 | 10.20.0.254 | 10.20.0.255 |
| GUEST | ~150 | /24 | 255.255.255.0 | 10.20.1.0 | 10.20.1.1 | 10.20.1.254 | 10.20.1.255 |
| FINANCE | ~40 | /26 | 255.255.255.192 | 10.20.2.0 | 10.20.2.1 | 10.20.2.62 | 10.20.2.63 |
| SERVERS | ~20 | /27 | 255.255.255.224 | 10.20.2.64 | 10.20.2.65 | 10.20.2.94 | 10.20.2.95 |
| MGMT | ~10 | /28 | 255.255.255.240 | 10.20.2.96 | 10.20.2.97 | 10.20.2.110 | 10.20.2.111 |
| *Free for growth* | (none) | (none) | (none) | 10.20.2.112 onwards | (none) | (none) | (none) |

**Worked example: FINANCE needs about 40 hosts.**
- A /27 gives 2⁵ − 2 = 30 hosts. Too small.
- A /26 gives 2⁶ − 2 = 62 hosts. Fits, with room to grow.
- /26 means the last octet's block size is 256 − 192 = **64**, so subnets start at .0, .64, .128 and .192. FINANCE takes 10.20.2.0–.63.
- The next free block starts at 10.20.2.64. SERVERS (/27, block size 32) takes .64–.95, and MGMT (/28, block size 16) takes .96–.111.

I checked every row of the table with Python's `ipaddress` module.

## 4. Planned addresses

| Device | Address |
|---|---|
| R1 subinterfaces (gateways) | .1 of each segment (.65 for SERVERS, .97 for MGMT) |
| DNS server | 10.20.2.66 |
| Intranet web server | 10.20.2.67 |
| Syslog server | 10.20.2.68 |
| Admin PC | 10.20.2.98 |
| Switch management IPs | 10.20.2.99–.101 |
| DHCP pools | STAFF .50–.250, GUEST .50–.250, FINANCE .10–.60 |
