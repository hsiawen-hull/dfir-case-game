# HV-2603-0196: Defender incident 41733: "Possible AiTM attack" on a staff account

| | |
|---|---|
| **Priority** | 1 - Critical |
| **Opened** | 2026-03-13 09:48 UTC |
| **Reported by** | Defender XDR (automated) (Alert) |
| **Involved** | `silas.winterbourne@harborview.example` |

## What happened

On 2026-03-13, Microsoft Defender XDR (Harborview's security alert system) opened incident 41733, severity High: "Possible adversary-in-the-middle (AiTM) attack detected". AiTM means a fake sign-in page that passes everything through to the real one, so it can capture the password, the second sign-in step and the signed-in session. The account named is `silas.winterbourne@harborview.example`. The incident export is attached.

The incident also lists "Microsoft Azure CLI" as a "suspicious cloud app". Azure CLI is Microsoft's command-line tool for managing Azure. Management wants to know whether the account was taken over, and whether that "app" means someone approved an application's access to Harborview data.

Staff accounts sign in directly at Microsoft, which checks the password itself. There's no separate login service in front of it, as there is for learners.

## What you need to find out

1. Was `silas.winterbourne@harborview.example` taken over? What is this activity, really?
2. What is the "suspicious Azure CLI app"? Is there any sign of a consent grant (someone approving an app's access to Harborview data)?
3. Is anyone else's account at risk? Read the result codes carefully.
4. Which Azure CLI activity is normal work?
5. What can you block, and what must you not block?

## Open the full ticket

[`ticket-HV-2603-0196.html`](ticket-HV-2603-0196.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0196.html`](ticket-HV-2603-0196.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0196`)
