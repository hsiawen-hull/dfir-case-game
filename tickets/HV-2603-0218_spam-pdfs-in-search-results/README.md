# HV-2603-0218: Search results show our forms site hosting "free streaming" PDFs

| | |
|---|---|
| **Priority** | 3 - Moderate |
| **Opened** | 2026-03-15 16:20 UTC |
| **Reported by** | Communications office (Email) |
| **Involved** | forms.harborview.example (FORMS-WEB-01) |

## What happened

On 2026-03-15 the communications office emailed us. When they searched online for Harborview's name, the results included pages like `forms.harborview.example/system/files/webform/contact/_sid_/free-movies-streaming-2026-995.pdf`. They asked: "Have we been hacked?"

`forms.harborview.example` is the site that holds Harborview's online forms, such as the contact form. It runs on a CMS (content management system: the software that builds and runs the site). The contact form lets people attach a file.

## What you need to find out

1. Did anyone break into the server itself, or is something else going on? What exactly is happening?
2. How do the files get there, when nobody seems to have sent in the form?
3. Every one of these file paths contains `_sid_`. What does that tell you?
4. The contact form has a CAPTCHA (a "prove you're human" test) and a honeypot field (a hidden field that only automated tools fill in). Why don't they stop this?
5. How serious is it? What is the real risk, and what would you fix first?

## Open the full ticket

[`ticket-HV-2603-0218.html`](ticket-HV-2603-0218.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0218.html`](ticket-HV-2603-0218.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0218`)
