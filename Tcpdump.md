# TCPDump

## What is TCPDump?

**tcpdump** is a command-line packet analyzer used to capture and inspect network traffic in real time.

It captures packets directly from a network interface and displays them in the terminal or saves them to a `.pcap` file for later analysis.

---

# Why Do We Use TCPDump?

TCPDump is mainly used for:

- Network troubleshooting
- Packet analysis
- Security investigations
- Monitoring network traffic
- Capturing packets on Linux servers
- Saving packet captures for Wireshark analysis

---

# How TCPDump Works

Normally, network packets travel like this:

```
Internet
     │
     ▼
Network Interface (NIC)
     │
     ▼
Operating System
     │
     ▼
Applications
```

When TCPDump is running:

```
Internet
     │
     ▼
Network Interface (NIC)
     │
     ├────────► TCPDump
     │
     ▼
Operating System
     ▼
Applications
```

TCPDump only **captures a copy** of the packets.

It does **not** modify or block network traffic.

Think of TCPDump as a **CCTV camera for network packets**.

---

# What Can TCPDump Capture?

TCPDump can capture almost every network protocol, including:

- ARP
- DHCP
- DNS
- ICMP
- TCP
- UDP
- HTTP
- HTTPS
- SSH
- FTP
- SMTP
- POP3
- IMAP

---

# Live Capture vs Saved Capture

## Live Capture

Displays packets directly in the terminal.

```
Network
    │
    ▼
TCPDump
    │
    ▼
Terminal Output
```

Example:

```bash
sudo tcpdump
```

---

## Saved Capture

Stores captured packets in a `.pcap` file.

```
Network
    │
    ▼
TCPDump
    │
    ▼
traffic.pcap
```

Example:

```bash
sudo tcpdump -w traffic.pcap
```

The saved file can later be opened using:

- tcpdump
- Wireshark

---

# Why Save Packet Captures?

Saving packet captures allows you to:

- Analyze traffic later
- Share captures with teammates
- Open captures in Wireshark
- Keep evidence during investigations

This is common in penetration testing, incident response, and network troubleshooting.

---

# Why Are Filters Important?

A busy network may generate thousands of packets every second.

Instead of viewing everything, TCPDump allows you to capture only the packets you need.

Examples:

```
Only DNS Traffic

↓

Port 53
```

```
Only ICMP Traffic

↓

icmp
```

```
Only HTTP Traffic

↓

Port 80
```

Filters make packet analysis much easier.

---

# Why is sudo Required?

TCPDump captures packets directly from the network interface.

Accessing the network interface for packet capture requires elevated (root) privileges on most operating systems.

That's why TCPDump is usually executed as:

```bash
sudo tcpdump
```

---

# TCPDump vs Wireshark

| TCPDump | Wireshark |
|----------|-----------|
| Command Line | Graphical Interface |
| Lightweight | Feature Rich GUI |
| Mostly Used on Servers | Mostly Used on Desktops |
| Fast Packet Capture | Detailed Packet Analysis |
| Ideal for Remote Systems | Ideal for Visual Analysis |

A common workflow is:

```
TCPDump

↓

Capture Packets

↓

Save .pcap File

↓

Open in Wireshark

↓

Detailed Analysis
```

---

# Where is TCPDump Used?

- Linux Servers
- Cloud Servers
- Security Operations Centers (SOC)
- Incident Response
- Digital Forensics
- Malware Analysis
- Network Troubleshooting
- Penetration Testing
- Capture The Flag (CTF) Labs

---

# Advantages

- Lightweight
- Fast
- Available on most Linux distributions
- Can capture packets remotely over SSH
- Supports powerful filtering
- Saves captures in `.pcap` format

---

# Limitations

- Command-line interface only
- Less user-friendly than Wireshark
- Requires root privileges for live captures
- Large captures can become difficult to analyze without filters

---

# Memory Hook

```
TCPDump

↓

Capture Packets

↓

Apply Filters

↓

Save as .pcap

↓

Analyze using TCPDump or Wireshark
```

---

# Interview Questions

### What is TCPDump?

A command-line packet analyzer used to capture and inspect network traffic.

---

### What is TCPDump mainly used for?

- Packet Capture
- Network Troubleshooting
- Security Analysis
- Saving PCAP Files

---

### Why is `sudo` usually required?

Because capturing packets requires low-level access to the network interface.

---

### What file format does TCPDump save captures in?

```
.pcap
```

---

### Can Wireshark open TCPDump captures?

Yes.

TCPDump saves captures in `.pcap` format, which can be opened directly in Wireshark.

---

### What is the difference between TCPDump and Wireshark?

TCPDump is a command-line packet capture tool.

Wireshark is a graphical packet analyzer used for detailed inspection.

---

### Why do we use filters in TCPDump?

Filters reduce unnecessary traffic and display only the packets relevant to the analysis.

---

### Does TCPDump modify network traffic?

No.

TCPDump only captures a copy of packets.

It does not modify or block network traffic.
