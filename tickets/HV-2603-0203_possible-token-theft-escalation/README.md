# HV-2603-0203: Escalation: possible token theft on a learner account

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-09 18:02 UTC |
| **Reported by** | Tier 1 analyst (Escalation) |
| **Involved** | `amoreau41@learn.harborview.example` |

## What happened

On 2026-03-09, a first-line analyst (Tier 1) escalated a Microsoft sign-in by the learner account `amoreau41@learn.harborview.example`. They think someone stole the account's token (the pass Microsoft hands out after a successful sign-in; whoever holds it can use the account without signing in again) and is reusing it. Their note:

> "The 17:14 UTC sign-in for this user shows **single-factor authentication**, the auth detail says > **'First factor requirement satisfied by claim in the token'**, and token protection is **unbound**. > No MFA was recorded. That looks like a stolen token being replayed. Recommend disabling the account."

In plain words: Microsoft recorded only one sign-in step, and no MFA (the second sign-in step, like a code sent by text message). "Token protection unbound" means the token wasn't locked to one device.

Learner accounts log in at GateKeep, Harborview's identity provider (a separate login service). GateKeep checks the password and the second step, then passes the person on to Microsoft 365.

## What you need to find out

1. Is the escalation right? What decides it?
2. Which fields in the Microsoft sign-in log can't tell theft apart from normal use for learner accounts, and why?
3. Write the two-line reply to Tier 1.

## Open the full ticket

[`ticket-HV-2603-0203.html`](ticket-HV-2603-0203.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0203.html`](ticket-HV-2603-0203.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0203`)
