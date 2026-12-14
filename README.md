### Sonata

Modular, asynchronous OSINT framework for Python 3.11+. The goal is the largest possible number of
data sources with the least code.

> **Status: stage 4.** Core, **76 Domain & IP sources**, the **Username & Social** module (24
> profile sources plus `site_scan`, which checks a username on up to ~17 000 sites from the
> Sonata, WhatsMyName, Maigret and Sherlock lists) and the **Email** module (17 sources).
> Phone sources arrive in the next stage — see the roadmap below.

## Features

- `asyncio` + `httpx` (HTTP/2, connection pooling, proxies, Tor via SOCKS5, retries with
  exponential backoff + jitter, `Retry-After` support, per-host concurrency cap).
- Plugin architecture: `@register_source` decorator, recursive auto-discovery of
  `sonata.sources`, third-party plugins through the `sonata.sources` entry-point group, and data
  providers (one source per dataset entry).
- Unified pydantic v2 model: `Entity`, `Target`, `Finding`, `Evidence`, `SourceError`, `RunResult`.
- Pivoting: entities found by one source become targets of the next level (`--depth`), with
  deduplication and a per-level cap.
- Per-source token-bucket rate limiting, global concurrency limit, SQLite cache with TTL.
- API keys from `.env` / environment / `config.yaml`; key-based sources switch on automatically
  when their key is present. `sonata sources list` explains the status of every source.
- Proxy, Tor (port 9050 service or 9150 Tor Browser — explicit config), User-Agent rotation.
  With a proxy/Tor, DNS switches to DNS-over-HTTPS through the proxy, and raw-socket sources
  (WHOIS, TLS, AXFR) are disabled so nothing leaks around the proxy.
- Declarative account checks: one YAML entry per site (status code, redirect, text markers,
  regex, POST bodies, field extraction). WhatsMyName, Maigret (incl. forum/wiki engine templates)
  and Sherlock lists are imported automatically, de-duplicated and ranked; your own checks go into
  `<config dir>/sites/*.yaml`. Positive matches from third-party lists are re-checked with a random
  username to drop soft-404 sites, bot-protection/geo-block pages are reported as inconclusive,
  and `sonata sites test` self-tests sites and quarantines broken ones.
- Downloadable datasets (fetched on first use): site lists, web-technology fingerprints, offline
  GeoIP (DB-IP Lite, MaxMind GeoLite2).
- `robots.txt` honoured for scraping sources (opt-out with `--ignore-robots`).
- Grey-zone sources off by default (`--allow-grey`).
- Reports: rich terminal output, JSON, CSV, HTML (single offline file), Markdown, GraphML and
  node-link JSON graph.
- Run history in SQLite; any past run can be re-rendered with `sonata report`.
- Serialisable progress events (`EventBus` → callbacks / `asyncio.Queue`) ready for a future
  FastAPI/WebSocket layer.

## Installation

Requires Python 3.11–3.13.

**Windows (PowerShell)**

```powershell
cd C:\Sonata
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -U pip
pip install -e ".[dev]"
```

**Linux**

```bash
cd sonata
python3.13 -m venv .venv
. .venv/bin/activate
pip install -U pip
pip install -e ".[dev]"
```

Optional configuration:

```bash
cp config.example.yaml config.yaml   # Windows: copy config.example.yaml config.yaml
cp .env.example .env                 # then put your API keys into .env
```

`config.yaml` and `.env` are looked up in the current directory first, then in the per-user
config directory (`sonata paths` shows it).

## Usage

```text
sonata email user@example.com
sonata username johndoe                       # 500 most popular sites + profile sources
sonata username johndoe --top 2000 --tags ru  # more sites, only those tagged "ru"
sonata username johndoe --all-sites --depth 1 # every site; pivot to linked accounts/emails
sonata phone +49123456789
sonata social johndoe
sonata domain example.com --subdomains --tech --tls
sonata ip 8.8.8.8
sonata ip AS15169
sonata auto <any target>            # detects email / phone / domain / IP / URL / username
sonata sources list [--details] [--category ip] [--enabled] [--json]
sonata sources update [dataset ...] [--force]   # site lists, fingerprints, GeoIP databases
sonata sources test [source ...]               # live self-test with built-in sample targets
sonata sources docs -o docs/SOURCES.md         # regenerate the source catalogue
sonata sites list [name] [--tags ru] [--excluded]  # site catalogue / what a scan would check
sonata sites tags                              # tags usable with --tags
sonata sites test [name ...] [--sites-from maigret --top 300]   # self-test site checks
sonata runs                          # history
sonata report <run_id> --format html [-o report.html]
sonata cache stats | clear [--source NAME] [--expired]
sonata paths                         # where config, history, cache and datasets live
```

Scan options (all scan commands):

| Option | Meaning |
|---|---|
| `-d, --depth N` | Pivot depth (0–5) |
| `-o, --output FILE` | Write a report; format from `--format` or the file suffix |
| `-f, --format` | `json`, `csv`, `html`, `md`, `graphml`, `graph.json` |
| `--proxy URL` | `http://…`, `socks5://…`, `socks5h://…` (remote DNS) |
| `--tor` / `--tor-port N` | Route through Tor (`socks5h`, so DNS also goes through Tor) |
| `-t, --timeout S` | Per-request HTTP timeout |
| `-c, --concurrency N` | Max simultaneous source queries |
| `--only-free` | Skip paid sources |
| `-i, --include` / `-x, --exclude` | Source names, comma-separated or repeated, globs allowed |
| `--allow-grey` | Enable grey-zone sources (see below) |
| `--ignore-robots` | Do not honour `robots.txt` |
| `--no-cache` | Bypass the cache |
| `--show-skipped` | Explain which sources did not run and why |
| `--subdomains`, `--tech`, `--tls` | `domain`/`auto` only: passive subdomain enumeration, web technology fingerprinting, SSL Labs grade |
| `--top N`, `--all-sites` | `username`/`email`/`auto`: number of sites for `site_scan` (default 500 most popular; all ≈ 17 000) |
| `--tags a,b`, `--sites-from list`, `--nsfw` | `username`/`email`/`auto`: site tags, site lists (`sonata`, `custom`, `whatsmyname`, `maigret`, `sherlock`), adult sites |
| `-v / -vv`, `-q` | Verbose / debug logging, quiet mode (prints only the run id) |

Exit codes: `0` success, `1` run failed/incomplete or a self-test failed, `2` usage/config error,
`130` interrupted (partial results are still saved).

## Sources

[`docs/SOURCES.md`](docs/SOURCES.md) lists every source with endpoint, key requirement, limits,
response format, terms-of-service notes and when/how it was verified. It is generated from the
source classes (`sonata sources docs`); the same data is available with
`sonata sources list --details`.

Tiers: **free** — no key; **free_key** — free registration gives a key; **paid** — useful access
requires a paid plan. A source whose key is missing is shown as `disabled: missing key: …` and is
skipped automatically. *Optional* keys only raise limits.

Stage 2 coverage (Domain & IP):

| Group | Sources |
|---|---|
| DNS & registration | `dns_records` (A/AAAA/MX/NS/TXT/SOA/CAA/DNSSEC/HTTPS, SPF, verification tokens), `dns_dmarc` (DMARC/MTA-STS/TLS-RPT), `dns_ptr`, `rdap` (IANA bootstrap, domains/IPs/ASNs), `whois` (port 43, ccTLDs without RDAP), `team_cymru`, `dns_axfr` (grey) |
| Subdomains (`--subdomains`) | `crtsh`, `certspotter`, `hackertarget`, `subdomain_center`, `urlscan_subdomains`, `wayback_subdomains`, `commoncrawl`, `rapiddns`, `netlas_subdomains`, keyed: `securitytrails`, `virustotal_subdomains`, `chaos`, `otx_passive_dns`, `dnsdumpster`, `fullhunt` |
| Web | `http_headers`, `tls_certificate`, `robots_txt`, `sitemap`, `security_txt`, `favicon_hash` (Shodan mmh3), `wayback`, `tranco`, `urlscan`, `web_tech` (`--tech`, Wappalyzer-format fingerprints), `ssllabs` (`--tls`) |
| IP geolocation | `ipinfo`, `ipapi_co`, `ipwhois_io`, `ipapi_is`, `geojs`, `freeipapi`, `ip_guide`, `ripestat_geo`, `ip_api_com` (off by default), offline `dbip_city`/`dbip_asn`, keyed `ipinfo_lite`, `geolite2_city`/`geolite2_asn` |
| Network / ASN | `ripestat_prefix`, `ripestat_abuse`, `ripestat_asn`, `peeringdb`, `robtex`, `reverse_ip`, `netlas_host`, `shodan_internetdb`, `hackertarget_asn` (off by default), keyed `shodan`, `censys` |
| Reputation / threat intel | `greynoise`, `otx`, `pulsedive`, `stopforumspam`, `proxycheck`, `blocklist_de`, `dnsbl` (8 DNSBLs), `tor_exit`, `spamhaus_drop`, `firehol_level1`, `feodo_tracker`, `openphish` (only with `--ignore-robots`), `phishstats`, keyed `abuseipdb`, `virustotal`, `urlhaus`, `threatfox`, `google_safe_browsing` |

Stage 3 coverage (Username & Social):

| Group | Sources |
|---|---|
| Account presence | `site_scan` — Sonata's curated checks (VK, Habr, Pikabu, My.Mail.ru ×4 with implied mailbox, TenChat, Boosty, DonationAlerts, Smart-Lab, Telegram, Bluesky, …) + WhatsMyName + Maigret + Sherlock |

The lists overlap heavily (Maigret grew out of Sherlock), so in a default scan every site is
checked once, with the rule from the first list in the order custom → sonata → WhatsMyName →
Maigret → Sherlock; each finding shows the other lists that know the site (`also_in`).
`--sites-from sherlock` (or any other list) builds the catalogue from that list alone and uses
its own rules — all ~460 usable Sherlock sites. `sonata sites test --sites-from sherlock`
self-tests them and quarantines rules that no longer match the live site.
| Developers | `github`, `github_emails` (emails in public commits), `gitlab`, `codeberg`, `devto`, `huggingface`, `dockerhub`, `npm` (maintainer email), `leetcode` |
| Russian segment | `habr` (card + contacts), `pikabu`, `boosty`, keyed `vk` (VK API service token) |
| Social / messengers | `telegram` (public t.me page), `mastodon`, `bluesky`, `reddit` (Arctic Shift archive), `tiktok` (oEmbed), `gravatar`, keyed `youtube`, grey `instagram` |
| Games | `steam`, `chess_com`, `lichess` |

Profile sources mine bios, websites and contact fields: emails, personal domains and handles on
other platforms (`x.com/…`, `t.me/…`, `github.com/…`) become related entities, so `--depth 1`
follows them automatically.

Services that were checked and are dead or unusable (BGPView, BufferOver, Anubis, ThreatMiner,
PhishTank, Google Cache, …) are listed at the end of `docs/SOURCES.md`.

Stage 4 coverage (Email):

| Group | Sources |
|---|---|
| Address analysis | `email_profile` (MX provider, SPF/DMARC, disposable & free-webmail lists, role account, Gmail canonical form), `microsoft_realm` (Entra ID tenant / ADFS federation) |
| Breaches & leaks | `leakcheck_public` (breach names + leaked field types, no key), `hudsonrock` (info-stealer infections), `stopforumspam_email`, keyed: `hibp` (paid), `leakcheck` (paid), `emailrep`, `hunter` |
| Linked identities | `gravatar_email` (SHA-256 lookup), `pgp_keys` (names and other addresses on PGP keys), `github_commit_author` (GitHub logins and names behind commits) |
| Grey (`--allow-grey`) | registration checks `reg_firefox`, `reg_microsoft`, `reg_adobe`, `reg_lastpass`, `reg_mailru` (Mail.ru group domains); `smtp_verify` (RCPT TO with catch-all detection) |

`leakcheck_public` and `hudsonrock` also accept usernames, so `sonata username` checks leaks too.
Leaked passwords are never stored or displayed, even when a paid API returns them.

### Adding a site check

Create `<config dir>/sites/my-sites.yaml` (`sonata paths` shows the directory):

```yaml
sites:
  - name: Example Forum
    url: https://forum.example.com/members/{username}/
    found_codes: [200]
    missing_codes: [404]
    missing_strings: ["The specified member cannot be found"]
    regex: '^[A-Za-z0-9_]{3,20}$'
    extract: {joined: 'Joined <time[^>]*>([^<]+)'}
    tags: [forum, ru]
    known: [admin]                 # used by `sonata sites test`
```

All fields are documented at the top of
[`src/sonata/data/sites.yaml`](src/sonata/data/sites.yaml). Custom entries take priority over the
built-in and third-party lists for the same site.

## Writing a source

```python
# src/sonata/sources/ip/example.py
from sonata.core.models import Category, Finding, Target, Tier
from sonata.core.registry import register_source
from sonata.core.source import Source
from sonata.core.targets import EntityType


@register_source
class ExampleIP(Source):
    name = "example_ip"
    category = Category.IP
    input_types = frozenset({EntityType.IP})
    tier = Tier.FREE_KEY
    api_keys = ("EXAMPLE_API_KEY",)
    rate_limit = 1.0
    endpoint = "https://api.example.com/v1/ip/{ip}"
    tos_notes = "Non-commercial use only."

    async def query(self, target: Target) -> list[Finding]:
        url = self.endpoint.format(ip=target.value)
        data = await self.http.get_json(url, headers={"Authorization": self.key()})
        if not data:
            return []
        return [
            self.finding(
                target, "geo", f"{data['city']}, {data['country']}", data=data, url=url,
                related=[self.related(EntityType.ASN, data["asn"], "announced_by")],
            )
        ]
```

Drop the file into the matching `sources/<category>/` package — it is discovered automatically.

A profile source for one platform derives from `ProfileSource`
(`sonata/sources/social/_base.py`): implement `fetch_profile(username)` returning a `Profile`
and links, emails and handles in the bio become pivots automatically.
External packages can expose sources through the `sonata.sources` entry-point group.

## Data locations

| | Windows | Linux |
|---|---|---|
| Config (`config.yaml`, `.env`) | `%APPDATA%\sonata` | `~/.config/sonata` |
| History, datasets | `%APPDATA%\sonata` | `~/.local/share/sonata` |
| Cache | `%LOCALAPPDATA%\sonata\Cache` | `~/.cache/sonata` |

`SONATA_HOME=/some/dir` puts everything under one directory.

## Third-party datasets and attribution

Datasets are **not** included in this repository. `sonata sources update` downloads them into
the per-user data directory, where they keep their original licences:

| Dataset | Licence | Source |
|---|---|---|
| WhatsMyName (`wmn-data.json`) | CC BY-SA 4.0 — © Micah Hoffman (WebBreacher) and contributors | https://github.com/WebBreacher/WhatsMyName |
| disposable-email-domains | CC0-1.0 | https://github.com/disposable-email-domains/disposable-email-domains |
| free-email-domains | MIT — Kiko Beats and contributors | https://github.com/Kikobeats/free-email-domains |
| Sherlock (`data.json`) | MIT — Sherlock Project contributors | https://github.com/sherlock-project/sherlock |
| Maigret (`data.json`) | MIT — Soxoj and contributors | https://github.com/soxoj/maigret |
| webappanalyzer (technology fingerprints) | GPL-3.0 — enthec and contributors (fork of the Wappalyzer fingerprints) | https://github.com/enthec/webappanalyzer |
| DB-IP City Lite / ASN Lite | CC BY 4.0 — "IP Geolocation by DB-IP" | https://db-ip.com |
| MaxMind GeoLite2 City / ASN (free account) | GeoLite2 EULA — "This product includes GeoLite2 data created by MaxMind" | https://www.maxmind.com |

If you redistribute a modified WhatsMyName dataset, the CC BY-SA 4.0 share-alike terms apply to it.
The GPL-3.0 fingerprints are data loaded at runtime and are not distributed with Sonata (MIT).

## Legal notice and responsible use

**Disclaimer.** Sonata is provided for lawful purposes only: security research on assets you own
or are authorised to test, due diligence, journalism, fraud prevention, academic research and
similar legitimate interests. The authors accept no liability for misuse. You alone are
responsible for complying with the laws of your jurisdiction and of the jurisdictions of the
people and systems you investigate, and with the terms of service of every data provider.

**Personal data (GDPR and similar laws).** Email addresses, usernames, phone numbers, IP addresses
and account data are personal data under the EU GDPR, UK GDPR, the Russian Federal Law No. 152-FZ
"On Personal Data", California CCPA/CPRA and comparable laws. Before collecting or storing them:

- have a lawful basis (e.g. legitimate interest with a documented balancing test, consent,
  legal obligation) and a defined purpose;
- collect only what the purpose needs (data minimisation) and delete it when no longer needed —
  Sonata keeps history and cache locally; use `sonata cache clear` and remove old runs;
- protect stored results (the SQLite files contain everything that was found);
- respect data-subject rights (access, erasure, objection) where they apply;
- be aware that some countries restrict collection of data about individuals without their
  knowledge, profiling, or processing of special-category data.

**Responsible-use guidelines.**

- Do not stalk, harass, dox or intimidate anyone; do not use results for discrimination.
- Prefer official APIs; keep rate limits low; do not try to bypass authentication, CAPTCHAs or
  paywalls.
- Treat findings as leads, not facts: accounts with the same name may belong to different people.
  Every finding carries a confidence value and the evidence URL — verify before acting.
- Leak/breach sources only show *that* data appeared in a breach; never use leaked credentials.

**Grey-zone sources (`--allow-grey`, off by default).** Some techniques are legal in many places
but conflict with providers' terms of service or put an account at risk:

- *Holehe-style registration checks* (`reg_*`) call the endpoints of sign-up/login forms. Sonata's
  checks never trigger password resets or emails to the owner, but automated use violates the
  services' terms and may be rate-limited.
- *Telegram phone lookup* imports the number as a contact into **your own** Telegram account via
  Telethon. Telegram actively limits and **may ban accounts** that do this at scale. Use a
  dedicated account, at your own risk.
- *Instagram* (`instagram`) uses the unofficial web profile endpoint for public metadata only;
  scraping is prohibited by Instagram's terms and is aggressively rate-limited. TikTok is covered
  through its official oEmbed endpoint and is not grey.
- *SMTP mailbox verification* talks directly to mail servers; it may be logged as abuse and is
  often blocked by ISPs (outbound port 25).
- *DNS zone transfer (`dns_axfr`)* asks the target's nameservers for the whole zone. It is a
  standard protocol operation but is commonly treated as hostile reconnaissance — use only on
  infrastructure you are authorised to assess.

**Active vs passive.** Most Domain & IP sources are passive (third-party databases). Sources that
contact the target itself — `http_headers`, `tls_certificate`, `robots_txt`, `sitemap`,
`security_txt`, `favicon_hash`, `web_tech` — send a handful of ordinary requests, comparable to a
browser visit. Exclude them with `-x http_headers,tls_certificate,...` when you must stay fully
passive.

**Username scans** (`site_scan`) send one request per site to the public profile URL (or the
site's public API), like a person opening the page. robots.txt is honoured for profile pages, so
some sites are reported as "not checked because of robots.txt"; API probes of curated checks
(`api: true`) are not crawling and skip robots.txt. Matches are leads: a common username on many
sites rarely belongs to one person.

Enabling `--allow-grey` prints a warning each run. **robots.txt** is honoured by default for
scraping sources; `--ignore-robots` disables that (also with a warning).

## Development

```bash
pytest                 # tests (HTTP mocked with respx, DNS and sockets faked; no network)
sonata sources test    # live check of every source against its sample target
sonata sources docs -o docs/SOURCES.md   # after adding or changing sources
ruff check src tests
ruff format src tests
mypy
```

## Roadmap

0. Architecture ✔
1. Core: models, registry, HTTP, rate limiter, cache, engine, CLI, reports, Shodan InternetDB ✔
2. Domain & IP: 76 sources ✔
3. Username & Social: declarative engine, WhatsMyName / Sherlock / Maigret import, 24 profile sources ✔
4. Email: 17 sources (breaches, info-stealers, Gravatar/PGP/GitHub identities, grey registration and SMTP checks) ✔
5. Phone
6. Correlation graph, HTML graph view, smarter `auto` mode
7. New tools: file metadata, photo geolocation, crypto/blockchain, company registries, …

## License

MIT — see [LICENSE](LICENSE). Third-party datasets keep their own licences (see above).
