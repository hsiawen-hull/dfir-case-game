# HV-2603-0162: Suspicious inbox rule created on a learner account

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-12 21:07 UTC |
| **Reported by** | Mail security (automated) (Alert) |
| **Involved** | `roakhurst38@learn.harborview.example` |

## What happened

At 21:07 UTC on 2026-03-12, mail security raised an alert: "Suspicious inbox manipulation rule". An inbox rule (a setting that moves or deletes incoming email automatically) had been created on the learner account `roakhurst38@learn.harborview.example`.

The service desk disabled the account at 21:15 UTC. Nobody has reached the learner yet.

Learner accounts log in at GateKeep, Harborview's identity provider (a separate login service). GateKeep checks the password and the second sign-in step, then passes the person on to Microsoft 365.

## What you need to find out

1. Did anyone other than the learner use this account? Build a timeline of the account's activity on 03-12. For each step, say whose action it was and how you know.
2. How was the second sign-in step (MFA, for example a code sent by text message) passed at each sign-in?
3. Given that, would "just reset the password" be enough? Why or why not?
4. Could anything let someone keep access after the account is disabled? If so, does disabling the account remove it?
5. Which audit records here can't be tied to a particular person by their IP address, and why?

## Open the full ticket

[`ticket-HV-2603-0162.html`](ticket-HV-2603-0162.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0162.html`](ticket-HV-2603-0162.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0162`)
