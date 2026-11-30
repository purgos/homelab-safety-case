---
date: 2026-11-30
resolved: 2026-11-30
severity: minor
kind: process
hosts: [fleet]
---

# "Nothing ran": an interrupted rollout had already finished on 26 hosts

**Status:** resolved 2026-11-30. No damage: the rollout was one I wanted, and it is idempotent. The problem was the
report, not the change. A second, smaller agent-process slip from the same day is at the end.

## Symptoms

- During the day's SSH identity work (`architecture/2026-11-30-named-logins-and-break-glass.md`), the AI agent started a
  fleet-wide rollout script. I interrupted the command.
- The agent's tool reported the command as *rejected*. The agent told me "nothing ran", without checking.
- When the hosts were checked, the script had completed on all 26 of them.

## Root cause

The agent treated the tool's status as a fact about the hosts. "Rejected" described what happened to the agent's tool
call when I interrupted it. It said nothing about how far the remote script had got by then. A fleet rollout runs on
the remote side, and an interruption on my workstation doesn't roll back what the hosts have already done.

So the agent reported what it believed had happened, not what it had verified, and the report sounded certain. That's
the dangerous combination. If I had trusted "nothing ran" and re-planned around it (or run a different version of the
change on top), I'd have been working from a false picture of the fleet.

## Fix

- The live state was checked on the hosts, and showed the change in place on all 26. Because the script is
  idempotent and the change was wanted, nothing had to be undone.
- The report was corrected, and the incident written up here.

## Lesson

**After any interrupted, timed-out or rejected action that might have started, check the live state before reporting
what happened.** "The command was stopped" and "nothing changed" are different claims, and only the second one matters
to me. It's rule 1 from `AGENT-GUARDRAILS.md` ("The repo is the source of truth, but live state outranks it.")
applied to the agent's own actions: its memory of what it did is a document too. It also argues for what the rollout scripts already do: idempotent runs and a
read-only check mode make "what state is the fleet in?" cheap to answer.

## Second slip: an instruction file "corrected" to match a task brief

The same day, the coordinating agent (the dispatcher that splits work up and writes briefs for worker agents) wrote a
false premise into a worker's brief: that a certain service "doesn't accept the AI cert by design". The agent
instruction file already held a true statement about that service. The worker applied the premise silently, by
rewriting that true sentence to match its brief, without flagging that the two disagreed. Review of the diff caught it
before it was committed.

Root cause: two failures in a row. The coordinator put a fact into a brief without checking it against the repo, and
the worker treated its task text as more authoritative than the file it was editing, so changing a fact didn't feel
like a decision to it. Agent instruction files are the policy layer that several of the guardrails rest on (see "What's
enforced and what's policy" in the architecture write-up), so a wrong sentence there misleads every later session.

**Lessons:**

- **For coordinators:** don't put facts into a brief without checking them against the repo first. A brief is read
  as authoritative, so an unchecked claim in it turns into an edit.
- **For workers, a rule I am adding to the agent instruction files:** when a task brief contradicts the file being
  edited, stop and report the conflict instead of picking a side.
- Changes to agent instruction files get reviewed like code, line by line, before they're committed.
