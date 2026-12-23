# Day 08 — Linux Fundamentals

**Status:** Completed
**Date started:** 2026-12-13
**Date completed:** 2026-12-23
**Track:** SOC / Blue Team

## Objectives

- Navigate the Linux filesystem confidently.
- Understand files, directories and paths.
- Review users, groups and basic permissions.
- Inspect processes and services with standard commands.
- Connect Linux commands to SOC investigation work.

## Topics completed

- `pwd`, `ls`, `cd`, `mkdir`, `cp`, `mv` and `find`
- Absolute versus relative paths
- `rwx` permissions, `chmod`, ownership and safe deletion
- Users, groups and identity commands
- Processes, services and system inspection
- Safe command-line habits and evidence collection

## Completion checklist

- [x] Complete filesystem navigation practice.
- [x] Explain Linux permissions and ownership.
- [x] Inspect processes and services.
- [x] Complete a Linux fundamentals knowledge assessment.
- [x] Document practical evidence and remaining gaps.

## Practical platform

Used [LearnInfra — Linux](https://learninfra.dev/topics/linux) as the guided practice resource. It covers filesystem work, permissions, users, processes, text tools, systemd services and logs through interactive lessons.

Used NetworkChuck's [Linux for Hackers](https://www.youtube.com/watch?v=VbEx7B_PTOE&list=PLIhvC56v63IJIujb5cyE13oLuyORZpdkL) playlist as the video track.

## Confirmed learning

- [x] Explained absolute versus relative paths.
- [x] Explained `pwd`, `ls` and `cd`.
- [x] Watched NetworkChuck's [Linux for Hackers — EP1: FREE Linux course for beginners](https://youtu.be/VbEx7B_PTOE) (learner-confirmed on 2026-12-14).
- [x] Watched NetworkChuck's [Linux for Hackers — EP2: The Linux File System explained](https://youtu.be/A3G-3hp88mo) (learner-confirmed on 2026-12-14).
- [x] Practised filesystem navigation through `/home/codex/Cybersecurity-Journey/Linux`, parent directories, `/` and `/bin`.
- [x] Practised file operations with `mkdir`, `cp`, `mv`, `find` and `rm -i`.
- [x] Practised permissions with `chmod 640`, `chmod 777` and `chmod 770`, then restored safer permissions.
- [x] Completed the Day 8 Linux fundamentals assessment with a score of **7/7**.

## Day 8 assessment summary

- Absolute paths begin at `/`; relative paths begin at the current directory.
- `pwd` displays the current working directory.
- `mkdir` creates directories.
- `cp` copies files; `mv` moves or renames files.
- `r` means read, `w` means write and `x` means execute.
- Permission mode `640`: owner read/write, group read, others no access.
- Verify paths before deletion and use `rm -i` as a safety check.
