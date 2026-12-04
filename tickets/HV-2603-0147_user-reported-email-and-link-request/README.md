# HV-2603-0147: Suspicious "HR file share" email, and a website link request

| | |
|---|---|
| **Priority** | 3 - Moderate |
| **Opened** | 2026-03-12 19:10 UTC |
| **Reported by** | Shared mailbox triage (Email) |
| **Involved** | `lazlo.galloway@harborview.example` |

## What happened

On 2026-03-12, two separate things arrived in the security team's shared mailbox.

1. **A suspicious email.** `lazlo.galloway@harborview.example` got an email saying the HR department had shared a file, "Q1-Compensation-Review.pdf", and reported it as odd (`artifacts/reported-message.eml`). They did download the PDF (`artifacts/Q1-Compensation-Review.pdf`), but they say they didn't type their password anywhere.
2. **A request to link a website.** Two staff members forwarded an email asking Harborview to add a link to an outside study-guide website (`artifacts/forwarded-link-request.eml`).

## What you need to find out

1. Is the HR file-share email genuine? Follow the PDF: where would its links take someone, and would a website-reputation check have flagged them?
2. Who else got this email, and did anyone click? Did anyone give away their password, and which records would show it if they had?
3. Is the study-guide website request harmful? What would you tell the staff who forwarded it?
4. Who do you report this to, and what do you tell them?

## Open the full ticket

[`ticket-HV-2603-0147.html`](ticket-HV-2603-0147.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0147.html`](ticket-HV-2603-0147.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`artifacts/`](artifacts/): the emails, documents or letters involved, as they were received
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0147`)
