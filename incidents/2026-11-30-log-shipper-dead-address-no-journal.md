---
date: 2026-11-30
resolved: 2026-11-30
severity: degraded
kind: incident
hosts: [fleet, log server]
---

# The log shipper pushed to a dead address for three months, and never shipped the journal

**Status:** resolved 2026-11-30. Found while proving that the AI agent's new sudo audit trail reaches the log server
(`architecture/2026-11-30-named-logins-and-break-glass.md`).

## Symptoms

- The test was simple: run one `sudo` command as the agent's `ai` account, then look for that exact journal line in
  Loki. It wasn't there, on any host.
- Loki held only container logs, with the labels `container`, `service`, `service_name` and `stream`. There was no
  `host` label and no journal job at all, so sshd, auth and sudo lines from the fleet had never been searchable.
- The container log shipper (promtail) on the Docker hosts logged the same error every few seconds:
  `error sending batch, will retry ... context deadline exceeded`.
- Nothing alerted on any of this.

## Root cause

Four separate problems, all quiet:

1. **A dead push address.** Loki moved from one VM to another in August 2026. The shipper's config file and its rollout
   script still pointed at the old address. One host had been fixed by hand in October; nobody updated the shared
   config. For about three months almost no host shipped anything.
2. **The shipper image can't read the journal.** The config only had a Docker job. Even if a journal job had been added,
   the official container image is built without journal support. It says so at startup (`Journal target was configured
   but support for reading the systemd journal is not compiled into this build`), and then does nothing.
3. **No `host` label.** Logs that did arrive couldn't be told apart by machine.
4. **Stale coverage.** Hosts without Docker had no shipper at all, a few Docker hosts had never been given one, and the
   rollout script's host list and source path were out of date.

The common thread: the monitoring stack was checked once when it was built, and never again from the receiving end.

## Fix

- **Native shipper on 22 hosts.** A systemd service running the upstream release binary (which is built with journal
  support), with a journal job only, a 12-hour `max_age`, and labels for host, unit and syslog identifier. A new rollout
  script deploys it with `sudo` when it lands as `ai`.
- **Container shipper fixed on 12 Docker hosts.** Docker logs only, the correct push address, a `host` label filled in
  at deploy time, and positions kept on disk so a restart doesn't re-send everything. The old rollout script was
  rewritten (sudo-aware, backups, batches) and now also removes a stray shipper container that had been started by hand
  outside Compose.
- **One firewall rule.** One host sits on a separate VLAN, and the gateway's catch-all "deny to private" rule blocked it
  from reaching Loki. One narrow gateway rule now allows that host to reach Loki's port and nothing else.

**Gotchas during the rollout:**

- The native service first listened on a port that cAdvisor already publishes on the Docker hosts, and crash-looped
  with `bind: address already in use`. Moved to the next port.
- The first start of the fixed container shipper backfilled every container log on disk and hit Loki's ingest limit
  (`429 ... ingestion rate limit exceeded`). The shipper retries, and no `final error` lines appeared, so nothing was
  dropped.

## Verification

Rolled out to two pilot hosts first, then three batches, with the log server last. After each batch, on every host:
run one `sudo` command as `ai`, then query Loki for `{job="systemd-journal"} |= "ai :" |= "COMMAND=..."` with that
exact command. All 22 hosts return their line. The host on the separate VLAN was checked with a TCP test before and
after the rule (blocked, then open) and then the same query.

Some hosts are not covered yet.

## Lesson

A log pipeline isn't working until you've found a line you put there on purpose. "The shipper is running" and "the
dashboard shows logs" were both true for three months, and they were checking the wrong things. The audit trail I was
building only became real when I tested it end to end: make a known event on the host, then find it at the far end.
The same check now runs after every rollout batch.
