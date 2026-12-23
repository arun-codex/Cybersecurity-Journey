# Cybersecurity Journey — SOC / Blue Team Course

A 6-month structured, self-paced course to build job-ready **SOC / Blue Team / Security Analyst** skills alongside BCA coursework.

- **Career direction:** SOC Analyst / Blue Team
- **Primary study lane:** Networking, Linux, Windows/Sysmon, Wireshark, Nmap, SIEM, Incident Response and Python.
- **Current course checkpoint:** Month 2 — Day 11, Security Fundamentals.

## Full-time SOC Analyst L1 — 12-week job-readiness and application plan

**Goal (confirmed 2026-12-23):** Obtain a first full-time entry-level SOC Analyst L1 / Junior SOC Analyst / Blue Team job. Prioritize full-time applications over internships while maintaining current income until a suitable offer is secured. This plan supplements the existing six-month course; it does **not** mark future lessons complete.

**Verified starting point:** Networking and Linux modules completed; Day 8 assessment 7/7, Day 9 6/6, Day 10 6/7. Current documented checkpoint: Day 11 Security Fundamentals in progress. Windows investigations, SIEM and job-readiness assessments remain upcoming.

| Weeks | Planned learning | Required evidence before marking complete |
|---|---|---|
| 1–2 | Security fundamentals, authentication/authorization, common attacks, MITRE ATT&CK; networking/Linux revision | Knowledge assessment and attack-to-log mapping notes |
| 3–4 | Windows Event Viewer, event IDs 4624/4625, Sysmon | Reproducible Windows login investigation with event evidence |
| 5–6 | One SIEM (Splunk or equivalent), queries, dashboards and detection | Documented suspicious-login searches and interpretation |
| 7–8 | Alert triage, IOCs, false positives, escalation | Two complete SOC incident reports |
| 9–10 | Phishing, endpoint and network investigation | Third documented portfolio investigation |
| 11–12 | Mock interviews, resume, practical assessment and application review | Demonstrated readiness assessment and active application log |

**Job application plan (all targets, none claimed completed):**
- Weeks 1–2: Build ATS-friendly SOC resume, update LinkedIn, shortlist 20 employers.
- Weeks 3–6: Target 3–5 eligible full-time junior/fresher applications weekly.
- Weeks 7–12: Target 5–8 quality applications weekly where realistic; review responses and practice interviews.
- Check degree-in-progress eligibility, shifts, location/relocation and pay before applying; do not invent experience.

**Suggested sustainable weekly allocation:** 5 hours labs, 3 hours theory, 2 hours applications, 1 hour review; retain BCA and daily English practice and protect sleep.

**Practical readiness gate:** Investigate a simulated sequence of failed SSH logins followed by success; identify evidence, assess alternative explanations, document severity and escalation, and explain findings without copying a solution. Publish three honest portfolio investigations with objective, environment, method, evidence, findings, limitations and recommendations.

**Tracking rule:** Planned tasks are not completed tasks. Record actual application dates, employer, role, status and results only after the action occurs. No guarantee of employment by week 12.

## Current Progress

Only the active work is listed here:

- **Day 11 — Security Fundamentals:** In progress
  - CIA Triad video completed
  - CIA practical started: confidentiality, integrity and availability
  - Next: authentication, authorization, common attack concepts and MITRE ATT&CK basics

Completed days are recorded in the module history below.

## Course Progress

| Module | Focus areas | Timeline | Status |
|---|---|---:|---|
| [Networking](Networking/README.md) | OSI/TCP-IP models, IP addressing, subnetting, ports, protocols and packet analysis | Month 1 | ✅ Completed |
| [Linux](Linux/README.md) | Filesystem, permissions, users/groups, processes and Bash | Week 3 | ✅ Completed |
| [Security Fundamentals, Wireshark & Nmap](#security-fundamentals-wireshark--nmap) | CIA triad, authentication, MITRE ATT&CK, Wireshark, Nmap and OWASP Top 10 | **Day 11 / Month 2** | 🟡 In progress |
| SOC, Windows & Sysmon | Event Viewer, Sysmon telemetry, alert triage and SOC investigations | Month 3 | ⚪ Upcoming |
| SIEM, Log Analysis & Python | Microsoft Sentinel/Splunk, detections, log parsing and automation | Month 4 | ⚪ Upcoming |
| Incident Response, Vulnerability Management & Digital Forensics | IR playbooks, CVE/CVSS, artifact analysis and portfolio projects | Months 5–6 | ⚪ Upcoming |

**Status key:** ✅ Completed · 🟡 In progress · ⚪ Upcoming

## Completed Module History

### 1. [Networking](Networking/README.md) *(Completed)*
- [Day 01 — Environment Setup](Networking/Day-01-Environment-Setup.md)
- [Day 02 — Networking Introduction](Networking/Day-02-Networking-Introduction.md)
- [Day 03 — OSI Model](Networking/Day-03-OSI-Model.md)
- [Day 04 — TCP/IP Model](Networking/Day-04-TCP-IP-Model.md)
- [Day 05 — IP Addressing & Subnetting](Networking/Day-05-IP-Addressing-and-Subnetting.md)
- [Day 06 — Networking Labs & Common Ports/Protocols](Networking/Day-06-Networking-Labs-and-Ports.md)
- [Day 07 — Networking Labs & Weekly Review](Networking/Day-07-Networking-Labs-and-Weekly-Review.md)

### 2. [Linux](Linux/README.md) *(Completed)*
- [Day 08 — Linux Fundamentals](Linux/Day-08-Linux-Fundamentals.md)
- [Day 09 — Linux Users, Processes & Services](Linux/Day-09-Linux-Users-Processes-Services.md)
- [Day 10 — Bash, Text Tools & Logs](Linux/Day-10-Bash-Text-Tools-and-Logs.md)
- Completed filesystem, file-management, permissions, filtering, pipelines, real-time log monitoring, journal inspection, process, service and socket practicals.
- Assessments: Day 8 **7/7**, Day 9 **6/6**, Day 10 **6/7**.

### 3. Security Fundamentals, Wireshark & Nmap *(In Progress — Day 11)*
- CIA triad, authentication, authorization, MITRE ATT&CK, Wireshark, Nmap and OWASP Top 10.

### 4. SOC, Windows & Sysmon *(Upcoming — Month 3)*
- Event Viewer, Sysmon telemetry, alert triage and first SOC investigation.

### 5. SIEM, Log Analysis & Python for Security *(Upcoming — Month 4)*
- Microsoft Sentinel / Splunk, detections, Python log parsing and automation.

### 6. Incident Response, Vulnerability Management & Digital Forensics *(Upcoming — Months 5–6)*
- IR playbooks, CVE/CVSS, artifact and timeline analysis, portfolio projects.

## Lab Environment

See [Current Cybersecurity Lab Environment](Lab/Current-Environment.md) for the latest documented Kali Linux/Xfce, WSL2 Ubuntu, Docker Juice Shop and lab-safety notes.

## Learning method

Use the [Cybersecurity Learning Method](Learning/Cybersecurity-Learning-Method.md) for every practical. Understand the command, its purpose, the evidence, and the security conclusion before marking a topic complete.

## Learning rule

Study → practise → document evidence → review mistakes → commit.

## Daily Notes & Labs

- [2026-12-12 — Linux Auth Log Triage: SSH Brute-Force & Sudo Abuse](Lab/2026-12-12-Linux-Auth-Log-Brute-Force-Triage.md)
- [2026-12-10 — DNS Tunneling & Exfiltration Detection](Lab/2026-12-10-DNS-Tunneling-and-Exfiltration-Detection.md)
- [2026-12-07 — Wireshark TCP Handshake & RST Analysis](Lab/2026-12-07-Wireshark-TCP-Handshake-and-RST-Analysis.md)
- [2026-12-06 — Common Ports & Protocols Lab](Networking/2026-12-06-Common-Ports-and-Protocols-Lab.md)
