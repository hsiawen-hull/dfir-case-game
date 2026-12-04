# HV-2603-0224: Repeated VPN-portal login failures from a satellite-ISP address. Block it?

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-10 21:58 UTC |
| **Reported by** | Firewall team (Chat) |
| **Involved** | vpn.harborview.example (VPN-PORTAL-01) |

## What happened

On 2026-03-10 at 21:58 UTC (Coordinated Universal Time), the firewall team messaged us about the VPN portal. That's the website staff use to connect to Harborview's network from outside, through a VPN (a private, encrypted link).

They saw hundreds of connection attempts and failed VPN logins from `198.18.127.71`. The address belongs to a satellite internet provider (ISP). They also saw **one successful tunnel**, which means one VPN connection was set up and used. They want to block the address and the whole provider, and asked if that's OK.

## What you need to find out

1. Is this an attack? What decides it?
2. Did everything stay inside what was approved? Check the account used, the scope (which system and which ports) and the time.
3. Should the address, or the whole provider, be blocked? Why or why not?
4. What is the rest of the traffic in the log, and does it matter here?

## Open the full ticket

[`ticket-HV-2603-0224.html`](ticket-HV-2603-0224.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0224.html`](ticket-HV-2603-0224.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`artifacts/`](artifacts/): the emails, documents or letters involved, as they were received
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0224`)
