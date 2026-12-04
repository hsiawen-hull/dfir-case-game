# HV-2603-0287: "Mass download by a single user" alerts on two staff accounts

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-12 10:05 UTC |
| **Reported by** | Defender for Cloud Apps (automated) (Alert) |
| **Involved** | `sunita.vasquezreyes@harborview.example`, `lazlo.galloway@harborview.example` |

## What happened

On 2026-03-12, Defender for Cloud Apps (Microsoft's service that watches how people use cloud apps) raised its second "Mass download by a single user" alert of the week. The last one came in at 09:58 UTC (Coordinated Universal Time, the time zone all the logs use). The two alerts are about two different staff accounts:

1. **`sunita.vasquezreyes@harborview.example`**, alert raised on 03-10.
2. **`lazlo.galloway@harborview.example`**, alert raised on 03-12.

The queue merged them into one ticket because the alert type and the week are the same. A first-line analyst (Tier 1) pulled the file, sign-in and device records for 03-09 → 03-12.

## What you need to find out

1. For each account, is the download activity explained by normal use, or does it need containment?
2. The two alert counts differ a lot. Which alert should be worked first? What in the logs (not the count) supports that?
3. If some activity can't be explained: which session, device, app and address did it come from? How did that session start, and did the person complete MFA (the second sign-in step, like a phone approval) for it?
4. Was anything made reachable from outside the organisation? If so, was it used, and from where?
5. Some addresses in the audit log belong to Microsoft. What are they doing there?
6. What would you contain, revoke or follow up, and in what order? What should not be blocked or escalated?

## Open the full ticket

[`ticket-HV-2603-0287.html`](ticket-HV-2603-0287.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0287.html`](ticket-HV-2603-0287.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0287`)
