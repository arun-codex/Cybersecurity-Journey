# Day 06 — Networking Labs & Common Ports/Protocols

**Status:** In progress — TryHackMe Intro to LAN completed; common-ports practice remains  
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
- [ ] Record a separate knowledge-check score.
- [ ] Add hands-on packet evidence (for example, inspect ARP and DHCP traffic in Wireshark).
- [ ] Complete/review the common ports and protocols practice listed below.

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

## Learning Resources

- [TryHackMe — Intro to LAN](https://tryhackme.com/room/introtolan)
- [Common Ports - CompTIA Network+ N10-009 - 1.4](https://www.youtube.com/watch?v=jX1pobYmZdE)
- [Every Network Protocol Explained in 18 Minutes](https://www.youtube.com/watch?v=4I2AZ1by_sY)

## Next steps

1. Finish the common-port review and practise identifying services from port numbers.
2. Capture a DHCP lease sequence and ARP request/reply in Wireshark.
3. Continue to the OSI Model room and connect LAN concepts to Layers 2 and 3.
