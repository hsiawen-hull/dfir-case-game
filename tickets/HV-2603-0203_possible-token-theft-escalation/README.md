# HV-2603-0203: Escalation: possible token theft on `amoreau41@learn.harborview.example`

| | |
|---|---|
| **Priority** | 2 - High |
| **Category** | Security / Identity |
| **Opened** | 2026-03-09 18:02 UTC |
| **Reported by** | Tier 1 analyst (Escalation) |
| **Affected items** | `amoreau41@learn.harborview.example`, `HV-2603-0203` |

## What was reported

**Source:** escalation from tier 1, 2026-03-09.

> "The 17:14 UTC sign-in for this user shows **single-factor authentication**, the auth detail says > **'First factor requirement satisfied by claim in the token'**, and token protection is **unbound**. > No MFA was recorded. That looks like a stolen token being replayed. Recommend disabling the account."

## Ticket

The full ticket, with the details, the attached data, Tier 1's enrichment and the analysis requested, is [`ticket-HV-2603-0203.html`](ticket-HV-2603-0203.html). Open it in a browser from your clone or download; GitHub's web view shows HTML files as source.

## In this folder

- [`ticket-HV-2603-0203.html`](ticket-HV-2603-0203.html): the trouble ticket
- [`logs/`](logs/): the exports attached to the ticket
- [`../../enrichment/`](../../enrichment/): Tier 1's lookups for this ticket (filter on `ticket` = `HV-2603-0203`)
