# HV-2603-0266: Unfamiliar sign-in properties, two learner accounts

| | |
|---|---|
| **Priority** | 2 - High |
| **Category** | Security / Identity |
| **Opened** | 2026-03-11 06:02 UTC |
| **Reported by** | Identity protection (automated) (Alert) |
| **Affected items** | `myardley17@learn.harborview.example`, `ldelacroix21@learn.harborview.example`, `HV-2603-0266` |

## What was reported

**Source:** identity-protection alert, 2026-03-11 06:02 UTC. **Assigned to:** you.

Identity protection raised "unfamiliar sign-in properties" for two learner accounts in the same week: `myardley17@learn.harborview.example` and `ldelacroix21@learn.harborview.example`. The service desk revoked sessions and reset the password on the first account at 07:18 UTC as a precaution, before anyone had looked at the logs.

Learner accounts sign in through the GateKeep identity provider, which then hands the user to the cloud tenant.

## Ticket

The full ticket, with the details, the attached data, Tier 1's enrichment and the analysis requested, is [`ticket-HV-2603-0266.html`](ticket-HV-2603-0266.html). Open it in a browser from your clone or download; GitHub's web view shows HTML files as source.

## In this folder

- [`ticket-HV-2603-0266.html`](ticket-HV-2603-0266.html): the trouble ticket
- [`logs/`](logs/): the exports attached to the ticket
- [`../../enrichment/`](../../enrichment/): Tier 1's lookups for this ticket (filter on `ticket` = `HV-2603-0266`)
