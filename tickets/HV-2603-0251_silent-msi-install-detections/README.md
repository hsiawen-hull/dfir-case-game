# HV-2603-0251: Two hosts flagged: msiexec silently installing an MSI

| | |
|---|---|
| **Priority** | 2 - High |
| **Category** | Security / Endpoint |
| **Opened** | 2026-03-13 14:45 UTC |
| **Reported by** | SOC detection rule (Alert) |
| **Affected items** | `HVI-FIN-022`, `HVI-ADM-007`, `HV-2603-0251` |

## What was reported

**Source:** SOC detection "msiexec /qn installing package from a temp or cache folder", 2026-03-13, two hits four minutes apart: `HVI-FIN-022` (user `quentin.varga`) and `HVI-ADM-007` (user `sunita.vasquezreyes`).

## Ticket

The full ticket, with the details, the attached data, Tier 1's enrichment and the analysis requested, is [`ticket-HV-2603-0251.html`](ticket-HV-2603-0251.html). Open it in a browser from your clone or download; GitHub's web view shows HTML files as source.

## In this folder

- [`ticket-HV-2603-0251.html`](ticket-HV-2603-0251.html): the trouble ticket
- [`logs/`](logs/): the exports attached to the ticket
- [`../../enrichment/`](../../enrichment/): Tier 1's lookups for this ticket (filter on `ticket` = `HV-2603-0251`)
