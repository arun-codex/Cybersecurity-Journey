# Current Cybersecurity Lab Environment

**Last updated:** 6 December 2026  
**Purpose:** Record the currently documented learning environment. Values below are from the latest available setup notes and should be re-checked before troubleshooting or running commands.

## Primary Linux lab

- Kali Linux with Xfce is the latest documented bare-metal security-learning environment.
- Last recorded kernel: `7.2.15+kali-amd64`.
- Last recorded memory: approximately 15 GiB.
- Last recorded root filesystem: approximately 110 GB total, with around 86 GB free at the time of the check.
- The HDD volume labeled `CyberLab` was mounted at `/mnt/cyberlab`.
- Recorded supplementary groups include `dialout`, `wireshark`, and `ollama`.

Arch Linux XFCE/LTS was also installed and tested during OS experiments. Do not assume Kali is the only installed or bootable OS without checking the machine.

## Windows / virtual lab

- WSL2 with Ubuntu 24.04.
- Docker-based OWASP Juice Shop for web application security practice.
- Tailscale used for remote lab access in an IT-approved setup.

## Learning platforms and direction

- TryHackMe beginner SOC rooms.
- HTB Academy.
- Primary career direction: SOC Analyst / Blue Team.
- Core roadmap: networking, Linux, Windows/Sysmon, Wireshark, Nmap, SIEM, incident response and Python for security.

## Operational and evidence discipline

1. Practise only on localhost, owned systems/VMs, or explicitly authorized targets.
2. Record commands, target scope, timestamp and relevant output for hands-on work.
3. Separate observations from interpretations and unverified assumptions.
4. Sanitize credentials, tokens, personal device identifiers and sensitive network details before publishing.
5. Treat OS versions, kernel versions, mounts, free-space figures and group membership as point-in-time observations.

## Current study checkpoint

The active course checkpoint is Month 1, Week 1, Day 5: IPv4 addressing and subnetting. Five of nine playlist episodes are confirmed complete. The remaining episodes and independent subnetting exercises are still pending. See [Day 05 notes](../Networking/Day-05-IP-Addressing-and-Subnetting.md).
