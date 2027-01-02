# SOC Analyst L1 — Interview Preparation

A living record of interview practice, organized by topic. The objective is to explain concepts clearly, investigate evidence, and communicate decisions in simple English. Practice is separate from completed hands-on lab evidence.

## Practice method

**Study scope:** Base each session on the previous day's actual, verified course study. If no study was recorded yesterday, review the latest confirmed topic rather than introducing material outside the syllabus. The roadmap is a future reference only; topics remain locked until studied. Ask one question at a time in simple English.

1. Ask one interview question or give one realistic SOC scenario.
2. Answer independently in simple English.
3. Review technical accuracy and missing checks.
4. Improve the answer naturally, without memorizing a script.
5. Record the date, question, key learning, and next practice topic.

## Topic roadmap

| Topic | Practice status | Focus |
|---|---|---|
| Networking and TCP/IP | Planned | DNS, HTTP/S, ports, handshakes, TCP FIN/RST |
| Linux and authentication logs | Started | Failed logins, source IP, account activity |
| Security fundamentals | Planned | CIA, authentication, MFA, common threats |
| Wireshark and packet evidence | Planned | Capture filters, network behavior, limitations |
| SOC alert triage | Started | Prioritization, evidence, escalation |
| Incident response | Started | Containment, recovery, documentation |
| Windows and Sysmon | Planned | Windows events, process and network telemetry |
| SIEM and detection | Planned | Search queries, correlation, false positives |
| Phishing and malware analysis | Planned | Safe analysis, indicators and investigation |
| Behavioral and communication | Planned | Clear explanations, uncertainty, teamwork |

Statuses reflect interview practice only, not course completion.

## Practice log

### 2027-01-02 — Brute-force login alert

**Format:** Verbal scenario practice (no hands-on investigation claimed).

**Question:** How would you investigate repeated failed login attempts?

**Key points in the answer:** Check failed attempts, whether they came from one or multiple IPs, affected accounts, and whether any login succeeded afterward.

**Improved answer:** “First, I would review the failed login attempts. Then I would identify the source IP addresses and affected accounts. I would also check whether any login succeeded after repeated failures.”

**Follow-up:** Why does a successful login matter?

It may indicate that an attacker gained access, but it does not prove compromise. Correlate activity with the device, source address and other authentication evidence.

**Follow-up:** How would you protect the account?

Learning points: preserve evidence, escalate, temporarily disable the account when authorized, revoke active sessions, reset credentials, verify identity and MFA, review recent activity, and restore access safely.

**Communication improvement:** Say “temporarily disable the account” rather than “revoke the account”; revoke *sessions* instead.

[Detailed practice note](2027-01-02-SOC-Interview-Practice.md)

## Next practice (not completed; only when covered in actual study)

- Explain TCP termination using FIN and RST and distinguish a normal reset from evidence requiring further investigation.
- Describe the difference between a brute-force attempt and confirmed compromise.
- Practice explaining evidence and escalation in a concise SOC handover.
