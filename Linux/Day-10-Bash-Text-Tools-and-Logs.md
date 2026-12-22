# Day 10 — Bash, Text Tools & Logs

**Status:** In progress
**Date started:** 2026-12-16
**Track:** SOC / Blue Team

## Objectives

- Build command pipelines with pipes and redirection.
- Search files and logs with `grep` and `find`.
- Read large or changing files with `less` and `tail`.
- Use `journalctl` for system and service logs.
- Use command history safely during investigations.
- Complete a Linux fundamentals assessment.

## Commands to practise

```bash
grep
find
less
tail
journalctl
history
wc
sort
uniq
head
```

## Practical exercises

- Search a log for errors and authentication events.
- Follow a log file with `tail -f`.
- Filter command output through a pipeline.
- Find files by name, type and modification time.
- Inspect recent journal entries and explain their timestamps.

## Confirmed learning

- [x] Watched NetworkChuck's [Linux for Hackers — EP5: apt, dpkg, Git and Python pip](https://youtu.be/vX3krP6JmOY) (learner-confirmed on 2026-12-16). Topics included Linux package managers, repositories, updates, removal, Git cloning and Python package installation.
- [x] Watched NetworkChuck's [Linux for Hackers — EP6: start, stop, restart Linux services](https://youtu.be/wOWhfNB_r-0) (learner-confirmed on 2026-12-18). Topic: Linux services and daemons.
- [x] Watched NetworkChuck's [Linux for Hackers — EP7: KILL Linux processes!!](https://youtu.be/LfC6pv8VISk) (learner-confirmed on 2026-12-20). Topic: managing and terminating Linux processes.
- [x] Watched NetworkChuck's [Linux for Hackers — EP8: 2 cool web things to do in Linux](https://youtu.be/HSRghjwTTOQ) (learner-confirmed on 2026-12-20). Topic: web services and `curl`.
- [x] Watched NetworkChuck's [Linux for Hackers — EP9: you need to HACK faster!!](https://youtu.be/ACM36qtHIEg) (learner-confirmed on 2026-12-20). Topic: Linux terminal productivity techniques.
- [x] Watched NetworkChuck's [I KILLED my Linux computer!! (to teach you something)](https://youtu.be/ugt3PBeqHIo) (learner-confirmed on 2026-12-20). Practised file and directory operations including `touch`, `echo`, `mkdir`, `mv`, `cp` and `rm`.
- [x] Completed a file-management practical in `linux-lab/tools`: copied `a.txt` to `b.txt` with `cp`, renamed it to `c.txt` with `mv`, checked its type with `file`, and safely removed `a.txt` and `c.txt` using `rm -i`.
- [x] Verified the practical with `ls -l tools` and recorded the commands using `history`.

## Completion checklist

- [ ] Explain pipes, redirection and exit status.
- [ ] Practise `grep` and `find`.
- [ ] Practise `less`, `tail` and `journalctl`.
- [x] Complete a file-management practical using `cp`, `mv`, `file`, `rm -i` and `ls -l`.
- [ ] Complete a SOC-style log search exercise.
- [ ] Complete the Day 10 assessment.

## Day 9 carryover

Day 9 remains incomplete. Users/groups, permissions, services, sockets and its final assessment are still pending.
