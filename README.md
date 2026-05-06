# Real-Time Network Traffic Monitoring and Intrusion Detection System

A Python-based network monitoring tool for real-time packet capture, traffic analysis, and basic intrusion detection — built for digital forensics use cases using **Scapy**.

---

## Overview

This project captures live network traffic, inspects packets at the IP/TCP/UDP/DNS layers, detects suspicious behavior such as port scans, and logs activity for forensic analysis.

---

## Features

- **Live packet sniffing** — captures real-time traffic on the active network interface
- **Protocol detection** — identifies TCP, UDP, and DNS query packets
- **IP traffic analysis** — logs source and destination IPs for every captured packet
- **Port scan detection** — raises an alert when a single source IP accesses more than 10 distinct destination ports
- **DNS logging** — records all domain names queried via DNS
- **Alert logging** — writes timestamped security alerts to `alerts.log`
- **Website access logging** — writes accessed domain names to `website_log.txt`

---

## Tech Stack

| Component | Detail |
|---|---|
| Language | Python 3.x |
| Packet capture | [Scapy](https://scapy.net/) |
| Data structures | `collections.defaultdict` |
| Logging | Python built-in file I/O |

---

## Requirements

- Python 3.6+
- Scapy
- Root / administrator privileges (required for raw packet capture)

---

## Installation

```bash
# Clone the repository
git clone https://github.com/your-username/network-monitoring-system.git
cd network-monitoring-system

# Install dependencies
pip install scapy
```

---

## Usage

### Full network monitor (packet analysis + port scan detection + DNS logging)

```bash
sudo python network_monitoring_system.py
```

### Port scan detector only

```bash
sudo python detect_port_scan.py
```

> **Note:** Root/sudo privileges are required because Scapy uses raw sockets to capture packets at the network interface level.

---

## Output Files

| File | Contents |
|---|---|
| `alerts.log` | Timestamped port scan alerts (e.g., `2024-01-01 12:00:00 - ALERT: Possible Port Scan from 192.168.1.5`) |
| `website_log.txt` | Domain names resolved via DNS queries |

---

## How It Works

1. `sniff()` from Scapy starts capturing packets on the default interface.
2. Each packet is passed to `analyze_packet()`, which:
   - Extracts source/destination IPs from the IP layer
   - Identifies the transport protocol (TCP or UDP)
   - Tracks which destination ports each source IP has accessed
   - Fires an alert if a source IP accesses more than **10 unique ports** (port scan heuristic)
   - Decodes and logs DNS query names if the packet contains a DNS query layer

---

## Detection Logic

```
Port Scan Threshold: > 10 unique destination ports from a single source IP
```

This is a simple heuristic — in a production system this would be combined with time-windowing and whitelisting.

---

## Limitations

- Requires root privileges — cannot run in sandboxed or restricted environments
- Port scan detection uses a simple count heuristic with no time window
- Does not decrypt or inspect encrypted traffic (TLS/HTTPS)
- Designed for educational and forensics lab use — not a production IDS

---

## Use Cases

- Digital forensics labs and network analysis exercises
- Learning packet-level networking with Python
- Lightweight traffic monitoring on a local network
- Academic demonstrations of intrusion detection concepts

---

## Project Structure

```
network-monitoring-system/
│
├── network_monitoring_system.ipynb   # Main Jupyter notebook
├── alerts.log                        # Generated: port scan alerts
├── website_log.txt                   # Generated: DNS query log
└── README.md
```

---

## License

This project is intended for educational and research purposes. Use responsibly and only on networks you own or have explicit permission to monitor.
