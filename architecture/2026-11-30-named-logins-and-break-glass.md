# 2026-11-30: Named SSH logins for the agent and for me, plus a break-glass key

**Why.** Since 2026-11-20 the AI agent has had its own SSH identity: a separate SSO user and an 8-hour certificate for
its own principal (`ssh-ai`, see `architecture/2026-10-10-ssh-certificate-authority.md` and rule 0 in
`AGENT-GUARDRAILS.md`). But on the hosts that certificate logged in as `root`. The certificate's Key ID showed up in the
sshd line, and nowhere after that: every later log line, shell history and sudo record said `root`, the same as for my
own logins. "Which of us ran that command?" had no answer on the host itself.

The second problem was the opposite one. Every login now depends on certificates, and certificates depend on an
identity provider that runs in the cloud. If that host or the CA is down, nobody can mint a certificate, including me.
The existing long-lived break-glass certificate still depends on each host's CA trust; the new key does not depend
on the CA at all.

This change covers three things built the same day: a named `ai` account for the agent, a named certificate-only
account for me, and a break-glass key that doesn't depend on the CA at all.

## 1. The agent logs in as `ai`

- **Account.** A local user `ai` on 25 hosts: locked password, a normal shell, passwordless sudo, and a principals file
  that accepts only the agent's principal. Hosts that refuse the agent certificate on purpose (the CA host, the backup
  server, the identity provider) don't get it. The hypervisor has no sudo, so the agent stays `root` there.
- **Client side.** An `ssh_config` `Match` block switches the login to `ai` only when the shell's SSH agent socket is the
  agent's dedicated one. My shells, cron jobs and systemd units don't match and keep their old logins. The block lists
  hosts by name on purpose: ssh treats a list made only of negations as never matching, and a new host that isn't
  listed keeps its old login instead of breaking.
- **Escape hatch.** An environment flag skips the switch, for older rollout scripts that assume they land as root. The
  agent can set that flag itself, so it's an attribution aid, not a boundary.
- **Attribution.** Every sudo call becomes a journal line naming `ai`, the working directory and the command
  (`ai : PWD=... COMMAND=...`). On most hosts the journal is shipped to the log server, so the record survives even
  though `ai` can become root on the host. Proving that last part is what turned up
  `incidents/2026-11-30-log-shipper-dead-address-no-journal.md`.
- **sudo vs sudo-rs.** Five hosts run classic sudo and also get a sudo I/O log (`log_input`, `log_output`). The rest run
  sudo-rs (the Ubuntu 26.04 default), which rejects those options as unknown. The rollout builds the sudoers file in
  layers: the NOPASSWD rule has to parse, then each `Defaults` line is test-parsed on its own and left out if rejected.
  A dry run found this before any host was changed. On sudo-rs hosts the journal line is the whole audit trail.
- **Fail fast.** A second `Match` block puts the agent's shells in batch mode with every interactive prompt off. Hosts
  that refuse its certificate now fail at once with `Permission denied`, instead of falling through to my
  passphrase-protected keys and raising a passphrase dialog on my screen.

## 2. My own named, certificate-only login

My admin certificate got a named account too, so my sudo use is attributable the same way. The goal was
**certificate-only**: the rollout never writes an `authorized_keys` entry, and on a converted account it removes them.
It runs next to the existing root login, which stays untouched, so a working admin path is always there while it rolls
out.

- **24 hosts: 23 created fresh, 1 converted in place.** On 23 hosts the account didn't exist and was created fresh,
  with a user ID chosen so it never collides with files owned by existing service or container users.
- **One account converted in place.** On one host an account with that name already existed. An audit before touching
  it found a large project directory in its home that was probably the only copy, deploy files owned by its uid, and a
  running application container using the same uid. Deleting and recreating the account would have risked all of that
  (see `incidents/forgejo-data-loss-userdel-hardening.md` for how that goes). So it was converted in place: backups
  first, then install and verify the principal and sudo rule, then remove the keys, then lock the password. uid, home,
  groups and files stayed as they were.
- **One host held.** One host is held because a backup job uses that account. Converting it would break the backup,
  so it waits until that job has its own service account.
- **A hold list for `userdel -r`.** The script also has a delete-and-recreate mode, and it refuses (hard hold, no
  override) if any of these is true: Docker bind mounts at or under the home (including stopped containers), processes
  running as the uid outside a login session (containers, system services), enabled or active systemd units that use
  the account or its home, machine keys (forced commands, `from=`, `restrict`) or key lines it can't parse, a forced
  command or restricted shell, or a home directory that isn't a plain local directory owned by that user.

## 3. The break-glass key

- **One key, plus a spare.** One ed25519 key with a strong passphrase, generated by me (never by the agent; the
  passphrase never appeared in a chat), plus a spare with its own passphrase. Both are on 26 hosts.
- **Where it goes.** On hosts with sudo, a dedicated break-glass account with passwordless sudo whose
  `authorized_keys` holds the key lines. On a few hosts without sudo the key goes into root's `authorized_keys`, and
  only where sshd already allows root key logins (the script never edits `sshd_config`).
- **Source restriction.** Every line carries `from=`: the admin LAN on home hosts, and only my two desktops' tailnet
  addresses on the cloud hosts. A stolen key file alone isn't enough: it also needs a foothold on that network.
- **Alerting.** On the hosts that ship their journal to the log server, log alerts fire on a login to, or sudo by,
  the break-glass account, on any accepted login with one of the
  break-glass key fingerprints (under any user), and on a key offered from outside its `from=` list (OpenSSH logs
  "correct key but not from a permitted host"). The alerts were deployed before the first test login, so the test
  logins were also the alerts' test.
- **Using it from an agent session.** A small helper lets the agent *start* a break-glass login. It opens a GUI dialog
  that names the host, the user and the key, and I type the passphrase. The passphrase goes from the dialog straight
  into ssh's pipe. It never shows up in the agent's output, a variable or a log, and the helper refuses to answer
  anything except a real ssh key prompt. The key is never loaded into an agent. The agent has to announce a break-glass
  login before it starts one, and I cancel any popup I didn't expect.
- **Rotation and removal.** The script adds keys idempotently and keeps keys it wasn't given (with a note). Dropping one
  lost key everywhere is a single command by fingerprint, and a host left with no key says so.

## What's enforced and what's policy

| Control | Enforced by |
|---|---|
| The agent can't get my certificate, and I can't get its certificate | The identity provider: each CA login app is bound to one group. |
| The agent can't reach the CA host, the backup server or the identity provider with its certificate | Those hosts' principals files. |
| The agent logs in as `ai`, not `root` | Client-side `ssh_config` only. The certificate still allows `root` until root login is closed, and the agent can set the escape-hatch flag. |
| sudo use is attributable | sudo/sudo-rs journal lines, shipped off-host to the log server. Local logs can be edited by anyone who is root on that host. |
| My named login is certificate-only | No `authorized_keys` written or kept, checked by the script's `--check` mode. |
| Break-glass key works only from the expected networks | `from=` on every key line, checked by sshd. |
| Break-glass use is noticed | Log alerts, on the hosts that ship their journal to the log server. |
| The agent doesn't use the break-glass key | **Policy plus the passphrase.** The agent runs as my Unix user, so it can read the encrypted key file and could use the key through any agent socket it can reach while the key is loaded there. Written in the agent instruction files, and listed in `AGENT-GUARDRAILS.md` → Known gaps. |
| The agent's SSH connections are each approved | **No longer.** Replaced by an auto-approve helper that logs every approval (below). |

**The confirm popup.** The agent's key used to be confirm-on-use. Every SSH connection raised a dialog reading "Allow use
of key `<temporary file path>`?". It named the key and never the destination, because ssh-agent isn't told where a
connection is going. Approving a stream of popups that can't say what they're for isn't oversight. I replaced it with
an auto-approve helper that writes a log line for each approval and still refuses to answer passphrase prompts. I want
to be plain about this: it trades an approval gate for a log. I now see each use after it happens, not before.

**The second factor that didn't ship.** A TOTP second factor for the break-glass account (an authenticator app plus
scratch codes, through PAM) was designed and reviewed, then dropped. Break-glass is the path you use when other things
are already broken. PAM changes on every host, plus a code source that has to be available during an outage, add more
ways to stay locked out than the second factor removes. The `from=` restriction, the passphrase and the alerts cover
the same threat with fewer moving parts.

## Order of operations

The rule for every step was: **install and verify the replacement path before removing anything.**

1. The agent's `ai` account was added alongside its existing `root` login and verified per host
   (`ssh -l ai <host> 'sudo -n true'`). Only then did the client-side login switch go in, and the `root` login stays
   until the step under "What's next".
2. Before relying on the new audit trail, I checked that it actually arrives: run one sudo command as `ai` on each host,
   then query the log server for that exact line. That check found the log shipper problem, which was fixed before
   moving on.
3. My named login: a read-only key audit first, then a non-destructive add on all hosts (hosts with existing keys
   skipped), then a dry run of the in-place conversion on the one existing account, then the real conversion. In that
   conversion, the principal and the sudo rule are installed and verified first. If the check fails, both are rolled
   back and no key is touched.
4. Break-glass: the key was generated, then a dry run, the install, a read-only check, the alerts deployed, and only
   then the test logins.

## What review caught

The rollout scripts went through several review rounds before they touched a host. Those rounds caught:

- **A `pkill -u <uid>` that would have killed a live application container.** The container ran as the same uid as the
  account being converted. Ending sessions now goes through `loginctl terminate-user`, which only touches login
  sessions, and the script aborts if any process still runs as that uid.
- **A log check that would never have fired.** The "recent non-certificate key logins" check searched for the `sshd`
  identifier. Current OpenSSH logs authentication from a separate `sshd-session` binary, so the check would have always
  come back clean. It now searches both, plus the auth log files.
- **Key bodies leaking into audit output.** A naive `awk` parser for `authorized_keys` would have printed whole key lines
  for any line with options it didn't expect. The audit now prints only key type, option names and comment, redacts
  option values except `from=` and the first word of `command=`, and counts unparseable lines instead of echoing them.
- **Ordering.** An early draft removed keys before the replacement login was proven. The order is now: back up, install
  the replacement, verify it, then remove.

## What's next

- **Close root login for the agent's certificate.** The script step that drops the agent's principal from `root` is
  written but not run. It waits on a few automated jobs (certificate push, backups, mounts) that still log in as root.
  Each needs its own service account first. A number of older rollout scripts also assume they land as root, and need `sudo` or
  an explicit `-l root`.
- **The held host**, once its backup job has moved to a service account.
- **Ship the sudo I/O logs off-host**, not just the journal lines. Today the I/O log lives on the host, isn't rotated,
  and can be edited by anyone with root there.
- **Least privilege.** `ai` still has passwordless sudo. A read-only account for diagnostic work is still the goal.
