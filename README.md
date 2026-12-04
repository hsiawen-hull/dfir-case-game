# dfir-training-logs

## ▶ Play: [hsiawen-hull.github.io/arcade](https://hsiawen-hull.github.io/arcade/)

Two games in your browser, no install or sign-up, on a computer or a phone:

| Game | What it is | Launch |
|---|---|---|
| **Night Shift** | Arcade defence. The attacks are live and you're the night shift: pick your move on the big lit buttons, see what happened and why, and take on the final boss, an AI attack console that adapts to everything you do. Less log reading, more defender judgement; about 25 minutes. | [▶ Play Night Shift](https://hsiawen-hull.github.io/arcade/night-shift/) |
| **Case Terminal** | Investigation practice with the fifteen tickets in this repository: pull the logs, filter the rows, pin the evidence, make your call, then read the debrief. | [▶ Open the Case Terminal](https://hsiawen-hull.github.io/arcade/case-terminal/) |

Practice cases for learning to investigate security incidents (digital forensics and incident response,
or DFIR). There are fifteen tickets from a made-up organisation, Harborview Institute. Each one has the
alert or request that started it, the logs an analyst would be given, the lookups a first-line analyst
already did, and the questions the security team lead wants answered.

Nothing tells you the answer up front. Some tickets turn out to be real attacks, some are harmless, and
some are in between. Several include something that looks bad but isn't (or looks fine but isn't). Your
job is to decide which, and to back it up with the log rows that prove it.

The tickets read like real work: nothing inside them says they're practice. This README is the only place
that does.

## Start here

There are three ways to work a ticket.

### In your browser: the case terminal

Open **https://hsiawen-hull.github.io/arcade/case-terminal/**. It's a full-screen, keyboard-driven text game: arrow keys
move a highlighted bar, Enter selects, Esc goes back, and nothing scrolls. Pick a case, pull logs from a menu (each one
says what it is and when it helps), filter rows with `/`, pin the rows that matter to your case board with `n`, take
hints one step at a time, make your call, then read the debrief. On a phone, tap the lines and the buttons at the
bottom. Your notes and pins stay in your browser only. Nothing is sent anywhere. It reads the cases straight from
this repository's files.

### With an AI agent, as a guided game

Open this folder with an AI coding agent that reads `AGENTS.md` (or loads `skills/`), and say
**"let's play a case"**. The agent follows `skills/dfir-case-game/SKILL.md`:

1. **Pick a ticket** and read what happened.
2. **Choose which logs to look at** from a menu. For each one, the agent explains what it is, when it
   helps, and where you'd find it at work. Ask for something that wasn't collected and it tells you why
   it's missing.
3. **Work through the evidence.** The agent coaches you and gives hints if you ask. Nobody keeps score.
4. **Make your call**, then open the visual debrief (`game/debriefs/<ticket>.html`). It shows how an
   analyst works through the case step by step, with a timeline, the evidence, what could mislead you, and
   the easy mistakes.

### On your own

1. Open the ticket folder's `README.md`, then its `ticket-*.html` in a browser. Before opening any logs,
   write down what you'd need to answer each question.
2. Build a timeline in UTC (universal time). Write down every time-zone conversion you make.
3. For each account, computer or address involved, decide: harmed, not harmed, or can't tell yet. Back
   each call with the specific rows.
4. Say what you would block, what you would NOT block, and why.
5. Write a short reply (two paragraphs) to the person who opened the ticket.
6. Compare with the debrief in `game/debriefs/`. It has the answer, so open it only after you've decided.

### First time working with logs?

- **A log is a list of things that happened, one per row.** In a `.csv` file each line is one row, and the first
  line names the columns. A `.jsonl` file is the same idea with one record per line, written as `name: value`
  pairs. Text logs (web servers, the firewall) are one event per line too.
- **Open them in a spreadsheet or a text editor.** Excel, LibreOffice or Google Sheets open `.csv` files directly;
  use a text editor for `.jsonl` and `.log`. Opening a log file is safe. The files you shouldn't open normally are
  the PDF and the emails under `artifacts/`; read those as text.
- **Start from one question.** For example: "Did this sign-in work?" Then pick the log that would record it (the
  ticket's "What you have" section says what each file holds), and search for the account name or the time from
  the ticket. Note the file, the time and the columns that answer your question.
- **Say how sure you are.** A row shows what was recorded, nothing more. If something isn't in the logs, it may
  not have happened, or it may not have been recorded. Say which, and what you'd ask for to find out.
- **Stuck on a word?** `game/log-sources.html` explains every kind of log here in plain language.

`game/log-sources.html` explains every kind of log in plain language, with no spoilers. It's a good
place to start if the log names are new to you.

## What's in a ticket

```
play/              moved: the case terminal is now at hsiawen-hull.github.io/arcade/case-terminal/
tickets/HV-2603-xxxx_<what-was-reported>/
  README.md        the ticket at a glance: what happened and what you need to find out
  ticket-HV-2603-xxxx.html
                   the full ticket: what happened, the questions, what you have, how to handle
                   it safely, and the lookups already done. Open it in a browser
  logs/            the log exports for this ticket
  artifacts/       emails, documents or letters, as received (some tickets)
game/
  log-sources.html what each kind of log is, and when it helps (no spoilers)
  menus/           each ticket's menu of logs to look at (no spoilers)
  debriefs/        each ticket's answer, reasoning, timeline and evidence (SPOILERS)
skills/dfir-case-game/
  SKILL.md         the instructions the AI agent follows
enrichment/
  README.md        what each lookup file holds and how to read it
  ip-intel.csv     who owns each address, for every address in every ticket
  *.csv            the first-line analyst's lookups (reputation, website age and history, link
                   and file checks). Every row has a `ticket` column: keep the rows for yours
```

A ticket folder's name says what was **reported** ("suspicious inbox rule alert", "spam PDFs in search
results"), never what turned out to be true.

## Rules for handling the data

- **Check the time zone before you trust a time.** Most files use UTC, but not all. Each file's header or
  description says which.
- **Treat every file as evidence, and some of it as dangerous.** Don't open PDFs in a PDF reader and don't
  visit any web address in the data. Read documents as plain text or with a parsing tool.
- **The people, organisation, websites, codes and phone numbers are invented.** The websites weren't
  registered when the data was made. If one exists by the time you read this, someone else registered it
  later, and it has nothing to do with these cases.
- **The IP addresses aren't real.** Every public-looking address comes from ranges set aside for
  testing and documentation (`198.18.0.0/15` and `2001:db8::/32`), so no real network has ever used them.
  The owner, ASN (network number) and location given for each address in `enrichment/` are part of the
  story: real companies and internet providers are named so the patterns look the way they do at work,
  but none of them is involved in anything. Use `enrichment/` as the source of truth; looking these
  addresses up online won't tell you anything useful.
- **The lookups look like real services, but none of it came from them.** The files are laid out like
  AbuseIPDB, GreyNoise, VirusTotal, Shodan, crt.sh, urlscan.io, WHOIS, passive-DNS and sandbox results so
  the work feels real. Every score, count, detection, date and verdict in them was made up for these cases.
  They say nothing about any real address, website, file or company.
- **Missing data is part of the job.** If you need evidence that isn't here, say what you'd ask for and why.

## About Harborview and the data

Harborview Institute (`harborview.example`) has staff accounts, plus learner accounts that sign in through
a separate login service called **GateKeep**. Everything covers two weeks, 2026-03-02 → 03-15.

The logs are simplified copies of the real thing. Column names follow the real products closely, so what
you learn here carries over to work.

| Kind of data | Format | Modelled on |
|---|---|---|
| Microsoft 365 sign-ins (typed in, and in the background) | CSV | `SigninLogs` / `AADNonInteractiveUserSignInLogs` |
| Changes to accounts and apps | JSONL | `AuditLogs` |
| Actions in email and files | JSONL | unified audit log / `OfficeActivity` |
| Emails, links in emails, clicks | CSV | `EmailEvents`, `EmailUrlInfo`, `UrlClickEvents` |
| Programs, connections, files and settings on computers | CSV | Defender `Device*Events` |
| PowerShell scripts that ran | JSONL | event 4104 |
| Windows activity on servers | JSONL | Sysmon (1, 3, 11) |
| Web servers | text | IIS W3C, Apache combined |
| Firewall, VPN logins | text | FortiGate key=value |
| Website-name lookups | CSV | DNS resolver query log |
| Login service, text-message codes | CSV | vendor exports |
| Apps signing in as themselves, apps reading data | JSONL | `AADServicePrincipalSignInLogs`, `MicrosoftGraphActivityLogs` |
| Azure-hosted website: requests, file changes, errors | CSV | `AppServiceHTTPLogs`, `AppServiceFileAuditLogs`, `AppServiceConsoleLogs` |
| Web firewall, website database, Azure changes | CSV | `AzureDiagnostics`, `AzureActivity` |
| Cloud alerts, cloud-app alerts, company devices | CSV | Defender for Cloud / Defender for Cloud Apps alerts, Intune |
| Emails, documents | `.eml`, `.pdf`, `.md` | as received |

## Using it with other tools

- **ir-analyst skills:** point your agent at a ticket folder and work it as a case, using the skill's
  notes and timeline templates.
- **privacy-vault:** the data is made up and safe to share, so it's a good place to practise
  `sanitize-file` and `audit` before you use them on real exports.
- **Loading it:** every CSV/JSONL file loads into a notebook, Excel, or a free Kusto/ADX cluster
  (`.ingest` or `externaldata`) if you want to practise KQL queries.

## License

MIT. See [LICENSE](LICENSE).
