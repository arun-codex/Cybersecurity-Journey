# Wireshark Lab: TCP 3-Way Handshake & RST Analysis (2026-12-07)

## Objective
Capture and analyze normal TCP connection establishment (3-way handshake), graceful teardown (`FIN`), and abnormal/scan-induced resets (`RST`) using `tcpdump` and Wireshark display filters.

## 1. Packet Capture Setup
Capture traffic on the loopback or primary interface while generating a test connection:
```bash
# Terminal 1: Capture TCP traffic on port 8080
sudo tcpdump -i lo -w tcp_lab.pcap "tcp port 8080"

# Terminal 2: Start a temporary local listener, then connect
python3 -m http.server 8080 &
curl -I http://127.0.0.1:8080
```
Stop `tcpdump` with `Ctrl+C` and open `tcp_lab.pcap` in Wireshark (or inspect with `tshark`).

## 2. Wireshark Display Filters

| Scenario | Display Filter | What to Observe |
| :--- | :--- | :--- |
| **Full 3-Way Handshake** | `tcp.flags.syn == 1 \|\| (tcp.flags.ack == 1 && tcp.seq == 1)` | `SYN` → `SYN, ACK` → `ACK` |
| **SYN Scan / Half-Open** | `tcp.flags.syn == 1 && tcp.flags.ack == 0` | High volume of `SYN` packets without completed `ACK` |
| **Connection Reset** | `tcp.flags.reset == 1` | Immediate `RST` or `RST, ACK` indicating closed port or firewall drop |
| **Graceful Teardown** | `tcp.flags.fin == 1` | Normal `FIN, ACK` exchange |

## 3. Quick CLI Triage with `tshark`
```bash
# Print TCP flags for each packet in the capture
tshark -r tcp_lab.pcap -T fields -e frame.number -e ip.src -e ip.dst -e tcp.srcport -e tcp.dstport -e tcp.flags.str
```

## Key Takeaways for SOC Analysts
1. **Closed Port vs. Filtered Port:** A `SYN` followed by `RST, ACK` means the host is reachable and the port is closed; no response (retransmissions) usually indicates a firewall `DROP`.
2. **Port Scan Signature:** One source IP sending `SYN` packets to many sequential destination ports with `RST, ACK` replies is a classic Nmap `-sS` (SYN scan) indicator.
3. **Relative Sequence Numbers:** Wireshark normalizes `Seq=0` by default; disable *Relative sequence numbers* in TCP preferences when correlating raw packet logs across tools.
