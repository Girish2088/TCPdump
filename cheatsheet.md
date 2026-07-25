# TCPDump Cheat Sheet

---

# Basic Syntax

```bash
tcpdump [options] [filter]
```

---

# Capture Packets

```bash
sudo tcpdump
```

Capture on default interface.

```bash
sudo tcpdump -i eth0
```

Capture on a specific interface.

```bash
sudo tcpdump -i any
```

Capture on all interfaces.

---

# Save & Read Captures

Save packets

```bash
sudo tcpdump -w traffic.pcap
```

Read packets

```bash
tcpdump -r traffic.pcap
```

---

# Limit Packet Capture

Capture first 10 packets

```bash
sudo tcpdump -c 10
```

Example

```bash
sudo tcpdump -i eth0 -c 20
```

---

# Numeric Output

Disable hostname resolution

```bash
tcpdump -n
```

Disable hostname & port resolution

```bash
tcpdump -nn
```

---

# Host Filters

```bash
tcpdump host 192.168.1.10
```

```bash
tcpdump src host 192.168.1.10
```

```bash
tcpdump dst host 192.168.1.10
```

---

# Port Filters

```bash
tcpdump port 80
```

```bash
tcpdump src port 443
```

```bash
tcpdump dst port 53
```

---

# Protocol Filters

TCP

```bash
tcpdump tcp
```

UDP

```bash
tcpdump udp
```

ICMP

```bash
tcpdump icmp
```

ARP

```bash
tcpdump arp
```

IPv4

```bash
tcpdump ip
```

IPv6

```bash
tcpdump ip6
```

---

# Logical Operators

AND

```bash
tcpdump tcp and port 80
```

OR

```bash
tcpdump tcp or udp
```

NOT

```bash
tcpdump not tcp
```

---

# Packet Size Filters

Large packets

```bash
tcpdump greater 1000
```

Small packets

```bash
tcpdump less 200
```

---

# TCP Flag Filters

Only SYN

```bash
tcpdump "tcp[tcpflags] == tcp-syn"
```

Contains SYN

```bash
tcpdump "tcp[tcpflags] & tcp-syn != 0"
```

Contains SYN or ACK

```bash
tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"
```

---

# Output Options

Quick summary

```bash
tcpdump -q
```

Show Ethernet (MAC) header

```bash
tcpdump -e
```

Display payload as ASCII

```bash
tcpdump -A
```

Display payload in Hex

```bash
tcpdump -xx
```

Display payload in Hex + ASCII

```bash
tcpdump -X
```

---

# Practical Commands

Read capture

```bash
tcpdump -r traffic.pcap -nn
```

Read first 10 packets

```bash
tcpdump -r traffic.pcap -c 10 -nn
```

Count TCP packets

```bash
tcpdump -r traffic.pcap tcp -nn | wc -l
```

Show DNS traffic

```bash
tcpdump -r traffic.pcap port 53 -nn
```

Show ICMP traffic

```bash
tcpdump -r traffic.pcap icmp -nn
```

Show HTTPS traffic

```bash
tcpdump -r traffic.pcap tcp and port 443 -nn
```

Display HTTP payload

```bash
tcpdump -r traffic.pcap tcp and port 80 -A -nn
```

Display HTTP payload (Hex + ASCII)

```bash
tcpdump -r traffic.pcap tcp and port 80 -X -nn
```

Display Ethernet header

```bash
tcpdump -r traffic.pcap arp -e -nn
```

---

# Most Used Commands

```bash
sudo tcpdump

sudo tcpdump -i any

sudo tcpdump -nn

sudo tcpdump -w traffic.pcap

tcpdump -r traffic.pcap

tcpdump icmp

tcpdump arp

tcpdump port 53

tcpdump tcp and port 80

tcpdump tcp and port 443

tcpdump host <IP>

tcpdump -A

tcpdump -X

tcpdump -e
```

---

# Memory Hook

```text
Capture
  ↓
Filter
  ↓
Analyze
  ↓
Save (.pcap)
  ↓
Read (.pcap)
```
