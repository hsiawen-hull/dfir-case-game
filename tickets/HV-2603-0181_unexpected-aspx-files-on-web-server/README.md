# HV-2603-0181: Odd .aspx files in the facilities-request app's attachments folder

| | |
|---|---|
| **Priority** | 1 - Critical |
| **Opened** | 2026-03-12 20:30 UTC |
| **Reported by** | Web team (Phone) |
| **Involved** | `FRAPP-01` |

## What happened

On 2026-03-12 at 20:30 UTC (all times in this ticket are UTC, Coordinated Universal Time), the web team phoned us about the facilities-request app, FacReq. Anyone can use it to send in a maintenance request and attach files. It runs on the server `FRAPP-01` (10.30.8.21) and is public at `https://fr.harborview.example`.

That afternoon the team found two `.aspx` files they didn't expect in the app's attachments folder. An `.aspx` file is a web page that the server runs as a small program whenever someone opens it. The team asked the firewall team to cut the server's internet access. They haven't deleted anything.

## What you need to find out

1. How did the .aspx files get there? Did anything run through them? Build a timeline from the logs.
2. Did anything run with SYSTEM rights (the highest level of access on a Windows server)? Cite the records that support your answer, and say what they can't show.
3. Was a registry hive (a file holding part of Windows' settings, such as the local accounts) saved? If so, was it taken off the server? For each answer, cite the records that support it and say what they can't show.
4. Did any data leave the server? Was anything tried that didn't work?
5. Did this server reach out to other systems? If so, which ones, and with what?
6. Which traffic in these logs comes from known, expected sources, and how do you know? Does the 2021 log matter here?
7. Did cutting internet access at 20:41 stop everything? What would you check?

## Open the full ticket

[`ticket-HV-2603-0181.html`](ticket-HV-2603-0181.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0181.html`](ticket-HV-2603-0181.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0181`)
