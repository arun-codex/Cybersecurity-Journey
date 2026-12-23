# Day 10 — Bash, Text Tools & Logs

**Status:** Completed
**Date started:** 2026-12-16
**Date completed:** 2026-12-23
**Track:** SOC / Blue Team

## Objectives

- Build command pipelines with pipes and redirection.
- Search files and logs with `grep` and `find`.
- Read large or changing files with `less` and `tail`.
- Use `journalctl` for system and service logs.
- Use command history safely during investigations.
- Complete a Linux fundamentals assessment.

## Commands practised

```bash
grep
find
less
tail
tail -f
journalctl
history
wc
sort
uniq
head
```

## Confirmed learning

- [x] Watched NetworkChuck's [Linux for Hackers — EP5: apt, dpkg, Git and Python pip](https://youtu.be/vX3krP6JmOY) (learner-confirmed on 2026-12-16).
- [x] Watched NetworkChuck's [Linux for Hackers — EP6: start, stop, restart Linux services](https://youtu.be/wOWhfNB_r-0) (learner-confirmed on 2026-12-18).
- [x] Watched NetworkChuck's [Linux for Hackers — EP7: KILL Linux processes!!](https://youtu.be/LfC6pv8VISk) (learner-confirmed on 2026-12-20).
- [x] Watched NetworkChuck's [Linux for Hackers — EP8: 2 cool web things to do in Linux](https://youtu.be/HSRghjwTTOQ) (learner-confirmed on 2026-12-20).
- [x] Watched NetworkChuck's [Linux for Hackers — EP9: you need to HACK faster!!](https://youtu.be/ACM36qtHIEg) (learner-confirmed on 2026-12-20).
- [x] Watched NetworkChuck's [I KILLED my Linux computer!!](https://youtu.be/ugt3PBeqHIo) (learner-confirmed on 2026-12-20). Practised `touch`, `echo`, `mkdir`, `mv`, `cp` and `rm`.
- [x] Completed file-management practice using `cp`, `mv`, `file`, `rm -i`, `ls -l` and `history`.
- [x] Analysed `auth.log` with `grep`, output redirection, `wc -l`, `sort | uniq -c`, `head` and `tail`.
- [x] Located files with `find`, including `find -type f -name "*.log"` and `find -exec ls -l`.
- [x] Monitored new log entries in real time with `tail -f`.
- [x] Inspected system journal entries with `journalctl`, including today’s error-priority messages.
- [x] Passed the Day 10 assessment with a score of 6/7.

## Completion checklist

- [x] Explain pipes, redirection and exit status.
- [x] Practise `grep` and `find`.
- [x] Practise `less`, `tail` and `journalctl`.
- [x] Complete a file-management practical.
- [x] Complete a SOC-style log search exercise.
- [x] Complete the Day 10 assessment.

## Day 9 carryover

Day 9 remains incomplete. Users/groups, permissions, services, sockets and its final assessment are still pending.
