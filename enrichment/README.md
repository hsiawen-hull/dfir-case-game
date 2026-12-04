# Lookups already done

Before each ticket reached you, a first-line analyst (Tier 1) looked up its addresses, websites, links and
files in outside services. These files are their results. Every file has a `ticket` column (which ticket the
lookup was for) and `queried_at` (when it was run, in UTC). Keep only the rows for your ticket.

Results are as of `queried_at`: a website's age, an address's report count or a file's detections can all
change later.

| File | Modelled on | What it tells you |
|---|---|---|
| `ip-intel.csv` | the organisation's own address list | who owns each address, its network number (ASN), country and type, for **every** address in every ticket |
| `abuseipdb-check.csv` | AbuseIPDB | how often people have reported the address for abuse, and what for |
| `greynoise-community.csv` | GreyNoise | whether the address is known for scanning the whole internet (`noise` = true) or belongs to a well-known business service (`riot` = true) |
| `virustotal-ip.csv` | VirusTotal | how many security vendors flag the address |
| `shodan-host.csv` | Shodan | what a scanning service found on the address when it last checked: open ports (numbered doors that network services listen on), names and software. It may have changed since |
| `virustotal-domain.csv` | VirusTotal | how many vendors flag the website name, its categories, when it was created |
| `whois-domains.csv` | WHOIS | when the website name was registered, how old it was at the lookup, who it's registered with |
| `passive-dns.csv` | VirusTotal | which addresses the website name pointed to, and when (a history of the name's DNS records, the internet's address book) |
| `crtsh-certificates.csv` | crt.sh | the website's security certificates (what makes the padlock in the browser work): who issued them and when. A new site usually gets its first one within days |
| `virustotal-url.csv` | VirusTotal | how many vendors flag each link |
| `urlscan-results.csv` | urlscan.io | what a scanning service saw when it opened the link |
| `virustotal-file.csv` | VirusTotal | whether a file is known, by its fingerprint (hash): detections, first seen, signature. `NotFoundError` means nobody has uploaded it |
| `sandbox-reports.csv` | Hybrid Analysis / ANY.RUN | existing reports from services that run files to see what they do (sandboxes) |
| `useragent-parse.csv` | a user-agent parser | the browser, version, system and device behind each user agent (the browser or tool name sent with a request) |

How to read them:
- A reputation result describes the address, website or file, not what happened in your ticket. Shared
  addresses (content networks, VPN services, cloud providers, mobile and satellite internet) carry other
  people's history. New addresses often have no history yet.
- File lookups only cover files whose fingerprint appears in the ticket's logs. "Not found" means nobody has
  uploaded that file, not that it's safe.
- Nothing was uploaded or scanned for these lookups. They are searches of results that already existed.
