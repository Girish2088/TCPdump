# Capture All Traffic

## Goal

I wanted to see what my computer was actually sending and receiving on the network without applying any filters.

Instead of capturing only DNS or HTTP traffic, this captures **everything**.

---

## Command Used

```bash
sudo tcpdump
```

---

## Steps

1. Open Terminal.
2. Start TCPDump.

```bash
sudo tcpdump
```

3. Generate some network traffic.

For example:

- Open Google
- Open YouTube
- Ping a website

4. Stop the capture using:

```
Ctrl + C
```

---

## What I Saw

Even without any filters, packets immediately started appearing.

Some of the protocols I observed were:

- DNS
- ICMP
- UDP
- IPv4
- IPv6
- Reverse DNS (PTR)

At the end of the capture:

```
59 packets captured
```

---

## Why So Many Packets?

Even when I'm not actively browsing, my computer is constantly communicating.

For example:

- Browser requests
- DNS lookups
- Background applications
- Network services

So TCPDump immediately starts showing packets.

---

## What Happened?

```
Internet
      │
      ▼
Network Interface
      │
      ├────► TCPDump
      │
      ▼
Operating System
```

TCPDump simply **copies the packets** and displays them.

It does **not** stop or modify the traffic.

---



## What I Learned

- `tcpdump` starts capturing immediately.
- Without filters, it captures all visible traffic on the selected interface.
- Different protocols can appear together in a single capture.
- Press `Ctrl + C` to stop capturing and view the capture summary.

---

## Interview Question

### What happens when you run `sudo tcpdump` without any filters?

It captures all packets on the selected (or default) network interface until the capture is stopped.
