# Lab 3 — Did the TCP handshake complete?

[All Wireshark labs](../README.md) · [Previous — DNS](../Lab-02-DNS/README.md) · [Next — FIN and RST](../Lab-04-TCP-Termination/README.md)

**Day 12 · 1 January 2027**  
[Open the three-packet capture](Lab-03-Handshake.pcapng)

The client sent a SYN from port 37000 to port 443. The server replied with SYN, ACK and the client acknowledged the server’s SYN. **The TCP handshake completed in about 35.55 ms.**

## How to reproduce the finding

1. Filter for the first connection request with `tcp.flags.syn == 1 && tcp.flags.ack == 0`. This hides the two replies.
2. Replace the filter with `tcp.port == 37000` to see all three packets in the shared file. In the original capture I used `tcp.stream == 8`. Wireshark assigns stream indexes within each file.
3. Expand **Transmission Control Protocol → Flags**. I initially read the IPv4 “Don’t fragment” flag. The TCP field in the first frame reads `0x002 (SYN)`.

## Packet evidence

| Shared / original frame | Ports | TCP flags | Raw SEQ | Raw ACK | Relative SEQ / ACK |
|---|---|---|---:|---:|---|
| 1 / 532 | 37000 → 443 | SYN | 1622013767 | 0 | 0 / — |
| 2 / 539 | 443 → 37000 | SYN, ACK | 3708175904 | 1622013768 | 0 / 1 |
| 3 / 540 | 37000 → 443 | ACK | 1622013768 | 3708175905 | 1 / 1 |

A sequence number tracks a position in the sender’s byte stream. An acknowledgment tells the peer which sequence number to send next. In frame 1 the ACK flag is clear, so the raw zero has no acknowledgment meaning.

Each side chooses its own starting number. The server’s SYN, ACK does two jobs in frame 2. It acknowledges the client’s SYN with `1622013767 + 1` and announces the server’s starting number. The client confirms that number with `3708175904 + 1`. Each SYN uses one sequence number. A pure ACK uses none.

## SOC conclusion

The three frames show a TCP connection to port 443. To verify a successful web request, I would look for the TLS exchange and application or browser logs. If many SYNs appear without replies, I would check the capture location, packet loss, firewall logs and the distribution of source and destination addresses before deciding whether to investigate scanning or a SYN flood.
