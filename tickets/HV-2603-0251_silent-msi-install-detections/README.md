# HV-2603-0251: Two PCs flagged for silently installing software

| | |
|---|---|
| **Priority** | 2 - High |
| **Opened** | 2026-03-13 14:45 UTC |
| **Reported by** | SOC detection rule (Alert) |
| **Involved** | `HVI-FIN-022`, `HVI-ADM-007` |

## What happened

On 2026-03-13 a SOC detection rule fired twice, four minutes apart. The rule looks for msiexec (the built-in Windows program that installs `.msi` software packages) running with `/qn`, which means "quiet: show the user nothing". It only fires when the package is installed from a temporary or cache folder.

1. **`HVI-FIN-022`**, user `quentin.varga`.
2. **`HVI-ADM-007`**, user `sunita.vasquezreyes`.

## What you need to find out

1. For each PC: is this install harmful or routine? What decides it?
2. For each PC: what was installed, and where did the package come from?
3. If a command line gives an address in an unusual form (for example a single long number instead of four numbers with dots), turn it back into a normal IP address. Show how you worked it out. Hint: an IPv4 address can be written as one number. To convert it back, divide it by 256 and note the remainder, then divide what's left by 256 again, four times in all. The four remainders, read in reverse order, are the four parts of the address. You can do it with a calculator or a programming tool, but write down each step.
4. Who or what started each install? What records that you don't have would you want?
5. What does each installed program do afterwards? Does it connect to anything outside Harborview's network?

## Open the full ticket

[`ticket-HV-2603-0251.html`](ticket-HV-2603-0251.html) has everything: what you have to work with, how to handle it safely, and the lookups already done. Open it in a browser from your copy of the repository (GitHub shows HTML files as code).

## In this folder

- [`ticket-HV-2603-0251.html`](ticket-HV-2603-0251.html): the full ticket
- [`logs/`](logs/): the log exports for this ticket
- [`../../enrichment/`](../../enrichment/): lookups already done (keep the rows where `ticket` is `HV-2603-0251`)
