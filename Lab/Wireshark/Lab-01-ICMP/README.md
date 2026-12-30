# Lab 1 — Reading ping traffic in Wireshark

[Wireshark module](../../../Security/Wireshark-Module.md) · [Next lab — DNS](../Lab-02-DNS/README.md)

**Day 12 · 31 December 2026**  
[Download the sanitized ping capture](Lab-01-ICMP.pcapng) and open it in Wireshark.

## Did each ping get a reply?

I first picked an IPv4 ICMP message that reported an unreachable UDP port (type 3, code 3). The ping used IPv6. Checking the message type helped me separate the error from the ping exchange.

Apply this display filter to show ICMPv6 Echo Requests and Echo Replies.

```wireshark
icmpv6.type == 128 || icmpv6.type == 129
```

Expand **Internet Control Message Protocol v6**. Type 128 is a request and type 129 is a reply. Match the identifier, sequence number and reversed source and destination addresses. In this capture all four pairs use identifier `0x311b`.

| Sequence | Shared frames (request → reply) | Original frames | Round-trip time |
|---|---|---|---|
| 1 | 1 → 2 | 679 → 703 | 31.83 ms |
| 2 | 3 → 4 | 1146 → 1150 | 40.58 ms |
| 3 | 5 → 6 | 1456 → 1489 | 37.14 ms |
| 4 | 7 → 8 | 1745 → 1762 | 23.93 ms |

## Finding

I counted eight packets. Breaking them down gives **four requests and four matching replies**. The remote host replied to every ping in this sample. A SOC analyst can use this to check reachability during the capture. Testing a web service would require separate evidence.

## About the shared file

This extract contains only the eight Echo packets from the original 1,887-frame capture. The earlier IPv4 error is outside the extract. MAC and IPv6 addresses were replaced, ping payloads were zeroed, and capture metadata was removed. Timestamps start at zero and preserve relative timing to the nearest microsecond.
