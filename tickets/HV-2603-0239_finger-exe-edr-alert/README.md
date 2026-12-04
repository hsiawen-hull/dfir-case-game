# HV-2603-0239: Security alert: finger.exe made a network connection on HVI-LAB-114

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-10 21:52 UTC |
| **Reported by** | EDR (automated) (Alert) |
| **Involved** | `HVI-LAB-114` |

## What happened

On 2026-03-10 at 21:51 UTC (Coordinated Universal Time, the time zone used in all these logs), Harborview's EDR raised an alert called "Suspicious use of finger.exe". EDR (endpoint detection and response) is the security software on each PC that records what runs on it and raises alerts. finger.exe is an old, built-in Windows tool that fetches a short text reply from another computer. Almost nobody uses it today.

The PC is `HVI-LAB-114`, a shared PC in an open lab, on the lab's own part of the network (VLAN 40). The user signed in was `ryardley44`.

At 23:13 the PC's antivirus removed one file. The alert then closed itself with the status "remediated" (meaning "fixed").

## What you need to find out

1. What happened on this PC, step by step? What started it, and when?
2. Is anything set to start again the next time someone signs in to this PC? If so, is it still there after 23:13?
3. Is "remediated" correct?
4. Which addresses, website names or files would you block, or search for on other PCs? Which would you NOT block, and why?
5. Which parts of your story are worked out by reasoning rather than shown in these logs? What records would confirm them?

## Open the full ticket

[`ticket-HV-2603-0239.html`](ticket-HV-2603-0239.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0239.html`](ticket-HV-2603-0239.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0239`)
