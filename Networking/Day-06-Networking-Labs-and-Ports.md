# Day 06 — Networking Labs & Common Ports/Protocols

**Status:** Completed — TryHackMe Intro to LAN, networking videos, packet exercises and final assessment completed
**Track:** SOC / Blue Team  
**Date logged:** 2026-12-11

## Completed Lab — TryHackMe: Intro to LAN

<https://tryhackme.com/room/introtolan>

**Platform:** TryHackMe  
**Module:** Network Fundamentals  
**Completion:** Confirmed by learner on 2026-12-11

### What I learned

#### 1. LAN topologies and network devices

- **LAN (Local Area Network):** connects devices within a limited geographic area, such as a home, office or campus.
- **Star topology:** devices connect through a central switch or hub. It is common, scalable and relatively easy to troubleshoot, but requires more cabling and central equipment. A central-device failure can disrupt the network.
- **Bus topology:** devices share a common communication backbone. It is comparatively inexpensive to deploy, but the shared medium can become a bottleneck and a backbone fault can affect the network.
- **Ring topology:** devices form a loop. A cable or device failure can disrupt communication in a basic single-ring design.
- **Switch:** connects devices inside a LAN and forwards Ethernet frames toward the appropriate port using its MAC address table. This is more efficient than a hub, which repeats traffic across ports.
- **Router:** connects different IP networks and forwards packets between them using routing.

#### 2. Subnetting fundamentals

- **Subnetting** divides a larger IP network into smaller logical networks.
- An IPv4 address and IPv4 subnet mask each contain **32 bits**, commonly written as four 8-bit octets.
- Each decimal octet ranges from **0 to 255**.
- **Network address:** identifies the network/subnet.
- **Host address:** identifies an interface/device within that subnet.
- **Default gateway:** the local router address a host uses to reach destinations outside its own subnet.
- Subnetting helps organize address space, reduce unnecessary broadcast scope and separate network segments for administration and security.

#### 3. ARP — Address Resolution Protocol

- ARP resolves an IPv4 address to a MAC address on the local network.
- An **ARP Request** asks which device owns a target IPv4 address; it is normally broadcast on the local LAN.
- The matching device responds with an **ARP Reply** containing its MAC address.
- **IP address:** logical, Layer 3 identifier.
- **MAC address:** link-layer identifier used for local Ethernet delivery.
- ARP does not provide strong authentication, so forged ARP messages can enable ARP spoofing/poisoning and man-in-the-middle activity on a LAN.

#### 4. DHCP — Dynamic Host Configuration Protocol

DHCP automatically provides hosts with network configuration, such as an IP address, subnet mask, default gateway and DNS server.

The common DHCP allocation sequence is **DORA**:

1. **Discover** — client broadcasts to find DHCP servers.
2. **Offer** — server offers an address and configuration.
3. **Request** — client requests the offered address.
4. **ACK** — server acknowledges the lease.

### Security / SOC relevance

- Watch for unexpected IP-to-MAC mapping changes and suspicious ARP activity.
- Investigate unauthorized or unexpected DHCP servers and unusual DHCP lease behavior.
- Understand whether suspicious traffic is local-subnet traffic or routed traffic.
- Network segmentation can limit exposure between user, server, guest and management networks.
- Switches, routers, ARP and DHCP logs/telemetry provide useful context during LAN troubleshooting and incident triage.

### Completion evidence and limits

- [x] Learner-confirmed completion of the TryHackMe Intro to LAN room.
- [x] Documented the room's core topics: LAN topologies, switches/routers, subnetting, ARP and DHCP.
- [x] Watched the common-ports and protocols video: [CompTIA Network+ N10-009 — 1.4](https://www.youtube.com/watch?v=jX1pobYmZdE) (learner-confirmed on 2026-12-13).
- [x] Watched [Every Network Protocol Explained in 18 Minutes](https://www.youtube.com/watch?v=4I2AZ1by_sY) (learner-confirmed on 2026-12-13).
- [x] Demonstrated the DHCP DORA sequence in active recall: Discover, Offer, Request and ACK (learner-confirmed on 2026-12-13).
- [x] Completed the main Day 6 knowledge review through active recall: ARP, DHCP, DNS, gateway behavior and common ports (learner-confirmed on 2026-12-13).
- [x] Completed the final Day 6 assessment on 2026-12-13: 6/8 independent first attempts; 8/8 after correction and explanation. Review points: ARP spoofing terminology and HTTPS uses port 443.
- [ ] Record a separate knowledge-check score.
- [x] Captured and inspected ARP traffic on `wlan0`; saved evidence as `Lab/day6-arp-capture.pcapng` (learner-confirmed on 2026-12-13).
- [x] Captured and inspected DHCP traffic on `wlan0`; saved evidence as `Lab/day6-dhcp-capture.pcapng` (learner-confirmed on 2026-12-13).
- [ ] Complete/review common-ports practice with active recall.

No score, flag value or independent practical result is claimed here because none was supplied.

## Common Ports & Protocols Reference

| Port | Service | Purpose |
| --- | --- | --- |
| 21 | FTP | File Transfer Protocol |
| 22 | SSH | Secure Shell (remote login) |
| 23 | Telnet | Unencrypted remote login |
| 25 | SMTP | Email routing |
| 53 | DNS | Domain Name System |
| 80 | HTTP | Unencrypted web traffic |
| 443 | HTTPS | Encrypted web traffic (TLS) |

## ARP practical evidence

The active route uses `wlan0`:

```text
default via 192.168.1.1 dev wlan0 src 192.168.1.8
```

Capturing on `eth0` produced no packets because it is not the active interface. Capturing on `wlan0` produced repeated request/reply pairs:

```text
ARP, Request who-has 192.168.1.8 tell 192.168.1.1
ARP, Reply 192.168.1.8 is-at d0:c6:37:9d:b6:0b
```

The capture produced 10 packets with zero drops and was saved at `Lab/day6-arp-capture.pcapng` (1.6 MB).

## DHCP practical evidence

Wireshark was filtered with `dhcp || bootp` on `wlan0`. The capture showed a DHCP Request from `0.0.0.0` to `255.255.255.255`, followed by a DHCP ACK from `192.168.1.1` to `192.168.1.8`. This represents a lease request/renewal exchange; the full Discover and Offer were not visible in this capture.

The capture was saved at `Lab/day6-dhcp-capture.pcapng` (724.4 KB).

The socket check also confirmed the DHCP endpoints:

```text
192.168.1.8%wlan0:68  192.168.1.1:67  users:(("NetworkManager",pid=1052,...))
```

This confirms the client uses UDP port 68 and the DHCP server uses UDP port 67.

## Learning Resources

- [TryHackMe — Intro to LAN](https://tryhackme.com/room/introtolan)
- [Common Ports - CompTIA Network+ N10-009 - 1.4](https://www.youtube.com/watch?v=jX1pobYmZdE)
- [Every Network Protocol Explained in 18 Minutes](https://www.youtube.com/watch?v=4I2AZ1by_sY)

## Next steps

1. Practise identifying services from port numbers using active recall.
2. Capture a DHCP lease sequence and ARP request/reply in Wireshark.
3. Continue to the OSI Model room and connect LAN concepts to Layers 2 and 3.
