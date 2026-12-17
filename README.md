### Sonata

An OSINT tool for the command line. . The goal is the largest possible number of
data sources with the least code. Give it an email, username, phone number, domain or IP and
it asks 130+ sources what they know, follows the leads it finds, and puts everything into one
report with a graph of how the pieces connect.

```text
$ sonata auto jdoe@example.com https://github.com/jdoe -d 1 -o case.html
```

What it covers:

- **Email** — breaches and info-stealer logs, Gravatar/PGP/GitHub identities behind the
  address, mail provider and SPF/DMARC, disposable and role addresses.
- **Username** — account check on 500 popular sites by default (up to ~17 000 from the
  WhatsMyName, Maigret and Sherlock lists), plus detailed profiles from GitHub, VK, Habr,
  Telegram, Reddit, Bluesky, Mastodon, Steam and others.
- **Phone** — country, line type and original carrier, the Russian numbering plan (operator,
  region, INN), "who called me" reviews, leaks, optional paid validators.
- **Domain and IP** — DNS, WHOIS/RDAP, subdomains from certificate logs and archives, web stack,
  TLS, geolocation, ASN, open ports, blocklists and threat feeds.
- **Your own leak databases** — import CSV dumps, combo lists or JSON you have, and every
  email, username, phone and IP scan looks them up offline.
- **Correlation** — which identifiers belong together, how many independent sources back each
  one, and a short list of what deserves attention first.

Most sources work without API keys. The ones that need a key switch on when you add it.

## Install

Python 3.11–3.13, Windows or Linux.

```bash
git clone https://github.com/luvlately/Sonata
cd Sonata
python -m venv .venv
.venv\Scripts\activate          # Linux: source .venv/bin/activate
pip install -e .
```

Optional extras: `pip install -e ".[geoip]"` for offline GeoIP databases,
`".[telegram]"` for the Telegram phone lookup, `".[dev]"` for tests and linters.

API keys go into `.env` (copy `.env.example`); settings into `config.yaml` (copy
`config.example.yaml`). Both are looked up in the current directory first, then in the user
config directory — `sonata paths` shows where that is.

## Usage

```bash
sonata email jdoe@example.com
sonata username jdoe --tags ru -o jdoe.html
sonata phone "8 916 123-45-67"
sonata domain example.com --subdomains --tech
sonata ip 8.8.8.8
sonata auto <anything>              # email, phone, domain, IP, URL, @handle, profile link
```

`sonata` alone shows the commands; `sonata -h` adds a one-line description of every command
and option; `sonata <command> -h` shows all options of one command. The ones you'll use most:

| Option | |
|---|---|
| `-d N` | Follow found emails, usernames and domains N levels deep |
| `-o FILE`, `-f FORMAT` | Save a report: `html`, `json`, `csv`, `md`, `graphml`, `graph.json` |
| `-i` / `-x SOURCES` | Run only / skip these sources (comma-separated, globs like `reg_*`) |
| `--allow-grey` | Enable sources that are against some service's terms (see below) |
| `--tor`, `--proxy URL` | Route traffic through Tor or a proxy |
| `--top N`, `--all-sites`, `--tags` | How many and which sites the username check covers |
| `--show-skipped` | Explain why sources did not run |

Every run is saved. `sonata runs` lists them and `sonata report <id> -f html` renders one again.

```bash
sonata sources list --details   # all sources: enabled or not and why, endpoint, limits, terms
sonata sources update           # download site lists, GeoIP and numbering-plan data
sonata sources test             # check sources against live services
sonata sites list --tags ru     # which sites the username check would visit
sonata sites test               # verify site rules; broken ones are skipped afterwards
sonata cache clear
```

## Your own leak databases

If you have leak files(YOUR OWN, not someonce personal information), Sonata can search them. Nothing is downloaded for you: you import
files you already have, and they stay on your machine.

```bash
sonata leaks import dump.csv combo.txt users.jsonl
sonata leaks list
sonata leaks search jdoe@example.com          # only your databases, nothing else
sonata email jdoe@example.com                 # a normal scan includes them (local_leaks)
sonata leaks remove dump
```

Supported: CSV/TSV/`;`/`|` tables with or without a header, `email:password` and
`user:password` combo lists, JSON Lines and JSON arrays (nested objects are flattened). Columns
are recognised by name (`E-Mail`, `login`, `пароль`, `reg_ip` …) or by what the values look
like. If that fails, name them: `--columns email,password,ip`. The encoding (UTF-8, cp1251,
latin-1) is detected; `--encoding` overrides it.

Files up to 1 MB are searched in place, line by line, so keep them where they are. Bigger files
are indexed into SQLite in the data directory: a million-line combo list imports in about 15
seconds and is searched in milliseconds, and the original file can be deleted afterwards.
`--raw` and `--index` force either mode; `leaks.raw_max_mb` in the config moves the threshold.

Records are matched by email, username, phone (any spelling: `8 916…`, `+7 (916)…`) and IP.
Other identifiers in a matching record become graph links and, with `-d`, new targets. Passwords
and hashes are masked (`h***2`) unless you pass `--show-secrets` or set `leaks.show_secrets`.

`examples/leaks/` has three small files with made-up data to try it on.

## Sources

[docs/SOURCES.md](docs/SOURCES.md) lists all 133 sources with endpoint, key, limits, response
format, terms of service and when each was last checked. It also lists services I checked and
did not use, and why. Quick numbers: 104 work without a key, 26 need a free key, 3 are paid. A source without its key
is simply skipped; `sonata sources list` says so.

### Phone numbers

Numbers are converted to international format first (`8 916 …` → `+7916…`). A number without
a country code is read as a number of `phone.default_region` (RU by default).

Carrier data — from libphonenumber and from the Russian numbering plan — is the operator the
number range was issued to. Ported numbers still show the old operator.

The numbering plan comes from the Ministry of Digital Development's open data portal, whose TLS
certificate is signed by the Russian Trusted Root CA. That CA is not in standard trust stores,
so Sonata ships it and trusts it for this one download only.

## Where files are kept

| | Windows | Linux |
|---|---|---|
| `config.yaml`, `.env` | `%APPDATA%\sonata` | `~/.config/sonata` |
| run history, datasets, leak indexes | `%APPDATA%\sonata` | `~/.local/share/sonata` |
| cache | `%LOCALAPPDATA%\sonata\Cache` | `~/.cache/sonata` |

`SONATA_HOME=/some/dir` puts everything into one directory.

## Datasets and licences

Sonata's code is MIT. Datasets are not part of this repository; they are downloaded into the
data directory and keep their own licences:

| Dataset | Licence | Source |
|---|---|---|
| WhatsMyName | CC BY-SA 4.0, Micah Hoffman and contributors | https://github.com/WebBreacher/WhatsMyName |
| Sherlock | MIT, Sherlock Project | https://github.com/sherlock-project/sherlock |
| Maigret | MIT, Soxoj and contributors | https://github.com/soxoj/maigret |
| webappanalyzer | GPL-3.0, enthec (fork of Wappalyzer fingerprints) | https://github.com/enthec/webappanalyzer |
| disposable-email-domains | CC0-1.0 | https://github.com/disposable-email-domains/disposable-email-domains |
| free-email-domains | MIT, Kiko Beats | https://github.com/Kikobeats/free-email-domains |
| Russian numbering plan | Open data, free reuse — Минцифры России | https://opendata.digital.gov.ru/registry/numeric |
| DB-IP City/ASN Lite | CC BY 4.0, "IP Geolocation by DB-IP" | https://db-ip.com |
| MaxMind GeoLite2 (free account) | GeoLite2 EULA | https://www.maxmind.com |

The GPL fingerprints are loaded at runtime and not distributed with Sonata.

### Legal and responsible use. Only for legal purpose.

Use Sonata only where you have a legitimate reason: security work on systems you are allowed to
test, due diligence, journalism, fraud prevention, research. You are responsible for following
the law where you and the people you look up are, and the terms of the services you query.

Email addresses, usernames, phone numbers and IPs are personal data under the GDPR, Russia's
152-FZ, the CCPA and similar laws. Have a lawful basis and a clear purpose, collect only what
you need, keep the results safe (the history database contains everything found) and delete
them when you're done — `sonata cache clear` and removing old runs.

Don't use it to stalk, harass or expose anyone. Treat findings as leads: two accounts with the
same name are often two different people. Every finding has a confidence value and a link to
its evidence. Online breach sources only say *that* an address appeared in a leak; Sonata never
shows passwords from them, even when a paid API returns them. Leak files you import yourself are
your responsibility: owning or processing such data is illegal in some countries. 

robots.txt is respected for scraped pages. `--ignore-robots` turns that off.

## Development

```bash
pip install -e ".[dev]"
pytest                  # no network: HTTP is mocked, DNS and sockets are faked
ruff check src tests
ruff format src tests
mypy
sonata sources docs -o docs/SOURCES.md    # after changing sources
```

[docs/ROADMAP.md](docs/ROADMAP.md) has ideas for what to build next.

## License

MIT, see [LICENSE](LICENSE).

