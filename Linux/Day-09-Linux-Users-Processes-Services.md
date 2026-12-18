# Day 09 — Linux Users, Processes & Services

**Status:** In progress
**Date started:** 2026-12-15
**Track:** SOC / Blue Team

## Objectives

- Understand Linux users, groups and account records.
- Practise ownership and permission reasoning.
- Inspect running processes and identify process owners.
- Inspect services, logs and listening sockets.
- Connect these commands to SOC investigation tasks.

## Commands to practise

```bash
whoami
id
groups
getent passwd
ps aux
pgrep -a process-name
top
systemctl status service-name
journalctl -u service-name
ss -tulpn
```

## Practical exercises

- Inspect the current user and group memberships.
- Find a process, identify its owner and observe its PID.
- Check a safe system service and read recent journal entries.
- Identify listening TCP/UDP sockets with `ss`.
- Explain how a SOC analyst could use process, service and socket evidence.

## Confirmed learning

- [x] Watched NetworkChuck's [Linux for Hackers — EP3: HELP for when you suck at Linux](https://youtu.be/Y17KTiJLcyQ) (learner-confirmed on 2026-12-15). Topics included terminal help, `ps`, `man`, `-h` and `apropos`.
- [x] Watched NetworkChuck's [Linux for Hackers — EP4: sudo = POWER!!](https://youtu.be/jwnvKOjmtEA) (learner-confirmed on 2026-12-15). Topic: managing Linux users and privileged commands.
- [x] Practised Linux system inspection on 2026-12-16: used `ps`, `pwd`, `id`, `hostname`, `uname -a`, `ip`, `ifconfig` and `netstat` to inspect processes, identity, kernel, interfaces and active connections.
- [x] Practised process filtering on 2026-12-18 with `ps`, `ps -aux` and `ps -aux | grep sublime`; the result showed no Sublime process, only the `grep` search command.

### Practical corrections

- `cd..` failed because the shell requires a space: `cd ..`.
- `su root` failed because the root password was not accepted; this is separate from the user's `sudo` permission.
- `sudo root` failed because `root` is not a command. Use `sudo <command>`, or `sudo -i` for an administrative shell when appropriate.

## Completion checklist

- [ ] Explain users, groups and `/etc/passwd`.
- [ ] Explain ownership and permission effects.
- [ ] Inspect processes and process owners.
- [ ] Inspect services and journal logs.
- [ ] Inspect listening sockets.
- [ ] Complete the Day 9 assessment.

## Day 8 carryover

Day 8 remains incomplete. File operations, permissions practice, the remaining Linux video lessons and the final Day 8 assessment are still pending.
