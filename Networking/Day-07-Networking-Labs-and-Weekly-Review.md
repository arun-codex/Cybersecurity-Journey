# Day 07 — Networking Labs & Week 1 Review

**Status:** Completed — Week 1 review and final assessment completed
**Date started:** 2026-12-13
**Track:** SOC / Blue Team

## Objectives

- Review OSI and TCP/IP models.
- Consolidate IP addressing, subnetting, ports and protocols.
- Revisit ARP, DHCP, DNS, switches, routers and gateways.
- Connect networking concepts to SOC investigation evidence.
- Complete a final Week 1 knowledge assessment.

## Planned review

- Active recall before checking notes.
- Explain the path of traffic on the local network and to an external network.
- Interpret basic packet-capture and socket evidence.
- Record mistakes and corrections accurately.

## Completion checklist

- [x] Complete the Week 1 review questions.
- [x] Revisit weak areas from earlier assessments.
- [x] Complete the final Week 1 assessment.
- [x] Document the assessment result and remaining gaps.

## Final Week 1 assessment

Completed on 2026-12-13 through active recall: **6/10 independent first attempts; 10/10 after correction and explanation**.

Topics reviewed:

- OSI Layers 2–4: frames/MAC, IP routing and TCP/UDP ports.
- `/24` subnetting, network/host/broadcast addresses and usable host count.
- Default gateway behavior.
- ARP, DHCP and DNS roles.
- Switch forwarding using MAC addresses.
- TCP versus UDP.
- TCP SYN scanning and interpreting RST replies from closed ports.

Review points corrected during assessment:

- The subnet mask defines the network/host boundary; it is not itself the host address.
- `192.168.1.0/24` has usable hosts `192.168.1.1–192.168.1.254` and broadcast `192.168.1.255`.
- Sequential SYNs followed by RST replies can indicate a TCP SYN port scan.

## Next task

Begin the active-recall review with OSI/TCP-IP mapping, then move through subnetting, ARP/DHCP/DNS and common ports.
