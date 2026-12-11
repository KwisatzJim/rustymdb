# RustyMDb

A self-hosted movie, TV and people browser for **macOS and Linux**, written in
Rust with Axum, Askama, SQLite, plain CSS and a little JavaScript. No separate
frontend build or database server is required.

IMDb datasets are the primary source. Optional TMDB access adds missing details,
artwork and discovery features. Templates, styles and scripts are embedded in
the executable.

## Features

- Local title and People search with filters, pagination and IMDb ID lookup.
- Movie and TV pages with IMDb ratings, principal cast, directors and writers.
- Collapsible TV seasons with lazily loaded episode lists and pagination.
- Person biographies, profile photos and filmographies with verified local links.
- Optional TMDB storylines, expanded credits, trailers, recommendations and collections.
- Shared watchlist with watched status, notes and filters.
- Maintenance jobs, optional refresh/backup schedules and opt-in backup retention.
- Verified SQLite backups and a helper for preparing restores separately from live data.
- Responsive pages with keyboard-accessible controls and a floating Back to top link.

## Screenshots

![RustyMDb home page](docs/images/home.jpg)

![Collapsible TV seasons](docs/images/seasons.jpg)

The season screenshot uses synthetic demonstration data, not a personal watchlist
or bundled provider artwork.

## Quick start

Install the current stable Rust toolchain and your platform's C compiler/linker
(Xcode Command Line Tools on macOS, or build-essential on Debian/Ubuntu).
Then, from a copy of this repository:

```sh
cargo run --locked
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000). Stop with Ctrl-C.
Persistent data is stored in `data/rustymdb.sqlite3` by default. SQLite is bundled.
A fresh installation has no datasets; title search can initially use IMDb's
suggestion service, which may be unavailable or blocked by IMDb.

For an optimized build:

```sh
cargo build --release --locked
./target/release/rustymdb
```

## Import IMDb data

These commands download official IMDb datasets and import them transactionally.
Run them one at a time; allow several gigabytes of storage and potentially lengthy
downloads. Failed imports preserve the previous committed dataset.

```sh
cargo run --release --locked -- import-ratings
cargo run --release --locked -- import-titles
cargo run --release --locked -- import-credits
cargo run --release --locked -- import-cast
cargo run --release --locked -- import-episodes
```

Title and People indexes are built during the corresponding imports. Existing
installations can rebuild them with `index-titles` or `index-people`. Import
credits/people before importing cast. Once the server is running, the Maintenance
tab provides the same operations and shows job progress. Only one maintenance job
runs at a time. Avoid separate manual imports while a maintenance job is running.

The datasets are offered for personal and non-commercial use under IMDb's terms:
[IMDb Non-Commercial Datasets](https://data.imdb.com/non-commercial-datasets/).
No datasets, provider images or user databases are distributed in this repository.

## Optional TMDB setup

Open **Options** for step-by-step account/API access instructions. Save either a
TMDB API Read Access Token or v3 API key. The application verifies it before
activation and makes no TMDB requests while unconfigured. Never enter your TMDB
account password into RustyMDb.

Credentials are stored in an owner-only `tmdb-credentials.json` file in the data
directory, separately from SQLite. They are excluded from database-only backups
and are never returned to the browser or included in image URLs. Configure them
again after restoring to another data directory.

IMDb IDs establish title/person matches. Names and release years are never used
to guess a mapping. TMDB coverage can differ from IMDb; each section identifies
its source. Trailers are external links, with no embedded player or autoplay.

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `RUSTYMDB_BIND` | `127.0.0.1:3000` | Listening address and port |
| `RUSTYMDB_ALLOWED_HOSTS` | Local addresses and concrete bind IP | Additional comma-separated HTTP authorities, including ports when used |
| `RUSTYMDB_DATA_DIR` | `data` | Persistent data directory |
| `RUSTYMDB_IMAGE_CACHE_MB` | `512` | Maximum cached artwork payload in MiB (1–16384) |

For example:

```sh
RUSTYMDB_DATA_DIR=/path/to/data RUSTYMDB_BIND=127.0.0.1:3000 ./target/release/rustymdb
```

The application reads environment variables; it does **not** automatically load a
`.env` file. The example systemd service loads its environment file explicitly.

## Deployment and access

**This is a single-household/trusted-network application with no login system.**
Everyone who can reach it shares the watchlist, notes, API configuration and
maintenance controls. Form tokens protect against forged submissions; they do
not provide user authentication. Do not expose an unauthenticated instance to
the public internet. Use a trusted private network or an authenticating reverse
proxy with HTTPS.

For private-network access, bind to an appropriate interface or `0.0.0.0:3000`
and apply your host/network access controls. Keep other applications' ports and
HTTPS routes separate: a Tailscale Serve rule on `/` port 443 can take over an
existing service at the same hostname.

Requests must use an approved hostname and port. Localhost, loopback IPs and a
concrete bind IP are allowed automatically at the actual listening port. For a
wildcard bind (`0.0.0.0` or `[::]`), explicitly add the LAN IPs/names clients use.
For example, `RUSTYMDB_ALLOWED_HOSTS=192.168.1.20:3000,movies.home.arpa` permits
that LAN address and an HTTPS proxy using `movies.home.arpa` without a port.
Use authorities only, without `http://`, paths or wildcards. Ports are exact:
`movies.home.arpa` and `movies.home.arpa:8443` are separate entries.
A reverse proxy must preserve an approved `Host` or set it to an approved backend
authority. Forwarded-host headers do not grant access. This check prevents DNS
rebinding; it does not replace network access controls or authentication.

See [Linux service setup](docs/linux-deployment.md) and
[backup, retention and restore](docs/backup-and-restore.md).

## Validation

```sh
cargo fmt --check
cargo test --locked -- --test-threads=1
cargo clippy --locked --all-targets -- -D warnings
cargo build --release --locked
python3 deploy/test-restore.py
```

Tests use generated fixtures and local mock servers; no IMDb download or TMDB key
is required. Single-threaded test execution avoids file-lock inheritance races
when the maintenance tests spawn subprocesses. GitHub Actions is configured to
run these checks on Linux and macOS.

## License and data attribution

The application source is [MIT licensed](LICENSE). That license does not grant
rights to IMDb/TMDB datasets, API content, artwork, trademarks or third-party
libraries. See [third-party notices](THIRD_PARTY_NOTICES.md) and the generated
[dependency license inventory](docs/dependency-licenses.md).

This product uses the TMDB API but is not endorsed or certified by TMDB.
The TMDB logo is used for attribution; RustyMDb is not affiliated with IMDb or TMDB.

### Local IMDb person details

Person pages show IMDb birth/death years, primary professions, and known-for titles
without requiring TMDB credentials. Existing installations must refresh credits in
Maintenance (or run `rustymdb import-credits`) once after upgrading to populate
these fields. This uses the existing `name.basics` download; no additional dataset
is needed. Unknown fields stay blank. Known-for titles link to local title pages;
when a title is absent from the local catalog its IMDb ID is shown instead.
IMDb information remains separately labeled from TMDB biographies and full dates.

### Age ratings and regional releases

With TMDB configured, title pages include a collapsible **Age ratings and release
dates** section when data is available. Movies show country codes, certifications,
and release dates by type (premiere, limited theatrical, theatrical, digital,
physical, TV). TV series show country-specific content ratings; these are series
ratings, not episode-specific certifications. Missing certifications are labeled
“Not supplied.” Dates use YYYY-MM-DD. Existing positive TMDB title caches refresh
on the next visit after this upgrade to fetch the additional fields. IMDb fields
remain unchanged. No requests are made without saved TMDB credentials.

### Where to watch

Options → Where to watch saves a shared two-letter viewing country (default US).
With TMDB configured, movie and series pages show a collapsible provider section
with subscription, free, ad-supported, rental and purchase groups when listed.
Availability is provided by JustWatch via TMDB and cached for up to 24 hours.
The TMDB viewing-options link leads to provider links; RustyMDb does not embed
provider players or check subscriptions. No listing does not establish that a
title is unavailable. Episode pages do not inherit series availability.
The country setting is stored in SQLite and included in database backups.

### Plot keywords

When TMDB supplies keywords for a movie or series, its title page includes a
collapsed **Plot keywords** section. These describe themes separately from genres
and may contain spoilers. Duplicate keywords are combined; keywords are plain
text, not search links. Existing cached details refresh on the next visit after
this update. Credentials are required; episode pages do not inherit series keywords.

### Image galleries

Movie and series pages show a collapsible TMDB gallery when artwork is available,
with up to 12 posters, backgrounds, and title logos per category. English and
language-neutral artwork is requested. Thumbnails load lazily; selecting one
opens a larger image through RustyMDb. Images use the local proxy/cache (24 hours),
validated provider filenames, no redirects, and the existing 5 MiB download
limit. Unsupported formats are omitted. TMDB credentials are required even for
cached gallery image requests. Episode galleries are not included.

### Alternative titles

Movie and series pages include a collapsible **Alternative titles** section when
TMDB provides regional names. Titles are grouped by country code, retaining
provider labels such as working title and Unicode text. Exact duplicate entries
are removed; names from different countries remain visible. This adds display
information only: local search still uses the existing IMDb title index. No
`title.akas` download is needed. Credentials are required, and existing cached
title supplements refresh on the next visit after upgrading.

### Artwork cache limits

Expired artwork is removed at startup, hourly, and on cache writes. The image
cache defaults to 512 MiB of image payload; set `RUSTYMDB_IMAGE_CACHE_MB` to a
whole number from 1 to 16384 to change it. Images expiring soonest are evicted
first when the limit is reached. Images larger than the limit are served without
being cached. Watchlists, notes, datasets, and backups are not pruned by this
cleanup. Cleanup may wait until a dataset import releases SQLite's write lock.
SQLite reuses freed pages; an existing database file does not immediately shrink,
and the limit excludes database/index overhead and other tables.

Gallery URLs identify artwork by filename, so provider reordering cannot change
which image an existing URL represents. Removed artwork may return not found.
Missing TMDB items are cached as absent instead of pausing unrelated requests;
network failures, HTTP 429, and server errors retain the shared retry pause.

When retention is enabled, the next successful scheduled backup reconciles interrupted retention entries. Files that no longer match their recorded identity are preserved.
