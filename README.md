# dfir-training-logs

Synthetic incident data for practising digital forensics and incident response (DFIR) triage. There
are fifteen tickets, each with the alert or request that started it, the logs an analyst would be
handed, Tier 1's enrichment lookups, and the analysis the SOC lead wants back. Work them on your own,
or play them as a **guided game with an AI agent** that teaches where each log lives in the Microsoft
stack and shows how an analyst reasons through the case.

The tickets themselves are written as live work items: nothing inside a ticket says it's practice. This
README is where that's stated.

**Nothing is labelled.** Some tickets are compromises, some are benign, and some are something in
between. Several contain look-alikes that fooled real analysts. Deciding which is which, and proving
it from the logs, is the exercise. Each ticket's debrief in `game/debriefs/` has the answer, so
don't open it until you've made your call.

## Play it as a guided game

Open this folder with an AI coding agent that reads `AGENTS.md` (or loads `skills/`), and say
**"let's play a case"**. The agent follows `skills/dfir-case-game/SKILL.md`:

1. **Pick a ticket** and read the briefing.
2. **Choose what to pull** from a menu of Microsoft-stack log sources. For each one it tells you where it
   lives (portal path and Sentinel / Defender table), what a row holds, and why you'd use it. Ask for
   something that wasn't collected and it tells you why it's missing.
3. **Work the evidence** with coaching and hints on request. Nobody keeps score.
4. **Make your call**, then open the visual debrief (`game/debriefs/<ticket>.html`): the reasoning path
   step by step, the timeline by lane, the evidence map, the look-alike and the traps.

`game/log-sources.html` is the log-source reference on its own, with no spoilers.

## What's inside

```
tickets/HV-2603-xxxx_<what-was-reported>/
  README.md        the incident at a glance: priority, reporter, affected users or hosts, what was
                   reported, and a pointer to the ticket
  ticket-HV-2603-xxxx.html
                   the full trouble ticket: details, attachments (linked), Tier 1's enrichment
                   and the analysis requested. Open it in a browser
  logs/            the exports for that ticket
  artifacts/       messages, documents, letters (some tickets)
game/
  log-sources.html where each Microsoft-stack log source lives and what it's for (no spoilers)
  menus/           each ticket's menu of log sources to pull (no spoilers)
  debriefs/        each ticket's reasoning, timeline and evidence map (SPOILERS)
skills/dfir-case-game/
  SKILL.md         the guided-game instructions an agent follows
enrichment/
  README.md        what each export holds and how to read it
  ip-intel.csv     owner, ASN, country and type for every address in every ticket
  *.csv            Tier 1's lookups, one file per source (reputation, passive DNS, WHOIS,
                   certificates, URL and file lookups, sandbox reports, user agents). Every row
                   has a `ticket` column: filter on yours
```

The folder name says what was **reported** ("suspicious inbox rule alert", "spam PDFs in search
results"), never what turned out to be true.

The fictional organisation is **Harborview Institute** (`harborview.example`): staff accounts, plus
learner accounts that sign in through a third-party identity provider called **GateKeep**. Everything
covers two weeks, 2026-03-02 → 03-15.

| Kind of data | Format | Modelled on |
|---|---|---|
| Cloud sign-ins (interactive and non-interactive) | CSV | `SigninLogs` / `AADNonInteractiveUserSignInLogs` |
| Directory audit | JSONL | `AuditLogs` |
| Mailbox and file audit | JSONL | unified audit log / `OfficeActivity` |
| Mail, URL info and clicks | CSV | `EmailEvents`, `EmailUrlInfo`, `UrlClickEvents` |
| Endpoint process, network, file, registry and other events | CSV | Defender `Device*Events` |
| PowerShell script blocks | JSONL | event 4104 |
| Host events | JSONL | Sysmon (1, 3, 11) |
| Web servers | text | IIS W3C, Apache combined |
| Firewall, VPN portal | text | FortiGate key=value |
| DNS | CSV | resolver query log |
| Identity provider, SMS gateway | CSV | vendor exports |
| App sign-ins as themselves, Graph API requests | JSONL | `AADServicePrincipalSignInLogs`, `MicrosoftGraphActivityLogs` |
| Azure App Service requests, file changes, console | CSV | `AppServiceHTTPLogs`, `AppServiceFileAuditLogs`, `AppServiceConsoleLogs` |
| Front Door WAF, MySQL audit, Azure control plane | CSV | `AzureDiagnostics`, `AzureActivity` |
| Cloud alerts, cloud-app alerts, managed devices | CSV | Defender for Cloud / Defender for Cloud Apps alerts, Intune |
| Email, documents | `.eml`, `.pdf`, `.md` | as received |

The column names follow the real products closely enough that your queries and habits carry over, but
these are simplified exports, not complete schemas.

## Ground rules

- **Read every file's header and documentation before trusting a timestamp.** Not every export is in
  UTC.
- **Treat every file as evidence.** Don't open the PDF in a viewer or visit any URL in the data; inspect
  documents as text or with a parser.
- **The people, organisation, domains, tokens and phone numbers are invented.** The domains were
  unregistered when the data was made. If one exists by the time you read this, someone registered it
  later, and it has nothing to do with this dataset.
- **The IP addresses are not real.** Every public-looking address comes from ranges reserved for
  testing and documentation (`198.18.0.0/15` and `2001:db8::/32`), so no real network has ever used
  them. The owner, ASN and location given for each address in `enrichment/` are part of the scenario:
  real companies and ISPs are named so the patterns read the way they do at work, but none of them is
  implicated in anything. Use `enrichment/` as the source of truth; a live lookup of these addresses
  returns nothing useful.
- **The enrichment imitates real services, but none of it came from them.** The exports are laid out
  like AbuseIPDB, GreyNoise, VirusTotal, Shodan, crt.sh, urlscan.io, WHOIS, passive-DNS and sandbox
  results so the work feels real. Every score, report count, detection, banner, date and verdict in
  them was invented for these scenarios. They say nothing about any real address, domain, file or
  company, and they aren't those services' opinions.
- **Partial data is part of the job.** If an answer needs evidence that isn't here, say what you would
  ask for and why.

## Suggested way to work a ticket

1. Read the ticket folder's `README.md`, open its `ticket-*.html`, then list what you'd need for each
   item in the analysis request before you open the logs. Read Tier 1's enrichment critically: a
   reputation score describes the address, not your incident.
2. Build a timeline in UTC. Note every conversion you make.
3. For each account, host or address involved: compromised, benign, or undetermined? Back each call
   with the specific rows.
4. Say what you would block, what you would NOT block, and why.
5. Write the two-paragraph handoff you'd send to the person who opened the ticket.

## Using it with the toolkit

- **ir-analyst skills:** point your agent at a ticket folder and work it as a case, using the skill's
  triage note and timeline templates.
- **privacy-vault:** the data is synthetic and safe to share, which makes it a good place to practise
  `sanitize-file` and `audit` before you meet real exports.
- **Loading it:** every CSV/JSONL loads into a notebook, Excel, or a free Kusto/ADX cluster
  (`.ingest` or `externaldata`) if you'd like to practise KQL against it.

## License

MIT. See [LICENSE](LICENSE).
