# HV-2603-0266: Unfamiliar sign-in properties, two learner accounts

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-11 06:02 UTC |
| **Reported by** | Identity protection (automated) (Alert) |
| **Involved** | `myardley17@learn.harborview.example`, `ldelacroix21@learn.harborview.example` |

## What happened

At 06:02 UTC on 2026-03-11, identity protection (Microsoft's automatic sign-in risk checks) raised an alert: "unfamiliar sign-in properties". It named two learner accounts in the same week: `myardley17@learn.harborview.example` and `ldelacroix21@learn.harborview.example`. The alert means a sign-in looked different from the account's usual pattern, for example a new place, device or network.

At 07:18 UTC the service desk acted on the first account as a precaution. They ended all its signed-in sessions and reset its password. They did this before anyone had looked at the logs.

Learner accounts log in at GateKeep, Harborview's identity provider (a separate login service). GateKeep checks the password and the second sign-in step, then passes the person on to Microsoft 365.

## What you need to find out

1. For each account: did someone other than the owner use it, was it the owner, or can't you tell yet? Give the evidence for each answer.
2. If someone else got in: how did they get in, and when did their access start and end?
3. Did the 07:18 response work? Cite the records that support your answer either way, and say what they can't show.
4. What would you do next? What would you NOT block, and why?

## Open the full ticket

[`ticket-HV-2603-0266.html`](ticket-HV-2603-0266.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0266.html`](ticket-HV-2603-0266.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0266`)
