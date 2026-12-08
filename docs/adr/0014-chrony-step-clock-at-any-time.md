# 14. chrony steps the clock at any time (`makestep 1 -1`)

## Status

Accepted

## Context

This ADR covers only how chrony on the `core_nodes` host corrects a large
clock offset (the `chrony` role, two lines of `/etc/chrony.conf`). It does
not change the time sources, the host's time zone (already `Europe/Warsaw`),
or anything inside the containers.

Vaultwarden rejected every TOTP code while two-factor authentication was
being enabled. Its error message showed `Server time: 13:17:52 UTC` when the
real time was about 17:14 UTC. On the host:

- `chronyc tracking` reported `System time: 14195 seconds slow of NTP time`
  (about 3 h 57 min), although chrony had reachable sources
  (`time2.polcom.com.pl`, `time.cloudflare.com`, reach `377`);
- `timedatectl` reported `System clock synchronized: no`, and the RTC was
  wrong as well.

The host is a VM on a QNAP NAS. The most likely cause is a suspend and
resume of the VM, after which the guest clock came back hours behind in one
jump.

AlmaLinux 9 ships `/etc/chrony.conf` with `makestep 1.0 3`: chrony may step
the clock only during the first 3 clock updates after it starts. After that
it only slews (changes the clock's rate). At chrony's default maximum slew
rate (`maxslewrate`, 83333 ppm on Linux), slewing away 14195 s takes at least
about 47 hours, and the clock stays hours off for most of that time. The
default file also contains `rtcsync`, but chrony copies the system time to
the RTC only while the system clock counts as synchronized, which it did
not, so the RTC stayed wrong too.

The clock was fixed by hand with `chronyc makestep`. Nothing in the
configuration prevented the same thing from happening at the next resume.

A wrong clock breaks more than TOTP on this host: Caddy's ACME requests and
TLS certificate validity checks, and the timestamps in logs, Prometheus and
Grafana.

## Decision

- A new `chrony` role sets `makestep 1 -1` in `/etc/chrony.conf`: whenever
  the offset is larger than 1 s, chrony steps the clock, with no limit on
  how many times or how long after start.
- The role also makes sure `rtcsync` is present, so the RTC follows the
  system clock and a reboot does not start from a stale RTC. It is already
  in the default file; the role only keeps it there.
- Only these two lines are managed, with `lineinfile` replacing the
  existing line. The rest of the distribution's file (pool, `sourcedir`,
  `driftfile`, `leapsectz`, ...) stays as shipped instead of being replaced
  by a template.
- The role installs chrony, enables and starts `chronyd`, restarts it when
  the file changes, and applies the change before the next role runs
  (`meta: flush_handlers`).
- It is the first role in `site.yml`, before `docker`: every service after
  it assumes a correct clock.

### Rejected alternative

**Keep the default `makestep 1.0 3`.** It covers a clock that is wrong at
boot, but not a jump while chronyd is running, such as the resume of a
suspended VM. Exactly that case produced the 14195 s offset.

## Consequences

- After a jump of more than 1 s, chrony steps the clock back at its next
  measurement, instead of slewing for days.
- The clock can now jump while services are running, forwards or
  backwards. Software that measures elapsed time from the wall clock can
  see a negative or very long interval, and logs can show timestamps out of
  order. This is acceptable on this host: the only services are containers
  that keep working across a step, and a one-off jump does less damage than
  a clock that is hours off (rejected TOTP codes, failing ACME, wrong
  timestamps everywhere).
- The step is not immediate: it happens at chrony's next measurement of
  its sources, which can be several minutes after the jump. On the test VM
  (Vagrant, AlmaLinux 9.8), a clock set back by 3600 s with `date` was
  stepped back about 2.5 minutes later (`Backward time jump detected!`,
  then `System clock was stepped by 3600.006788 seconds`). `chronyc
  makestep` still forces it at once.
- The file keeps the distribution's comment above the `makestep` line,
  which still describes the old value ("the first three updates").
- `/etc/chrony.conf` is `%config(noreplace)` in the chrony RPM: after a
  package update the edited file stays in place and the new default goes to
  `chrony.conf.rpmnew`. Changes to the distribution's defaults are then not
  picked up automatically, but the two managed lines survive.
- A clock offset is still not alerted on. node_exporter already exposes
  `node_timex_offset_seconds` and `node_timex_sync_status`, which would make
  that possible without new components.
