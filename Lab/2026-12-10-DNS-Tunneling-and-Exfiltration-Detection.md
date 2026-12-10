# DNS Tunneling & Exfiltration Detection Lab (2026-12-10)

## Objective
Identify DNS tunneling and data exfiltration indicators using packet-level inspection (`tshark`/Wireshark) and log-based detection rules.

## 1. Why Attackers Abuse DNS
DNS (UDP/TCP 53) is rarely blocked at egress firewalls. Tools such as `dnscat2`, `iodine`, and `dnsx` encode command-and-control (C2) traffic or stolen data inside subdomain labels (e.g., `4a6f686e2d446f65.c2.example.com`) and `TXT`/`NULL`/`CNAME` responses.

## 2. Key Detection Indicators
- **High subdomain entropy / length:** Subdomain labels > 40–50 characters with base32/base64/hex patterns.
- **Unusual record types:** Spikes in `TXT` (type 16), `NULL` (type 10), or `MX` queries from standard workstations.
- **High NXDOMAIN ratio:** Failed lookups from DGA (Domain Generation Algorithms) or misconfigured C2 channels.
- **Query volume anomalies:** Single endpoint sending thousands of unique subdomains to one parent domain.

## 3. Hands-On Triage with `tshark` & Wireshark

### Wireshark Display Filters
```text
# Filter all DNS queries for TXT or NULL records
dns.qry.type == 16 || dns.qry.type == 10

# Filter long DNS query names (> 50 chars)
dns.qry.name.len > 50

# Filter NXDOMAIN responses (rcode 3)
dns.flags.rcode == 3
```

### `tshark` Top Queried Domains & Long Subdomains
```bash
# Extract DNS query names and lengths from a capture
tshark -r capture.pcap -Y "dns.flags.response == 0" -T fields -e ip.src -e dns.qry.name | awk '{ if (length($2) > 50) print $1, length($2), $2 }'
```

## 4. Example Detection Logic (Splunk SPL)
```spl
index=dns sourcetype=stream:dns
| eval query_len=len(query)
| where query_len > 50 OR record_type IN ("TXT", "NULL")
| stats count dc(query) as unique_subdomains by src_ip, domain
| where unique_subdomains > 50
| sort - unique_subdomains
```

## Key Takeaways for SOC Analysts
1. Legitimate CDNs and cloud services (e.g., `amazonaws.com`, `akadns.net`) can produce long domains—always baseline and allowlist known-good parent domains.
2. Focus on **unique subdomain count per parent domain** (`dc(query)`) rather than raw query count alone; normal apps repeat the same hostname, whereas DNS tunnels generate unique encoded labels.
