# Day 08 — Linux Fundamentals

**Status:** In progress
**Date started:** 2026-12-13
**Track:** SOC / Blue Team

## Objectives

- Navigate the Linux filesystem confidently.
- Understand files, directories and paths.
- Review users, groups and basic permissions.
- Inspect processes and services with standard commands.
- Connect Linux commands to SOC investigation work.

## Planned topics

- `pwd`, `ls`, `cd`, `mkdir`, `cp`, `mv` and `find`
- Absolute versus relative paths
- `rwx` permissions, `chmod`, `chown` and `umask`
- Users, groups and identity commands
- Processes, services and useful system-inspection commands
- Safe command-line habits and evidence collection

## Completion checklist

- [ ] Complete filesystem navigation practice.
- [ ] Explain Linux permissions and ownership.
- [ ] Inspect processes and services.
- [ ] Complete a Linux fundamentals knowledge assessment.
- [ ] Document practical evidence and remaining gaps.

## Practical platform

Use [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) as the hands-on Linux path. Bandit is designed for absolute beginners and starts at Level 0, with each completed level providing the information needed to begin the next one.

Use [LearnInfra — Linux](https://learninfra.dev/topics/linux) as the guided practice resource. It covers filesystem work, permissions, users, processes, text tools, systemd services and logs through interactive lessons.

Use NetworkChuck's [Linux for Hackers](https://www.youtube.com/watch?v=VbEx7B_PTOE&list=PLIhvC56v63IJIujb5cyE13oLuyORZpdkL) playlist as the video track. The playlist contains 10 videos and approximately 3 hours 28 minutes of material, so it will be spread across multiple study sessions rather than rushed into one day.

## Confirmed learning

- [x] Explained absolute versus relative paths.
- [x] Explained `pwd`, `ls` and `cd`.
- [x] Completed OverTheWire Bandit Level 0: connected over SSH, inspected `/home/bandit0`, listed hidden files, and read `readme` to obtain the next level credential (learner-confirmed on 2026-12-13). Passwords are intentionally not stored in the repository.
- [x] Completed OverTheWire Bandit Level 1: connected as `bandit1` and safely read the file named `-` with `cat ./-` (learner-confirmed on 2026-12-13). Passwords are intentionally not stored in the repository.
- [x] Completed OverTheWire Bandit Level 2: handled a filename beginning and ending with dashes and spaces using `cat -- "--spaces in this filename--"` (learner-confirmed on 2026-12-13). Passwords are intentionally not stored in the repository.
- [x] Completed OverTheWire Bandit Level 3: located the hidden file in `inhere` and read the Level 4 credential (learner-confirmed on 2026-12-13). Passwords are intentionally not stored in the repository.
- [x] Completed OverTheWire Bandit Level 4: identified the only human-readable file in `inhere` and read the Level 5 credential (learner-confirmed on 2026-12-13). Passwords are intentionally not stored in the repository.
- [x] Watched NetworkChuck's [Linux for Hackers — EP1: FREE Linux course for beginners](https://youtu.be/VbEx7B_PTOE) (learner-confirmed on 2026-12-14).
- [x] Watched NetworkChuck's [Linux for Hackers — EP2: The Linux File System explained](https://youtu.be/A3G-3hp88mo) (learner-confirmed on 2026-12-14).
- [x] Practised filesystem navigation: verified `/home/codex/Cybersecurity-Journey/Linux`, moved through parent directories to `/`, inspected `/` and `/bin`, and used `whoami` and `pwd` (learner-confirmed on 2026-12-14).

## Next task

Continue with OverTheWire Bandit Level 5 using the credential obtained from Level 4.
