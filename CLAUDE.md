# CLAUDE.md - STAC DEM BC Project Guidelines

## Project Overview: Automated Monthly STAC DEM BC Updates

This project maintains the STAC catalog for BC's LidarBC DEM collection with automated monthly updates: a GitHub Actions workflow (`update.yml` — cron + workflow_dispatch, OIDC to S3) runs change detection and an incremental build, then commits refreshed caches back to main. Performance patterns (parallel processing, pre-validation) were ported from the orthophoto STAC catalogue.

**Architecture:** GitHub Actions cron → Change detection → Parallel validation/processing → S3 sync → pgstac registration (`stacs register --config stacs.toml --mode drift`, client-side upsert, run from a machine with access to the host — CI cannot reach it)

**Expected Performance:**
- First run (full): ~1-1.5 hours (down from 5-6 hours)
- Monthly runs (incremental): scale with volume — a typical ~8k-file month is ~75–90 min on the runner; a no-change month exits in ~6 min
- Cost: $0 additional (uses existing VM)

### Key Implementation Phases

**Phase 1-2: Modernization ✅ COMPLETE (2026-02)**
- Port the orthophoto catalogue's performance improvements
- Pre-validation system with COG detection
- Parallel item creation using ThreadPoolExecutor
- Incremental update logic with change detection
- Optimize spatial extent calculation
- **Result:** 100-item test passed, ready for VM automation

**Phase 4: DSM as a second asset ✅ COMPLETE (2026-08-29, v1.0.0, #31)**
- Every item carries `dsm` beside the bare-earth DEM asset, paired on tile id +
  acquisition date + utm zone; convention recorded as an assertion, not a lookup
- 90 published items whose `href`s carried literal spaces repaired (#25's tail)
- `providers`/`keywords` on the collection (#30)
- **Published: 102,460 items, 95,888 carrying `dsm`** (API served 60,126 before)

**Phase 6: The rename ✅ COMPLETE (2026-09-01, v2.0.0, #34)**
- Collection `stac-dem-bc` → **`stac-elevation-bc`**; bare-earth asset key
  `image` → **`dem`**. One break, because #31 deferred both to this point.
- **Three names that used to be two, and they are all different now:**

  | thing | name |
  |---|---|
  | repo | `stac_elevation_bc` (renamed from `stac_dem_bc`, #40) |
  | STAC collection | `stac-elevation-bc` |
  | S3 bucket | `stac-dem-bc` — **unchanged, deliberately** |

  The bucket is IaC-managed in the infrastructure repo and appears in all 102,460 item link hrefs, so
  renaming it is a separate and larger decision. `tests/test_collection_identity.py`
  asserts that every surviving `stac-dem-bc` under `scripts/` is a bucket URL.
- **Item ids do not change** — the `-dem-` segment is the source product
  directory, and it keeps the DEM/DSM/CHM tiling apart from the finer
  `pointcloud` tiling (#35). So the rewrite was in place: no new objects, no
  orphans, every href byte-identical.
- 102,460 items rewritten in 12m35s, **0 errors**; no downtime (load-then-delete)
- `scripts/item_rewrite.py` is the shared harness; `item_migrate.py` and
  `item_backfill.py` are its two callers
- **A half-done rename is invisible to every pre-existing check** — ids do not
  change, so set equality reports IN SYNC over a mixed catalogue. The property is
  *homogeneity*: `stacs audit` (formerly `register_manifest.py audit-items`). The
  workflow runs it over every item it is about to publish, and `stacs register` over
  every body it is about to send. Neither `verify` nor a drift with nothing to send
  audits what is already registered.

**Phase 5: Client-side registration ✅ COMPLETE (2026-08-30, v1.1.0, #27)**
- `scripts/catalogue_register.sh --drift` (since #49, `stacs register --mode drift`)
  upserts whatever the API is missing;
  stateless, so a month nobody registers is picked up by the next run
- Nothing in the routine path deletes — the prior tool DELETEd the collection
  before reloading and took the public API to zero items on 2026-08-29
- Collection stamped with the STAC Version Extension
- Remaining: registration from CI needs a network-access/deploy-key decision in the infrastructure repo

**Phase 3: Automation ✅ COMPLETE (2026-07, #23)**
- Landed as the monthly GitHub Actions workflow (`.github/workflows/update.yml`), not the originally-planned VM cron (that VM was never built)
- First scheduled run 2026-08-03 handled a deletions-only month correctly
- Remaining follow-ups: incremental pgstac registration (infrastructure repo), upstream-deletion pruning (#28)

### Project Context

**DSM coverage is temporal, not geographic** (measured 2026-09-27): 95,888 of 102,460
items carry a `dsm`, but it is concentrated in the **2024** deliveries — `094o`, `094i`,
`094h`, `093g`, `092p`, `094p`, `093f`, `094j` lead. So whether an AOI has a surface
model depends on *when* it was last flown, not where it is. The Bulkley is the case that
makes this concrete: **330 items across 2000-2020 and zero `dsm` at any date**, which is
why the README's worked example renders `dem`-only and says so rather than swapping AOI.

**Dataset:** 100,171 DEM + 95,889 DSM GeoTIFFs from BC provincial objectstore (nrs.objectstore.gov.bc.ca/gdwuts), measured 2026-08-29 on a full bucket walk (575,411 keys). Also present and **unindexed**: 175,172 `pointcloud/` `.laz`, 264 `chm/` `.tif`, and non-elevation products that are out of scope for this collection (#35)
- History of large undocumented growth: 22,548 → 58,109 (discovered Feb 2026), then +63% to 98,039 in five months (July 2026 catch-up, #23) — arrival may be bulk loads, not steady monthly
- ~90 files with parentheses in filename excluded (all fail validation - see issue #8)

**Actual Performance (Feb 2026 - Full Build):**
- 58,028 items created in ~5.5 hours (~6,450 items/hour)
- Validation caching working (cache fix applied)
- Parallel processing with 32 workers
- 99.86% success rate (81 items failed/missing)
- **Bottleneck:** Network I/O reading remote GeoTIFFs for metadata

**Current Status (v2.0.0, 2026-09-01):**
- ✅ **Collection is `stac-elevation-bc`, bare-earth asset is `dem`** (#34). The
  live collection serves `version: 2.0.0`; `stac-dem-bc` is dropped and 404s.
- ✅ Catalogue versioned by NEWS.md + git tags — a tag means "S3 and the API are in
  this state", following `stac_uav_bc`. `DESCRIPTION` is a `Type: Project`
  dependency manifest and is deliberately **not** versioned (matches water-temp-bc)
- ✅ DSM paired and published as a second asset (#31)
- ✅ Client-side pgstac registration, upsert-only (#27) — now the `stacs` package (#49): `stacs register --config stacs.toml --mode drift`
- ✅ Collection carries a version via the STAC Version Extension (#27)
- ✅ Incremental update capability (change detection working)
- ✅ Validation caching (GeoTIFF validation)
- ✅ STAC JSON validation layer (new)
- ✅ Monthly automation via GitHub Actions (`update.yml`: cron 3rd of month + workflow_dispatch, OIDC to S3); pgstac registration is a client-side upsert in this repo (#27), still run by hand because no runner can reach the host
- **A publish ends with its registration.** After any run that publishes items, from a machine with `STACS_HOST` set: `uv run stacs register --config stacs.toml --mode drift`, then `uv run stacs verify --config stacs.toml` must read `IN SYNC`. Nothing reminds you: December 2026's 4,234 items stayed out of the API for four weeks (#88)
- ✅ A failed or cancelled monthly run opens one `run-failed` issue, or comments on the open one (#72); before that, the 2026-11-03 failure went unseen for 17 days. The run's R dependencies come from `DESCRIPTION`, which pins `ngr@v0.0.6`: ngr's earlier tags follow spacehakr's rename to bag and cannot install
- ✅ Neither rebuild list loses a change a failed run did not publish (#57): `urls_pairing_changed.txt`, like `urls_footprint_changed.txt`, is cumulative. A URL leaves it only when, after a successful sync, its staged item carries the change (for the pairing: its `dsm` asset is the current pairing, or it has none where the pairing has none), or its DEM has left the listing that sync commits. At most 2000 pairing URLs are rebuilt per run, and never one whose DEM is missing from the run's listing. `item_create.py --urls-file` names every URL it drops and fails past 0.1% of the catalogue (#56)
- ✅ A failed or cancelled run does not commit the listing it detected (#63): the always() cache commit restores every file `detect_changes.R` writes, and `dem_dsm_pairs.csv` and its report (derived from that listing), unless the sync succeeded or the job succeeded without one, so the next run re-detects the same URLs. Its commit message then ends `listing withheld`. The test runs the step's own shell (`tests/test_workflow_failed_run.py`); the sync alone is the wrong predicate, because a deletions-only month can skip it and still succeed
- ✅ Spatial extent optimized (hardcoded BC bbox)
- ✅ Temporal extent widened on every monthly patch (#70): `collection_patch.py --extent-from data/urls_list.txt`
  never narrows it, because retained items (#28) predate the listing's earliest date

**Goals:**
1. ~~Reduce full processing time to ~1-1.5 hours~~ → **Reality: 5-6 hours** (network I/O limited)
2. ✅ Monthly incremental updates via GitHub Actions (typical month fits the runner comfortably; oversized batches fall back to a local run)
3. ✅ Implement robust validation and error handling
4. ✅ Automated monthly updates — GitHub Actions, not VM cron (#23; catalog 102,460 items as of v1.1.0, 2026-08-30)
5. ✅ Maintain audit trail and benchmarking

**Key Learning:** Performance is network I/O bound, not CPU bound. Future optimization: local metadata caching (Issue #10).

### Related Work
- **The orthophoto STAC catalogue:** Reference implementation for parallel processing patterns
- **stac_uav_bc:** VM deployment patterns and automation functions
- **Issue #3:** Proper GeoTIFF validation and media type assignment
- **stacs** (NewGraphEnvironment/stacs#1, formerly #37): registration and verification
  are the public `stacs` package, adopted at `v0.1.0` (#49) and configured by
  `stacs.toml`. Change them there, not here. The tag lives in `pyproject.toml`
  (`[tool.uv.sources]`); bump it there and run `uv lock`, since the workflow installs
  with `uv sync --locked` (`tests/test_stacs_config.py` checks pyproject, the lock and
  the installed copy). `stacs.toml` also declares the `lidarbc:delivery` queryable (#62).
- **Point clouds** go to a separate repo `stac_pointcloud_bc` and bucket
  `stac-pointcloud-bc` (decided 2026-09-30; bucket provisioned in the infrastructure repo); it was
  blocked on stacs#1, which landed as v0.1.0 (2026-10-06). The repo exists (2026-10-07) and #35 moved there as NewGraphEnvironment/stac_pointcloud_bc#1. CHM stays here as a third asset (#47).

### Data Tracking & Validation System

**File-based tracking for quality assurance and incremental updates:**

```
data/
├── urls_list.txt              # Master DEM URL list from BC objectstore (~102k URLs)
├── urls_dsm.txt               # DSM URL list (~96k) — second asset source
├── dsm_groups.txt             # Mapsheet-years having a dsm/ dir, .laz-only included
├── urls_new.txt               # New URLs detected by change detection
├── urls_deleted.txt           # Deleted URLs (audit trail)
├── dem_dsm_pairs.csv          # DEM→DSM pairing (dem_key, dsm_key, convention, status)
├── dsm_pairing_report.md      # What paired, and every tile that did not
├── footprints.csv             # Per-tile footprint, valid %, sha256 + size (#2); empty WKT = the BCGS cell
├── urls_footprint_changed.txt # Published URLs whose footprint arrived after their item was built
├── urls_pairing_changed.txt   # Published URLs whose DSM pairing changed; cumulative, pruned after sync (#57)
├── stac_geotiff_checks.csv    # Source validation (url, is_geotiff, is_cog)
└── stac_item_validation.csv   # Output validation (item_id, json_valid, error)
```

**Source URLs are stored as `https://`, in every file under `data/` (#51).** Until
ngr 0.0.3 they were `https:/` (one slash), because `ngr::ngr_s3_keys_get()` joined with
`fs::path()` (ngr#38), and every reader repaired them through `stac_utils.fix_url`.
The pin and the cache rewrite landed in one commit, because either alone makes change
detection read every URL as new and deleted. Three guards keep the old form out:
- `detect_changes.R` refuses a listing or cache not spelled `https://`, exiting 2
- the Python URL-list loaders raise on a one-slash line (`stac_utils.url_scheme_check`); the readers of `stac_geotiff_checks.csv` do not, and rely on the test below
- `tests/test_urls_scheme.py` fails if any tracked file under `data/` holds one

Do not reintroduce a silent repair.

**DEM/DSM pairing (#31):** matching is on parsed semantics — tile id, acquisition
date, utm zone, mapsheet-year — and the naming convention is recorded *afterwards*
as an assertion on an already-matched pair. An unfamiliar convention therefore
still pairs and surfaces as `convention=unknown`, rather than dropping a DSM.
Never construct a sibling path: `/dem/` → `/dsm/` swapping resolves in 4 of 157
mapsheet-years and is what produced the earlier finding that BC published no
surface models. `dsm_groups.txt` is not redundant with `urls_dsm.txt` — without it
a `.laz`-only `dsm/` is indistinguishable from "no `dsm/` directory", which would
misreport 1,211 tiles as `no_dsm_dir`. Neither has a surface model: the `.laz` in
those 11 deliveries' `dsm/` is an RGB-colourised copy of the same-tile point cloud,
not surface points (#53, measured in stac_pointcloud_bc#1).

**Validation layers:**
1. **GeoTIFF validation** (`stac_geotiff_checks.csv`) - Validates source data quality
   - Checks if URL is readable GeoTIFF
   - Detects Cloud-Optimized GeoTIFF status
   - Caches results to avoid re-validation
   - Used during item creation to skip invalid sources
   - Each read is tried 3 times, clearing GDAL's cached failure first (a plain
     in-process retry sends no request), and a failed re-read never downgrades a
     row that was readable (#56); a new URL that fails every read is still
     cached unreadable (#80)

2. **STAC JSON validation** (`stac_item_validation.csv`) - Validates output data quality
   - Checks generated STAC item JSONs are valid
   - Uses pystac for spec compliance
   - Tracks validation errors for debugging
   - Filters items before PgSTAC registration
   - Script: `scripts/item_validate.py`

3. **DSM pairing** (`dem_dsm_pairs.csv`) - Which tiles get a second asset
   - Every DEM lands in exactly one of five statuses; counts are asserted to sum
     to the input before anything is written
   - `dsm_verify.py` samples the inherited-media-type assumption rather than
     measuring all ~96k (a 15-20h pass that cannot fit the runner)
   - Script: `scripts/dsm_pair.py`

**Workflow integration:**
```
Source URLs → GeoTIFF Validation → DSM Pairing → Item Creation → JSON Validation → Registration
 (urls_list)   (geotiff_checks)   (dem_dsm_pairs)   (.qmd/.py)    (item_validation)   (pgstac)
```

**Key insight:** Separation of source quality (can we read it?) from output quality (is STAC valid?) enables better debugging and incremental processing.

### Script Evolution: .qmd → .py

**Current state:**
- `.qmd` files: Good for exploration, mixed R/Python workflows
- `.py` scripts: Better for production, automation, testing

**Migration strategy (Issue #7):**
- New scripts: Write as pure Python (`.py`)
- Existing `.qmd`: Migrate gradually to standalone scripts
- Keep `.qmd`: For documentation/examples if useful

**Benefits of .py for production:**
- Better IDE support and debugging
- Easier testing and CI/CD integration
- Cleaner for cron/automation
- Standard Python packaging and distribution
- No R dependency for core workflows

---

## Project-Specific Notes

### Registration is client-side here; the infrastructure repo owns the host

This repo registers the catalogue into pgstac itself (#27), with the `stacs`
package and this repo's `stacs.toml` (#49) — `stacs verify`, then
`stacs register --mode drift`. **The infrastructure repo still owns the host** — its
provisioning, credentials and runbook live in that private repo — but loading a
collection is no longer something you go there to do.

**Read the infrastructure runbook before concluding any infra path is unavailable.**
Its failure-modes section answers the common ones by name, including access details
that are not what you would guess. Cost 2026-08-29: a wrong access detail was read as
"no access to the host", and a capability gap was reported to the user that did not
exist. The runbook was available the whole time.

**The host is a variable to set, `STACS_HOST`; no setting or script here names it.** It is
the STAC host's ssh target, `<user>@<host>`, set once on each machine that registers. `stacs`
reads it, and so does `scripts/collection_unregister.sh`, where `STAC_HOST` wins over it for one
run. With neither set, both stop with a message that names the variable. CI needs no host: it
runs only the checks that do not reach one. Key material, fingerprints and passwords stay out
too; `POSTGRES_PASSWORD` is sourced on the host and never leaves it, and is passed to pypgstac
through the PG* environment rather than argv so it does not surface in `ps aux`.

Hazards in the registration path:
- **Never delete-then-load.** `pgstac.items.collection` is
  `ON DELETE CASCADE`, so dropping the collection row destroys every item. The
  infrastructure repo's `stac_register-pypgstac.sh` does exactly that before reloading, and on
  2026-08-29 it failed in between and left the public API serving zero items.
  Everything in this repo upserts; the single destructive script
  (`collection_unregister.sh`) requires `--yes` and prints the count first.
- **Register the collection BEFORE its items** — the same foreign key. This is the
  deliberate inverse of `s3_sync-ci.sh`, which uploads items first so a failure
  leaves unreferenced items rather than dangling links. Both are correct for their
  transport; do not "fix" one to match the other.
- **The asset rules are declared, not inferred** (#49). `stacs.toml` says every item
  carries `dem` and none carries `image`; a flag can add to that and never loosen it,
  whatever collection id it names. That replaced #42's own-bucket test, which had to
  infer "is this our catalogue" from the id, the bucket and the item hrefs — each
  narrower test had been found to fail toward "foreign", the branch with no asset
  audit. The toml spells values the modules also define (`COLLECTION_ID`,
  `PATH_S3_STAC`, `ASSET_DEM`, `ASSET_RENAMES`); `tests/test_stacs_config.py` pins
  each to its module. Change the module, then the toml.
- **Never verify a registration by a count.** The API has no aggregation extension
  (`/aggregate` 404s) and returns `numberMatched: null`, and a `/search` on a list
  of ids silently omits the ones that do not exist — so "asked for N, got N" can be
  true while the sets differ. Compare id **sets**, in both directions.
  Enumerating ids is the only count the API gives: `POST /search` with
  `fields: {include: ["id"]}`, keyset-paged on the `next` link's `body.token`
  (102,460 ids in 11 requests, ~212 s, measured 2026-08-30). A `/search` body with
  no `limit` returns **10** features however many ids it names — a verifier once
  shipped that failed every run over 10 items because its only test used 3. Items
  carry no `updated`/`created`, so the only true write timestamp is
  `max(updated_at)` on `pgstac.items`, queried on the host.
- **Id sets are not enough either: compare bodies (#45).** A rebuild keeps every
  id, so id-set equality reported IN SYNC over a catalogue whose bodies had all
  changed. `stacs verify` / `--mode drift` digest every published body against the API's —
  sha256 of the canonical JSON minus `links`, which is the only member the API
  rewrites. Two things pgstac does not preserve are canonicalised (stacs'
  RFC 8785 digest; its `research/pgstac_round_trip.md`), each found by the first full run and not by
  the 2,000-item sample: null members are stripped (160 items, `proj:epsg`), and
  PostGIS serves an integral float as an integer (`-126.0` → `-126`, 29 items).
  A third normalisation, if one appears, surfaces as items reported `changed`
  that nobody touched, and the post-register content check fails the first
  drift run rather than letting it loop monthly. Items are served *hydrated*
  against the collection (its `item_assets` and `stac_version`), so a collection
  upsert can change how untouched items read. That is why `--mode all` and a drift
  whose collection changed re-compare the whole catalogue after writing. Measured 2026-11-21 (#75): such a drift took
  about 18 min end to end over 102,460 items, and a `stacs verify` after it about 13 min.
- `data/dem_dsm_pairs.csv` and the item JSONs are large enough that concatenation
  must use `find -exec cat {} +`, never a glob — see the ARG_MAX entry in the
  code-check conventions below.

### Testing Strategy
- Use `test_only = True` and `test_number_items = 10` for development
- Test in worktrees before merging to main
- Validate with dev S3 bucket and PgSTAC instance
- Benchmark timing at each phase
- Verify STAC API queries through images.a11s.one

**IMPORTANT: Always run tests and production with logging enabled:**
```bash
# Test run with logging
quarto render stac_create_item.qmd --execute 2>&1 | tee logs/$(date +%Y%m%d_%H%M%S)_test_phase1_10items.log

# Production run with logging
quarto render stac_create_item.qmd --execute 2>&1 | tee logs/$(date +%Y%m%d_%H%M%S)_prod_full_run.log
```
Logs capture: configuration, validation progress, item creation, errors, warnings, timing, and summary statistics.

### Key Trade-offs Documented in Issues
- **Spatial extent:** Hardcoded BC bbox vs calculated (saves ~20 minutes, BC boundary stable)
- **Validation caching:** Pre-validate all files vs validate on-demand (frontload cost, faster iterations)
- **Parallel processing:** ThreadPoolExecutor vs multiprocessing (avoid rasterio threading issues)

### Parallel Processing & Performance Patterns

**Proven from Phase 1-2 (the orthophoto catalogue + stac_dem_bc):**

**1. ThreadPoolExecutor for Rasterio Operations**
```python
# CORRECT: Works reliably with rasterio
with concurrent.futures.ThreadPoolExecutor() as executor:
    results = list(executor.map(process_geotiff, urls))

# WRONG: Causes threading conflicts, hangs/crashes
with multiprocessing.Pool() as pool:
    results = pool.map(process_geotiff, urls)
```
WHY: Rasterio uses internal threading that conflicts with multiprocessing. ThreadPoolExecutor avoids these conflicts while still providing parallelism for I/O-bound operations (reading remote GeoTIFFs via /vsicurl/).

**2. Validation Caching Strategy**
- Pre-validate all files in parallel using `rio cogeo validate`
- Cache results in CSV (`url, is_geotiff, is_cog`)
- Skip unreadable files during item creation (logged, not fatal)
- Incremental mode: only validate new URLs not in cache
- **Benefit:** Frontload ~20-30 min cost once, skip 100-500 invalid files on every subsequent run

**3. Test Mode Design Pattern**
When implementing test modes that support both clean runs and incremental appends:
```python
if test_only and not incremental:
    # Clear BOTH metadata AND files
    collection.links = [link for link in collection.links if link.rel != 'item']
    for old_json in glob.glob(f"{path_local}/*-*.json"):
        os.remove(old_json)
```
WHY: Clearing only collection links leaves orphaned JSON files across test runs. Must clean both to prevent accumulation and mismatches.

**4. Incremental Mode Duplicate Prevention**
```python
existing_item_hrefs = {link.target for link in collection.links if link.rel == 'item'}
for result in results:
    item_href = f"{path_s3_stac}/{result['id']}.json"
    if item_href not in existing_item_hrefs:
        collection.add_link(Link(...))
```
WHY: Reprocessing same URLs (e.g., after failures, testing) would create duplicate links without explicit checking. PySTAC doesn't prevent duplicates automatically.

**5. Dataset Monitoring**
- BC DEM objectstore grew 158% undocumented (22,548 → 58,109 files)
- Change detection discovered 35,569 new files, 8 deleted
- **Lesson:** Always implement monitoring/change detection for external data sources, even if "stable"

### Dependencies
- Python: declared in `pyproject.toml`, locked in `uv.lock` (#16); `uv sync` builds `.venv`,
  which the scripts, the tests and the workflow call by path. The lock was held to what the
  monthly run resolved on 2026-11-21; there is no conda environment
- Python packages: pystac, rio_stac, rasterio, rio-cogeo, pandas, tqdm, stacs, concurrent.futures (built-in)
- System: rio CLI tools (rasterio[cogeo])
- Infrastructure: DigitalOcean VM, S3 (stac-dem-bc), PgSTAC

### Infrastructure Management

**Current State (Phase 1-3):**
- VM deployment: Manual via `vm_upload_run()` function from stac_uav_bc
- S3 management: AWS CLI commands
- Server provisioning: Scripts similar to stac_uav_bc setup

**Future Migration (Post-Phase 3):**
- **Infrastructure repo** (private)
- OpenTofu/Terraform-based infrastructure management
- S3 buckets already IaC-managed: `stac-dem-bc` (prod), can easily create `dev-stac-dem-bc` for testing
- Other managed buckets: imagery-uav-bc, stac-orthophoto-bc, water-temp-bc, backup-imagery-uav
- Features: versioning, lifecycle policies, CORS, public access controls
- Reproducible, version-controlled server setups (future)

**Note:** The monthly update runs on GitHub-hosted runners (no VM). S3 buckets, the OIDC role and the pgstac host are provisioned in the infrastructure repo; the host is the one `STACS_HOST` names.

**The OIDC trust names this repo's immutable subject, not its name.** The rename (#40) switched the repo to GitHub's immutable subject format, so `role_gha_stac_dem_bc` trusts `repo:NewGraphEnvironment@46538103/stac_elevation_bc@1022379308:ref:refs/heads/main` (the prefix in the role's trust policy, set outside this repo; GitHub reports it as `sub_claim_prefix`). Before any further rename, read `gh api repos/NewGraphEnvironment/stac_elevation_bc/actions/oidc/customization/sub` and plan the trust change with it; changing only the repo string locked CI out on 2026-10-17 until the prefix was set.

### File Locations
- **Main repo:** a local clone, named `stac_elevation_bc` where the clone has been moved after #40, `stac_dem_bc` where it has not. GitHub redirects the old remote either way; only the directory name differs
- **Infrastructure repo:** private; provisions the bucket, OIDC role, and STAC host
- **STAC catalog:** `s3://stac-dem-bc/` is the only complete copy. Local builds write to a scratch workspace via the `STAC_OUTPUT_DIR` env override in `scripts/stac_utils.py` (the old local prod directory is empty/historical)

<!-- BEGIN SOUL CONVENTIONS — DO NOT EDIT BELOW THIS LINE -->


# Agent Operating Rules

How an agent session works here: clocks and waiting, subagents, evidence, and when to come
back to the user. Worked commands and background, under the same headings, are in
soul's `conventions/reference/agent-operations.md`, which no `CLAUDE.md` loads.

Citations sit in `<!-- evidence -->` blocks, which a repo's `CLAUDE.md` omits, counting them
in one line at its end; the full text is in `conventions/agent-operations.md`. A new citation goes in its rule's block, and the
remedy stays in the rule (`code-check.md`'s header; `/compact-prep` step 5).

## 1. You Have No Clock Between Tool Calls

**Every duration claim comes from `date`, never from how much waiting felt like
it happened.**

Background `sleep` returns at once, and a count of polls is not elapsed time: two tool calls
15 seconds apart by the clock can feel like ten minutes of waiting.

**How to apply:** before saying *any* duration — "still running after N
minutes", "this has been X a while", "longer than usual" — run `date -u` and
subtract a real start time. `gh run list --json createdAt` gives it for CI. If a
claim about slowness would change what the user does next, it needs a measured
number or it does not get made.

The same rule covers process state: `ps` and task-status listings have both been observed
wrong. Check the artifact (an output file's size, its mtime, the service's own API), not the
wrapper, and the file, not a link to it (`ls -lL`; §2, "Don't trust status").

**Measure in UTC; report clock times to the user in Vancouver time, and write those words.**
An ETA or a "finished at" for the user reads `9:22 AM Vancouver time`, not `16:22Z`, and never
the tz abbreviation, which prints `MST` since BC dropped the clock change; add UTC only when the
exact instant matters. Convert with a tool, never by hand, on a host whose tz database knows BC's
change (`TZ=America/Vancouver date +%z` reads `-0700` in winter; `-0800` means a stale one):
`TZ=America/Vancouver date '+%-I:%M %p Vancouver time'`, or the converter in the reference file for a given instant; keep
an input's trailing `Z`, because a time with no offset is read as machine-local. Durations need
no zone. Stored artifacts stay in UTC: commits, logs, filenames, `research/`, PR and issue bodies.

### The same blind spot picks the wrong waiting tool

Not having a clock also makes a **chain of background sleeps** feel like
waiting when it is not. Pick the instrument by how many answers you need:

| you need | use |
|---|---|
| one notification when a condition becomes true | `Bash(run_in_background)` with an `until` loop that exits, its probe local or the whole loop on the remote host |
| one per state change, ending on its own | `Monitor` with a command that emits and then exits |
| a value you must have before the next step | a **foreground** call, so the blocking is explicit |
| a long job that notifies when it exits | `Bash(run_in_background)` with the command as plain foreground text: no `&`, no `nohup` |

A repeated `sleep N; grep` suits none of them. **Every background loop has a deadline**
(`timeout 6h …`, or a count), never a `pgrep -f` gate. **Tell: if you are about to spawn a
second waiter for the same thing, the first was the wrong shape.**

**An `until` waiter over `ssh` to a Mac exits 0 whatever the remote command did:** gate on
what it prints (`code-check-shell.md`, "Over Tailscale SSH to a Mac, `ssh` exits 0").

**And a waiter's notification is a wrapper's exit too.** Re-read the condition and the job's
own state in a foreground call before reporting it done, against a marker only this run's end
can produce: clear it at launch, or check it is newer than a stamp touched at launch
(`code-check.md`, "A wrapper's exit is not the work"), never a string grepped out of a log.

A `Monitor` filter must match failure states too: silence reads as "still running".

**Never end a backgrounded call's command with a trailing `&`.** Nothing in it waits on the
job, so the call's wrapper exits at once and notifies **exit 0** whatever the job then does. Pick one mechanism from the table, never two.

### Don't edit files a long-running suite is still reading

`devtools::test()` and its equivalents load each test file **when they reach it**, so edits
made mid-run are half-applied and the result describes a tree that never existed. **The tell
is a moving denominator:** 3490 passes, then 3496, then 3500, on "the same" tree.
`Rscript file.R` parses incrementally too, and there the tell is a **syntax error quoting a
line that does not exist**.

Before a long run, commit. While it runs, touch nothing it reads: do issue bodies, PR text,
reading, planning. If an edit cannot wait, kill the run rather than keep a result that has to be re-litigated. When a long run fails, get the `file:line` before forming any theory: a
mid-flight edit and a real regression look identical in a summary line. **A commit is an edit too** where a pre-commit hook stashes unstaged files: stage what the run reads, or hold the commit.

## 2. Subagents Are Evidence, Not Dependencies

**Spawn on your own judgment. Don't block on one. Don't trust its status. Verify its claims in both directions.**

### Spawning is your call, not the user's

Deciding to spawn a subagent is an engineering judgment, like writing a test. **Do not ask
permission for it.** Under **Always Away** the work stalls on an answer that was yours to make.

This does not soften `karpathy.md` §1's asks — *"if uncertain, ask"*. Those are about
**what the user wants**: intent, scope, a tradeoff only they can weigh. Ask about intent;
decide about mechanism.

#### Standing authorization: the harness bars the Agent tool by default on Opus 5

Opus 5 sessions carry a hardcoded CLI instruction, *"Do not call the AgentTool unless the
user requested it"*, which no local setting reaches. **The clause is conditional, so this
convention is the request:** invoking a skill that mandates subagents (`/code-check`'s
rounds, the Plan review in `planning.md`) **is** the user requesting them. Spawn them. This
is a standing user instruction (the owner, 2026-08-29), for the mandated spawns only: the
bounds below hold, and a workflow or deep-research fan-out still needs an explicit ask.

**Spawn without asking** when a skill or convention mandates it, when you want fresh eyes on
your own work, when a sweep will **locate** what matters faster than reading serially (then
read directly whatever you will act on), or when independent items can run concurrently.
**Do it yourself** when one grep answers it, or when the work depends on conversation context
a subagent will not have.

**Bounds you enforce yourself, rather than converting into questions:**

- **Two or three concurrent is the working default, and about five per task.** Bound both.
  Past that total, **say so in your next message.**
- **Do not let a subagent fan out again.** `Explore` and `Plan` cannot spawn;
  `general-purpose` can, so put "do not spawn subagents" in its prompt.
- Unnamed, delivering by file — `planning.md` carries the mechanics.
- **Stop only a run you started**, by its PID or process group, never `pkill` or `killall` on
  a pattern: other sessions run the same suites, and one such kill ended a session's Claude.
- **Report after, not before.** Say what you spawned, and relay what it found — a subagent's
  report never reaches the user on its own.

### Don't block

Spawn a background subagent, then keep working on the lowest-risk part of the task
(scaffolding, data files, tests). Treat findings as a review of landed work, not a
precondition. If a result must precede the next step, wait for its report
before that step (`/code-check` says how).

### When your own queue is empty, wait; a new move starts elsewhere

With nothing of the task left while a review or a long run is in flight, wait or finish without
asking, and name the free moves (`planning/backlog.md`, `umbrella.sh next`) in the report. A
waiting session starts none.

### Don't trust status

**Never report an agent as stalled, or as still working, on status alone.** A subagent's
`tasks/<id>.output` is a symlink that `ls -l` reports as frozen; `ls -lL` follows it.
Never read the transcript itself, it overflows the context; even a growing one shows activity,
not that a report will arrive. Decide nothing on it; wait for the event, against a clock:

- **Note the spawn time with `date -u`** (§1) and wait for the completion notification, not a
  file waiter. Until it arrives, the report is "spawned at T, no notification yet", never
  "stalled". Keep working, outside the diff.
- **Deadline:** 60 minutes from the spawn for a `/code-check` reading round, 120 for an
  enumeration round; none for a background Plan review, checked against `date -u` at each wake.
- A replacement gets its own findings path, and is a spawn, so it counts toward the bound. The
  original may still deliver: read whichever arrives, both if both do.

**Never record a review as "Clean" on an idle notification.** The reviewer **writes its
findings to a file and reports only the path**; a missing or empty file after the
notification or the deadline means the round is re-run.

### Verify claims, in both directions

Subagent output is evidence, not verdict: acting on a wrong finding and dismissing a late
review wholesale both happen. **Cheap probe first, then act.** Reproduce the claim before you fix it
and before you dismiss it: a finding you cannot reproduce is one you do not yet understand.
Probe a quoted source by reading the passage around the quote, not by finding it.

### Fan out inside one process

A workflow that shells out **once per item** costs one permission prompt per item; **inside
one process** it costs one. An unattended run that stops for approval on item 3 of 200 has
gone idle, and the wrapper reports nothing.

- **Prefer one process doing N items over N processes doing one.** Loop inside the
  language runtime; shell out once, for the batch.
- Where a per-item subprocess is genuinely required, allowlist its command **before**
  the run.
- If a run keeps stopping for approval, look at whether the loop sits inside or outside
  the process boundary before adding allowlist entries.

### A subagent that must not know the answer must be a Plan or Explore type

A `general-purpose` subagent carries the project's `CLAUDE.md`; `Plan` and `Explore` do not.
So a blind reader, a blind reviewer or any control that must not see prior results is spawned
as `Plan` or `Explore`. Check it rather than trusting the brief: a canary of each type, given
no tools and asked whether its context mentions the term, settles it in seconds. Neither
type can write, so take its output from the transcript by script, not by retyping, and audit
the transcript's tool calls for reads outside what it was given.

---

## 3. Evidence, Not Impressions

**Measure before you characterise. Presence is not provenance. "Unknowable" is a
claim.**

### Measure before you characterise

When a decision turns on **what something contains**, open it and count. Do not
describe it from its structure, from an issue's claim about it, or from a tag list.
A heading tells you a thing is *present*, never that it is *populated*.

**A measurement carries the time it was taken.** One made earlier in the same session is not
a current one, least of all for anything another session can change underneath it. For
anything git-backed, `git fetch` first: reading a local clone and reporting it as the state of the world is the same error
with a longer fuse. **And before hand-rolling a parser for a probe, check whether the code
already has one**: a bespoke parser silently narrows the population it can see.

**It also carries the artifact it was taken from, so two measurements that contradict are
usually two artifacts rather than one wrong number.** A schema and a migrated database, a
changelog and the code, a freshly built table and the persisted one it writes into: each
answers differently, and a rule written from one is wrong about the other. Name the artifact
each was taken from, and which one the claim is about, before calling either wrong.

**A host that times out from one machine is not blocked until the local link is ruled out**:
ping the gateway, try a second machine.

### A share is not robust to an unresolved definition until you measure the spread

When a result is expressed as a share, a ratio or a ranking and called "unaffected by
whichever definition proves correct", **compute the statistic under each candidate
definition and report the spread beside it.** If the spread is material against the claim
being made, the definition is a blocker, so schedule it first. A share is invariant to a
filter only when the filter is uncorrelated with the thing being measured.

### Presence is not provenance

When something's **presence** is offered as evidence for **how it got there**, find
the fact that actually discriminates. **Consistency is not support.** Before offering
"X shows Y", ask what else would produce X. If anything would, X is not evidence. When the
user pushes back on an inference, re-derive rather than defend.

### Documents that share an ancestor corroborate nothing

Finding the same claim in three places is not triangulation if one was written from
another. **The tell is agreement with no independent derivation.** Ask of each
restatement: what did its author read? Prose repeats; code does not, so the discriminating
check is almost always to read the thing the prose describes.

- **A search engine's summary is not a source:** fetch the document it names and read the
  sentence's passage, or attribute the claim to the snippet.
- **Derive every number in a release note from the artifact it describes**, not the issue.
- **For "you can tell X by looking at Y", check that Y separates X from not-X.**
- **A carve-out is a number too:** run the check over the population before writing it.
- **Read the code behind a stated quantity or scope before repeating it;** when one instance
  is stale, grep for the sentence, not the file.
- **Treat `every`, `each`, `all N`, `nothing else`, `roughly doubles` and `between X and Y`
  as words to check:** walk the per-member evidence before writing the quantifier. When review
  keeps finding them, list every claim the diff wrote or changed and each copy of a fact it changed, with a measured verdict
  (`code-check.md`, "A guard's scope, escape hatches, and remedies").

### "It can only be answered by testing" is a claim with an author

An issue or a colleague saying a question needs a field season, a device or a deploy
is stating a claim, not a property of the problem. Spend the cheap probe first. Then
**bound what the probe closed**: reading a desktop plugin says nothing about the mobile app.
An over-claimed probe is worse than none.

### A real bug is not necessarily the reported bug

A defect found while investigating a symptom is **evidence, not the answer**. Before
offering it as the cause, check that it produces *exactly* the symptom described,
including the details that sound incidental. Write the reported symptom out and ask whether
the proposed cause produces **all** of it, and say which parts are still unexplained: "this
is a real bug and it may not be your bug" is honest and cheap.

### An enumeration is not a checklist

A probe listing what exists — subkeys present, columns found, files listed — answers
"what is here", never "what do we want". Before a probe's output becomes work, grep for
each item and ask whether anything consumes it. When it duplicates something already done
another way, name the comparison.

### A relative descriptor is meaningless without its anchor

"Upstream", "downstream", "above", "below", "before", "after", "parent" — each is
relative to something named **elsewhere in the document**. Resolve the anchor before
drawing any inference from the term; getting it wrong produces a confident and specific
wrong answer. **Where a source describes a sequence — crossings on a stream, releases in a
changelog, stages in a pipeline, commits on a branch — write the order out before
interpreting a single relative term in it.**

### A safeguard whose mechanism is a human reading a diff is not a control

When a design says "the writes are uncommitted, so the diff is the review", check
whether anyone reads diffs. Here nobody does, so gate on **blast radius** instead: a write
that reaches one repo just happens; a write that reaches every repo (a soul convention) may
be appended to within its budget but edited or removed only through an issue. Where a real check is
needed, make it mechanical — a grep for a contradicting rule, an assertion that nothing
above the `CLAUDE.md` marker moved, a guard that resolves every heading against a base SHA.
The user still wants a short, honest account of what was written: a report, not a review.

### Not finding it is not evidence it does not exist

Before building a fetcher, harvester, backup or sourcing routine, **search the sibling
packages for the verb** — enumerate the org's installed packages and grep their exports
(the command is in the reference file), and list the directory it names where
operational drivers live outside any package. **Then read the README ownership table and the
above-marker `CLAUDE.md` of any package plausibly adjacent — exports understate remit.**

**Tell:** you are about to write something whose name is a verb the ecosystem already does
somewhere. Fetch, sync, harvest, backup, source, register, publish. **A function existing
in two places is worse than it existing in neither**, and **check what the *architecture*
says, not just what exists**: an issue that already assigned the boundary settles it.

#### The storage version: one store is not the world

A negative result is only as wide as the store you looked in. **`aws s3` and `s3cmd` address
different clouds and are invisible to each other**, so enumerate the stores before searching
them, and prefer the job that stages data to whatever a bucket happens to hold.
The same holds for **checkouts**: a local `grep` across the local checkouts answers a question
about this disk. Use `gh api -X GET search/code -f q="org:NewGraphEnvironment <term>"`,
which indexes **default branches only**: a file on a feature branch needs
`gh api repos/<owner>/<repo>/contents/<path>?ref=<branch>`. Its index is not complete even
there, so confirm a negative that matters by cloning and grepping the repos it covers. Each
S3 tool lists only its own provider's buckets; the backup script names the rest.

#### The temporal version: what you build against may be about to change

**Before a design depends on a peer repo's artifact** (a guard comparing against its files,
an extractor reading its output, automation keyed to its layout), **search the peer repo's
open issues and PRs for work that changes it**, and read the body of each adjacent hit, not
only its title. Unquoted words match anywhere; a quoted phrase must match exactly and misses
rewordings. An underscore name is not split: search it whole and as its words, and read 0 on one form
alone as unmeasured. A full 100 rows of either type means the list was cut: narrow the words.

```bash
for t in issue pr; do gh api -X GET search/issues -f q="repo:NewGraphEnvironment/<peer> is:$t is:open <artifact words>" -f per_page=100 --jq '.items[] | "\(.number) \(.title)"'; done
```

## 4. Decisions Up Front, Then Run

**Ask at the plan gate. After approval, run to the PR. Before a plan exists, a question wants an answer.**

The first three subsections are one rule on one axis, *when* to come back to the user, and
are only correct as a set. The rest decide what the user is handed when you do.

### After plan approval, run every phase to the PR

Plan approval is the authorization for every mechanical step after it. Run every
phase, commit atomically per phase, archive the PWF, push, open the PR, and report
**once**, at the end. Do not stop between phases to report progress. **The merge is a
separate instruction** — *to the PR* ends at the open PR, and `/gh-pr-merge` runs when the
user invokes it or the instruction says so. One exception: soul's `/coordinator` merges a PR
that passes its every merge gate, and builds a parked plan that passes its plan gate.

- **Inside it:** correcting the plan when a review disproves it (reported in the summary),
  unless the correction is itself a fork of the kind below; filing issues, opening PRs and
  editing bodies in NGE repos; pushing the feature branch. Blockers that cannot be resolved
  are filed as issues and named in the final report rather than held open.
- **Not inside it:** posting outside our repos (below), and anything a convention names as
  its own gate — the merge, a change to the machine (`newgraph.md`), a push into an artifact
  a human is testing on (`code-check.md`).

### Before a plan exists, a question wants an answer

The same terseness that means "go" after approval means "answer me" before it. A turn that
ends in a question mark, with no approved plan, gets an answer and a one-line offer of the
work, not the first commit toward it. To explain something, be short and concrete: a worked
example beats a taxonomy. **The mandate starts at plan approval.**

**When the owner agrees a plan or a scope change about an open issue, write it into #N's body**
as `## Plan` / `## Decisions` (a fold names both issues) and say so in the reply: the next
session reads the body, not this conversation.

### What still interrupts, and where it goes

A decision that permanently shapes stored data — a key, an identifier, a schema
choice, a shim or a hard rename — goes to the user at the
**plan gate**, batched, as two or three concrete options with the recommended one
first and the consequence stated, including a word or field an upstream contract lacks. Found mid-run, still theirs:
ask it the same way, commit, and go on with the phases that do not need it
(`planning.md`, "When Something Keeps Failing": escalating is not stopping).

In plan mode, ask the "this changes what I build" forks together before `ExitPlanMode`.
**Ask only a real fork** (stored data, a post outside our repos, a machine change bar the first-party install `newgraph.md` allows, a merge, scope
and priority); do anything else and report it. A question opens with what is happening (what
started, where, what it does first), a link to catch up from, then the options. A count it
quotes names what it counts.

### Record the owner's answers; promote a class only on the record

A hook (`settings/hooks/answers_log.py`) records each `AskUserQuestion`; record a question
asked in prose with its `--manual` form. `/backlog-sweep` in soul proposes a class after 5
recommended answers in a row; an issue writes an accepted one here. The real forks above,
scope included, are never proposed; work under a promoted class is still reported. The coordinator's gated merge is not a promotion.

**Promoted 2026-11-22: mechanism** (decide it, name it in the report; one reaching upstream
is still asked) **and idle-work** (§2).

### Never post outside our own repos without approval

Never post to a venue outside NGE's own repositories (upstream GitHub issues and PR comments,
mailing lists, forums, third-party trackers) without the user's explicit approval for that
specific post. **Drafting is welcome and expected**: write the
comment, show it, wait. The sending needs the word: an upstream comment is published under
our name, indexed at once, and cannot be unpublished.

- Our own repos are unaffected; filing and editing issues there needs no asking.
- **Reading upstream is unrestricted and worth doing.**
- Offer the draft in the reply, and say plainly that nothing has been posted.

### Upstream, we are guests: fork first, offer an issue, disclose AI

We build on other people's work, with gratitude and humility. Maintainers may read anything
we write about their code: describe what we saw rather than diagnose their design, offer
rather than propose (no imperative, a polite one included), and leave them every road to lead.

- **The finding session captures; a fork session fixes.** The finder files the reprex, versions,
  exact lines and whether it blocks as an `upstream-draft` stub on our fork (in soul if none; the `upstream` track queues them),
  never opens the fork, and files nothing that would not help their other users. The fork
  session fixes, does the homework and drafts: one concern per branch from upstream's default
  branch, no planning files, no `#N` in commits, no whitespace-only hunks (Edit drops trailing
  spaces). Only a blocking defect is fixed the same day, the finder pinning the fork's
  integration branch until upstream holds every fix.
- **Upstream gets a short issue that offers:** thanks, a reprex, the options as we see them,
  and a pull request if it helps; about 200 words besides an inline diff, no SRED line, a design
  change as a question. Send one when asked, or first only where outside pull requests are
  routinely merged. One open item per repo, timed around the maintainers' load. Never say what
  the maintainer is doing or testing. A separate defect gets its own issue, not a comment on a
  related open one.
- **Smallest first, written their way.** When they ask for more, send the smallest fix alone
  and offer the rest one at a time. Match their merged commits; leave their changelog to them
  where their log shows they write it.
- **A fix of a few lines (about 20) goes in the issue as its reviewed diff,** as what we tested, branch and test linked, pull request on offer; only the version that survived `/code-check`. A larger fix is described, linked and offered.
- **Say plainly that Claude Code helped,** from the `upstream-draft` on, and offer an
  `Assisted-by` reword in the pull request unless they have merged a Claude co-authored commit
  (check their log). Where AI help is unwelcome, send no code.
- **Never ping by accident:** in our repos' issues and pull requests an upstream item is
  backticked, never a URL, link or bare `#N`, unless the user wants the ping; commit messages
  name none. In a fork checkout `gh` targets upstream: pass
  `--repo` for our fork.
- **Homework before, notes after:** who contributes, policy, AI use, load, pace, kept in
  soul's `research/upstream-projects.md`, revised after every reply.

### Review and thank outside PRs

Default contributor files: `NewGraphEnvironment/.github`. Review an outside PR as ours, by its
template: first ask, once, when "AI use" is blank or missing, and for `Assisted-by:` where it names
a tool a commit lacks; then close what the guide says we may, with its reason. Thank in `NEWS.md`
where kept, `ctb` if we judge it earned.

### Credit Claude; a session link only on a cloud PR in a private repo

In our repos, commits end with `Co-Authored-By`, PR bodies with "Generated with Claude Code",
and issues carry no Claude line bar an `upstream-draft`'s sentence. A session link has one
home: the PR body a **cloud** session opens in a **private** repo keeps the harness's footer;
commits, local sessions and public repos carry none. The harness's attribution reminder asks
for a `Claude-Session:` trailer and a URL, and defers to a repo's rule: this one.
A cloud session reads no user settings, so in a public repo
only this line guards it. `/gh-pr-merge` step 3b strips a public PR body's link; trailers stay.

### Auto mode refuses a production write whatever the chat says

Auto mode's classifier can refuse a command as a production write (a live store rewritten, a
deploy, a publish), and approval given in chat does not reach it. On the **first** such
refusal, say so once and offer two routes: the user leaves auto mode for that step (Shift+Tab)
and approves the prompt, or runs the bare command themselves (below). Do not retry or suggest a restart.

It names a **category** ("Production Deploy"), not *earlier conversation content*, so it is
not the secret-read clamp (`newgraph.md`), which needs a restart.

**It classifies the command text, so it also fires on a write the file tools can make
safely.** Where what was refused is an edit to a tracked file rather than the publish itself,
take Read and Edit first, as the denial text offers, and say the classification was wrong.
Keep the two routes above for the command that really does publish.

### Hand the user bare commands

When the user must run a command themselves (an interactive login, a sudo-needs-TTY
operation, anything the Bash tool is blocked from running), give the **bare command** in a
fenced block, ready to paste. Never prefix it with `!`: here it does not run, or runs from `$HOME`.

- **Anchor every path**: absolute, or after `cd <repo-root> &&` on the same line.
- Keep it paste-safe, **short enough not to wrap**, and say what the first output line must read (`PUBLISH run`), so a
  dropped flag shows before anything is written.
- **Several commands go on one line.** A multi-line paste can run only its first line, with no
  error: join them with `&&` or a `for` loop over the list, still short enough not to wrap;
  past that, or for a hidden value, hand one per turn.

**A file under `~/Downloads` may be unreadable by the agent process.** Probe with
`ls ~/Downloads >/dev/null 2>&1 && echo readable || echo blocked`; Desktop and Documents are
granted separately, so probe each. If blocked, ask for one copy into the repo, with absolute
paths.

### Read a name for what it sounds like: the user dictates

Messages often arrive by voice, so names come spelled by sound ("maxxam creek" was Maxan
Creek). Resolve a place name against BC Geographic Names or the Freshwater Atlas before it
lands in an issue, code or a query, and read an odd phrase for the word it sounds like
before asking about it.

### Link every issue and PR you name to the user

When a message to the user names an issue or a PR, make the number a link:
`[repo#12](https://github.com/<owner>/<repo>/issues/12)`,
`[repo PR #13](https://github.com/<owner>/<repo>/pull/13)`.

- **Say what each one is** in a few words, unless its sentence already does: a list of bare
  links fails this. A `Stop` hook, `settings/hooks/reply_links-check.py`, holds a reply that
  breaks either half; its no-context check is a heuristic, so a reply it misjudges may stand.
- **Cross-repo references carry the repo** (`other#12`): a bare `#N` is a working link to the
  wrong repo, and naming the collision in prose afterwards does not fix it; re-qualify the link.
- Before sending a report with many numbers, spot-check two or three through `gh`: the ones
  typed from memory or whose type you inferred.
- Scope is messages to the user, and PR and issue bodies read from outside the repo; commit
  messages autolink already. An upstream item in our repos' GitHub text is backticked (§4, pings).

### Surface upstream defects and gaps; do not work around them

When a dependency or an external API misbehaves, or its contract lacks a concept you need,
surface it and ask rather than coding around it: a workaround hides the defect from whoever
could fix it, and most such dependencies are **first-party**, so a local patch leaves the bug
for every other consumer.

**How to apply:** first check an installed package is current (`check_pkg_stale.sh`, then our
package's tag and `main`, a CRAN package's CRAN) and state the versions beside the diagnosis.
Then reproduce it minimally, file an issue in the owning repo with the
repro and the exact lines (a third party's: a fork stub, above), report it, and carry on if it is not blocking: *do not hide it*, not *do not continue*.

**A gap is a change request:** file it with the contract's owner before coining a name, and
bring the choice to the plan gate. Tell: you are explaining why your names are not the contract's.

*499 lines of evidence for the rules above are in `conventions/agent-operations.md`.*


# Cartography

## Style Registry

Use the `gq` package for all shared layer symbology. Never hardcode hex color values when a registry style exists.

```r
library(gq)
reg <- gq_reg_main()  # load once per script — 51+ layers
```

**Core pattern:** `reg$layers$lake`, `reg$layers$road`, `reg$layers$bec_zone`, etc.

### Translators

| Target | Simple layer | Classified layer |
|--------|-------------|-----------------|
| tmap | `gq_tmap_style(layer)` → `do.call(tm_polygons, ...)` | `gq_tmap_classes(layer)` → field, values, labels |
| mapgl | `gq_mapgl_style(layer)` → paint properties | `gq_mapgl_classes(layer)` → match expression |

### Custom styles

For project-specific layers not in the main registry, use a hand-curated CSV and merge:

```r
reg <- gq_reg_merge(gq_reg_main(), gq_reg_custom("path/to/custom.csv"))
```

Install: `pak::pak("NewGraphEnvironment/gq")`

## Map Targets

| Output | Tool | When |
|--------|------|------|
| PDF / print figures | `tmap` v4 | Bookdown PDF, static reports |
| Interactive HTML | `mapgl` (MapLibre GL) | Bookdown gitbook, memos, web pages |
| QGIS project | Native QML | Field work, Mergin Maps |

## Key Rules

- **`sf_use_s2(FALSE)`** at top of every mapping script
- **Compute area BEFORE simplify** in SQL
- **No map title** — title belongs in the report caption
- **Legend over least-important terrain** — swap legend and logo sides when it reduces AOI occlusion. No fixed convention for which side.
- **Four-corner rule** — legend, logo (our north arrow), scale bar, keymap each get their own corner. Never stack two in the same quadrant.
- **Bbox must match canvas aspect ratio** — compute the ratio from geographic extents and page dimensions. Mismatch causes white space bands, and tmap pads the panel so its scale bar reads short: draw each panel on a canvas of its own box's shape (`tmap_save(width, height = width * dy / dx)`) and stack the PNGs.
- **Consistent element-to-frame spacing** — equal margins from the frame edge
- **Map fills to frame** — basemap extends edge-to-edge, no dead bands. Use near-zero `inner.margins` and `outer.margins`.
- **Suppress auto-legends** — build manual ones from registry values
- **ALL CAPS labels appear larger** — use title case for legend labels (gq `gq_tmap_classes()` handles this automatically via `to_title()` fallback)
- **Google imagery is a link, never an embed beside our map** — its terms bar its services "with or near a non-Google Map", key or not. Link per feature (template in the `cartography` skill), as an undated look
- **A maptiles custom provider URL ends in `.jpg`** (`.../MapServer/tile/{z}/{y}/{x}.jpg`) — an extensionless one fails at `get_tiles()` in maptiles 0.11.0 and is read as PNG from 0.12
- **Ask Wayback, not the map, for newer Esri imagery** — call `dft_wayback_captures(zoom = z)` once per zoom, 10 to 22, and compare: one call keeps one zoom per feature
- **Give a web map hex colours, never R colour names** — MapLibre (mapgl) cannot parse `grey80` and drops the whole layer. Convert with `m <- grDevices::col2rgb(x, alpha = TRUE); grDevices::rgb(t(m[1:3, ]), alpha = m[4, ], maxColorValue = 255)`, refusing `NA` first: it converts to transparent
- **Choose the window by measuring** — grid the area and draw the part where the story separates; the first window tried rarely shows it
- **Every map places its reader** — town labels on every map (from `gns_geographical_names_sp`, gq's `town`, or, on a web map, a basemap naming them), and the river named on the map and in the caption. An article's static map also gets Esri World Topographic Map blended with World Shaded Relief (`gq_basemap_tiles()`, `gq_basemap_blend()`), Freshwater Atlas stream names, and data colours that stand off its blue water
- **Labels follow the registry, with a halo, never a box**
- **Compare two rules side by side** — a pair across the page, each map showing what that rule alone holds
- **Draw in BC Albers with tiles warped to it** (`crs = 3005`), and rasterize a large polygon onto the window rather than `st_crop()` it: both failures cut the layer silently

## Self-Review (after every render)

Read the PNG and check before showing anyone.

### Placement

1. Correct polygon/study area shown? (verify source data, not just the bbox)
2. Map fills the page? (no white/black bands)
3. Keymap inside frame with spacing from edge?
4. No element overlap? (each in its own corner)
5. Legend over least-important terrain?
6. Consistent spacing across all elements?
7. Scale bar breaks appropriate for extent?

### Does it communicate?

Every check above is about **where elements sit**; a map can pass all seven and
still not say what it is about. These are the half placement cannot reach.

8. **Is every prominent feature in the legend?** Rank what draws the eye *in the
   rendered image*, then confirm each of the top few is in the legend. A legend
   checked against the layer list always says yes.
9. **Is the subject obvious to someone who has never seen this area?** An AOI
   that renders identically to its surroundings is not delineated by a thin
   boundary line — the reader has to be told where to look. Containment (a fill,
   a dimmed exterior, a mask) is what does it.
10. **Does the symbology have a hierarchy, or is it flat?** If one class holds
    the great majority of the features, it will dominate regardless of how
    correct its size is. Ask what the map is *for* and de-emphasise or filter
    accordingly — and say in the caption or prose that you did.
11. **Does the basemap earn its contrast cost?** A basemap that adds no readable
    terrain is not neutral: it lowers the contrast of everything drawn over it.
    Blend parameters that mute it into a flat field are worse than no basemap; fade
    it only as far as the data reads and the terrain and names still do.
12. **Is the type sized for the width it is published at, not rendered at?** A
    7 in figure in a ~700 px column shrinks about 40%, so `size = 0.5` text lands
    at a few pixels. Check it at its delivered width.
13. **Does every layer's data cover the whole window?** Dim the part of the
    window a layer's data does not reach, in every map that shares the window: a
    layer read for some watershed groups, catalogue items or one model run leaves
    the rest blank, and blank reads as none: no access, no floodplain.
14. **Does it look finished?** Thin bars, white separators between classes, no
    boxes or shadows.

### Why this half exists

Placement checks can all pass on a map nobody can read; these ask whether it communicates.

See the `cartography` skill for full reference: basemap blending, BC spatial data queries, label hierarchy, mapgl gotchas, and worked examples.

## Land Cover Change

Use [drift](https://github.com/NewGraphEnvironment/drift) and [flooded](https://github.com/NewGraphEnvironment/flooded) together for riparian land cover change analysis. flooded delineates floodplain extents from DEMs and stream networks; drift tracks what's changing inside them over time.

**Pipeline:**

```r
# 1. Delineate floodplain AOI (flooded)
valleys <- flooded::fl_valley_confine(dem, streams, area_field = "upstream_area_ha")

# 2. Fetch, classify, summarize (drift)
rasters   <- drift::dft_stac_fetch(aoi, source = "io-lulc", years = c(2017, 2020, 2023))
classified <- drift::dft_rast_classify(rasters, source = "io-lulc")
summary    <- drift::dft_rast_summarize(classified, unit = "ha")

# 3. Interactive map with layer toggle
drift::dft_map_interactive(classified, aoi = aoi)
```

- Class colors come from drift's shipped class tables (IO LULC, ESA WorldCover)
- For production COGs on S3, `dft_map_interactive()` serves tiles via titiler — set `options(drift.titiler_url = "...")`
- See the [drift vignette](https://www.newgraphenvironment.com/drift/articles/land-cover-change.html) for a worked example (Neexdzii Kwa floodplain, 2017-2023)

*41 lines of evidence for the rules above are in `conventions/cartography.md`.*

# CI Monitoring
When this repo has GitHub Actions workflows, scan recent runs on session start, so a failed deploy, vignette build or citation update does not linger until someone notices.

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/ci-monitoring.md`; read a rule's section there before you act on it.*

## On Session Start
Scan the last 20 runs (the block in this section) and surface each workflow whose run on a branch failed, timed out, never started or awaits approval (`action_required`) with no passing run of it there since, unless the branch's PR has merged or closed.

## A green run does not mean the site is current
Check the deploy commit on `gh-pages` against the last commit that started a run before calling a site current: a green run and published content are two different facts.

## Don't push to the default branch between a merge and its CI settling
Watch a merge's runs to completion before pushing anything else to the default branch: a cancelled run reads like a failed one.

## Don't use `gh run watch` to wait
Poll a run sparingly with `gh run view <id> --json status,conclusion`, never `gh run watch`, which polls hard enough to trip GitHub's *secondary* rate limit, which `gh api /rate_limit` does not report — every primary bucket reads full while calls return 403.

## A setup failure and a build failure look identical in the status column
Read which step failed (`gh run view <id> --log-failed`) before drawing a conclusion from a red run: `gh pr checks` and the Actions UI report one word per job.

## A timed-out run reads `cancelled`
Read a `cancelled` run's annotations before calling it superseded: its job ids from `gh run view <id> --json jobs --jq '.jobs[].databaseId'`, then `gh api repos/<o>/<r>/check-runs/<job id>/annotations`.

## R workflows live in NewGraphEnvironment/flows
Change a runner, timeout or step in flows, fast-forward `v1`, then re-run all jobs, since re-run failed reuses the old copy; a workflow marked at its top as its own is changed in its repo.

## A workflow names an action by its commit
Write `owner/action@<commit> # vX.Y.Z`, a version at least 7 days old; calls to our own `flows` workflows stay on `@v1`.

## A hung setup step holds the concurrency group for six hours
A run `in_progress` long past its usual duration, a newer run `pending` behind, no step moving (`gh run view <id> --json jobs`) and no package compiling (`ℹ Building <pkg>`) is a hang: `gh run cancel <id>`; the lasting fix is `timeout-minutes:`.

## A job-level `concurrency` group must vary with the matrix, or the jobs cancel each other
Put the matrix value in a job-level `concurrency` group's name.

## A push `paths:` filter skips an empty commit, and dispatch and schedule run only from the default branch
Before re-running a branch's workflow, read its trigger: a `push` with a `paths:` filter skips an empty commit silently, so re-run it with `gh run rerun <id>` or a commit touching a filtered path; dispatch and schedule run only from the default branch.

## A commit pushed by the Actions token starts no workflow, so wait on the SHA you pushed
Key a CI waiter on the SHA you pushed, never on the default branch's tip: a bot commit made with `GITHUB_TOKEN` lands on top of yours and, by GitHub's design, starts no run.

## A pending run cancelled by a `concurrency` group runs no steps, so its failure alarm never fires
Count on the next scheduled run, or a dispatch by hand, to pick up a pending run its `concurrency` group cancelled, never on an `if: failure() || cancelled()` step.

## A deploy commit on `gh-pages` is not yet a served page
Before telling anyone a Pages URL is live, fetch it and compare the bytes with the source: the deploy commit lands on `gh-pages` before the `pages-build-deployment` run publishes it, and until that run finishes the URL still answers 404.

## A Quarto website renders every Markdown file unless `project: render:` lists its pages
Set `render:` in `_quarto.yml` (`["*.qmd", "!comms/"]`, or the site's own pages): with none, a Quarto website renders every `.md` in the repo, `CLAUDE.md` and `comms/` included, so one file Quarto cannot read fails every publish and one it can is published.

## `gh run list --commit` needs the full SHA, and `--workflow` cannot name the Pages run
Key a CI waiter on `gh run list --commit "$(git rev-parse <ref>)"` and pick a run by name in `--jq`: a short SHA returns an empty list with exit 0, and `--workflow` cannot name the Pages run.

# Code Check — Python
Traps in Python: the interpreter, pytest, the HTTP stack under pystac, and MkDocs.

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/code-check-python.md`; read it before writing or reviewing code in its area. `/code-check` loads it in full.*

### A script named after a stdlib module shadows that module when run by path
Name a script so it cannot collide with the standard library (`enum_sites.py`, not `enum.py`).

### Proxy variables do not take a pystac test offline: block at the socket
To make Python tests network-proof, patch the socket layer to refuse every non-loopback lookup and connection, in `pytest_configure`, and clear the proxy variables with `NO_PROXY=*`.

### A conftest guard covers only the invocations that load it
Put a session-wide guard in the repository's root `conftest.py`, and pin it by behaviour in a child process.

### `mkdocs build --strict -q` passes a dead link
Run `mkdocs build --strict` without `-q`, and set all seven `validation:` keys to `warn` in `mkdocs.yml`.

### `tempfile.mkstemp` then `os.replace` leaves the target at mode 0600
Set the temp file's mode before the rename: the target's own (`os.stat(path).st_mode & 0o7777`) when it exists, `0o666 & ~umask` when it does not.

### A line break inside an f-string's braces parses only on Python 3.12+
Parse or test a script under its declared `requires-python` floor (`uv run --python 3.11 --script …`).

### Drive LibreOffice over UNO as an `soffice` macro, not with its bundled Python
Put the script in the private profile's `user/Scripts/python/` and start it as a macro, since on macOS LibreOffice's bundled interpreter run directly is killed at once.

### `re.match` with `$` accepts a trailing newline
Validate a whole string with `re.fullmatch()`, and write `[0-9]` for an ASCII digit.

### A path recorded on Windows may not exist as written once copied
Resolve it part by part with trailing dots and spaces stripped, and accept a rootless `Users/`.

### `urllib.parse` normalises differently on different routes
Remove dot segments yourself (RFC 3986 §5.2.4) and merge by hand before comparing a path from a URL with a key: `urljoin`, `urlsplit`, `urldefrag` and `posixpath.normpath` each normalise more, on some routes only.

### `Path.glob()` matches hidden files, and `glob.glob()` does not
Skip names that start with a dot when you list inputs with `pathlib.Path.glob()` or `rglob()`: `*.tif` matches `.x.partial.tif` there, while the shell and `glob.glob()` leave it out.

# Code Check — R
Traps in R: the language and base/utils behaviour, package internals (`R CMD build`, `.Rbuildignore`, roxygen, lintr, `data-raw/`, testthat, pak), and the DBI/duckdb/arrow data layer.

*Index only: each rule's heading and first sentence. 52 rules no review has applied are left out; `/code-check` still lists them. The full text is soul's `conventions/code-check-r.md`; read it before writing or reviewing code in its area. `/code-check` loads it in full.*

### Read-back shape must match write-back shape
A script that reads a file and writes it **back to the same path** is idempotent only if the reader accepts what the writer produces.

### Moving prose into a code chunk hides it from tools that scan the document
- Tools that scan an R Markdown document for prose (citations, cross-references, spell-check, word counts) skip code chunks.

### `fs::dir_ls(glob = )` matches the FULL path, so a bare filename pattern matches nothing
Give `fs::dir_ls()` an anchored `regexp =`, never a `glob =`: a glob matches the whole path, with `[...]` classes escaped.

### A replacement function on an `xml_missing` node is a silent no-op
`xml2::xml_find_first()` returns an `xml_missing` object when nothing matches — not `NULL`, not an error.

### A URL handed to a reader goes through R's 60 s connection timeout
Download a large remote file to a `tempfile()` with httr2 or curl and read the copy, never `jsonlite::fromJSON(url)`, `readRDS(url(u))`, `read.csv(u)`.

### A raw-accept `gh::gh()` result is bytes, and a GraphQL failure arrives with HTTP 200
Read a raw-accept `gh::gh()` result with `rawToChar(unclass(x))`, and stop on non-NULL `$errors` after `gh::gh_gql()`.

### `on.exit()` at a script's top level never fires
- `on.exit()` registers a handler on the *current frame*.

### A `data-raw/` script must load the source tree, not the installed package
- `requireNamespace("pkg")` succeeds whenever **any** version is installed.

### Regenerated binaries churn git even when nothing changed
- Formats that embed a creation timestamp or other run-varying metadata produce a different file on every rebuild.

### Tests that silently do not run
`expect_snapshot()` **skips on CRAN**, and `testthat` treats a non-interactive run as CRAN by default.

### testthat counts an uncaught error under `error`, not `failed`
Count `r$failed > 0 | r$error` over `r <- as.data.frame(testthat::test_file(f))`, never `failed` alone, and skips from `ProgressReporter`'s `n_skip`.

### A `skip_if_not()` skips only its own `test_that()` block
Before blaming a failure, or its absence, on a skip, find the `test_that()` block the skip sits in.

### pak Behavior
- pak stops on first unresolvable package — all subsequent packages are skipped

### Reproducibility
- Branch pins (`pkg@branch`) are not reproducible — document why used; the fuller pin policy (no suffix by default, never a bare SHA) is under "Two repos pinning the same remote" below

### A duplicate knitr chunk label fails the build, and reading the diff will not find it
Chunk labels must be unique **within a document**.

### `R CMD build` ships every top-level directory not in `.Rbuildignore`
- Internal coordination directories (`comms/`, `research/`, `planning/`, `dev/`) land in the tarball and so in the library of anyone installing from GitHub.

### `R CMD build` ships the `.git` FILE when you build from a worktree
A package built from a `git worktree` ships `.git` (a file holding an absolute path); list `^\.git$` in `.Rbuildignore`.

### Shiny serves a dependency's whole `src`
Give an `htmlDependency` a `src` holding only its files: Shiny ignores `all_files`.

### Base name shadowing in formal args
- Avoid `names`, `length`, `data`, `c`, `t`, `T`, `F`, etc. as formal argument names.

### Cross-function consistency for label/string normalization
- When two functions in a package both decide whether a string is a "system value" (or any normalized form), they MUST use the same comparison.

### `$` on a list partial-matches, so a longer sibling key answers for a missing one
- `x$foo` on a list returns `x$foo_bar` when `foo` is absent and `foo_bar` is the only key with that prefix.

### `modifyList()` can ignore an unnamed or empty list
Set whole named fields, `x[names(val)] <- val`, with every element of `val` named.

### A database driver's value is not a base R type — and it fails twice
A column fetched through DBI does not arrive as the base type its SQL type suggests.

### RPostgres can commit nothing and still return TRUE
Run optional queries under a savepoint.

### A value compared as `::text` in SQL has PostgreSQL's spelling, not R's
Write native types from R and cast once in SQL.

### arrow in R: grouped slice needs the duckdb bridge, and `col_select` is tidy-evaluated
- arrow's dplyr backend errors on grouped `slice_max`/`slice_min` (`arrow_not_supported("Slicing grouped data")`).

### as.POSIXct on a Date pins UTC midnight; on a character it uses the machine zone
Construct instants explicitly, passing `tz =` at parse time.

### as.POSIXct on character infers ONE format for the whole vector
- `as.POSIXct(x)` on a character vector picks one format, the first that parses **every** element, and `strptime` **ignores trailing characters**.

### `nzchar(NA)` is TRUE — non-empty checks silently pass NA
- `nzchar(NA)` returns `TRUE`, so the natural "is this cell filled in" test — `all(nzchar(trimws(x)))` — waves through a column full of `NA`.

### `paste()` with a zero-length argument returns length ONE, not zero
`paste0("x", character(0))` is `"x"`, so a key built per element gains a phantom member for an empty vector; guard that case.

### `strsplit()` drops a trailing empty field, so a trailing separator vanishes
Leading empties survive and trailing ones do not, which is what makes it hard to reason about from memory.

### `identical()` on two reader results tests the reader, not the file
Compare the file itself (`tools::md5sum()`) to show it was not modified, never two reader results.

### Under `R CMD check`, tests run from a temp dir against the INSTALLED package
Three shapes, all green under `devtools::test()` and broken under `R CMD check`, the direction that costs the most time.

### CSV whitespace: `trim_ws` and `strip.white` do not do what the name suggests
- `readr::read_csv()` defaults to **`trim_ws = TRUE`** and silently strips leading and trailing whitespace.

### readr crashes R on a byte its declared encoding does not define
Before a `readr` read with a single-byte `locale(encoding = )`, refuse a file holding a byte it leaves undefined.

### `sort()` and `order()` collate by `LC_COLLATE`, so a canonical form is locale-dependent
Sort with `method = "radix"` wherever the order builds a canonical string.

### A library call that dispatches on a global option is not a pure function
A function whose *units* or *algorithm* a session-wide setting chooses behaves differently by what the caller did before reaching it.

### Two repos pinning the same remote at different tags is an unsolvable install
`Remotes:` pins are per-repo, but resolution is global.

### `file(open = "wb", encoding = )` does not re-encode on write
The `encoding` argument to `file()` governs how bytes coming *in* are interpreted.

### Never name a durable artifact by a hash the library reserves the right to change
`rlang::hash()` carries **no cross-version stability guarantee**, and rlang says so in its own NEWS for 1.3.0:

### Two renders of one Rmd at the same time swap their text, because both write `<name>.knit.md`
Render one Rmd's outputs one at a time, or give each `rmarkdown::render()` its own `intermediates_dir`: runs that overlap share `<name>.knit.md` beside the source, and each page can carry another run's text with exit 0.

### chromote waits on a private event loop, and a throw inside a paged.js hook hangs `chrome_print()`
Serve a page chromote must load from a separate process, and never `throw` inside a paged.js hook.

### `pagedown::chrome_print()` in a test leaves Chrome's scratch directories in `$TMPDIR`
Run it under `withr::with_envvar(c(TMPDIR = tempdir()))`: on Linux R CMD check reports the leftover `com.google.Chrome.*` directories.

### `kable()` with no `format` writes a pipe table, and `kable_styling()` rebuilds it without `table.attr`
Pass `format = "html"` to `knitr::kable()` when its `table.attr` must survive `kableExtra::kable_styling()`, and leave `label` at its default.

### `stats::aggregate()` has three separate silent behaviours, and each fails in a different direction
All three measured on R 4.5, all three met inside one 800-line script (drift#67).

### A design matrix does not hold everything a formula says
Refuse an `offset()` or `|` your design matrix loses (`attr(terms(f), "offset")`, `all.names(f)`), and say what `predict()` re-evaluates.

### `deparse(body(f))` excludes formal defaults, so a body scan cannot see a default
A guard that scans function bodies for a forbidden literal is blind to that literal in a **signature**.

### `deparse()` re-encodes non-ASCII, so it answers about itself rather than the file
Scan R source for non-ASCII with `tools:::.check_package_ASCII_code()`, as `R CMD check` does, never `parse()` and `deparse()`.

### `chk::chk_whole_number()` passes `Inf` and near-whole doubles
Round the value after `chk::chk_whole_number()`, before arithmetic, and refuse non-finite values separately.

### `tryCatch(warning = )` DISCARDS the value the expression produced
A `warning =` handler is not a filter: it replaces the whole expression.

### `match()` treats NA as a matchable VALUE, so two unknowns join to each other
`match(NA, c("1", NA))` is **2**.

### `expect_false(identical(x, y))` cannot fail when the two are different types
`identical()` is type-strict, so it is already `FALSE` for any pair that differs in storage mode.

### `tolerance` in testthat is RELATIVE, so it pins a published figure far more loosely than it looks
`expect_equal(x, 12.529, tolerance = 2e-2)` accepts anything within **two percent**.

### `cli` reads `{.name}` as a STYLE, not a variable, and a fold can swallow an interpolation
A `cli` message can lose a value or run code.

### `[[` on a named ATOMIC vector with an absent key is an error, not `NULL`
A list returns `NULL` for a missing `[[` key.

### `data.frame()` recycles a scalar against a zero-length column
It does not yield a 0-row frame — it raises, because a length-1 column and a length-0 column cannot be recycled together:

### `\<` and `\>` are word boundaries in R's default regex, not escaped `<` and `>`
Leave `<` and `>` unescaped when you build a pattern from data.

### Long non-ASCII text makes base R extraction crawl
Use stringr or stringi, not `gregexpr(perl = TRUE)`, `regmatches()` or `substring()`.

### `tempfile()` lives in the session tempdir, so a path printed in an error names a file R is about to delete
R removes its session `tempdir()` on exit, including after `stop()`.

### testthat's failure snapshots land in `tests/` and ride in on `git add -A`
testthat 3e writes `tests/testthat/_problems/*.R` and `tests/testthat/testthat-problems.rds` when tests fail.

### Postgres row order is never fixed unless the query fixes it, so a pick, a float sum and a presence check can each depend on it
End every `ORDER BY` on a unique key.

### A CTE used once can re-run for every outer row
Time a slow statement's parts alone, and write `AS MATERIALIZED` where they take seconds and the whole takes hours.

### `sprintf("%g", x)` writes `Inf` and `NA` into SQL as bare words, which Postgres reads as column names
A numeric formatter such as `sprintf("%.10g", x)` has no SQL form for non-finite values.

### Verify a float-formatting fix in its consumer, not through `as.numeric()`
Compare where the literal is parsed, or compare IEEE 754 bytes, never through `as.numeric()`.

### An `information_schema` lookup by the literal table name misses what Postgres resolves
`WHERE table_schema = 's' AND table_name = 'T'` compares the text you passed.

### Rscript reads a script as it runs, so never edit a script while a run of it is in flight
Run a copy of the script for anything long-running, or leave the file alone until the run exits.

### A `pkg::` call in a test passes `devtools::test()` and fails `R CMD check` if `pkg` is undeclared
List every package a test reaches with `::` in `DESCRIPTION`.

### `earthdatalogin`'s search and download calls overwrite the netrc when they find no Earthdata entry
Search NASA's CMR and download with `curl` given the netrc, or check `earthdatalogin:::has_edl_netrc()` first.

### `bind_rows()` of all-`NULL` is a 0 x 0 tibble, and a typed template must take its types from the rows' source
Bind per-group results under a zero-row template so an all-dropped result keeps its columns.

### `system2(stdout = TRUE)` warns on a non-zero exit instead of raising, so a `tryCatch(error =)` around it never fires
Read the exit status off the result: `st <- attr(out, "status")`, `NULL` on success (exit 127 raises an error instead).

### `c(name = x)` keeps `x`'s own name, so a value from a named vector becomes `name.X`
Strip the name before you label it: `c(axis = unname(v[1]))` or `c(axis = v[[1]])`.

### `read.delim()` quotes by default, so a `"` in a field silently swallows rows
Read a TSV you wrote unquoted with `quote = "", na.strings = character(), comment.char = "", fill = FALSE`.

### duckdb in R: the query that autoloads `icu` binds unreliably, so `LOAD icu` before it
Run `LOAD icu` on the connection before any query that needs it, or use a function that needs no extension.

### duckdb refuses a parent delete in the transaction that deleted its children
Delete rows a foreign key still points at as separate autocommit statements, children first, never in one `DBI::dbWithTransaction()`.

### `utils::URLencode()` returns its input unchanged once it holds any `%xx`
Encode a URL's raw-unsafe characters with an encoder of your own: `URLencode()` does nothing to a partly encoded string.

### `curl`'s `timeout` handle option drops the fraction of a second
Pass `timeout_ms = round(seconds * 1000)` to `curl::new_handle()`, not `timeout = seconds`, when the limit can be fractional.

### A `function(...)` mock hides arguments the real callee no longer accepts
Assert a `function(...)` mock's argument names against the real callee's `formals()`.

### `load_all()` refuses an installed dependency below the `Imports:` floor, so measure old-against-new from a frozen worktree
Run the old-dependency side of a before/after comparison from a `git worktree` of the pre-bump commit.

### `fs::file_move()` onto an existing directory nests the source inside it
Move a directory into place with `base::file.rename()` and check its return value, FALSE for a non-empty directory, a symlink or a file target.

### `normalizePath()` renames through a symlink and returns a missing path as it was
Make a path absolute with `file.path(normalizePath(dirname(x), mustWork = TRUE), basename(x))`, which keeps its name.

### `cffr::cff_create()` writes a CRAN DOI for any package that shares a name with a CRAN package
Drop the generated DOI (`x$doi <- NULL`) unless it is your own, and supply your own through `keys = list(doi = ...)`.

### `load_all()` runs every `.R` file at the top of a package's `data/` as a data script
Keep helper and ad hoc scripts out of `data/`: `load_all()` sources any `data/*.R` it finds there as package data.

### `ifelse()` with an all-NA test returns a logical vector, whatever `yes` and `no` are
Resolve NA before an `ifelse()` whose result must keep a type (`!is.na(x) & x`), or use `dplyr::if_else(..., missing = )`.

### `officer::body_replace_all_text()` misses a phrase that spans Word runs
Replace whole paragraphs, not phrases inside them.

### Fill an xlsx template through its sheet XML, not openxlsx's `saveWorkbook()`
Write the input cells into the sheet XML with xml2 and re-zip, so only the parts you edit change.

### Copy a live SQLite database with its `-wal`
Keep the pair only if both files' mtime and size held across the copy.

### jsonlite writes an empty name as the element's position
Write a JSON object with an empty key as text, not through `toJSON()`.

### Probing a TMB objective can break `vcov()` on the fit
Compute `vcov()` and `SE()` before probing a TMB objective, or save and restore `env$last.par.best` and `env$value.best`.

### Numeric routines that err at their edge, and `round()`
`besselI(x, nu, expon.scaled = TRUE)` returns 0 with no warning for large `x`.

### knitr and pandoc rewrite a caption: `fig.cap` is evaluated late, and `alt` copies it
Set `fig.alt` from a call, not from the caption's value.

### A test from n random resamples cannot report a p below 1/n, so a 0 is not "< 0.001"
Print a resampling p of 0 from n draws as `< 1/n`, or compute it as `(r + 1) / (n + 1)`, where r counts the draws at least as extreme as the data.

### `lme4::glmer()`'s default likelihood can be badly wrong when groups differ a lot and hold few rows
Refit a mixed count or binary model at `nAGQ = 25` before reading its AIC or slopes.

# Code Check — Shell
Tool-level traps in bash, sed, git and `gh`, and in the host toolchain those commands depend on.

*Index only: each rule's heading and first sentence. 30 rules no review has applied are left out; `/code-check` still lists them. The full text is soul's `conventions/code-check-shell.md`; read it before writing or reviewing code in its area. `/code-check` loads it in full.*

### Reading a file line-by-line drops the last line without a trailing newline
- `while IFS= read -r line; do ...; done < file` skips a final line that has no newline after it.

### Two bash 3.2 traps under `set -u`
Two traps: an empty array, and `BASH_SOURCE` after an imported function.

### Quoting
- Variables in double-quoted strings containing single quotes break if value has `'`

### A heredoc whose body contains its own delimiter ends early, and the rest runs as shell
Give an outer heredoc a delimiter its body cannot contain, or run the script from a file.

### Paths
- Hardcoded absolute paths (`/Users/<name>/...`) break for other users

### Diagnose env/PATH problems in the shell that actually runs, not the ambient one
- Get ground truth **before** forming any theory: `env -i HOME=$HOME TERM=$TERM bash -lc 'echo $PATH | tr ":" "\n" | nl'`.

### Parallel writers sharing one output file interleave mid-record
- `xargs -P N ... >> shared_file` (or any fan-out appending to one path) is safe only while each record fits in one `write()`.

### `mktemp` template needs enough X's, and a failed `mktemp` leaves an empty var
- BSD/macOS `mktemp -d -t <name>` requires the template to contain at least 3 `X`s (`XXXXXX` is the safe default).

### A `curl` in a parallel fan-out needs `--max-time`
- Without it, one hung connection pins a worker slot indefinitely.

### BSD vs GNU sed/grep portability (macOS hits this constantly)
- macOS ships BSD `sed`/`grep`.

### On this Mac `stat` and `date` are GNU, so the same flag letter means something else
Prefer a flavour-free form (`find -newermt`, `python3`), or call the binary by absolute path.

### `gh` CLI
- **`gh pr create` resolves branch from CWD, not `--repo`**.

### A destructive setup and its undo must not share one timeout-able command
Never chain a destructive setup and its undo (`git stash && slow && git stash pop`) in one timeout-able command.

### `git checkout <path>` restores from the index, not from HEAD
After a `git add`, `git checkout <path>` reinstates the broken *staged* copy, so the "fix" reproduces the failure.

### Git plumbing calls whose default answers a different question
Pass the flag that names the question you mean.

### A value validated with one numeric grammar and consumed with another
Normalise a numeric string once (digits only and at most 9 of them, then `x=$((10#$x))`, then a bounded range).

### A `pgrep -f` waiter matches a waiter's command line, so it never exits
Wait on a PID with `while ps -p "$PID" >/dev/null 2>&1; do sleep 30; done`, never `pgrep -f "job"`.

### `timeout` is GNU coreutils — a portable deadline
An assertion around something that might hang can only pass or hang, never fail (`code-check.md`, "Restore the bug and prove the guard fires").

### `aws s3 cp` cannot tell a missing key from a missing bucket
Probe `s3api head-bucket` then `head-object`: only a 404 from a reachable bucket means absent, and a 403 is permissions.

### An S3 multipart ETag depends on the uploader's part size, so try every size that gives its part count
Verify an upload by comparing each object's ETag with its file, trying every part size that gives its part count.

### A verification command can be shadowed by a shell function or alias
- The shell loads the user's profile, so `diff`, `grep`, `ls` and `cat` may be wrappers, not the binary you assume.

### `pwd` keeps typed case; key on `env pwd -P`
Key on `env pwd -P`.

### A second `trap … EXIT` replaces the first
`trap` registers **one** handler per signal.

### A `git filter-repo` seed carries the source repo's tags, and a path sed misses the language's path constructor
Two traps from seeding one repo out of another's history (2026-09-02), both silent.

### `git check-ignore -v` prints the matching pattern, and its exit status is not a per-file verdict
`-v` reports the **last matching pattern**, negations included.

### Assert capabilities, not versions — a tool upgrade can remove one silently
A tool upgrade across the fleet can remove a capability without reporting failure.

### An Excel save driven by AppleScript can report success while the file keeps the old version
Read the saved file back from disk (readxl or openpyxl) before every commit, never the save's return.

### An amd64-only image needs `--platform`, and it works on your machine because it is cached
Pass `--platform` to `docker run` for an amd64-only image.

### `grep -c` prints the count AND exits 1 when it is zero
Write `n=$(grep -c …) || n=0`, never `|| echo 0` inside the substitution.

### A failed `git fetch` leaves the comparison you make next reading stale refs
`git fetch` and the check that follows it are two commands, and nothing links them.

### macOS `/usr/bin/awk` aborts when a regex meets a byte slice that cuts a multibyte character
Test a `substr()` slice with `==`, never with `~`, `match()` or `sub()`.

### macOS `sed` dies on an invalid byte, and GNU sed misparses it
Parse logs with `LC_ALL=C sed`: invalid UTF-8 exits 1 on macOS and misparses silently with GNU sed.

### A variable in a sed replacement is parsed, so its `\` and `&` are not literal
Never interpolate data into the replacement half of `sed "s#…#$var#"`: sed reads `\(` as `(` and `&` as the whole match.

### A failed `cd` lets every later command run in the directory you were already in
Write `cd "$D" || exit 1` (or `cd "$D" && …`), never `cd "$D"; …`.

### A skill's bash blocks run as separate calls, and its `$` + digits are replaced by its arguments
Open every block after the first with guards.

### An apostrophe in a `${VAR:?message}` inside double quotes is an unterminated quote
Keep apostrophes out of the message of a `"${VAR:?…}"` guard.

### An apostrophe in a comment inside a single-quoted program closes the program
Keep apostrophes out of comments inside an `awk '…'`, `sed '…'` or `python3 -c '…'` program in a script.

### A `git push` can land and still report failure, so confirm the ref rather than the exit code
After a rejected push, read the remote ref first: `git fetch -q origin && git merge-base --is-ancestor HEAD origin/<branch>`.

### Over Tailscale SSH to a Mac, `ssh` exits 0 whatever the remote command returned
Test what `ssh <mac-host> cmd` prints over Tailscale SSH, never its exit status.

### awk `==` compares version strings as numbers, so `1.1` matches `1.10`
Compare a field to a version as strings, `($i "") == (v "")`.

### `gh api` prints an HTTP error's body on stdout and exits 1, ignoring `--jq`
Branch on `gh api`'s exit status before reading its output.

### Put cleanup on the EXIT trap, not RETURN: a shell killed by a signal never runs RETURN
Clean up temp files and worktrees in one EXIT handler that reads globals.

### `git worktree prune` deregisters every missing worktree in the repo, not only yours
Remove only your own registration: `git worktree remove --force "$wt"`, and on failure delete only its admin dir.

### `for x in $(cmd | grep … || true)` hides a failing `cmd`
Assign the command on its own line under `set -e` (`out=$(cmd)`), then filter `out` with `|| true`.

### A sed/awk range can run to EOF
Never pipe a `sed`/`awk` range extract into an interpreter.

### `a && b || c` runs `c` when any step before the `||` fails
Give each setup step its own `|| exit 1` and branch with `if`.

### An Actions `run:` step with no `shell:` has no `pipefail`
Set `defaults: run: shell: bash` on the job, since a Linux step with no `shell:` runs `bash -e {0}`.

### `git mv -k` on an untracked file exits 0 and moves nothing
Rename an untracked file with `mv` and a tracked one with `git mv` without `-k`, then check the new path exists.

### `pipefail` fails `cmd | head -N | grep -q` on SIGPIPE
Capture the output first (`out=$(cmd 2>&1)`) and test the variable, or run the probe without `pipefail`.

### A list read page by page repeats an item when the list grows between pages
Drop repeats (`awk '!seen[$1]++'`) before anything counts the list or refuses a repeat.

### An `ssh` inside a remote command whose script arrives on stdin reads that script
Pass `-n` to every `ssh` that runs before `bash -s` in a remote command, or the inner `ssh` takes the piped script.

# Code Check — Spatial
terra, sf, bcdata, GDAL/OGR CLIs.

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/code-check-spatial.md`; read it before writing or reviewing code in its area. `/code-check` loads it in full.*

### Negative coordinates get parsed as CLI options — every BC bbox hits this
- BC longitudes are all negative, so `--bounds -124.73 49.485 -124.595 49.565` fails with `Error: No such option: -1`.

### bcdata: an empty result raises AttributeError, it does not return an empty collection
- A bbox query matching nothing exits non-zero with an `AttributeError` from geopandas about an unset geometry column.

### bcdata: `filter()` translates the calls inside it, so build strings, value lists and transforms before the query
Compute any query string, value list or transformed geometry into a variable before `bcdata::filter()`, or wrap the call in `local()`.

### terra: operator dispatch and edge cases in package code
- **SpatRaster `%in%` is not dispatched when terra is *imported* (only when *attached*).**

### A classed abort raised while computing an argument to a terra S4 generic loses its class
Compute an argument whose evaluation can abort before calling the terra generic: `pre <- f(); post <- g(); terra::cover(pre, post)`, never `terra::cover(f(), g())`.

### terra: `extract()` returns no row for ground beyond the raster, and counts cells by centre
- Two traps in one call, and both make a partial result look complete.

### A `...` constructor may discard trailing arguments based on the class of the first one
- A constructor that takes `...` is free to branch on **what its first argument is** and build the result from that alone.

### terra: `mask()` is `touches = TRUE`, so two "clip to the polygon" routines disagree by a cell ring
Swapping one polygon clip for another looks like a refactor and is a **methodology change**.

### terra: `sources()` on a derived raster is `""` or a random temp path, never the input
- A raster that came out of `crop()`, `project()`, `mask()`, or arithmetic is **derived**, so it has no source file.

### `sf::st_as_binary()` returns a LIST of raw vectors, so `is.raw()` on it is FALSE
The obvious way to feed WKB into a canonicalizer is a `is.raw(x)` branch that hex-encodes it.

### Canonicalize geometry before hashing it — ring order and orientation are not fixed by topology
`code-check.md`'s cache-key row prescribes hashing WKB (`sf::st_as_binary(sf::st_geometry(x), endian = "little")`) rather than the sfc object.

### sf: `st_join(largest = TRUE)` ignores the join predicate
`st_join(largest = TRUE)` matches by intersection area whatever `join =` says, and drops zero-area geometries, so point and line overlays cannot use it.

### A point on a polygon edge can test outside on arm64 and inside on amd64
Where a point can lie on an edge, use `ST_DWithin(p, geom, 0)` and break ties explicitly: `ST_Intersects` and `ST_Covers` differed between arm64 and amd64.

### sf: name validation must account for the geometry column
- The active geometry column is a named entry in `names(x)`, but its name is **not fixed**.

### sf: `st_intersection()` / `st_difference()` return a GEOMETRYCOLLECTION that QGIS will not draw
- Intersecting or differencing two polygon layers yields a `GEOMETRYCOLLECTION` wherever the inputs *also* touch along a line or at a point.

### sf: reproject the polygon to get a lat/lon bbox, never transform the projected bbox corners
- To hand a geographic (EPSG:4326) bounding box to a bbox-filtered query (WFS/OGC features, `?bbox=`), reproject the whole AOI **geometry** then take its bbox: `sf::st_bbox(sf::st_transform(aoi, 4326))`.

### An offset regex must be anchored to a time, or a date looks like a zone
- Refusing or stripping a trailing UTC offset with something like `[+-][0-9]{2}(:?[0-9]{2})?$` also matches the end of a plain ISO date.

### A reader that accepts a UTC offset may not be applying it
GDAL accepts a UTC offset in a GeoPackage `DATETIME` and silently drops it, returning wall-clock digits that are then read in the machine's zone, so one file gives a different instant on every machine.

### Ask the file about its field names, not R
`sf::st_read()` returns a data frame, and R makes column names syntactic on the way in.

### QGIS embeds a layer's style in the `.qgs`, so rewriting the `.qml` sidecar changes nothing
A `.qgs` carries each layer's style **inside** its `<maplayer>` node — the sidecar's children are copied in when the layer is declared.

### A QGIS value map's empty choice is a fixed GUID value; its `<NULL>` label is editable
When reading a value map's choices from a `.qml` or `.qgs`, drop QGIS's empty choice by its value, `{2839923C-8B7D-419E-B84B-CA2FE9B80EC7}`, not its editable `<NULL>` label.

### An XML comment written into a `.qgs` must not contain `--`, which xml2 writes and every reader refuses
Check comment text for `--` before `xml2::xml_comment()`: XML forbids it inside a comment, xml2 writes it without complaint, and QGIS then refuses the whole project with `Expected '>', but got '[a-zA-Z]'`, a message that names no comment.

### A GeoPackage is a SQLite database, and that leaks in three ways
Writing to one directly (a `layer_styles` row, an attribute fix) is a plain `INSERT` and needs no GDAL.

### The same leak reaches R and OGR SQL, and a GeoPackage's bytes are not its content
Edit a live GeoPackage through GDAL (`ogrinfo -sql`) rather than RSQLite, and assert row state rather than `dbExecute()`'s count, which includes trigger writes.

### Restoring a GeoPackage from a copy: refuse sidecars before the first read, delete them before the copy-back
A byte copy of the main file is a snapshot only when no `-journal`, `-wal` or `-shm` exists and the header is in rollback mode (bytes 18-19 = `01 01`).

### A coordinate stored as an attribute can disagree with the geometry it describes
A spatial layer that also carries `LATITUDE` / `LONGITUDE` columns has the same fact twice, and nothing keeps them consistent.

### GeoJSON in a projected CRS is silently non-portable
`sf::st_write()` and `ogr2ogr` will write GeoJSON from a projected object and emit a `crs` member naming it:

### `sf::st_perimeter()` needs lwgeom on projected data, and lwgeom is not a dependency of sf
An exported sf function whose body branches on `requireNamespace("lwgeom")` is an undeclared dependency.

### terra keeps a result in memory whenever it fits, so a per-class loop over a large grid accumulates full-grid rasters
`ifel()`, `focal()`, arithmetic and `rasterize()` return in-memory SpatRasters whenever the result fits under `memfrac` (60% of RAM by default).

### `geom_sf(data = NULL)` draws nothing, silently
A `NULL` `data` argument does not error and does not warn — the layer inherits the plot's data, which for `ggplot()` with no global data is empty, so it contributes a **zero-row layer**.

### terra: `app()` calls a vector-tolerant `fun` once per CELL, and reads a 5-column return on a 5-column raster as transposed
Two contracts inside `terra::app()` that read as the opposite of what they are, both measured on terra 1.9.34 (drift#9, 2026-09-05):

### terra: `levels<-` and `coltab<-` copy first; `set.cats()` mutates in place, setting or stripping
`terra::set.cats()` mutates the raster it is given whether it strips (`value = NULL`) or sets levels.

### terra `metags()`: the empty case is `NULL`, and the sidecar is half the artefact
Three measured facts about raster **container** metadata, all of which fail quietly (floodplains#83, 2026-09-05, terra 1.9.34 / GDAL 3.8.5).

### terra `metags<-` merges into the tags a raster already has, and its setters work only from 1.8-54
To replace a raster's dataset tags, clear them first (`metags(x) <- NULL`, only when there are any) and then set, and require `terra (>= 1.8-54)`.

### `ggmap`: a fixed `zoom` silently crops points off the basemap, and `calc_zoom()` does not fix it
`ggmap::get_map()` fetches ONE fixed-size image at whatever `zoom` it is given.

### terra: `zonal()` outside its six-function fast path materializes the WHOLE grid in R
`terra::zonal()` dispatches to C++ only when `fun` is one of `max`, `min`, `mean`, `sum`, `notNA`, `isNA`.

### sf: close a rotated ring by copying the first vertex, never by recomputing it
Rotating a polygon by multiplying its whole vertex matrix — `xy %*% rot` — looks exact, and for a ring built closed it is not.

### terra: `plot(type = "classes", levels =, col =)` maps colours by POSITION, per layer
A `levels`/`col` pair is not a value-to-colour mapping.

### terra: `wrap()` carries the tempfile basename in `varnames`, so a committed artifact churns
Set `varnames` and `longnames` before `wrap()` or writing a raster produced with `filename = tempfile()`, or its random basename makes a committed artifact churn.

### `terra::plot()` leaves the device in a state where a keyword-placed `legend()` draws nothing
`graphics::legend("topleft", …)` after a `terra::plot()` or `terra::plotRGB()` **silently draws nothing**.

### A name is not a key: `GNIS_NAME` matches features all over BC
`filter(GNIS_NAME == "Buck Creek")` returns every Buck Creek in the province.

### `sf::st_read()` on a KML drops `<SchemaData>`, silently
GDAL has two KML drivers and picks `KML` by default, which does not read the `<SchemaData>` block.

### GDAL applies `-srcnodata` and an alpha mask together, and the mask loses
Two ways of saying "these pixels are not data" reach `gdalwarp` independently, and giving it both is not an error — it is an instruction to do both.

### Check an alpha-masked raster by its mask flags, not its colorinterp
Assert that rasterio's `ds.mask_flag_enums` is `[per_dataset, alpha]` on every image band, as an absolute check.

### `parallel::mclapply()` over a remote raster aborts every fork on macOS, and the wrapper exits 0
GDAL's curl handles do not survive a fork.

### terra: `align()` defaults to `snap = "near"`, so the aligned window need not contain the input
`terra::align(e, r)` snaps each edge of `e` to the **nearest** cell boundary of `r`, which moves an edge *inward* as readily as outward.

### GDAL reserves 3,276 MB per process before reading a cell, and PSOCK workers outlive their master
Two independent reasons a parallel raster job uses far more memory than its data, both measured on a 64 GB machine (fly#58).

### `terra::distance(x, target = NA)` measures FROM the NA cells, so every data cell reads 0
Reaching for it to answer "how far is each data cell from the nearest nodata" gives the opposite.

### `summarise()` on a grouped `sf` returns an `sf`, and the geometry rides into your CSV
`dplyr::summarise()` dispatches to `summarise.sf` on an `sf` object.

### A raster's drawn footprint is its valid data, not its extent
Before comparing a rendered shape against a raster, get the raster's valid-data window, not its bbox.

### `sf::gdal_utils()` does not raise when GDAL cannot open the source
Test the result for `character(0)` or `NA` before parsing it.

### A shift measured on one grid is wrong when applied on another
Apply a displacement in the CRS it was measured in: transform the point there, add the shift, transform back.

### Writing KML: `<color>` is `aabbggrr`, and a remote icon href renders nothing offline
Do the hex swap in **one** helper and omit `<Icon><href>` entirely.

### `rio cogeo validate` exits 0 when the file is NOT a valid COG
It reports the verdict in text and returns success either way, so the exit status carries no information at all:

### `terra::rast()` on a SpatRaster returns an empty template, not a copy
Pass a SpatRaster through as is (`if (inherits(x, "SpatRaster")) x else terra::rast(x)`): `rast(x)` on one returns a template with the same geometry and **no values**.

### terra integer rasters: `rasterize(filename =)` writes the background as 0, and `project()` keeps NoData as data
Rasterise in memory and then `writeRaster(datatype = …)`, and cast an integer raster to float (`x * 1`) before `terra::project()`.

### GDAL's `average` warp across a rotated CRS weights the wrong pixels; average in the target CRS instead
To move class fractions or means from a fine grid onto a coarser grid in another CRS, resample nearest onto a grid aligned with the target and `fact` times finer, then `terra::aggregate(fact, mean)`.

### `terra::densify()` on lon/lat follows great circles, so a raster extent's parallel edges bow poleward
Pass `flat = TRUE` (with the interval in degrees) when densifying a lon/lat extent before projecting it.

### Planetary Computer STAC: a floodplain-scale read hits three limits a reach never does
Query a large AOI by its convex hull, re-sign items before each tile, and give `datetime` explicit times (`…T00:00:00Z/…T23:59:59Z`).

### gdalcubes records only a failed image OPEN; check `chunk_status`, and know what it misses
Read the `chunk_status` variable of every `write_ncdf()` output with ncdf4 and abort on any value but 0 or the int fill, and on the warning `could not be added to output` once the call returns.

### `gdalcubes::cube_view()` reads an aggregation or resampling it does not know as a default, with no error
Validate `aggregation` and `resampling` against sets measured by round-tripping each value through `cube_view()`, not against `?cube_view`.

### terra reads a multi-variable gdalcubes NetCDF with its variables in alphabetical order
Select layers by name after `terra::rast()` of a `gdalcubes::write_ncdf()` output, never by position.

### terra's COG writer emits a `.aux.json` sidecar when the raster carries a time
Strip `time` (and `units`, `varnames`, `longnames`, `metags`, `scoff`) before `writeRaster(filetype = "COG")`, or have the publisher move `<file>.aux.json` with the raster.

### `sf::st_read()` promotes a mixed POLYGON/MULTIPOLYGON layer to all-MULTIPOLYGON
Read with `promote_to_multi = FALSE` whenever a layer will be written back.

### `sf::st_make_valid()` rewrites geometry that was already valid
Run it on the invalid rows only (`!st_is_valid(x)`), or keep the original geometry and use the made-valid copy just for the computation.

### `st_union()` fails after `st_transform()` of a source mixing XY and XYZ rings
Drop Z with `sf::st_zm()` before any `st_union()` or `st_combine()` on data that may mix XY and XYZ rings and has been through `st_transform()`.

### terra: `unique()` and `freq()` on a factor return its labels, not its codes
Read a factor raster's codes from a copy with its levels stripped (`levels(y) <- NULL`), never from `terra::unique(x)[, 1]` or `terra::freq(x)$value`.

### A GDAL failure partway through `sf::st_read()` returns the rows read so far, with only a warning
Treat any warning during a read whose completeness matters as a failed read: wrap it in `withCallingHandlers(st_read(...), warning = function(w) stop(...))`, retry, then stop.

### `terra::project()` over a remote strip-organised TIFF issues a range request per strip, so download it first
Check `gdalinfo` for `Block=<width>x1` before reading a remote raster through `/vsicurl/`, and where it is strip-organised download the whole file to a tempfile and read that.

### LidarBC tiles can carry an undeclared nodata of -3.4e38, which a mean takes as data
Clamp a LidarBC DEM or DSM to plausible elevations before any aggregate: `terra::clamp(r, -100, 5000, values = FALSE)`.

### bcdata returns a column whose values are all missing as character, not numeric
Coerce every field you do arithmetic on (`as.numeric(v$PROJ_AGE_1)`) right after `bcdata::collect()`.

### The BC WFS caps an un-paged `GetFeature` at 10,000 features and still answers HTTP 200
Hold any raw WFS read to the server's own count.

### bcdata's error text does not carry a WFS failure's cause, so read it from the response
To tell a throttle from any other bcdata failure, record the status off the request itself (wrap `crul:::crul_fetch`), not from the message.

### sf and terra can link different GDALs, so a probe through one says nothing about the other
Check `sf::sf_extSoftVersion()[["GDAL"]]` and `terra::gdal()` before concluding that "GDAL" cannot read something.

### `arrow::write_parquet()` of a geoarrow table is not GeoParquet
Write GeoParquet with GDAL's Parquet driver (`ogr2ogr -f Parquet`), and check the file's schema metadata carries a `geo` key.

### `atan2(0, 0)` is 0, so two points at one place have a bearing of due north
Treat a zero-length step as having no heading: test the step length before taking its azimuth, and return `NA` rather than a bearing when it is 0.

### gdalwarp writes INTO an existing destination and keeps its grid
Delete the output before re-warping to the same path (`unlink(out)` before `sf::gdal_utils("warp", ...)`, or pass `-overwrite`).

### GDAL caches a failed `/vsicurl/` open, so an in-process retry sends no request
Before retrying a `/vsicurl/` read in the same process, set `CPL_VSIL_CURL_NON_CACHED` to the URL's prefix.

### THREDDS NCSS returns one time step unless the request says `temporal=all`
Add `&temporal=all` (or an explicit `time_start`/`time_end`) to every NetCDF Subset Service grid request.

### BC's water rights licence view repeats a row per licensee, so deduplicate before summing quantities
Keep one row per licence, purpose, point of diversion, `QUANTITY_FLAG` and units before summing `QUANTITY` from `WHSE_WATER_MANAGEMENT.WLS_WATER_RIGHTS_LICENCES_SV`.

### QGIS cannot draw Esri Wayback, and a Wayback release date is not a capture date
Fetch Wayback imagery with GDAL or curl into a local raster, choosing the release by its **capture** date (from the release's `metadataLayerUrl`), never by its release date.

### A VRT composites over a source's mask band, so overlapping chips must be clipped with nodata
Clip overlapping rasters bound for one VRT with a nodata value, not a mask band.

### Test HTTP range support by a 206, not by `Accept-Ranges`
Trust a `Range` GET's `206`, not a HEAD's `Accept-Ranges`, and refuse a `200` (the whole object).

### A label slice that ends exactly on a grid edge drops that edge when the stored coordinates drift
Pad a label slice by half a cell (`sel(latitude=slice(60.05, 47.95))`, not `slice(60, 48)`) and assert the cell count of the result before fetching anything.

### `terra::cells(r, lines, touches = FALSE)` gives each line's own cells, so a shared cell can belong to both
Take per-feature cell membership from `terra::cells(r, terra::vect(x), touches = FALSE)`, which returns `ID` and `cell` for exactly the cells `rasterize(touches = FALSE)` burns.

### A Freshwater Atlas main stem's downstream end lies on the receiving river's centreline, not at the confluence
Do not use the `DOWNSTREAM_ROUTE_MEASURE = 0` point of a tributary's main stem as its mouth on the ground.

### `terra::project()` given only a CRS lets GDAL and PROJ choose the grid and the datum step, and their choices move between versions
Pass `terra::project()` a template grid, and between east/north NAD83 CRSs a pinned `pipeline`, when a reprojection must reproduce.

### pystac `Collection.add_item()` rewrites the item's self href and fetches the root over the network
Re-set the item's self href after `add_item()`, and call `collection.set_root(collection)` once its self href is set.

### `pdist::pdist()` loses centimetres at projected coordinates
Subtract a local origin before `pdist::pdist()`: at BC Albers magnitudes it returns 0 for points up to 7 cm apart.

### FWA `upstream_route_measure` misses the next segment's start
Take a segment's top from the next segment's `downstream_route_measure`, and compare measures from different sources within 1 mm.

### FWA main flow is not edge type 1000 alone
Select main flow with `edge_type IN (1000, 1050, 1200, 1250, 1450)`, and test what the layer is for rather than that it is non-empty.

### FWA lookup area follows watershed codes, so side channels get the river's
Never take from `fwa_streams_watersheds_lut` the area of a side channel (edge type 1100, 1150, 1300 or 1350) or of a main-flow segment whose polygon's `localcode_ltree` sorts below its own, and check a mouth segment's polygon has its own `wscode_ltree`.

### A relation between FWA watershed codes is not a place
A placement derived from watershed codes needs an independent check before it is trusted: codes say which watersheds are related, not which polygon a segment touches.

### terra: `focal(na.rm = TRUE)` drops NA cells from the vote, so where you fill NA around a filter changes its output
Fill NA with the value you mean (`ifel(is.na(x), 0L, x)`) **before** a `focal()` majority or min/max filter, not after it, whenever those cells should count.

### `terra::plot()` and `plotRGB()` draw at most 500,000 cells, so a large raster's thin features break up
Pass `maxcell = terra::ncell(r)`, or draw with `rasterImage()` at one cell per device pixel, whenever a figure's point is a thin feature.

### lidR's `rasterize_terrain()` masks every cell beyond the points' hull by default, whatever `extrapolate` says
Pass `shape = "bbox"` (or a polygon) to `rasterize_terrain()` when the DTM must cover the whole window.

### A plain difference of two DEMs can hide a half-cell shift between them
Before calling two DEMs the same surface, regress their difference on the reference's gradient, or difference them at each half-cell shift.

### A nodata value written to PNG comes back from magick as alpha
Read a PNG that terra or GDAL wrote with `magick::image_convert(magick::image_read(f), matte = FALSE)`: their nodata becomes a tRNS chunk, which magick reads as alpha.

### An ogr2ogr load's column order depends on whether it was the database's first
Set a loaded table's column order and row number yourself when anything hashes its rows: the first load into a database puts the geometry last, every later one second, and `ogc_fid` follows arrival order.

### Headless Chrome's `--screenshot` captures a MapLibre map before it draws
Capture a mapgl or MapLibre page after a real wait (`chromote`, `Sys.sleep(15)`), never with Chrome's `--screenshot --virtual-time-budget`.

### tippecanoe stamps its command line into the file and tiles past an input it cannot open
Run tippecanoe in its own directory with relative names, set `-n` and `-N`, and check each input exists before the call.

### terra's `flowdir` is 0 at every pit, so fill depressions before accumulating flow
Fill depressions before `terra::terrain(v = "flowdir")`, then check that only outlets keep `flowdir == 0`: the DEM's edge and the cells beside missing ones.

### Read a GDAL `/vsizip/` path by GDAL's own split, never by a pattern of your own
Name the archive in `/vsizip/`, `/vsitar/`, `/vsi7z/` or `/vsirar/` paths by the first leading part that ends in that handler's own extension list and exists, read braces (`/vsizip/{./a.zap}/x.shp`), and treat a remainder starting with `vsi` as a chained handler, never a local file.

# Code Check Conventions
Structured checklist for reviewing diffs before commit.

*Index only: each rule's heading and first sentence. 4 rules no review has applied are left out; `/code-check` still lists them. The full text is soul's `conventions/code-check.md`; read it before writing or reviewing code in its area. `/code-check` loads it in full.*

## Mechanisms
Fourteen shapes that keep producing bugs.

### A guard that fails toward pass
A check decides whether to do something consequential — cut a tag, run a migration, report a sweep clean.

### A fixture that cannot reach the failure mode
Hand-picked fixtures test the cases you thought of.

### A proxy is not the property
A condition that stands in for the thing you actually want.

### Verification that reads its own output
A check whose reference was produced by the thing it checks cannot disagree with it.

### A guard's scope, escape hatches, and remedies
Every guard grows the things that silently disable it.

### A fix lands in one of two callers that share a harness
Two entry points over one library, two workflows over one action, two scripts sourcing one shell lib.

### Restore the bug and prove the guard fires
A test that stays green against the code it was written to reject is decoration, and reading it will not tell you.

### A shared working tree, and what generators leave in it
A working tree has one checked-out branch.

### A wrapper's exit is not the work
A wrapper reports its own exit.

### Zero-length, empty, and unset are three different things
`paste0(character(0), "x")` is `"x"` — one phantom row from an empty frame.

### The probe is broken before the world is
When an ad-hoc probe reports that long-shipped code is broken, the prior belongs on the probe.

### Written data outlives the fix
Changing the writer changes nothing already written.

### Serialization loses meaning silently
Set `na=` and `null=` explicitly on every writer.

### One fact derived twice
A count taken from one artifact and the things counted produced from another, with a guard comparing the two.

## Rules that stand alone
General, and not an instance of a mechanism above.

### Do not edit files a long test run is reading
- `devtools::test()` (and most runners) load each test file **when they reach it**, not at launch.

### Test the cold/create path of idempotent code, not just the warm no-op
- Idempotent provisioning has a **cold** path that creates and a **warm** path that finds the artifact present and skips.

### Do not write to an artifact a human is testing on
- Handing someone a deployed thing to test (a synced project, a staging database, a preview build) and then pushing changes into it makes two writers for one artifact.

### Percent-encode a URL at construction, not at consumption
- A URL built by string-concatenation from filenames inherits whatever those filenames contain.

### A preview flag is only safe if it previews
- `--dry-run`, `DRY=1`, `--plan` conventionally mean "show me what would happen".

### Bare `y`, `n`, `on`, `off`, `yes`, `no` are booleans in YAML 1.1
- The YAML 1.1 core schema resolves `y`, `Y`, `n`, `N`, `yes`, `no`, `on`, `off`, `true`, `false` (and their case variants) to **booleans**.

### Documentation Staleness
- Moving/renaming scripts: update CLAUDE.md, READMEs, usage comments

### An ordered dispatch makes severity ordering load-bearing, and nothing enforces it
A `CASE`, an `if/elif` chain, or any first-match dispatch that reports a *verdict* carries an unwritten invariant: every serious arm precedes every advisory one.

### A link to a repo-hosted artifact must be *tracked*, not merely present
When the published site **is** the repository (Pages serving `docs/`, or a `raw.githubusercontent.com` URL), "does this file exist" is the wrong predicate.

### An assertion that matches an interpolated value cannot see the claim around it
`expect_error(f(x), "some_column")` looks like it pins the guard.

### A pluralisation marker takes the quantity of whatever was substituted last
`cli`'s `{?a/b}` reads the most recent quantity in the string, and **any** substitution resets it, even a length-1 one the marker is not about.

## Security

### Process Visibility
- Secrets passed as command-line args are visible in `ps aux`

### Secrets in Committed Files
- `.tfvars` must be gitignored (contains tokens, passwords)

### Firewall Defaults
- `0.0.0.0/0` for SSH is world-open — document if intentional

### Credentials
- Passwords with special chars (`'`, `"`, `$`, `!`) break naive shell quoting

### Gitleaks pre-commit hook
Configuration patterns and false-positive handling for the `gitleaks` pre-commit hook:

### "Public bucket" ≠ listable: GetObject vs ListBucket
- A bucket policy granting only `s3:GetObject` on `bucket/*` makes exact-key fetches public but NOT listing.

## Spreadsheets and PDFs

### A `"<>"` criterion counts a formula's `""` as filled
Over a column of formulas, write "has a value" as `"?*"`, never `"<>"`: LibreOffice counts a formula returning `""` as non-empty under `"<>"`.

### Verify PDF links from the annotations, not the extracted text
`pdftotext` returns anchor text, not the href.

### Extracted PDF text carries corrupted glyphs, and a tolerant parser turns them into wrong numbers
Never strip non-digits to clean a number extracted from PDF text.

### Merge PDFs with `qpdf`, and check the merged file
Merge with `qpdf --empty --pages a.pdf b.pdf -- out.pdf`, not `pdfunite`, and run `qpdf --check` on the result.


# NGE Feature Workflow

For non-trivial issue-driven work, follow this checklist. Each step exists for a reason — skipping leads to rework, broken builds, and avoidable bugs that we've hit repeatedly.

## The Sequence

1. **Start with `/planning-init <N>`** — given an issue number, enters plan mode for codebase exploration, presents a phase breakdown for user approval, then scaffolds branch + PWF baseline with the approved phases. One command replaces the manual issue → explore → plan → branch → scaffold dance.
2. **Write robust tests first** — failing tests that reproduce the issue or document the new behavior. Tests are the contract; they fail until the work makes them pass.
3. **Name with intent** — functions, parameters, internal helpers carry the naming style of the package they live in. Look at existing exports as the guide; consistency over cleverness. For files rather than functions — shell scripts and operational R scripts under `scripts/` or `data-raw/` — the standard is the `noun_verb-detail` pattern in `newgraph.md`, noun first.
4. **Examples that run** — every exported function gets a runnable `@examples` block. Pkgdown renders them; CI executes them. An example that doesn't run is documentation rot.
5. **Code-check before it merges** — `/code-check` on the staged diff before each commit, or `/code-check branch` once over the branch before the PR ("When to Skip" below). Catches what tests miss: edge cases, hard-coded paths, unguarded variables, security issues.
6. **Atomic commits** — each commit bundles code change + checkbox flip in `task_plan.md`. The diff and the progress live in the same commit, a tick or review file with no code riding in the next one; `git log -- planning/` tells the full story.
7. **`/planning-archive` when complete** — moves PWF to `archive/YYYY-MM-issue-N-slug/`, creates a fresh `active/`. Then `/gh-pr-push` opens the PR; `/gh-pr-merge` handles the release bookkeeping.

## Where the checkpoints are not

Step 1's plan approval is the authorization for every step after it. Run steps 2–7
through to the **open PR** without stopping to report between phases — the merge in
step 7 is outside the mandate unless the instruction includes it; put the decisions that
genuinely change what gets built at the plan gate, batched, with a recommendation
first; report once when the PR is open. The rule, its boundary (before a plan
exists, a question wants an answer) and its exceptions are `agent-operations.md` §4.

## Re-read origin before you open the PR, not just before you cut the branch

Verifying local is current with origin (`code-check-shell.md`, "Before you *cut* a
branch") protects the branch point. It
says nothing about the build window, which is where a parallel session lands, and both
sessions' pre-flight checks pass.

Before opening a PR, and again before merging:

```bash
git fetch -q origin
git log --oneline HEAD..origin/main          # what landed while you worked
git diff origin/main -- DESCRIPTION NEWS.md  # a NEWS bullet you did not write
```

**A release you did not make is the tell**, and usually the only one — the tree is
clean, the branch is healthy, and nothing in git hints that someone solved your problem
an hour ago.

On a collision, do not resolve conflicts file by file. The merge conflict hides the
useful question, which is *which body of work survives*. Ask, then re-land the delta on
top of what shipped; two independent attempts at one problem are usually complementary
rather than redundant, and a mechanical resolution keeps whichever half git preferred.

When main only moved under you, with other work and no duplicate, bring it in with
`git merge origin/main`, not a rebase: `progress.md` and the archive README cite the
branch's commit SHAs, and a rebase rewrites every one they name (2026-10-12).

When a merge replaces an earlier, unpushed one that you resolved by hand, compare every file,
not only the conflicted ones: read `git diff <old resolution> <new merge>` beside
`git diff <old base> <new base>`, since a change only in the first can be a hand fix the new
merge lost.

## Re-read the issue body before the baseline

Re-fetch it and diff against the copy you planned from. An edit made during plan mode
is invisible to a plan built on the first read: in stac_airphoto_bc#47 the body gained
two requirements that way, caught only by the plan review after three phases had landed.

## An issue number you did not file yet is somebody else's

GitHub allocates one sequence across issues **and** PRs, on creation. So a number
written down before the issue exists — a branch name, a code comment, a config header,
a commit trailer — is a reservation nobody honours, and in an active repo it will
eventually name a real issue about something else entirely.

That is the expensive direction. A number pointing at *nothing* is obvious; a number
pointing at a **stranger's issue** resolves, renders as a link, and reads as provenance.
Nothing downstream checks that the issue it names has anything to do with the code
beside it.

- **Cite an issue only after it exists.** If the work has no issue and does not warrant
  one, write no number: a comment that explains itself is better than a wrong pointer.
- **Before merging, resolve every issue number the branch introduces** and check the
  title is about this work — one call, and it is the only thing that separates a good
  citation from a plausible one:

  ```bash
  git diff --stat origin/main...HEAD >/dev/null   # three-dot: the branch's own changes
  git diff origin/main...HEAD | grep -oE '(^\+.*)(rtj|rfp|gq|soul|link)#[0-9]+' \
    | grep -oE '[a-z_]+#[0-9]+' | sort -u
  # then, per hit:
  gh issue view <N> --repo NewGraphEnvironment/<repo> --json title -q .title
  ```

- **Name the branch for the work when there is no issue** (`<client>-<area>-<year>`), and
  rename it once one exists — `git branch -m` before the first push costs nothing.

Sibling of the section above: both are parallel sessions moving underneath work that
looked settled when it started.

## The version lives in one place

Do not restate the current version in `README.md` or `CLAUDE.md` prose. A version
string typed into prose drifts from the moment it is written — the release step
maintains `DESCRIPTION` and `NEWS.md`, and one report repo's
`CLAUDE.md` was found eight minor versions behind, its `README.md` one behind, with both
canonical files correct. Link to `NEWS.md` instead. Where a claim genuinely must stay in
prose, `/gh-pr-merge` step 7 greps for the previous version string outside the two
canonical files and updates the prose restatements it finds, reporting each.

## When to Skip

The skip covers the **workflow**, never the **review**. Two questions, answered separately:

- **PWF, branch, archive: decided by size.** For one-line fixes, version-bump-only PRs, or
  small documentation edits, the scaffolding is overhead. Use judgment. The threshold is
  roughly: **multi-step issue, multi-file change, or anything that requires scoping** →
  use the workflow.
- **`/code-check`: not decided by size.** Every change to something that runs or is
  loaded as instructions (code, a script, a skill, a convention, config) is reviewed
  before it merges, however short it is. For a lone commit that means before the commit.
  On a PWF branch it means once over the branch's diff (`/code-check branch`), with the
  same three-round floor. Size does not predict whether a review finds something; where
  the change lands does, and a one-line edit to something every repo loads is still a
  one-line edit to something every repo loads.

Three things are exempt, each for a stated reason:

- **Whitespace, and spelling inside a single word.** Changing a word changes what a rule
  says, and one batch's wrong claims each read correctly on their own.
- **Commits a skill writes itself and gates mechanically**: `/gh-pr-merge`'s release
  bookkeeping, CLAUDE.md syncs, `CITATION.cff` refreshes.
- **Unattended skills' capture commits**: `/compact-prep` step 2's, which can carry code,
  and `/claude-memory-audit`'s `CLAUDE.md` and `research/` writes. Not covered, as each
  reaches one repo; a soul `skills/` commit on `main` is the open exception. Convention
  appends get one reviewer instead, held on a finding.

The review is the cheap half. Scaffolding costs a plan, a branch and an archive; a review
costs a few reviewer agents, and its three-round floor stays, because small edits are
exactly where its findings have come from.

## Skills That Slot In

- `/planning-init <N>` — start
- `/planning-update` — sync checkboxes mid-session
- `/code-check` — before each commit, or once over the branch (`/code-check branch`)
- `/planning-archive` — when issue closes
- `/gh-pr-push` — open the PR
- `/gh-pr-merge` — merge with release bookkeeping

## Issue bodies get edited, not appended

When work changes what an issue should say, **edit the body**. Don't add a
comment that corrects it, and retitle when the scope moves.

**Why:** an issue is read as a spec by whoever picks it up. A body saying one
thing with a comment three screens down saying the opposite costs the reader the
reconciliation, every time.

**How to apply:** `gh issue view N --json body -q .body` into a file, revise,
`gh issue edit N --body-file`. Name what changed and why when the correction is
load-bearing — the goal is a body that reads correctly top to bottom, not an
erasure of history (a public scrub names neither, below). Comments are for genuine commentary: a merge notice, a
cross-repo pointer, a question. Applies to PR bodies too. Commit messages are
immutable history and are never rewritten this way.

**The failure mode that keeps recurring: research findings feel like
commentary.** They are not — they are the spec. If a finding changes what
someone would *build*, it belongs in the body, with the durable version in
`research/` and the body linking to it. What `research/` holds, how a file is
named and what its header carries is `planning.md`, "`research/` — what is
known, outliving the issue that found it".

**Bodies drift at the moment work finishes, not while it is in flight.** Four
instances in a single day of rfp work, all of the same shape — the code learned
something and the issue did not:

| drift | what a reader saw |
|---|---|
| premise disproved by measurement | an issue arguing for a fix that was no longer needed |
| a conclusion asserted in the body but never landed in code | body and tree contradicting each other |
| the shape of the work moved during exploration | a spec describing a design nobody built |
| a decision made and shipped, body still listing options A–D | "decision needed" on a decision a year old |

Vigilance does not catch this, because the drift happens exactly when attention
moves to the merge. `/gh-pr-merge` reconciles at that moment — see its step 3b.

## Work owed between two open issues stays in both bodies

A task whichever PR merges second must do stays in both issue bodies until it is done, and
the merge that does it ticks both copies. Never write "moved to #M": a move bets on a merge
order nobody has decided. `/gh-pr-merge` 3b re-reads the other issue before writing a pointer to it.

## Public-repo text describes the package, and points nowhere private

In a public repo, issues, PRs, comments, commit messages, NEWS and roxygen describe
behaviour **in terms of the package's own inputs and conditions**. Our machines, tunnels,
ports, local env files and private repos stay out, with the two exceptions below. Check
where the text lands before you draft it, naming the destination: with no argument, `gh`
reports the repo the session stands in, which reads private when you file from a private
repo into a public one. A `pre-public` repo (`.claude/visibility`) is held to it from its
first commit.

```bash
gh repo view <owner>/<repo> --json nameWithOwner,visibility --jq '"\(.nameWithOwner): \(.visibility)"'
```

**Why:** a public package is a tool for anyone who installs it. "On our dev box the
tunnel on port N is down" tells an outside reader nothing about the package, and it
publishes our setup. A link to a private repo 404s outside the organisation, and names
internal work.

**How to apply:**

- **Restate an infrastructure-only repro as its general condition.** "Credentials are
  set and the server is unreachable, so the test errors instead of skipping" is the bug.
  Which host it happened on is not. Propose a general mechanism, such as gating on a
  reachable connection, not a workaround for one setup.
- **Host names, tunnels, ports and local env files** (`~/.Renviron` and its like) stay in
  private repos or machine-local notes. A public repo's `planning/` is committed, so it
  is public too. One exception: where the machine is the subject of a measurement, such
  as a benchmark between hosts or a run log named for the host that produced it, its
  label stays. The setup around it still goes.
- **No links to private repos, and no `owner/private-repo#N`, not even as provenance.**
  Describe the dependency in words, or leave it out. `soul` and `logic` may be named bare in
  prose (the owner, 2026-12-16).
- **One exception: the R&D tracking cross-reference.** `/gh-pr-push` writes it into PR
  bodies, resolved from the tracking issues' titles. It stays: it is deliberate claim
  tagging, and the only private pointer this rule allows.
- **Say what is built and where it goes, never why work is kept private or when it opens:**
  licence questions about others' data, those reasons and plans to open it stay in private records.
- **Name the work, not a campaign** ("habitat map", not "publish").
- **Write about another project's work as its maintainer would read it:** what we do with it,
  never a review of their licence or choices.
- **A scrub's public trace is neutral:** its commit, PR, issue, NEWS and `planning/` describe
  the change ("tighten descriptions"), never what was removed or why.
- **A scrub covers the surfaces you were editing; re-grep the others before merging.** The
  issue body is drafted at plan time and the code later, so scrubbing the tree and the PR
  body leaves the body untouched. `/gh-pr-merge` step 3b is the moment to grep it, then
  read it for the bare names a grep misses. It also refuses a branch whose diff adds a
  private repo's URL, `name#N` or, for the names on its bare list, the bare name to tracked
  files (`private_refs.sh`).
- **A leaked body is recreated, not edited: GitHub shows its edit history to anyone.** A fresh
  issue with no discussion is deleted (`gh issue delete`, admin) and refiled clean, the private
  side in a private-repo issue. Where the number must stay, edit it, then delete each older
  revision in the web UI (the "edited" menu); the API cannot. GraphQL `userContentEdits` lists
  the revisions. A leaked title stays in its `RenamedTitleEvent`, so only deleting the issue
  removes it. A private repo flipping public meets this for every body at once, before the flip.
- **A public repo's `CLAUDE.md` is contributor text, and it is still public.** Package-level
  setup, such as which env vars the connection helper reads and how live tests skip, stays.
  Our host topology does not: which machine runs what, cross-host ssh recipes, tunnel ports.
  Write those as a generic example, or keep them in machine-local memory. The
  conventions synced below the marker are generated, so fix a private reference in them
  at their source, never in place; soul's `check_public_render.sh` fails on one there.

This is the public-repo half of the rule that keeps project and client identifiers out of
public text. Both apply wherever the destination is public, whichever repo the session is
running in.

*52 lines of evidence for the rules above are in `conventions/feature-workflow.md`.*


# LLM Behavioral Guidelines

<!-- Source: https://github.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md -->
<!-- Last synced: 2026-02-06 -->
<!-- These principles are hardcoded locally. We do not curl at deploy time. -->
<!-- Periodically check the source for meaningful updates. -->
<!-- Only the upstream guidelines live here. NGE's own operating rules, once sections 5-8 of this file, are in agent-operations.md. -->

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

# Planning Conventions
How Claude manages structured planning for complex tasks using planning-with-files (PWF).

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/planning.md`; read a rule's section there before you act on it.*

## When to Plan
Use PWF when a task has multiple phases, requires research, or involves more than ~5 tool calls.

## The Workflow
Explore read-only, write the plan into `planning/active/` as `task_plan.md`, `findings.md` and `progress.md`, spawn a `Plan` agent to review it without waiting on it, commit the baseline, then work in atomic commits, `/code-check` before each lands, and `/planning-archive` at the end.

## The archive README is the measurement record
Where the work produced measurements, give the archive README a `## Measurement` section (numbers with units, and what changed because of them) and an `## Evidence` section (a log prefix, never a file list), and keep the wrong turns.

## `research/` — what is known, outliving the issue that found it
Put what is now known, a settled finding that outlives its issue, in `research/<topic>.md`.

### One topic file, revised in place — git is the version record
`research/<topic>.md`, noun-first, **no date in the filename**.

### The header is the provenance, in prose
Give a research file one provenance line under its H1, in prose: when it was last verified, what produced it, and which issues it came from and spawned.

### The directory carries a README
An index: one row per file, what it covers — rfp's is the model.

### R packages and public repos
`research/` is top-level and excluded from the tarball: `^research$` in `.Rbuildignore` (`code-check-r.md`, "`R CMD build` ships every top-level directory not in `.Rbuildignore`").

## Atomic Commits (Critical)
A commit that completes a planned task carries its code and its checkbox flip in `task_plan.md`, so `git log -- planning/` tells the full story.

## File Formats

### task_plan.md
Phases with checkboxes.

### findings.md
Append-only research log.

### progress.md
One entry per phase, with commit references.

## The Reboot Test
Before a long wait, a compaction or a machine switch, check that the planning files alone say where you are, where you are going, the goal, what you learned and what you did, and commit them.

## Directory Structure
Keep `planning/active/` tracked, never gitignored (`git check-ignore -v planning/active/task_plan.md` prints nothing), with completed work under `planning/archive/YYYY-MM-issue-N-slug/`.

## When Something Keeps Failing
Before a second attempt, name the failure class: re-run unchanged only a transient failure, change the inputs or the approach for a deterministic one, and escalate a clamped session or a rate limit at once.

### Log the errors that cost a retry
An error that took more than one attempt to get past goes in `findings.md`, so one task does not hit the same wall twice:

## Skills

# Provenance
How an output says what made it and what came out, and how a rebuild is judged against it.

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/provenance.md`; read a rule's section there before you act on it.*

### One receipt per output, in one shape: output, recipe, result, context
Once the receipt writer for its language ships (rule 4), write one `receipt.json` per output, replacing a `manifest.json` or `provenance.json` when the writer is next touched; until then, write the repo's current format and map its names (rule 10).

### Keep what changes on every rebuild out of the output's bytes
Write time, host and run id beside an output, never inside it, and pin what a format would stamp (GeoPackage `last_change`, layer order), so one recipe writes the same bytes: in new outputs, and in a writer when it is next touched.

### A recipe identity and a result identity; the machine is context
Hash code, config, seed and each input's **recipe** identity into one recipe hash (a receipt's `recipe_id`); never fold an input's result into it, and never let the host or toolchain into either identity, nor the host into a record that is published.

### crate holds the contract; each language implements it once against its test vectors
Write receipts through crate's contract (schema, RFC 8785 `recipe_id`, table fingerprint, test vectors): R packages call `crt_receipt_write()`, Python `stacs.receipt`, and any other writer passes the same vectors.

### Compare two records to one of three verdicts, and name the side that differed
Compare a rebuild with its reference copy and report `identical` (same recipe, same result), `equivalent` (same recipe, result within the declared tolerance) or `different` (another recipe, or past the tolerance), naming which of recipe or result differed and where.

### Declare tolerances per output, beside the code that writes it
State each output's tolerance where its writer lives: exact for a table of counts, a rounding for a floating sum, a declared spread or an invariant ("the same pick and region") for a model fitted with random draws.

### A published output keeps its result and record as the reference copy
Keep what is published, its bytes and its record, as the reference copy in the bucket; anything not published is rebuilt from its recipe and compared to that copy, never assumed equal.

### Read a record to report a difference; refuse only on integrity or same-operation parity
Read a provenance record to **report** what differs; refuse on one only when bytes received differ from what the sender listed, two parties in one operation must hold the same bytes now, or the record is older than its input.

### A per-field register says what a difference in each field does
Keep a register, one row per record field, saying whether a difference refuses, warns or is recorded, make it the comparison's input rather than a description of it, and test it with two records that differ in one field each.

### Map existing names to the shared keys and to STAC's; converge forward-only
Map each existing field name to its key in the receipt and, on a catalogue, to STAC's own (`file:checksum`, `file:size`, `processing:software`, `processing:datetime`), and rename only when the writer moves to a receipt (rule 1).

# Python Conventions
How New Graph Environment repos declare and run Python, the sibling of `r-packages.md`.

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/python.md`; read a rule's section there before you act on it.*

### Declare dependencies in `pyproject.toml` and commit `uv.lock`
A repo whose Python is a package, or whose scripts import a shared module of the repo's own, declares its dependencies in `pyproject.toml`, commits the `uv.lock` that `uv lock` writes, runs through `uv run`, and adds no `environment.yml`.

### A loose script carries its dependencies inline
A standalone script that imports no module of the repo's own declares its third-party imports in PEP 723 inline metadata and runs with `uv run --script`; one that imports only the standard library needs none.

### A script run unattended, or holding a credential, commits its lock
A script that names a third-party package, and that a schedule or workflow runs or that reads a key or token itself, commits the `<script>.lock` that `uv lock --script <script>` writes.

### Two exceptions, each named in the repo's `CLAUDE.md`
Conda stays where a conda-forge binary that has no wheel is load-bearing, and PyQGIS scripts declare nothing, because QGIS's own interpreter runs them.

### Never `conda run -n` an environment the repo does not declare
A script that runs `conda run -n <env>` against an environment declared in no file of its own repo cannot run from a fresh clone, so declare the dependencies here instead.

# Writing a README
A README tells a stranger what a package is, why it is worth their time, and how to try it, in that order and in the fewest words that stay true.

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/readme.md`; read a rule's section there before you act on it.*

### Open with what the package is and why it is valuable, not with a list of features
Open with one to three sentences on what the package is, what data it works on, and why that is valuable, naming the conservation or restoration decision it informs where there is one.

### Write the tagline, the description field, the GitHub About and the opening together
Change the README tagline, the DESCRIPTION `Title` (or pyproject `description`) and the GitHub About text together so they say the same thing, and keep the `Description` field and the README opening in step.

### Show a little code and its real output, a figure of real output, or both
Show the package working instead of listing what it can do: a figure of real output where it is spatial or visual, a short example with its real printed output, or both.

### Describe nothing that is not fully built
Leave out every capability that has not shipped, including partly built ones and those framed as a target, a next iteration or a roadmap; add each one when it ships.

### Check each claim against the code path a run takes
Before publishing a README sentence, find the code path a real run takes for it, and check that each "every", "each", "both" or plural holds for every member of its set.

### Sections run in a fixed order
Order a README as: name, hex sticker, a lifecycle badge while unstable, and tagline; the opening; the figure; Installation; the example; Learn more; Ecosystem; Data and methods it builds on; Citation, License and NOTICE.

### State development status with a lifecycle badge, not a warning in the prose
Mark an unstable installable package with a lifecycle badge under the title, and after the install command say that functions change between releases, link NEWS, and show how to pin one.

### A README figure of output is made by committed code
Make every README figure of the package's output from a committed script that runs on real data, check it at its published width, give it alt text and a short caption saying what it shows, and style a map through gq.

### Leave out what another file already keeps
Leave out roadmaps, changelogs, function tables, version strings in prose, counts of published things, and internal hosts or private repos, because each is kept elsewhere and goes stale in a README.

# Writing for the Reader
Anything an outside reader sees answers their questions in their order and carries nothing that served only its authors.

*Index only: each rule's heading and first sentence. The full text is soul's `conventions/writing.md`; read a rule's section there before you act on it.*

### Headings are the reader's questions, in the order they ask them
Make each heading a question the reader brings, in their order, within any sections a report template fixes; in a data product's article, limits and validation go last.

### Open with the answer
State the finding, with its numbers, in a sentence or two before any method, so a reader who stops there has the right answer.

### Orient the reader in one sentence per place
Place each site by the river it joins and the nearest town with a compass direction, checked against the Freshwater Atlas, on regional maps with keymaps.

### Write each article to stand alone
Describe each method, bar and comparison on its own terms, never by a sibling article, and carry the sentence the reader needs rather than the sibling's figure or paragraph.

### Organize several articles as hubs and spokes
When a package has more than one article, answer each question briefly in a hub, link it to the spoke with the full story, and link the spoke back.

### A number says what it is of, in the sentence that carries it
Write a difference of two shares in percentage points, and a transformed value as what it means.

### Each section, bullet and caption reads alone
Restate in a few words what a passage depends on, since a reader arrives from a link.

### Define a term in its own place, before it is used
Give a term the article depends on its own short section before its first use, with its rule, why it exists, and how many cases fall each way.

### Prefer a plain phrase to a term
Name a quantity by what it does for the reader ("the score; lower is better"), and keep a term only if the article reuses it, giving it its own place.

### Species common names in lower case
Write chinook salmon, coho and steelhead in lower case in prose and captions: it is our house style.

### Choose the form that lands with the reader
Pick a sentence, table, figure or map by which tells the reader the story fastest, judged by its effect on the reader, not a preference for prose.

### A sentence beside a table says what it shows, never what it holds
Say the pattern beside a figure or table and leave its values to it: a restated value is read twice, and one the table lacks has no source on the page.

### A caption names every mark the figure draws
When a figure gains a mark, its caption gains a phrase, or the new mark reads as one the caption already names.

### Define, read and cite every statistic you name
At the table that carries a statistic, say what it compares, how to read its values and its source, with a published rating scale where one exists.

### Cut what serves the authors
Remove what the authors needed and the reader does not: parity with superseded products, paths to internal research, and how a decision was reached.

### State a weakness as what the product does, not what the reader should do
Describe each weakness in one sentence about what the product does, with no advice on working around it beyond the product's own rule.

### State each claim by the code's definition
Describe a set the code defines by that definition, never by its best-known member or a proxy, or the sentence and its guard cover the proxy, not the set.

### State the version a claim holds from, and link code at its tag
State the version a claim about software holds from ("since link 0.81.0") and the build a result came from, and link code at a release tag, not `main`.

### Check that each guard covers the set its sentence names
Guard each claim over the whole set its sentence names, at the precision written, and re-read the guard whenever the sentence moves or is reworded.

### When explaining a decision, list every check and the way it points
Count the checks from the data, not the conclusion, give each its direction, and call a choice the evidence did not make a decision.

### Name, link and cite the software
Cite each package inline at first mention, ours included, data to its publisher and each claim to its page, from one `.bib` of Zotero entries and `citation()`.

### Measure the simplification
Report word and line counts before and after a rewrite, against the forecast, and name what set the floor.

### Lead with what the product does and why it matters
Open every public piece with what the product does for the reader and why it matters, before anything about how it was made.

### Write shared work as one team, and fence nothing off
Where work is shared outside the organisation, write "we" as everyone doing it, say who does what once, and state needs and offers without assigning any part of the work.

### Let visuals carry the story where they land better
Put the story in a map, figure or table when the reader takes it in faster than from prose, and keep the prose to what the visual cannot say.

### Show one case before the statistic that counts cases
Show an effect in one case, a figure or worked example, before the table counting how often it happens, and say in its lead-in why the count matters.

### Review a rendered article where the reader will read it
Offer the rendered page in a form that opens on a phone, before the merge, without being asked.

### Cut any number or caveat that does not change what the reader understands
Drop a number, a precision or a caveat that leaves the reader's understanding where it was: detail the reader does not need walls them off.
