

# Basic Syntax

```bash
tcpdump [options] [filter]
```

Example:

```bash
sudo tcpdump -i eth0
```

---

# Starting a Capture

### Capture on Default Interface

```bash
sudo tcpdump
```

Starts capturing packets on the default network interface.

### Capture on a Specific Interface

```bash
sudo tcpdump -i ens5
```

Capture on all interfaces:

```bash
sudo tcpdump -i any
```

---

# Limiting Packet Capture

Capture only a specific number of packets.

```bash
sudo tcpdump -c 10
```

Example:

```bash
sudo tcpdump -i ens5 -c 20
```

---

# Saving & Reading Captures

### Save Capture

```bash
sudo tcpdump -w traffic.pcap
```

### Read Capture

```bash
tcpdump -r traffic.pcap
```

---

# Numeric Output

Disable hostname resolution.

```bash
tcpdump -n
```

Disable hostname and port resolution.

```bash
tcpdump -nn
```

Example:

```bash
tcpdump -r traffic.pcap -nn
```

---

# Host Filters

Any traffic involving a host:

```bash
tcpdump host 192.168.1.10
```

Source host:

```bash
tcpdump src host 192.168.1.10
```

Destination host:

```bash
tcpdump dst host 192.168.1.10
```

---

# Port Filters

Any traffic on a port:

```bash
tcpdump port 80
```

Source port:

```bash
tcpdump src port 443
```

Destination port:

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

Large packets:

```bash
tcpdump greater 1000
```

Small packets:

```bash
tcpdump less 200
```

Example:

```bash
tcpdump tcp and greater 1500
```

---

# TCP Flag Filters

Only SYN packets:

```bash
tcpdump "tcp[tcpflags] == tcp-syn"
```

Contains SYN:

```bash
tcpdump "tcp[tcpflags] & tcp-syn != 0"
```

Contains SYN or ACK:

```bash
tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"
```

---

# Output Options

Quick summary:

```bash
tcpdump -q
```

Show Ethernet (MAC) header:

```bash
tcpdump -e
```

Display packet payload as ASCII:

```bash
tcpdump -A
```

Display payload in hexadecimal:

```bash
tcpdump -xx
```

Display hexadecimal + ASCII:

```bash
tcpdump -X
```

---

# Practical Examples

Read capture with numeric output:

```bash
tcpdump -r traffic.pcap -nn
```

Read first 10 packets:

```bash
tcpdump -r traffic.pcap -c 10 -nn
```

Count TCP packets:

```bash
tcpdump -r traffic.pcap tcp -nn | wc -l
```

Show DNS traffic:

```bash
tcpdump -r traffic.pcap port 53 -nn
```

Show ICMP traffic:

```bash
tcpdump -r traffic.pcap icmp -nn
```

Show HTTPS traffic:

```bash
tcpdump -r traffic.pcap tcp and port 443 -nn
```

Display HTTP payload (ASCII):

```bash
tcpdump -r traffic.pcap tcp and port 80 -A -nn
```

Display HTTP payload (Hex + ASCII):

```bash
tcpdump -r traffic.pcap tcp and port 80 -X -nn
```

Display Ethernet headers:

```bash
tcpdump -r traffic.pcap arp -e -nn
```

---

# Command Cheat Sheet

| Option | Purpose |
|---------|---------|
| `-i` | Capture on interface |
| `-r` | Read `.pcap` file |
| `-w` | Save capture |
| `-c` | Capture limited packets |
| `-n` | Disable hostname resolution |
| `-nn` | Disable hostname & port resolution |
| `host` | Filter by host |
| `port` | Filter by port |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `icmp` | ICMP packets |
| `arp` | ARP packets |
| `greater` | Packets larger than value |
| `less` | Packets smaller than value |
| `and` | Match both conditions |
| `or` | Match either condition |
| `not` | Exclude condition |
| `-q` | Quick output |
| `-e` | Show Ethernet header |
| `-A` | ASCII output |
| `-xx` | Hexadecimal output |
| `-X` | Hex + ASCII output |


- Use `-w` to save captures and `-r` to analyze them later.
- `-nn` is commonly used during analysis to prevent DNS and port name resolution.
- Combining filters and output options makes packet analysis faster and more effective.
