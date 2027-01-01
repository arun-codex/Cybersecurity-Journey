# Wireshark Module — SOC Analyst Learning Path

**Status:** In progress — 2 of 11 selected videos watched · [4 labs documented](../Lab/Wireshark/README.md)

**Goal:** Learn practical Wireshark packet capture and analysis for entry-level SOC investigations.

## Source playlist

[Wireshark Complete Training Playlist](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX)

The playlist contains 70 videos. Watch the selected videos below; do not try to complete all 70 videos now.

## Required video path

These are **direct links to the individual videos** from the playlist.

### Foundation

- [x] [Video 1 — Wireshark Tutorial for Beginners: Capture Network Traffic](https://www.youtube.com/watch?v=byL8VMEMC0M) — 52:36
- [x] [Video 2 — Wireshark Tutorial for Beginners: Part 2](https://www.youtube.com/watch?v=lSLA7IUuja0) — 50:44
- [ ] [Video 27 — Wireshark Tutorial for Beginners With Live Demo](https://www.youtube.com/watch?v=8I3bazzp3Xw) — 57:47
- [ ] [Video 28 — Wireshark Basic to Advanced: Part 1](https://www.youtube.com/watch?v=JmsojC66XhM) — 24:46
- [ ] [Video 29 — Wireshark Basic to Advanced: Part 2](https://www.youtube.com/watch?v=RS8mcsb2Qu0) — 28:02
- [ ] [Video 33 — Wireshark Basic to Advanced: Part 3](https://www.youtube.com/watch?v=ZVhhbniZpQk) — 24:03

### SOC packet analysis

- [ ] [Video 37 — TCP and UDP Protocol Analysis Using Wireshark](https://www.youtube.com/watch?v=EYjnCWLGqEI) — 45:07
- [ ] [Video 38 — TCP and UDP Protocol Analysis: Day 4 Part 2](https://www.youtube.com/watch?v=onCdv2_EDS0) — 1:04:25
- [ ] [Video 49 — Traceroute and ICMP Analysis: Part 1](https://www.youtube.com/watch?v=1QOn2-k39iU) — 36:30
- [ ] [Video 50 — Traceroute and ICMP Analysis: Part 2](https://www.youtube.com/watch?v=s8N_j9usvEM) — 35:55
- [ ] [Video 70 — Wireshark Beginners to Advanced Training (2026)](https://www.youtube.com/watch?v=Y2tJWy_s72Q) — 1:07:31

## Day 12 labs

Open the notes for the investigation steps, results and corrections. The captures are sanitized extracts from one session. Each file starts at frame 1.

| Lab | Notes | Capture |
|---|---|---|
| 1 | [ICMPv6 ping and error messages](../Lab/Wireshark/Lab-01-ICMP/README.md) | [8 packets](../Lab/Wireshark/Lab-01-ICMP/Lab-01-ICMP.pcapng) |
| 2 | [DNS queries, replies and client ports](../Lab/Wireshark/Lab-02-DNS/README.md) | [2 packets](../Lab/Wireshark/Lab-02-DNS/Lab-02-DNS.pcapng) |
| 3 | [TCP three-way handshake](../Lab/Wireshark/Lab-03-TCP-Handshake/README.md) | [3 packets](../Lab/Wireshark/Lab-03-TCP-Handshake/Lab-03-Handshake.pcapng) |
| 4 | [Graceful close and client reset](../Lab/Wireshark/Lab-04-TCP-Termination/README.md) | [FIN · 3 packets](../Lab/Wireshark/Lab-04-TCP-Termination/Lab-04-FIN.pcapng) · [RST · 3 packets](../Lab/Wireshark/Lab-04-TCP-Termination/Lab-04-RST.pcapng) |

**Next practical** — Lab 5, TCP retransmissions and duplicate ACKs. Then practise UDP, HTTP/HTTPS and a short SOC investigation report.

## Required practical skills

- [x] Select the correct capture interface.
- [x] Start and stop a packet capture.
- [x] Identify source and destination IP addresses.
- [x] Identify source and destination ports.
- [x] Identify SYN, SYN/ACK, ACK, FIN and RST in TCP conversations.
- [ ] Analyse DNS, TCP, UDP, HTTP/HTTPS and ICMP traffic.
- [x] Use display filters.
- [ ] Follow a TCP stream.
- [ ] Identify suspicious traffic and write a SOC conclusion.
- [x] Save a pcapng file as evidence.

## Filters to practise

    dns
    tcp
    udp
    http
    icmp
    arp
    ip.addr == YOUR_IP
    tcp.port == 443
    tcp.flags.syn == 1
    tcp.flags.fin == 1
    tcp.flags.reset == 1
    dns.qry.name

## Completion standard

After completing this module, Arun should be able to open a packet capture, filter traffic, explain a TCP connection, identify suspicious indicators, and write a short investigation report.

## Advanced videos — watch later

OSPF, BGP, VRF, IPSec VPN, TACACS/RADIUS, OpenSSL deep dives and packet-level TAC training are useful for network engineering but are not required for the first SOC Analyst foundation.
