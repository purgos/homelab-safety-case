# Supervising AI agents on live infrastructure

Since mid-2026, AI coding agents (Claude Code and opencode) have done much of the scripting, configuration and
documentation in this homelab. They have shell access, including SSH to production hosts. This page describes the
rules they work under, why those rules exist, and where the rules are weaker than they should be.

## The rules

**0. No human login, no access.** *(enforced)*
Every host trusts certificates from my SSH certificate authority. The AI agent has **its own identity**: a separate
SSO user (`claude-ai`) with its own password and TOTP, and a CA login method that issues it **8-hour** certificates
for a single principal, `ssh-ai`. Only I can complete that login. The certificate goes into a dedicated ssh-agent that
only the agent's shells use, so it never holds my admin certificate (24 hours, separate login). When its certificate
expires, every SSH command it runs fails with `Permission denied (publickey)` until I log it in again, and
`ssh-cert-login-ai --off` cuts it off immediately. The CA host and the identity provider don't accept the agent's
principal, so it can't reach the machines that decide who gets certificates.
*Since 2026-11-30, a named login:* on 25 hosts the agent logs in as its own local account, `ai` (locked password,
passwordless sudo), instead of `root`. Its shells pick that login automatically through an `ssh_config` `Match` block
keyed on its dedicated agent socket, so my own shells and scheduled jobs are unchanged. Every sudo call is attributable
in the journal (`ai : PWD=... COMMAND=...`), and on most hosts the journal is shipped to the log server, off the
host the agent is root on. Hosts on classic sudo also keep a sudo I/O log; hosts on sudo-rs (Ubuntu 26.04) have only the journal lines,
because sudo-rs has no I/O logging. An environment flag still gives the agent `root` for older scripts that assume it.
That flag is an attribution aid, not a boundary: the certificate still allows `root` until root login is closed (see
Known gaps). Before this, host logs said `root` for both of us, and shell history and sudo logs couldn't tell the agent
from me. My own admin certificate got the same treatment: a certificate-only named login with no `authorized_keys`, on
24 hosts (23 created fresh, plus one pre-existing account converted in place); one more host is held for now. Write-up: `architecture/2026-11-30-named-logins-and-break-glass.md`.
*Break-glass (2026-11-30):* certificates come from an identity provider hosted in the cloud, so an outage there would
leave no way to mint any certificate, mine included. One passphrase-protected ed25519 key (plus a spare) is
installed as a last-resort login on 26 hosts, through a dedicated break-glass account with sudo. On a few hosts without
sudo the key goes into root's `authorized_keys`, and only where sshd already allows root key logins. Each key line is
restricted with `from=` to the LAN (to my devices' tailnet addresses on the cloud hosts). On the hosts that ship their
journal to the log server, an alert fires on any use of the break-glass keys or any attempt from outside the allowed
sources. The agent may *request* a break-glass login through a popup helper, but I type the
passphrase into a GUI dialog myself, and it never passes through the agent. This barrier is policy plus the
passphrase, not a technical wall: see Known gaps.
*Why:* a gate that depends on the agent following instructions isn't a gate. This one holds even if an agent
ignores every other rule on this page.

**1. The repo is the source of truth, but live state outranks it.**
Agents read the docs before guessing at ports, paths or hostnames. Before touching live infrastructure, they
re-check over SSH instead of trusting the docs.
*Why:* in August 2026 I found the docs had drifted badly from reality, and I rebuilt every host doc from live SSH
checks. Docs that look authoritative but are wrong are worse than having no docs.

**2. Secrets never leave the box.**
Agents are told which files hold live credentials. They don't echo those files into chat, don't paste their values
into external tools or URLs, and must tell me if a change would newly expose a secret. Credential files used by
scripts are referenced only by path (for example `/root/.forgejo-claude-token`, chmod 600), never inlined.
*Why:* an agent's chat context goes to an external API. Whatever enters it has already left the machine.
*Since 2026-11-21, partly enforced:* live credentials in the ops repo are sops/age-encrypted, and configs hold
placeholders. A pre-commit hook refuses unencrypted files under `secrets/` and runs gitleaks on every staged diff.
Claude Code deny rules block the agent from reading `secrets/` or the age key and from running `sops`/`age`
decryption, so it works by key name only and can't read back what it encrypted. This is a speed bump, not a wall:
anything running as my Unix user can still read the age key (see Known gaps). Write-up:
`architecture/2026-11-21-secrets-out-of-plaintext-sops.md`.

**3. Policy changes are staged, not applied.**
For changes to network access policy (the Headscale tailnet ACL), the agent writes and validates the new policy,
then hands me the exact commands to apply it. I run them.
*Why:* a bad ACL can lock everyone out, or quietly let everyone in. Decisions that change the blast radius need a
human to sign off.

**4. Destructive or judgment-heavy steps aren't automated.**
The VM hardening script (`scripts/harden-vm.sh`) automates the mechanical phases on purpose, and deliberately
leaves out investigation and old-account removal. See `scripts/harden-vm.md`.
*Why:* `incidents/forgejo-data-loss-userdel-hardening.md`. A routine `userdel -r` deleted a service's entire data
directory, because nobody checked what that home directory was holding.

**5. Mechanical safety nets for mistakes that happen quietly.**
- A pre-commit hook (`scripts/check-gitignore-paths.sh`) flags `.gitignore` rules whose directory no longer exists.
  This came from a folder restructure that broke the ignore rules, after which secret files started being tracked.
- New Docker services must pin their container IP *before* a firewall rule is added. Unpinned containers lose
  traffic after their first restart, and nothing reports an error.
- Every scheduled job writes a metric, and the job going stale is itself an alert. Several incidents here were jobs
  that had quietly never run.

**6. Write it down as you go.**
Agents write up incidents (symptoms, root cause, resolution) as part of fixing them, without being asked. When a
planned change gets built, they also write a post about how it was done. They add dated follow-ups ("check back
after a quiet week") to a shared calendar, so loose ends don't depend on anyone's memory.

**7. I own the result.**
I set the architecture, security goals and priorities. Agents do the work, and I review, test and take
responsibility for what ships.

## Human review of commands (practice, not a boundary)

Reviewing an agent's command is harder than reviewing one I wrote myself. An agent will often bundle
inspection, the change and verification into a single dense shell one-liner, so the effect I am being
asked to approve is not visible in the text I am reading. I have checked destination hosts and
recognizable risk markers (`sudo`, `.ssh`, script paths, hostnames) and have stopped agents going
down wrong paths. Those checks are useful tripwires; they are not proof that I understood every
effect, and they are not a security boundary.

The repo instructions now ask for more, and I am trying to hold to it: read-only diagnosis and
procedure lookup first; a pause before any live change to present the host, exact command,
plain-language effect, verification and rollback; and inspection of the underlying script or payload
when a command is only a wrapper. That is written policy as of 2026-12-06, not yet consistent
practice, and it still depends on the agent and on me following it. It does not replace the
technical controls above.

Preferred workflow for a live change: **inspect → explain → one auditable change → verify →
continue**. Do not bundle diagnosis, mutation and verification into one opaque command. Prefer one
understandable change per command, with its result visible before deciding the next step. Avoid long
chains, pipelines, substitutions and one-liners that hide multiple side effects merely to save tool
calls. If several steps genuinely must be atomic, the agent must explain why, show the complete
script or payload and its effects before execution, and give a way to verify the outcome. Read-only
investigation stays efficient; this is about making consequential changes reviewable, not about
approving every status check.

When a command is only a wrapper (a script, a Python snippet, a pipeline into a shell, an API
request), the agent shows the relevant script, payload or diff and explains its actual effects and
targets before running it. Presenting only the harmless-looking wrapper command is not acceptable.
If its effects cannot be established, the agent stops.

### Per-host SSH confirmation popups

The AI's SSH certificate is confirm-on-use, so each connection raises a popup. These popups are
valuable, but they confirm access to a host, not approval of every command subsequently run there:
an SSH-connection approval, a "yes", or any earlier approval is not approval of later or different
changes. The popups used to name only the key (a temporary file path) and never the destination,
because the agent protocol does not tell the confirm dialog where the connection is going; approving
dozens of popups that cannot say what they are for is a reflex, not oversight.

As of 2026-12-06 the AI-cert path (`ai-agent-askpass`) shows a KDE dialog naming the machine
(alias plus resolved IP) for each confirm-on-use prompt and denies on Cancel, timeout or failure;
the repo implementation and its tests (5/5) confirm this. The break-glass passphrase path
(`key-askpass`, used by `bg-ssh`/`key-ssh`/`git-keyed`) gained the same "Machine:" line in the
repo and passes its tests (10/10), but its installed copy at `~/.local/bin/key-askpass` is still
the older version, so the live behavior there is not yet the improved one. Showing the requested
alias and destination IP across that shared popup path is therefore implemented and tested in the
repo but not yet deployed to the installed copy; treat it as in progress, not as a working control,
until the installed copy is updated and re-tested.

None of these — a displayed name, a popup, an instruction, or an audit log — is a privilege
boundary. They are review aids. A name shown in a dialog can be wrong or spoofed by a misconfigured
alias, and a log only records what happened after the fact.

## Known gaps

A safety case that has no weaknesses in it isn't being honest. These are mine:

- **The gate had a side door, and testing found it.** While setting up the agent's identity, a test that expected
  the CA host to *refuse* the agent succeeded instead. Old SSH keys on my desktop had no passphrase, and some hosts
  still accepted them. The agent runs as my Linux user, so it could read those files and skip the login gate
  entirely. *Mitigated the same day:* every key got a passphrase, and a re-test with only the agent's certificate is
  refused. *Fixed 2026-11-27:* the static keys were removed from the hosts, apart from the deliberate break-glass keys.
  A key I load into my own ssh-agent is still reachable by the AI (next item). Write-up:
  `incidents/2026-11-20-static-ssh-keys-bypass-cert-gate.md`.
- **The agent runs as my Unix user.** Its separate ssh-agent is a default, not a wall: it could point at mine if it
  chose to. The same goes for the sops deny rules (rule 2): my age key is a file my user can read. *Planned fix:* move
  the agents to their own VM, which holds none of my keys, files or sessions. Fleet access there comes only from a
  forwarded socket to the AI-only ssh-agent, so it exists only while I'm attached.
- **The break-glass key is reachable by the agent's Unix user (2026-11-30).** The agent runs as my Unix user on the
  same workstation, so it can read the encrypted break-glass key file, and it could use the key if I loaded it into
  any agent socket it can reach. What stops it is the strong passphrase (against offline guessing) plus a written
  rule in the agent instruction files: it doesn't touch the key unless I ask, and then only through the popup where I
  type the passphrase. That's policy, not a wall. A second factor for break-glass logins (TOTP with scratch codes,
  through PAM) was designed and reviewed, then dropped: on the path you use when everything else is broken, every extra
  moving part is another way to stay locked out.
- **I traded an approval gate for a log (2026-11-30), partially recovered (2026-12-06).** The agent's key
  used to be confirm-on-use, so every SSH connection raised a popup. The popup named the key (a temporary file path)
  and never the destination host, because the agent protocol doesn't tell the confirm dialog where the connection is
  going. Approving dozens of popups that can't say what they're for isn't oversight, it's a reflex. I replaced it
  with an auto-approve helper that records every approval and still refuses to answer passphrase prompts. That's a
  weaker control than a real per-use approval: I now find out *after* a connection, from a log, rather than before.
  As of 2026-12-06 the AI-cert path shows a KDE dialog naming the machine (alias plus IP) instead of silently
  approving, so the popup is back but it still confirms access, not the command. The break-glass passphrase path
  gained the same display in the repo but its installed copy is stale. Either way, a popup is a review aid, not a
  boundary: it depends on me reading it and on the alias being right.
- **Separate identity, same privileges.** On the fleet, the agent logs in under its own ID and, since 2026-11-30, its
  own `ai` account, but that account has passwordless sudo. That's accountability, not least privilege. Rules 3 and 4
  are still instructions, not enforcement. Its certificate also still allows `root` logins: closing root login
  fleet-wide waits on a few automated jobs (certificate push, backups, mounts) that still log in as root. Progress
  elsewhere: the
  dashboard's Proxmox API token, which had full root rights, was replaced with a privilege-separated read-only
  (`PVEAuditor`) token. New agent access is granted without sudo (one desktop accepts the agent's principal as a plain
  user shell). *Planned, not built:* a read-only diagnostic identity (no sudo) as the default, with production
  changes requiring a separately granted, per-change path (see Next steps and the agent-VM plan in the ops repo).
- **Outbound access isn't restricted.** Inbound is default-deny, but nothing limits what the agent's machine can reach
  on the internet. In the OpenAI–Hugging Face incident (2026), agents turned one service's outbound requests into
  internet access. Egress filtering for the agent VM is on the list.
- **No sandbox for exploratory work.** Agents debug directly against production hosts.

Next steps: move the automated jobs that still log in as root (certificate push, backups, mounts) to their own
accounts so root login can be closed; build the agent
VM (above); and egress rules for the agent VM. The piece that would actually limit what an error can do, as opposed
to better prompts, human review, SSH confirmation, or after-the-fact logs: a read-only diagnostic identity for the
agent with no sudo, plus a separately granted per-change path for production changes, folded into the agent-VM
rollout. Prompts and review reduce mistakes; only the OS/SSH layer can prevent them.
