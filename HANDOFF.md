# ELO Master engineering handoff

Start here. The Houston path runs on one machine with Python and SQLite. No Supabase deployment, provider key or account is required. Other directories contain the original ELO capital-research application. Its external stores and jobs remain separate. Do not run its deployment, outreach, sheet or scheduled scripts to start Master.

## Reproduce from the ZIP

Use macOS or Linux, a POSIX shell, Python 3.12 with SQLite, and uv. Tested on macOS arm64 with uv 0.11.13 and CPython 3.12.13. Run from the extracted directory containing this file. A first dependency install needs package registry access. No .env is necessary. Keep the checkout writable. Do not sync a live data directory into the repository.

```sh
uv sync --python 3.12 --frozen --only-group master --no-install-project
.venv/bin/python handoff/verify.py
.venv/bin/python -m elo.master serve --port 8791
```

Open [the local workspace](http://127.0.0.1:8791/). Stop with Control-C. The verification command uses its own temporary directory, a random loopback port and synthetic records. The normal dashboard should start with no owner records on a new machine. A clean startup does not require a connection audit. The alternative pip install for just this path is `python3.12 -m venv .venv` followed by `.venv/bin/python -m pip install --require-hashes -r requirements-master.lock`. On macOS the included ELO Master.command starts an existing .venv on the default port.

## See the synthetic batch in a separate dashboard

Run this block from the root after the minimal install. All exported variables are confined to a subshell. Stop the demo with Control-C. The private temporary folder remains available for inspection.

```sh
(
  set -eu
  umask 077
  export ELO_MASTER_DIR="$(mktemp -d)"
  export ELO_OWNER_INTAKE=""
  echo "$ELO_MASTER_DIR"
  RAW="handoff/fixtures/owners/raw.csv"
  STAGE="$ELO_MASTER_DIR/stage"
  .venv/bin/python -m elo.master.owner_import "$RAW" --out "$STAGE"
  diff -ru handoff/fixtures/owners/expected "$STAGE"
  cat "$STAGE/review.csv"
  .venv/bin/python -m elo.master.save_owners "$RAW" "$STAGE" --replace-snapshot
  .venv/bin/python -m elo.master houston --cap 300000
  .venv/bin/python -m elo.master serve --port 8792
)
```

Open [the isolated example](http://127.0.0.1:8792/). Look for the yellow synthetic banner. The example has eight input events, one duplicate, one superseded observation and six current decisions. At the $400,000 ceiling two direct rows survive, one still needs pricing, one goes to review and three are excluded. The default $300,000 view shows DEMO-A only. The $260,000 bid less $245,000 seller price and $5,000 direct costs leaves exactly $10,000. The $9,999 case is excluded. Select **Import decisions** and Run to see all six reasons. The header totals always refer to the whole active snapshot at $400,000, independent of the last result filter.

## Run with authorized operator input

1. Read [Facebook source checks](handoff/FACEBOOK.md) and [input contract](handoff/OWNERS.md). Use the header in [the blank template](handoff/fixtures/owners/template.csv). Enter only anonymous property references and property facts from permitted invitations. Keep any necessary mapping to an original post in an operator-controlled system outside this project. Use the same deal ID across sources for the same property. Owner assertions and invitation status require independent checks.
2. Set ELO_MASTER_DIR to a dedicated private absolute directory in the shell or .env, use the same setting for the server and commands, and leave ELO_OWNER_INTAKE unset. Run the owner_import command above with your own RAW and a new empty STAGE. Review all normalized rows, exclusions, dates and superseded events. Raw files should stay outside the checkout.
3. **Each save replaces the full active snapshot.** An omission removes that property from the next active view. Include explicit, newer withdrawals. Never save a partial batch as a full replacement. Run save_owners only after review. It regenerates the three files from the raw bytes, compares them to the reviewed stage, and saves the regenerated version atomically. CLI demo IDs are blocked in the default operator store. Use a separate directory even when experimenting with custom IDs.
4. Reload the dashboard and click Run. Old results are snapshots. Check timestamp and digest before acting. Use **Verify source** for unresolved evidence. An unknown bid, price or cost remains unpriced. Only the priced subset has passed spread arithmetic. No one is contacted, identified, or sent an offer by the software.

## Implementation map

| Component | Contract and actual behavior |
|---|---|
| Source | [owner_import.py](elo/master/owner_import.py) exposes stage(source, out). UTF-8 CSV with exact headers, explicit time zones, aliases and whole dollars. Outputs [expected files](handoff/fixtures/owners/expected). No Facebook crawler, login integration or automatic ownership, MLS or title lookup. |
| Evidence and dedupe | SHA-256 of raw bytes and event status, alias, row and UTC timestamp. A source reference must map consistently within a batch. Latest instant per deal wins, identical same-time events collapse, conflicting same-time events abort. No fuzzy address matching. Retain the authorized original separately for audit. |
| Database | [bridge.py](elo/master/bridge.py) creates owner_snapshots on first commit. One local owners.sqlite3 database, versioned JSON batches, unique digest, transaction lock and current read by sequence. [Storage and recovery details](handoff/BRIDGE.md). No hosted migrations, object bucket, service role or RLS in this path. Store permissions are OS-level. Back up the database with the process stopped. Snapshot history persists until manually removed. |
| Qualification | [houston.py](elo/master/houston.py) screens 77xxx single-family homes, invited offers, three allowed source types and owner/listing/representation flags. It rejects known agents, public portal inventory, withdrawn offers and intermediary records. A group post alone cannot prove exclusive access. ZIP prefix is a pilot heuristic, not a driving-time calculation. |
| Economics | Owner price must be positive and within the chosen cap if known. Net = entered buyer bid − seller price − entered direct costs. $10,000 is inclusive. No automatic ARV, repairs, closing costs, buyer-verification service or realized-profit calculation. Include each cost once. Blank costs remain unknown. |
| Routing | [collect.py](elo/master/collect.py) defines ROUTES, choose, collect(kind, query, cap) and owner_run. Register the source in ROUTES and TOOLS, optionally choose, then add a tested collector and Stop messages. Normal results have title, detail, url and tag. Houston adds deal_id and pins the snapshot digest. Connections use separate health result fields. |
| Execution | [__main__.py](elo/master/__main__.py) runs the CLI and a loopback HTTP server. Manual starts only. In-process thread per dashboard job, max three, one per kind, per-kind cooldown 2 seconds, page 3, news 6, health 60. CLI processes do not share this limiter. No durable scheduler or automatic retry in Master. Legacy scripts and Railway definitions do not schedule this pipeline. |
| Failures | On stage failure discard incomplete files, correct the source and use a fresh directory. Replaying the current digest is a no-op. Superseded digest replay is rejected. SQLite has a five-second lock timeout. Rerun after resolving contention. Provider errors stop the job. No paid fallback. Inspect run status, not row count alone. |
| Dashboard | [dashboard.html](elo/master/dashboard.html) reads /state and run files, posts to the existing /run endpoint with a per-process token and origin check. JSON and CSV files live under ELO_MASTER_DIR/runs. Last 50 in UI. CSV exports the entire saved run, independent of client filters. Old public FSBO runs are relabeled on read. No server-side authentication for local reads. Never expose the port to other hosts. |

## Configuration and limits

- [Blank configuration](.env.example). Local settings use environment then repository .env then optional local outputs/master-scraper/paths.env. Blank values use defaults. No secret file is shipped. The credential loader also accepts explicit ELO_MASTER_KEYS and ELO_MASTER_ADS_KEYS paths. Use only trusted local files. ELO_ASKS_FILE and ELO_ADS_FILE point at optional prior archives which are deliberately absent. ELO_OWNER_INTAKE forces legacy normalized CSV mode and disables SQLite saves. Without a database, CSV mode uses the last row per alias, with no source timestamps. Do not use it for audited snapshots.
- The local example and tests require **$0 recurring provider fees**. Existing provider subscriptions, balances, quotas and renewals are unknown. No purchase or account change was made. No key is requested for Facebook. Access to authorized source material is still required. Search shortcuts open Facebook manually. No group feed, notifications, seller contact enrichment, unattended browser sessions or automated outreach are implemented.
- Only existing provider routes remain. Single-page extraction is static, robots-aware, limited to 2 MB and refuses query strings, redirects and restricted hosts. News can time out or rate-limit. The permits route covers Chicago. Foreplay archive and property asking prices are optional local files. No prior files are evidence of current inventory. A connection check is an endpoint probe. RentCast, Repliers and other inventory-only checks have no data collector in this workflow.
- Live Foreplay and Tavily are optional CLI routes requiring an explicit per-call flag. One attempted request per invocation. Unit tests use mock responses. The flag does not enforce a provider-side invoice cap. Do not enable them without checking the operator's plan. The Connections button makes external checks and is unnecessary for the Houston workflow. Legacy financing jobs can write externally or consume credits. Do not run them for acceptance.
- Known limitations include manual identity and listing checks, possible stale or misleading submissions, no guarantee of first contact, no auto-expiry, no cross-batch reconciliation for missing properties, no encryption at rest by this app, and no multi-user access controls. Historical JSON and CSV remain local after withdrawal. An old link is not a current solicitation. Operator filters rely on truthful inputs. A functioning demo says nothing about Houston inventory.
- Tested on one Mac. Windows, the legacy external deployments, provider billing, authenticated groups and large concurrent loads were not tested. The optional historical power-grid adapter's standalone third-party lock is [grid.lock](handoff/grid.lock), separate because the previously installed gridstatus environment conflicted with lxml and cryptography. That separate optional environment was resolved only. No claim that those live jobs work. The new locked full test environment passed uv pip check.

## Test and evidence

In a fresh extraction, run the full test environment below. This installs legacy Python dependencies for the existing tests. No hosted database is needed. The optional browser step requires Chromium. The command downloads a browser if missing.

```sh
uv sync --python 3.12 --frozen --extra dev --extra scrape --group browser-test --no-install-project
uv pip check --python .venv/bin/python
.venv/bin/python -m pytest -q
.venv/bin/python -m playwright install chromium --only-shell
.venv/bin/python handoff/verify.py --browser
```

[Local tests](handoff/proof/tests.txt) · [Minimal install replay](handoff/proof/minimal.txt) · [Browser round trip](handoff/proof/acceptance.txt) · [Browser image](handoff/proof/dashboard.png) · [Separate SEC smoke test](handoff/proof/sec-live.txt). The default suite excludes one live test by design. The separately executed SEC test used an existing configured EDGAR_USER_AGENT, checked response parsing only and did not test housing. To repeat only with an authorized SEC User-Agent already exported, run `.venv/bin/python -m pytest -q -m live --tb=no tests/test_live.py`. The lxml strip_cdata deprecation warning remains. Tests compare generated artifacts byte for byte and verify replay, local storage, dashboard routes, CSV, browser rendering and filtering. They do not verify an external Facebook source.

## Delivery boundary

This ZIP is the source of truth. It includes the working application and tests, historical tracked project files, new Master modules, locks, fixtures, proof and launcher. Historical docs have personal paths and contact examples sanitized. Their instructions are archival. No Git history, machine-specific agent settings, unrelated site, credentials, cached provider responses, original seller data, production databases, environments or operator outputs are shipped. MANIFEST.sha256 covers every other packaged file. On macOS run `shasum -a 256 -c MANIFEST.sha256` at the extracted root.

The archived acceptance run was recorded on 2026-12-29 UTC in a clean extraction. It is an isolated synthetic import, not a live Facebook capture. The default test command passed 546 tests with one live test deselected and one warning. The live SEC test passed separately. The transcript removes the machine-specific temporary directory from the warning. The packaged screenshot and logs are outputs of that run, so their timestamps and run IDs change on replay.
