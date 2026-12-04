# HV-2603-0306: Defender for Cloud alert on the public news site: PHP run from an upload folder

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-11 05:02 UTC |
| **Reported by** | Defender for Cloud (automated) (Alert) |
| **Involved** | news.harborview.example (app-hv-news-prod) |

## What happened

On 2026-03-11 at 04:46 UTC (Coordinated Universal Time, the time zone the logs use), Defender for Cloud (Microsoft's security monitoring for Azure cloud services) raised a High alert on the public news site, `news.harborview.example`. The alert says a PHP file (a web page program the server runs) was run from a folder meant for uploaded files.

The site is WordPress, hosted on Azure App Service (Microsoft's service for running websites; the site's name there is `app-hv-news-prod`). An outside web agency builds and runs it, and they believe the alert is a false positive.

We need to know whether anything ran, what it touched, and whether the agency's work explains it.

## What you need to find out

1. Did a PHP file in an upload folder actually run? If it did, how did it get there, and when?
2. Which client (the computer on the other end) sent the requests behind the alert? Is the address named in the alert the one to block?
3. What changed during this time in the site's files, in its database, and in its Azure settings? Show each.
4. Was any data read or downloaded from the site? If so, what exactly, and by whom?
5. In the same hours, the agency updated plugins (add-ons for WordPress) and swapped in a new version of the site, and a scanning tool hit the site. Does either explain any of what the alert saw?
6. Is anything still in place now? What would you remove, change the passwords for, and block? What should not be blocked?

## Open the full ticket

[`ticket-HV-2603-0306.html`](ticket-HV-2603-0306.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0306.html`](ticket-HV-2603-0306.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0306`)
