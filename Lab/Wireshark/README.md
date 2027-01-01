# Wireshark labs

[Course overview](../../README.md) · [Wireshark module and videos](../../Security/Wireshark-Module.md)

**Day 12 · In progress**  
Four investigations use five short packet captures. Open a lab for the filters, field values and conclusions. To repeat it, download the linked PCAPNG file and open it in Wireshark.

| Lab | Question | Evidence | Capture |
|---|---|---|---|
| [1 · ICMPv6](Lab-01-ICMP/README.md) | Did each ping get a reply? | Four requests and four replies | [Ping](Lab-01-ICMP/Lab-01-ICMP.pcapng) |
| [2 · DNS](Lab-02-DNS/README.md) | What addresses did the resolver return? | Two A records in one reply | [DNS](Lab-02-DNS/Lab-02-DNS.pcapng) |
| [3 · TCP handshake](Lab-03-TCP-Handshake/README.md) | Did the client establish a connection? | SYN → SYN, ACK → ACK | [Handshake](Lab-03-TCP-Handshake/Lab-03-Handshake.pcapng) |
| [4 · TCP termination](Lab-04-TCP-Termination/README.md) | Which side closed or reset the connection? | Client initiated the close and reset a separate attempt | [FIN](Lab-04-TCP-Termination/Lab-04-FIN.pcapng) · [RST](Lab-04-TCP-Termination/Lab-04-RST.pcapng) |

## How to compare the TCP captures

Compare the third packet in the handshake and reset files. Both conversations start with SYN and SYN, ACK. The third packet tells the two outcomes apart. Then open the FIN file and check how each side acknowledges the other’s FIN.

## About the evidence

These extracts come from one 1,887-frame capture. Each shared file starts at frame 1 and time zero. The notes map the frames back to the original. The TCP extracts preserve ports, raw sequence and acknowledgment numbers, flags and relative timing to microsecond precision. They contain no application payload. MAC and IP addresses were replaced, TCP timestamps were removed and checksums were recalculated.

## Next practical

**Lab 5 — Retransmissions and duplicate ACKs.** Look for repeated sequence ranges and check what the receiver acknowledged before drawing conclusions about packet loss.
