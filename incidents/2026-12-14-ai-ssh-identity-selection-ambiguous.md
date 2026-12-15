---
date: 2026-12-14
resolved: 2026-12-14
severity: minor
kind: security
hosts: [workstation, client]
---

# AI diagnostic SSH reached a client without proving which identity it used

## What happened

A worker was asked for read-only SSH diagnostics and successfully reached a client machine through an SSH alias. The
exact authentication identity for that original session was never established. The configuration in the AI context
allowed a break-glass identity, did not require identities-only selection, and included the AI agent socket and
connection multiplexing. Credential selection was therefore ambiguous and unsafe for a task expected to use an
AI-only identity for a read-only task.

No state changes on the client were reported. A later reporting command was malformed, and the worker reported failed
SSH invocations. Their exact targets and results are unconfirmed; the report does not establish that no connection
occurred.

## Root cause

The client alias did not fail closed or constrain authentication to one known identity. A host alias and an intended
read-only task are not proof of the credential actually selected. The reporting error compounded the uncertainty by
leaving later invocation outcomes unverified.

## Resolution

The workstation SSH policy was changed so default client aliases fail closed. Separate explicit aliases now represent
personal-certificate access and break-glass access. The personal path requires the personal administrative socket and
uses only the personal CA certificate; companion-certificate auto-discovery is intentional only on the separately
named break-glass path. The personal login test exited successfully; the wired route was not tested.

AI instructions in six files now require per-task authorization for personal-certificate use and separate explicit
authorization for use of the personal agent. The AI cannot use the personal agent by default. These are policy and
configuration changes, not a technical isolation boundary: the AI and the human still share an operating-system user,
and SSH aliases/options can be overridden by a caller. The change narrows the default path but does not make user-level
credentials technically inaccessible to code running as that user.

## Lesson

Verify the effective SSH identity for the exact session before treating an alias as an identity boundary. Keep default
paths fail-closed, give exceptional credentials separate explicit paths, and describe unverified command outcomes as
unknown rather than as proof that no connection was made.
