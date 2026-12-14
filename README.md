# Sonata

Modular, asynchronous OSINT framework for Python 3.11+. The goal is the largest possible number of
data sources with the least code per source: a new API source is a 20–50 line class, a new
"does this account exist" site is one YAML/JSON entry.

> **Status: stage 1 (core).** The engine, CLI, storage, cache, reports and one reference source
> (Shodan InternetDB) are in place. Domain/IP, username/social, email and phone sources arrive in
> the next stages — see the roadmap below.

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
cd D:\Coding\Sonata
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
sonata username johndoe --depth 2
sonata phone +49123456789
sonata social johndoe
sonata domain example.com --subdomains --tech
sonata ip 8.8.8.8
sonata auto <any target>            # detects email / phone / domain / IP / URL / username
sonata sources list [--details] [--category ip] [--enabled] [--json]
sonata sources update [whatsmyname sherlock maigret] [--force]
sonata sources test [source ...]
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
| `-v / -vv`, `-q` | Verbose / debug logging, quiet mode (prints only the run id) |

Exit codes: `0` success, `1` run failed/incomplete or a self-test failed, `2` usage/config error,
`130` interrupted (partial results are still saved).

## Sources

`docs/SOURCES.md` lists every source with endpoint, key requirement, limits, response format and
terms-of-service notes. The same data is available offline with `sonata sources list --details`.

Tiers: **free** — no key; **free_key** — free registration gives a key; **paid** — useful access
requires a paid plan. A source whose key is missing is shown as `disabled: missing key: …` and is
skipped automatically.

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
External packages can expose sources through the `sonata.sources` entry-point group.

## Data locations

| | Windows | Linux |
|---|---|---|
| Config (`config.yaml`, `.env`) | `%APPDATA%\sonata` | `~/.config/sonata` |
| History, datasets | `%APPDATA%\sonata` | `~/.local/share/sonata` |
| Cache | `%LOCALAPPDATA%\sonata\Cache` | `~/.cache/sonata` |

`SONATA_HOME=/some/dir` puts everything under one directory.

## Third-party datasets and attribution

Site lists are **not** included in this repository. `sonata sources update` downloads them into
the per-user data directory, where they keep their original licences:

| Dataset | Licence | Source |
|---|---|---|
| WhatsMyName (`wmn-data.json`) | CC BY-SA 4.0 — © Micah Hoffman (WebBreacher) and contributors | https://github.com/WebBreacher/WhatsMyName |
| Sherlock (`data.json`) | MIT — Sherlock Project contributors | https://github.com/sherlock-project/sherlock |
| Maigret (`data.json`) | MIT — Soxoj and contributors | https://github.com/soxoj/maigret |

If you redistribute a modified WhatsMyName dataset, the CC BY-SA 4.0 share-alike terms apply to it.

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

- *Holehe-style registration checks* use password-reset/sign-up endpoints and violate the terms of
  most services; they may trigger security notifications to the account owner.
- *Telegram phone lookup* imports the number as a contact into **your own** Telegram account via
  Telethon. Telegram actively limits and **may ban accounts** that do this at scale. Use a
  dedicated account, at your own risk.
- *Instagram/TikTok scraping* retrieves public metadata only, but scraping is prohibited by their
  terms and is aggressively rate-limited.
- *SMTP mailbox verification* talks directly to mail servers; it may be logged as abuse and is
  often blocked by ISPs (outbound port 25).

Enabling `--allow-grey` prints a warning each run. **robots.txt** is honoured by default for
scraping sources; `--ignore-robots` disables that (also with a warning).

## Development

```bash
pytest                 # tests (HTTP mocked with respx; no network access)
ruff check src tests
ruff format src tests
mypy
```

## Roadmap

0. Architecture ✔
1. Core: models, registry, HTTP, rate limiter, cache, engine, CLI, reports, Shodan InternetDB ✔
2. Domain & IP: 15+ sources
3. Username & Social: declarative engine, WhatsMyName / Sherlock / Maigret import
4. Email
5. Phone
6. Correlation graph, HTML graph view, smarter `auto` mode
7. New tools: file metadata, photo geolocation, crypto/blockchain, company registries, …

## License

MIT — see [LICENSE](LICENSE). Third-party datasets keep their own licences (see above).
