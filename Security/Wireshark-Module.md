# Wireshark Module — SOC Analyst Learning Path

**Status:** Planned next module
**Goal:** Learn practical Wireshark packet capture and analysis for entry-level SOC investigations.

## Source playlist

[Wireshark Complete Training Playlist](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX)

The playlist contains many advanced network-engineering videos. Watch the selected videos below; do not try to complete all 70 videos now.

## Required video path

Each link opens the correct video position inside the playlist.

### Foundation

- [ ] [Video 1 — Wireshark Tutorial for Beginners: Capture Network Traffic](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=1) — 52:36
- [ ] [Video 2 — Wireshark Tutorial for Beginners: Part 2](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=2) — 50:44
- [ ] [Video 27 — Wireshark Tutorial for Beginners: Live Demo](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=27) — 57:47
- [ ] [Video 28 — Wireshark Basic to Advanced: Part 1](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=28) — 24:46
- [ ] [Video 29 — Wireshark Basic to Advanced: Part 2](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=29) — 28:02
- [ ] [Video 33 — Wireshark Basic to Advanced: Part 3](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=33) — 24:03

### SOC packet analysis

- [ ] [Video 36 — TCP and UDP Protocol Analysis Using Wireshark](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=36) — 45:07
- [ ] [Video 37 — TCP and UDP Protocol Analysis: Day 4 Part 2](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=37) — 1:04:25
- [ ] [Video 48 — Traceroute and ICMP Analysis: Part 1](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=48) — 36:30
- [ ] [Video 49 — Traceroute and ICMP Analysis: Part 2](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=49) — 35:55
- [ ] [Video 69 — Wireshark Beginners to Advanced Training (2026)](https://www.youtube.com/playlist?list=PL_o0Qzu-8MKhg6co37kssx6lRdQ4o1YpX&index=69) — 1:07:31

## Required practical skills

- [ ] Select the correct capture interface.
- [ ] Start and stop a packet capture.
- [ ] Identify source and destination IP addresses.
- [ ] Identify source and destination ports.
- [ ] Understand TCP: SYN, SYN/ACK, ACK, FIN and RST.
- [ ] Analyse DNS, TCP, UDP, HTTP/HTTPS and ICMP traffic.
- [ ] Use display filters.
- [ ] Follow a TCP stream.
- [ ] Identify suspicious traffic and write a SOC conclusion.
- [ ] Save a `.pcapng` file as evidence.

## Filters to practise

```text
dns
tcp
udp
http
icmp
arp
ip.addr == YOUR_IP
tcp.port == 443
tcp.flags.syn == 1
tcp.flags.reset == 1
dns.qry.name
```

## Completion standard

After completing this module, Arun should be able to open a packet capture, filter traffic, explain a TCP connection, identify suspicious indicators, and write a short investigation report.

## Advanced videos — watch later

OSPF, BGP, VRF, IPSec VPN, TACACS/RADIUS, OpenSSL deep dives and packet-level TAC training are useful for network engineering but are not required for the first SOC Analyst foundation.
