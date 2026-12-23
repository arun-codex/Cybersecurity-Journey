# Nmap Module — Network Scanning Fundamentals

**Status:** Upcoming
**Prerequisite:** Complete the Wireshark module first.

## Learning goals

- Understand host discovery and port scanning.
- Identify open, closed and filtered ports.
- Detect running services and versions.
- Read Nmap output as SOC evidence.
- Scan only systems you own or are explicitly authorized to test.

## Planned commands

```bash
nmap <authorized-target>
nmap -sn <authorized-network>
nmap -sV <authorized-target>
nmap -O <authorized-target>
nmap -p 22,80,443 <authorized-target>
```

## Completion checklist

- [ ] Explain host discovery.
- [ ] Explain TCP and UDP ports.
- [ ] Run a safe scan against an authorized lab target.
- [ ] Identify open services and versions.
- [ ] Write a short scan summary.
- [ ] Complete the Nmap assessment.
