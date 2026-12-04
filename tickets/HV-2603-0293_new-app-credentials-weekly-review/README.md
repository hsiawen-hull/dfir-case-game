# HV-2603-0293: Weekly review flagged new client secrets on two app registrations

| | |
|---|---|
| **Priority** | 3 - Moderate |
| **Category** | Security / Identity |
| **Opened** | 2026-03-13 17:30 UTC |
| **Reported by** | Tier 1 analyst (weekly identity review) (Internal) |
| **Affected items** | `HV-2603-0293` |

## What was reported

**Source:** Tier 1 analyst (weekly identity-change review), 2026-03-13 17:30 UTC.

The weekly review of directory changes flagged two app registrations that received new client secrets this period: `HR-Sync Connector` (03-03) and `Legacy Mailbox Archiver` (03-05). Rule hits are in `logs/weekly-credential-changes.csv`. Tier 1 could not tell from the report alone whether either change was expected and has passed it to Security Operations.

## Ticket

The full ticket, with the details, the attached data, Tier 1's enrichment and the analysis requested, is [`ticket-HV-2603-0293.html`](ticket-HV-2603-0293.html). Open it in a browser from your clone or download; GitHub's web view shows HTML files as source.

## In this folder

- [`ticket-HV-2603-0293.html`](ticket-HV-2603-0293.html): the trouble ticket
- [`logs/`](logs/): the exports attached to the ticket
- [`../../enrichment/`](../../enrichment/): Tier 1's lookups for this ticket (filter on `ticket` = `HV-2603-0293`)
