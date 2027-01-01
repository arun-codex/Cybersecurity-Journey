# Lab 2 — Matching a DNS query and response

[Wireshark module](../../../Security/Wireshark-Module.md) · [Previous lab — ICMP](../Lab-01-ICMP/README.md) · [Next lab — TCP handshake](../Lab-03-TCP-Handshake/README.md)

**Day 12 · 31 December 2026**  
[Download the sanitized DNS capture](Lab-02-DNS.pcapng) and open it in Wireshark.

## What did the client ask for?

I matched a query for the IPv4 addresses of `example.com` with its reply. An A record holds an IPv4 address. An AAAA record holds an IPv6 address.

| Filter | What to inspect |
|---|---|
| `dns.flags.response == 0` | The question and client source port |
| `dns.flags.response == 1 && dns.a` | The response containing IPv4 addresses |
| `dns.id == 0xebc4` | Both packets in this exchange |

## Evidence

| Field | Query | Response |
|---|---|---|
| Shared frame | 1 | 2 |
| Original frame | 663 | 676 |
| Source | 192.0.2.10 | 1.1.1.1 |
| Destination | 1.1.1.1 | 192.0.2.10 |
| UDP source port | 52395 | 53 |
| UDP destination port | 53 | 52395 |
| Transaction ID | `0xebc4` | `0xebc4` |

In frame 2, expand **Domain Name System → Answers**. The resolver returned two A records, `172.66.147.243` and `104.20.23.154`, about **44.6 ms** after the query. The matching ID, question and reversed endpoints link the two packets.

## Review and SOC conclusion

- **Why port 52395?** The operating system chose a temporary client port for this exchange. The resolver listens on UDP port 53 and sends the answer back to 52395. This tells us nothing about whether local port 53 was busy.
- **Why check DNS?** A SOC analyst can identify which device looked up a suspicious domain, then check connection logs and the process that made the request.
- **What can I conclude?** The lookup succeeded. A lookup alone cannot prove a website visit or infection. In the original capture, no later IPv4 packet went directly to either returned address. The two-frame extract only shows the lookup.

## About the shared file

These two frames come from the same capture as Lab 1. The client uses a documentation address and the MAC addresses were replaced. The resolver, domain, answers, ports and transaction ID were preserved. Capture metadata was removed and timestamps start at zero.
