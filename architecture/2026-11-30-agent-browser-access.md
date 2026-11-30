# Giving agents a browser: a throwaway one, and a scoped real one

Since late 2026 the coding agents have had shell access to live infrastructure. In November 2026 I added one more
capability: web browser access through Model Context Protocol (MCP) servers. This documents the design and the
boundary I drew around it, the same way the SSH identity and the secrets rules are documented.

## What it does

Two MCP servers give the agent browser access. They are deliberately different, so that the agent reaches a real,
persistent profile only where I want it to, and a disposable empty browser everywhere else.

**1. A throwaway headless browser (Playwright MCP).** A headless Chromium with a fresh, empty profile each session
— no cookies, no saved logins. Used for disposable browsing: reading public docs, checking pages. It can navigate,
fill forms, submit them, click, and read pages back.

**2. A scoped real profile (chrome-devtools-mcp).** A visible Chromium instance running a *dedicated* profile that
is not the operator's daily-driver browser — it exists for one narrow job (an automation dashboard and a home
automation panel on a spare monitor). This is the "drive a real browser" route, but deliberately pointed at a
purpose-built profile rather than the browser full of live personal logins.

## The boundaries

**1. Chromium only.** Both servers are pinned to Chromium; neither launches Firefox or WebKit.

**2. Real-profile access is scoped, not general.** The chrome-devtools-mcp server targets the dedicated profile by
its exact user-data directory and its exact binary. It does not reach the operator's personal browser. The
distinction matters because a browser full of live logins is a much larger thing to hand an agent than a
purpose-built one.

**3. The password vault is kept out of it.** The dedicated profile carries the password manager, but that vault is
left **logged out** by default. Sign-in is manual and per-credential, and the vault timeout is set to *log out*
(not merely lock) after a short window, with no PIN unlock. *Why:* a PIN is a weak substitute for the master
password in a profile an agent can reach. Anything in that profile is treated as readable by the agent.

**4. One browser at a time.** Chromium's singleton lock means the agent's profile instance conflicts with the same
profile opened by hand, so the operator keeps the spare-monitor browser closed unless needed. This is a real, if
informal, gate on the agent using it.

**5. Same secrets rule as everything else.** Neither browser is pointed at anything credential-bearing (webmail, the
password manager, the hypervisor dashboard). It is an outside-API tool: whatever it loads has left the machine, and
whatever it sees can enter the agent's context.

## Why this shape

A throwaway browser for the general case (no persistence, nothing to lose), plus a narrow, purpose-built profile for
the one job that genuinely needs a real session. The agent gets browser access that adds convenience without
expanding the blast radius to the operator's own browsing.

## Known gap

The MCP servers run as local processes under the operator's Unix user, like the rest of the agent tooling — the same
"separate identity, same privileges" gap documented in `AGENT-GUARDRAILS.md`. These are capability boundaries, not
permission boundaries; the "don't go near the vault" rule is still an instruction rather than an enforcement.
