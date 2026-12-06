# Common Ports & Protocols — SOC / Blue Team Lab (2026-12-06)

## Objective
Verify active listening ports, map services to standard TCP/UDP port numbers, and practice filtering protocol traffic in Wireshark and `ss`/`nmap` from a Blue Team perspective.

## Essential Ports & Protocols Reference

| Port | Protocol | Service | SOC / Blue Team Relevance |
| :--- | :--- | :--- | :--- |
| **22** | TCP | SSH | Brute-force attempts, unauthorized key logins, lateral movement |
| **53** | UDP/TCP | DNS | DNS tunneling, C2 beaconing, anomalous TXT/NXDOMAIN spikes |
| **80 / 443** | TCP | HTTP / HTTPS | Web exploit payloads, suspicious User-Agents, TLS JA3/SNI inspection |
| **389 / 636** | TCP | LDAP / LDAPS | Active Directory enumeration, credential spraying |
| **445** | TCP | SMB | Lateral movement, ransomware propagation, PsExec/admin shares |
| **3389** | TCP | RDP | External brute-force, unauthorized remote access |

## Hands-On Lab Commands

### 1. Inspect Local Listening Sockets (`ss`)
```bash
# List all listening TCP and UDP sockets with process names
sudo ss -tulnp
```
**What to look for:** Unexpected listeners on high ephemeral ports or services bound to `0.0.0.0` instead of `127.0.0.1`.

### 2. Localhost Service & Banner Verification (`nmap`)
```bash
# Fast SYN scan of top 100 ports with service version detection
sudo nmap -sS -sV --top-ports 100 127.0.0.1
```

### 3. Wireshark Display Filters for Triage
- **DNS queries & responses:** `dns`
- **HTTP traffic:** `http.request || http.response`
- **TCP SYN packets (connection initiation / port scans):** `tcp.flags.syn == 1 && tcp.flags.ack == 0`
- **SMB traffic:** `smb || smb2`

## Key Takeaways for SOC Analysts
1. Always correlate **port number** with **actual application protocol** (attackers frequently run C2 or SSH on port 443).
2. Baseline normal listening ports on endpoints so new listeners stand out immediately during triage.
3. Combine host-level telemetry (`ss -tulnp`) with network-level visibility (Wireshark/Zeek) to confirm whether a connection was merely attempted (`SYN`) or established (`SYN-ACK`).
