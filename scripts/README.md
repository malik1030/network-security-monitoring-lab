# Scripts

Planned:
- `portscan_detect.py`: reads Suricata `eve.json` or a pcap and flags any source that contacts many distinct ports on a host within a short window
- `dns_anomaly.py`: reads DNS query logs and flags long or high-entropy domains and NXDOMAIN spikes

Each script will have tests using small sample logs from my lab.
