# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

This is a **data and tooling repository** for [LAN cache](https://github.com/lancachenet/monolithic) DNS redirection — not a web app or API. The executable workflow is the DNS config generators under `scripts/`.

### System dependencies

- **bash** and **jq** are required. `jq` is the only installable dependency; everything else is plain text hostname lists and JSON metadata.

### Running the generators (core workflow)

1. Ensure `scripts/config.json` exists (copy from `scripts/config.example.json` if missing).
2. From `scripts/`, run:
   - `bash create-dnsmasq.sh` → writes `scripts/output/dnsmasq/`
   - `bash create-unbound.sh` → writes `scripts/output/unbound/`
3. Inspect `lancache.conf`, `hosts/*.hosts`, or `unbound/*.conf` for expected cache-server IPs and hostnames.

See `scripts/README.md` for deployment notes (dnsmasq, Unbound, Pi-hole).

### Lint / tests / CI

There is **no** in-repo linter, test suite, or GitHub Actions workflow. Validation is manual: run the generation scripts and verify output, or cross-check `cache_domains.json` entries against `*.txt` hostname files.

### External E2E (not in this repo)

Full game-download caching requires the external **lancachenet** stack (DNS redirector + nginx cache server, optionally sniproxy). See `faq.md` and issue/PR templates for production-like validation expectations.

### Known data quirks

- `cache_domains.json` references `twitch.txt`, which is not present in the repo; generation still creates an empty `twitch.hosts` entry.
