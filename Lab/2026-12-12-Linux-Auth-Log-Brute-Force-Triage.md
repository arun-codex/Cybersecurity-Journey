# Linux Auth Log Triage: SSH Brute-Force & Sudo Abuse (2026-12-12)

## Objective
Analyze `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL/CentOS) to detect SSH brute-force campaigns, identify successful compromises, and audit `sudo` privilege escalation.

## 1. High-Signal Log Patterns

| Event | Log Pattern | SOC Relevance |
| :--- | :--- | :--- |
| **Failed SSH Password** | `Failed password for` | Brute-force / password spraying |
| **Invalid Username** | `Invalid user` | User enumeration / automated scanners |
| **Successful SSH Login** | `Accepted password` / `Accepted publickey` | Verify if preceded by failed attempts |
| **Sudo Execution** | `sudo:.*COMMAND=` | Post-compromise privilege escalation |

## 2. Quick CLI Triage Commands

### Top Offending Source IPs (Failed SSH)
```bash
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head -n 10
```

### Most Targeted Usernames
```bash
grep "Failed password" /var/log/auth.log | sed -E 's/.*for (invalid user )?([^ ]+) from.*/\2/' | sort | uniq -c | sort -nr | head -n 10
```

### Check for Successful Logins & Sudo Commands
```bash
# Successful SSH logins
grep -E "Accepted (password|publickey)" /var/log/auth.log

# Recent sudo commands
grep "sudo:" /var/log/auth.log | grep "COMMAND=" | tail -n 20
```

## Key Takeaways for SOC Analysts
1. **Correlate Failures with Successes:** A burst of `Failed password` events from an IP followed by `Accepted password` from the same IP is a high-confidence compromise indicator.
2. **Watch `Invalid user` Spikes:** Automated bots frequently probe `admin`, `test`, `ubuntu`, and `postgres`—blocking or rate-limiting these with `fail2ban` reduces noise.
3. **Audit `sudo` After Login:** Always check what commands were run via `sudo` immediately after an anomalous SSH login.
