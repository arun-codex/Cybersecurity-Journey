# SOC interview practice — 2027-01-02

**Scope:** AI-assisted verbal scenario discussion; not a completed hands-on lab or production incident.

## Scenario: repeated failed logins

The initial investigation should review failed authentication events, identify the targeted accounts and source addresses, and check whether a successful login followed the failures. A success after repeated failures may indicate account compromise, but it is not proof: correlate the timestamp, source, device, MFA and subsequent account activity.

## Containment and follow-up

- Preserve relevant authentication evidence and escalate according to the incident-response process.
- If compromise is suspected and authorized, temporarily disable the affected account and revoke active sessions.
- Reset credentials, verify the legitimate user's identity, and confirm MFA before restoring access.
- Review subsequent activity and document the evidence, decisions, and actions.

## Interview response practice

> First, I would review the failed login attempts, identify the source IP addresses and targeted accounts, and check whether any login succeeded afterward. A successful login could suggest a compromised account, so I would investigate further before drawing a conclusion.

## Next step

Continue the existing Day 12 Wireshark lab sequence. The verbal scenario supplements the course without marking any new lab as completed.
