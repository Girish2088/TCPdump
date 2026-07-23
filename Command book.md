# TCPDump Commands

This document contains the most commonly used TCPDump commands for packet capturing and analysis.

---

# Basic Syntax

## Purpose

General syntax used to capture packets.

## Syntax

```bash
tcpdump [options] [filter]
```

## Example

```bash
sudo tcpdump -i eth0
```

## When to Use

Whenever you want to capture packets from a network interface.

---

# Capture Packets

## Capture on Default Interface

### Purpose

Capture packets on the system's default network interface.

### Command

```bash
sudo tcpdump
```

---

## Capture on a Specific Interface

### Purpose

Capture packets from a particular network interface.

### Command

```bash
sudo tcpdump -i eth0
```

Example

```bash
sudo tcpdump -i ens5
```

---

## Capture on All Interfaces

### Purpose

Capture packets from every available network interface.

### Command

```bash
sudo tcpdump -i any
```

---

# Limit Packet Capture

## Purpose

Stop capturing after a specific number of packets.

Useful while practicing.

### Syntax

```bash
sudo tcpdump -c <count>
```

### Example

```bash
sudo tcpdump -c 10
```

```bash
sudo tcpdump -i eth0 -c 20
```

---

# Save Packet Capture

## Purpose

Save captured packets into a `.pcap` file.

### Syntax

```bash
sudo tcpdump -w <file>.pcap
```

### Example

```bash
sudo tcpdump -w traffic.pcap
```

---

# Read Saved Capture

## Purpose

Read packets from a previously saved capture file.

### Syntax

```bash
tcpdump -r <file>.pcap
```

### Example

```bash
tcpdump -r traffic.pcap
```

---

# Numeric Output

## Disable Hostname Resolution

### Purpose

Display IP addresses instead of hostnames.

### Command

```bash
tcpdump -n
```

---

## Disable Hostname and Port Resolution

### Purpose

Display IP addresses and port numbers without resolving names.

This is commonly used during analysis.

### Command

```bash
tcpdump -nn
```

Example

```bash
tcpdump -r traffic.pcap -nn
```

---

# Host Filters

## Any Traffic From/To a Host

### Command

```bash
tcpdump host 192.168.1.10
```

---

## Source Host

### Command

```bash
tcpdump src host 192.168.1.10
```

---

## Destination Host

### Command

```bash
tcpdump dst host 192.168.1.10
```

---

# Port Filters

## Any Traffic on a Port

### Command

```bash
tcpdump port 80
```

---

## Source Port

### Command

```bash
tcpdump src port 443
```

---

## Destination Port

### Command

```bash
tcpdump dst port 53
```

---

# Protocol Filters

## TCP

```bash
tcpdump tcp
```

---

## UDP

```bash
tcpdump udp
```

---

## ICMP

```bash
tcpdump icmp
```

---

## ARP

```bash
tcpdump arp
```

---

## IPv4

```bash
tcpdump ip
```

---

## IPv6

```bash
tcpdump ip6
```

---

# Logical Operators

## AND

Match packets satisfying both conditions.

```bash
tcpdump tcp and port 80
```

---

## OR

Match packets satisfying either condition.

```bash
tcpdump tcp or udp
```

---

## NOT

Exclude packets matching a condition.

```bash
tcpdump not tcp
```

---

# Packet Size Filters

## Large Packets

```bash
tcpdump greater 1000
```

---

## Small Packets

```bash
tcpdump less 200
```

---

## Example

```bash
tcpdump tcp and greater 1500
```

---

# TCP Flag Filters

## Only SYN Packets

```bash
tcpdump "tcp[tcpflags] == tcp-syn"
```

---

## Packets Containing SYN

```bash
tcpdump "tcp[tcpflags] & tcp-syn != 0"
```

---

## Packets Containing SYN or ACK

```bash
tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"
```

---

# Output Options

## Quick Summary

```bash
tcpdump -q
```

---

## Show Ethernet Header

Displays MAC addresses.

```bash
tcpdump -e
```

---

## Display Payload as ASCII

Useful for viewing HTTP traffic.

```bash
tcpdump -A
```

---

## Display Payload in Hexadecimal

```bash
tcpdump -xx
```

---

## Display Payload in Hex + ASCII

```bash
tcpdump -X
```

---

# Common Practical Commands

## Read Capture with Numeric Output

```bash
tcpdump -r traffic.pcap -nn
```

---

## Read First 10 Packets

```bash
tcpdump -r traffic.pcap -c 10 -nn
```

---

## Count TCP Packets

```bash
tcpdump -r traffic.pcap tcp -nn | wc -l
```

---

## Show DNS Traffic

```bash
tcpdump -r traffic.pcap port 53 -nn
```

---

## Show ICMP Traffic

```bash
tcpdump -r traffic.pcap icmp -nn
```

---

## Show HTTPS Traffic

```bash
tcpdump -r traffic.pcap tcp and port 443 -nn
```

---

## Display HTTP Payload (ASCII)

```bash
tcpdump -r traffic.pcap tcp and port 80 -A -nn
```

---

## Display HTTP Payload (Hex + ASCII)

```bash
tcpdump -r traffic.pcap tcp and port 80 -X -nn
```

---

## Display Ethernet Headers

```bash
tcpdump -r traffic.pcap arp -e -nn
```

---

# Most Used Commands

```bash
sudo tcpdump

sudo tcpdump -i eth0

sudo tcpdump -i any

sudo tcpdump -c 20

sudo tcpdump -w capture.pcap

tcpdump -r capture.pcap

tcpdump -nn

tcpdump host <IP>

tcpdump port 80

tcpdump tcp

tcpdump udp

tcpdump icmp

tcpdump arp

tcpdump tcp and port 80

tcpdump -A

tcpdump -X
```
