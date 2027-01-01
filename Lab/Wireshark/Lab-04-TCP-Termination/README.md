# Lab 4 — Graceful TCP close or reset?

[All Wireshark labs](../README.md) · [Previous — TCP handshake](../Lab-03-TCP-Handshake/README.md) · [Wireshark module](../../../Security/Wireshark-Module.md)

**Day 12 · 1 January 2027**

The client ended two different conversations. In the first, each side acknowledged the other’s FIN. In the second, the client sent a reset during connection setup.

## Part 1 — Graceful close

[Open the FIN capture](Lab-04-FIN.pcapng) and apply `tcp.port == 45844`. Use `tcp.flags.fin == 1` to isolate the FINs, then clear that filter to see the final ACK.

| Shared / original frame | Ports | TCP flags | Raw SEQ | Raw ACK |
|---|---|---|---:|---:|
| 1 / 656 | 45844 → 443 | FIN, ACK | 3621859107 | 4191950172 |
| 2 / 658 | 443 → 45844 | FIN, ACK | 4191950172 | 3621859108 |
| 3 / 659 | 45844 → 443 | ACK | 3621859108 | 4191950173 |

The client sent the first FIN. The server acknowledged it and sent its own FIN in the same packet. That explains why the close took three packets. The final ACK confirms the server’s FIN. Each FIN advances the expected sequence number by one.

The extract begins at the close. Wireshark can show different relative numbers when the earlier handshake is missing. Compare the **raw** fields to the table.

## Part 2 — Client reset during setup

[Open the RST capture](Lab-04-RST.pcapng) and apply `tcp.port == 40574`. Use `tcp.flags.reset == 1` to isolate the reset. Check its source port to identify who sent it.

| Shared / original frame | Ports | TCP flags | Raw SEQ | Raw ACK |
|---|---|---|---:|---:|
| 1 / 1630 | 40574 → 443 | SYN | 2858611829 | 0 |
| 2 / 1713 | 443 → 40574 | SYN, ACK | 131774000 | 2858611830 |
| 3 / 1714 | 40574 → 443 | RST | 2858611830 | 0 |

**Reset review — 7/7.** I identified the client as the initiator, the destination port as 443, and the server’s reply in frame 1713. The client sent RST instead of the final ACK. The handshake remained incomplete and the connection attempt ended abruptly. These packets alone cannot establish an attack.

## SOC conclusion

The key evidence is who sent the reset and when. Here the server responded before the client aborted. I would check the initiating application’s logs and look for repeated attempts around the same time to investigate why. The capture cannot identify the process or its motive.
