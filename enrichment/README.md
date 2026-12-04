# SOC enrichment exports

Lookups the Tier 1 analyst ran while triaging each ticket, exported from the enrichment workbench. Every
file has a `ticket` column (which ticket asked for the lookup) and `queried_at` (when, UTC). Filter on
your ticket number. Results are as of `queried_at`: a domain's age, an address's report count and a
file's detections can all change later.

| File | Source | What it holds |
|---|---|---|
| `ip-intel.csv` | internal IP register + ASN data | owner, ASN, country, type for **every** address in every ticket |
| `abuseipdb-check.csv` | AbuseIPDB | community abuse reports: score, count, categories, last report, Tor / allow-list flags |
| `greynoise-community.csv` | GreyNoise | internet background noise: is the address a known scanner (`noise`) or a common business service (`riot`) |
| `virustotal-ip.csv` | VirusTotal | engine verdict counts and community reputation for each address |
| `shodan-host.csv` | Shodan | open ports, hostnames and service banners last seen on the address |
| `virustotal-domain.csv` | VirusTotal | verdict counts, web categories, creation date, registrar |
| `whois-domains.csv` | WHOIS | registration dates, age at the time of the lookup, registrar, name servers |
| `passive-dns.csv` | VirusTotal resolutions | which addresses a name resolved to, and when |
| `crtsh-certificates.csv` | crt.sh | certificates logged for the name: issuer, validity, names covered |
| `virustotal-url.csv` | VirusTotal | verdict counts for URLs found in the ticket |
| `urlscan-results.csv` | urlscan.io | what a scanner saw when it loaded the URL |
| `virustotal-file.csv` | VirusTotal | hash lookups: detections, first seen, signature, known names; `NotFoundError` = never uploaded |
| `sandbox-reports.csv` | Hybrid Analysis / ANY.RUN | existing public detonation reports for a hash, where one exists |
| `useragent-parse.csv` | user-agent parser | browser, version, OS and device for each user agent in the ticket |

How to read them:
- A reputation result describes the address, domain or file, not your incident. Shared infrastructure
  (CDNs, VPN exits, cloud tenants, mobile and satellite carrier pools) inherits other customers'
  history; new infrastructure often has none yet.
- Hash lookups only cover files whose hash appears in the ticket's exports. "Not found" means nobody has
  uploaded that file, not that it is safe.
- Nothing was submitted or scanned for these lookups: they are searches of existing results.
