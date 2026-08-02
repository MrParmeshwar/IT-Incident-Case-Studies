# Case Study 01: Cross-Domain Email Forwarding Failure (M365 → Google Workspace)

**Domain:** Email Routing / Exchange Online Administration
**Severity:** Medium (business communication disruption during domain migration)
**Status:** ✅ Resolved

---

## Background

The domain migration (old domain → new domain) had already happened before I took over this environment. There was no knowledge transfer or documentation on how the forwarding, DNS, or mail flow had been set up, so I had no prior context on the existing configuration.

Users started reporting that emails sent to the old domain weren't reaching them. With nothing to go on, I worked through the issue from scratch — starting with the basics (DNS) and working my way through logs until I found the actual cause.

## Problem

Emails sent to mailboxes on the **old domain** were supposed to automatically forward to the matching mailboxes on the **new domain**. Instead, some emails didn't forward at all, and others forwarded but didn't leave a copy in the original mailbox — even though the forwarding settings looked correctly set up in the admin console.

Senders were also getting a bounce-back (NDR) whenever the forwarding rule tried to send their message externally.

## Environment

- **Old domain:** Hosted on Microsoft 365 / Exchange Online
- **New domain:** Hosted on Google Workspace
- **Scope:** Multiple mailboxes on the old domain that needed forwarding during the migration period

## Investigation Steps

### Step 1 — Checked DNS first
My first guess was a DNS/MX record issue on the new domain. I ran an MX lookup (MXToolbox) and confirmed the MX records, DMARC, and mail routing were all set up correctly. **DNS wasn't the problem.**

### Step 2 — Found the forwarding block
Trying to forward mail gave this bounce message:
```
550 5.7.520 Access denied, Your organization does not allow external forwarding.
```
This is Exchange Online's **default outbound anti-spam policy** — it blocks automatic external forwarding by default as a security measure, so this is a common thing to hit during domain migrations.

**Fix applied:** Updated the outbound spam filter policy (Microsoft 365 Defender → Anti-spam policies → Outbound policy) to allow automatic forwarding.

### Step 3 — Still inconsistent
Even after turning on forwarding at the policy level, testing still gave mixed results — some test emails forwarded fine but never showed up in the original mailbox, even though "Keep a copy of forwarded messages" was already turned on at the mailbox level.

### Step 4 — Dug into Message Trace
I used Exchange Admin Center's **Message Trace** tool to look at the individual message events instead of just the overall delivery status. The detailed log showed this:

```
Event: Drop
Reason: {LED=250 2.1.5 RESOLVER.FWD.Forwarded; recipient forwarded}
```

This confirmed the original mailbox copy was being dropped in favor of the forward — the "keep a copy" setting wasn't actually working the way it should.

### Step 5 — Found the real cause: conflicting rules
Digging further into Message Trace on a different test email showed a more specific reason:

```
Event: Drop
Reason: {LED=550 5.2.1 Message redirected to '<new-domain-address>' by the transport rules agent}
```

This was the key clue — "redirected... by the transport rules agent" meant a separate **Mail Flow (Transport) Rule** was intercepting the message, not the mailbox forwarding setting. Checking Mail Flow rules, I found a rule named "Forward [user] to Google" set up with a **Redirect** action.

**Redirect vs. Forward — this is the important difference:**
- **Forward** (mailbox-level) delivers the original message and can also send a copy externally.
- **Redirect** (transport-rule level) completely replaces where the message goes — it never lands in the original mailbox at all, no matter what the "keep a copy" setting says, because the decision happens earlier, at the transport level.

### Step 6 — A third forwarding rule turned up
While sorting out the transport rule, I found a **third** forwarding setup: a user-level forwarding rule set directly in Outlook on the Web (OWA), separate from both the admin-level mailbox forwarding and the transport rule.

**So three separate forwarding mechanisms were active at the same time:**
1. Mailbox-level forwarding (Exchange Admin Center → Mailbox → Mail flow)
2. A Transport Rule using Redirect (Exchange Admin Center → Mail flow → Rules)
3. An OWA-level forwarding setting (Outlook Web → Settings → Mail → Forwarding)

These three were stepping on each other, which is why delivery behavior kept changing — depending on which one "won" for a given message.

## Root Cause

Three different forwarding setups (mailbox forwarding, a transport rule with Redirect, and an OWA-level rule) were all active on the same mailbox at once. The transport rule's Redirect action took priority and dropped the original message before it could reach the source mailbox, regardless of the "keep a copy" setting elsewhere.

## Resolution

1. Disabled the conflicting transport rule.
2. Disabled the extra OWA-level forwarding rule.
3. Kept only one clean setup: mailbox-level forwarding with "Deliver message to both forwarding address and mailbox" enabled.
4. Sent fresh test emails and checked Message Trace to confirm both the old-domain and new-domain mailboxes showed **"Delivered."**
5. Double-checked with the actual mailbox owner that both inboxes were receiving mail.

## Tools Used

- **Microsoft 365 Defender** — Anti-spam outbound policy settings
- **Exchange Admin Center** — Mailbox forwarding settings, Mail Flow (Transport) Rules
- **Message Trace / Message Trace V2** — Detailed delivery event logs (Receive, Redirect, Transport Rule, Drop, Deliver)
- **MXToolbox** — DNS/MX record checks
- **Outlook on the Web** — Checking user-level rules

## Key Learnings

- Don't jump to DNS as the cause just because it's the usual suspect — check it with a tool (MXToolbox) and rule it out quickly if it's not the issue.
- Microsoft 365 blocks external auto-forwarding by default — easy to forget about, and a common gotcha during domain migrations.
- **Redirect and Forward are not the same thing.** Redirect replaces delivery entirely at the transport level; Forward delivers the original and optionally sends a copy too. This one distinction explains a lot of "why isn't my copy showing up" problems.
- When settings look right but the behavior is inconsistent, the summary status (Delivered/Failed) isn't enough — the detailed Message Trace event log is what actually shows you where things are breaking.
- Forwarding can be set up in more than one place — mailbox level, transport rules, and OWA settings can all forward independently. Worth checking all three when something's not adding up.
- When you inherit a setup with no documentation or handover, working through it step by step (DNS → policies → detailed logs) is the only reliable way to figure out what's actually configured and why it's failing.
