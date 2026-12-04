# HV-2603-0293: Weekly review flagged new client secrets on two app registrations

| | |
|---|---|
| **Priority** | 3 - Moderate |
| **Opened** | 2026-03-13 17:30 UTC |
| **Reported by** | Tier 1 analyst (weekly identity review) (Internal) |
| **Involved** | App registrations listed in the weekly credential-change report |

## What happened

On 2026-03-13 at 17:30 UTC (Coordinated Universal Time, the time zone the logs use), a first-line analyst (Tier 1) passed this ticket to Security Operations.

Every week, a review of directory changes looks for apps that were given a new credential. This week it flagged two app registrations (an app registration is the entry in Microsoft's sign-in service, Entra ID, that lets an app sign in by itself, with no person involved). Each one got a new client secret (a password the app uses to sign in):

1. **`HR-Sync Connector`**, on 03-03.
2. **`Legacy Mailbox Archiver`**, on 03-05.

The review's output is in `logs/weekly-credential-changes.csv`. Tier 1 couldn't tell from the report alone whether either change was expected.

## What you need to find out

1. For each of the two changes: was it expected? Give the evidence for each answer.
2. Who or what made each change, and from which address? What happened in the sign-in logs around that time?
3. Has each new secret been used since it was added? If so, from where, and to do what?
4. If an app's secret was used for anything outside its normal job, when did that use begin? How sure can you be of the start date, given the logs you have?
5. What would you contain, replace or revoke? What should be left alone?

## Open the full ticket

[`ticket-HV-2603-0293.html`](ticket-HV-2603-0293.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0293.html`](ticket-HV-2603-0293.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0293`)
