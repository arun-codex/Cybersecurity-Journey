# Day 09 — Linux Users, Processes & Services

**Status:** Completed
**Date started:** 2026-12-15
**Date completed:** 2026-12-23
**Track:** SOC / Blue Team

## Objectives

- Understand Linux users, groups and account records.
- Practise ownership and permission reasoning.
- Inspect running processes and identify process owners.
- Inspect services, logs and listening sockets.
- Connect these commands to SOC investigation tasks.

## Commands practised

```bash
whoami
id
groups
getent passwd
ps aux
pgrep -a process-name
systemctl status service-name
journalctl -u service-name
ss -tulpn
chmod
```

## Confirmed learning

- [x] Watched NetworkChuck's [Linux for Hackers — EP3: HELP for when you suck at Linux](https://youtu.be/Y17KTiJLcyQ) (learner-confirmed on 2026-12-15).
- [x] Watched NetworkChuck's [Linux for Hackers — EP4: sudo = POWER!!](https://youtu.be/jwnvKOjmtEA) (learner-confirmed on 2026-12-15).
- [x] Practised Linux system inspection using `ps`, `pwd`, `id`, `hostname`, `uname -a`, `ip`, `ifconfig` and `netstat`.
- [x] Inspected the current user and group memberships with `whoami`, `id` and `groups`.
- [x] Inspected account records with `getent passwd` and identified the user shell and home directory.
- [x] Practised permissions with `chmod 640`, `chmod 777` and `chmod 770`, then restored the test file to safer `640` permissions.
- [x] Inspected processes and process owners with `ps aux`, `pgrep -a zsh` and `ps -o pid,ppid,user,stat,cmd`.
- [x] Inspected the `cron` service and recent logs with `systemctl status cron` and `journalctl -u cron`.
- [x] Inspected listening TCP/UDP sockets with `ss -tulpn`.
- [x] Completed the Day 9 assessment with a score of **6/6**.

### Practical corrections

- `cd..` failed because the shell requires a space: `cd ..`.
- `su root` failed because the root password was not accepted; this is separate from the user's `sudo` permission.
- `sudo root` failed because `root` is not a command. Use `sudo <command>`, or `sudo -i` for an administrative shell when appropriate.

## Completion checklist

- [x] Explain users, groups and `/etc/passwd`.
- [x] Explain ownership and permission effects.
- [x] Inspect processes and process owners.
- [x] Inspect services and journal logs.
- [x] Inspect listening sockets.
- [x] Complete the Day 9 assessment.

## Day 8 carryover

Day 8 remains incomplete. File operations, permissions practice, the remaining Linux video lessons and the final Day 8 assessment are still pending.
