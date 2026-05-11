# Tasks — dbt + BigQuery Portfolio Build

Phased execution plan for the 7-day v1 build. Lives in the repo. Pairs with `handoff.md` (vision / decisions) and `CLAUDE.md` (technical conventions, created in Phase 0).

## How to use this file

This is a plan, not a job. Don't ask Claude Code to "work through tasks.md" — that invites shallow execution across many surfaces at once, which is the failure mode this structure exists to prevent.

Workflow per phase:

1. Tell Claude Code which phase to work on (e.g., "Work Phase 2 from tasks.md. Read handoff.md and CLAUDE.md first.").
2. Claude Code executes only that phase. Stops at the acceptance criteria.
3. Review: `git diff`, run the phase's verification commands, eyeball the output.
4. Commit (the phase's commit message is in its acceptance criteria).
5. Move to the next phase in a fresh Claude Code context if possible — keeps each phase's reasoning isolated.

`NOTES.md` is a running scratchpad for README content. Each phase appends to it; Phase 10 consolidates.

If a phase needs to be cut mid-week (scope pressure), the first candidates are: Phase 11 (stretch), then Phase 8 (docs polish — minimum doc lives in yml files anyway), then Phase 9 (CI — manual `dbt build` still works). SCD2 (Phases 4–6) is the portfolio centerpiece and the bar to cut it is high.

---

## Phase 0 — Repo init + BigQuery + dbt connection

**Day:** May 11 (today)
**Goal:** Empty but functional dbt project. `dbt debug` green against BigQuery. `CLAUDE.md` scaffolded.

### Manual prereqs (before launching Claude Code)
- [ ] Create GitHub repo (public). Local clone ready.
- [ ] Create Google Cloud project. Verify current BigQuery free-tier specifics in the docs and note them.
- [ ] Enable BigQuery API.
- [ ] Create service account with `BigQuery Data Editor` + `BigQuery Job User` roles. Download JSON keyfile. Store outside the repo. Note the path.
- [ ] Python 3.11+ venv with `dbt-bigquery` installed.

### Scope
**This phase:** repo scaffolding, dbt project init, BigQuery profile, directory structure, CLAUDE.md.
**Not this phase:** any business logic, any models, the fixture generator.

### Steps
1. `dbt init <project_name>`; choose BigQuery adapter; accept defaults.
2. Configure `~/.dbt/profiles.yml` to use service account JSON keyfile. Target `dev`, dataset `dbt_dev_<user>`. Leave a clear placeholder for the keyfile path.
3. Update `dbt_project.yml`: name, version, model paths. Materializations: staging = view, intermediate = ephemeral, marts = table.
4. Directory structure under `models/`: `staging/`, `intermediate/`, `marts/dims/`, `marts/facts/`. `.gitkeep` in each.
5. Top-level `seeds/`, `snapshots/`, `tests/`, `macros/`, `fixtures/`, `scripts/`, `docs/` with `.gitkeep` where empty.
6. `CLAUDE.md` at repo root:
   - **Project overview** — 1 paragraph from handoff.md "Purpose."
   - **Tech stack** — dbt Core, dbt-bigquery, Python 3.11+, GitHub Actions. Pin installed versions.
   - **File structure** — annotated tree.
   - **Conventions** — Kimball staging→intermediate→marts; snake_case; suppliers is the v1 SCD2 dim; SQL style: lowercase keywords, leading commas, CTEs preferred.
   - **Working agreements** — terse version of handoff.md "Working agreements."
7. `.gitignore`: `target/`, `dbt_packages/`, `logs/`, `.env`, `.venv/`, `__pycache__/`, `.DS_Store`, `*.duckdb`.
8. `README.md` placeholder — project title + one-line description.
9. `NOTES.md` placeholder for accumulating README content.

### Do not touch
- Any SQL models.
- The fixture generator.

### Acceptance criteria
- [ ] `dbt debug` returns green.
- [ ] `dbt run` completes against the empty project.
- [ ] Directory structure matches the layout above.
- [ ] `CLAUDE.md` and `.gitignore` committed.
- [ ] Commit: `Phase 0: dbt project scaffold, BigQuery connection verified.`

### Append to NOTES.md
- Exact dbt + dbt-bigquery versions.
- BigQuery free-tier specifics as verified today.

---

## Phase 1 — Fixture generator

**Day:** May 12
**Goal:** Python generator emits two snapshots of realistic procurement data. Loaded via `dbt seed`.

### Scope
**This phase:** Python generator + initial seed load.
**Not this phase:** any dbt models, sources, snapshots config.

### Generator structure
- Entry point: `fixtures/generate.py` (CLI). Helper modules as needed.
- Config: `fixtures/config.yml` with defaults; CLI args override.
- Defaults: snapshots=2, products=40, suppliers=30, quote_lines=2500, window_months=18, seed=42, out=`seeds/`.

### Tables emitted
- `seeds/products__snapshot_<ts>.csv` — audit columns (created_at, updated_at). At least one SKU (the SKU-recycling case) has a materially different `spec` between snapshots. Same `sku_code`, different recipe / formulation.
- `seeds/suppliers__snapshot_<ts>.csv` — audit columns. 3–5 attribute drifts per supplier between snapshots: lead_time_days, payment_terms, address, primary_contact.
- `seeds/quotes.csv` — quote headers with `quoted_at` distributed across the 18-month window. Clustered arrivals, weighted toward business days.
- `seeds/quote_line_items.csv` — ~2500 rows. FKs to product/supplier. Realistic price spreads per SKU across suppliers. Some SKUs quoted by 5+ suppliers, others by 1–2.

### Realism notes (from operator substrate — see handoff.md)
- Supplier names: organic-cert co-packers, amendment suppliers, packaging vendors. Hand-curated list, not random strings or generic Faker output.
- Price spreads: per SKU, max/min ratio typically 1.2–2.5x across suppliers, not 10x.
- Quote clustering: weight some suppliers as frequent quoters (5x base rate), others as rare.

Also: `fixtures/README.md` documenting what it does, how to run, what it emits, config knobs.

### Do not touch
- `models/` directory.
- dbt source/seed configuration (Phase 2).

### Acceptance criteria
- [ ] `python fixtures/generate.py` runs cleanly with defaults; emits all expected CSV files.
- [ ] Two snapshots exist for products and suppliers, with drift between them.
- [ ] At least one product SKU has a materially different `spec` between snapshots.
- [ ] Quote line items count within 5% of 2500.
- [ ] Deterministic: same seed → identical CSVs.
- [ ] `dbt seed` loads all CSVs to BigQuery without error.
- [ ] `fixtures/README.md` exists.
- [ ] Commit: `Phase 1: fixture generator + initial seed load.`

### Append to NOTES.md
- Generator config knobs.
- The SKU-recycling case as a deliberate data-quality artifact (BuildASoil postmortem reference).

---

## Phase 2 — Sources + staging

**Day:** May 13
**Goal:** dbt sources configured. Staging models 1:1 with sources, light renames/casts only.

### Scope
**This phase:** sources.yml + staging models.
**Not this phase:** any business logic, intermediate models, marts, snapshots.

### Steps
1. `models/staging/sources.yml`:
   - Source `raw_procurement` pointing at the seeded dataset.
   - Tables: both product snapshots, both supplier snapshots, quotes, quote_line_items.
   - Column descriptions for keys and important fields.
2. Staging models:
   - `stg_products.sql` — UNION ALL the two product snapshot tables with a `snapshot_loaded_at` column added. Trim strings, cast types, snake_case columns.
   - `stg_suppliers.sql` — UNION ALL the two supplier snapshots with `snapshot_loaded_at`. Same cleanup.
   - `stg_quotes.sql` — 1:1 from `raw_procurement.quotes`. Renames / casts only.
   - `stg_quote_line_items.sql` — 1:1 from `raw_procurement.quote_line_items`. Renames / casts only.
3. `models/staging/_staging.yml`:
   - Table descriptions.
   - Column descriptions for keys.
   - Tests: `not_null` and `unique` on primary keys (composite for tables that UNION snapshots — key + snapshot_loaded_at).

Conventions: snake_case, lowercase SQL keywords, leading commas, CTEs preferred. No business logic in staging.

### Do not touch
- Fixtures (Phase 1 done).
- Intermediate / marts models.
- Snapshots (Phase 4).

### Acceptance criteria
- [ ] `dbt run --select staging` runs cleanly.
- [ ] `dbt test --select staging` passes.
- [ ] `dbt docs generate` shows staging models documented.
- [ ] Commit: `Phase 2: dbt sources and staging models.`

---

## Phase 3 — Intermediate models

**Day:** May 14 morning
**Goal:** Intermediate models prepping for marts. Ephemeral materialization.

### Scope
**This phase:** intermediate models — joins, derived columns, drift detection.
**Not this phase:** dim/fact tables, snapshots, tests beyond yml basics.

### Models
- `int_quote_line_items_enriched.sql` — join `stg_quote_line_items` to `stg_quotes` for header context (quote date, supplier_id). No dim joins yet.
- `int_supplier_attribute_changes.sql` — compare supplier rows between snapshots; emit one row per (supplier_id, attribute_changed) with old/new value and effective dates.
- `int_products_spec_changes.sql` — flag SKUs whose `spec` differs across product snapshots. Output: sku_code, snapshot_1_spec, snapshot_2_spec, changed (bool). Feeds the SKU-recycling test in Phase 7.

Add `models/intermediate/_intermediate.yml`.

### Do not touch
- Staging (done).
- Marts.
- Snapshots (Phase 4 next).

### Acceptance criteria
- [ ] `dbt run --select intermediate` runs cleanly.
- [ ] `dbt test --select intermediate` passes.
- [ ] `int_products_spec_changes` returns at least one row with `changed = true`.
- [ ] Commit: `Phase 3: intermediate models.`

---

## Phase 4 — dbt snapshots for suppliers SCD2

**Day:** May 14 afternoon
**Goal:** Configure dbt snapshots to build SCD Type 2 history for suppliers from the two source snapshots.

### Read this carefully — the approach is non-obvious

The fixture generator emits two static snapshots of supplier state. dbt's `snapshot` feature is designed for live sources whose state changes over time. The bridge: build a Jinja-templated snapshot that filters to one source snapshot at a time using a `--vars` flag, then orchestrate running `dbt snapshot` twice — once per source snapshot — so dbt detects the row changes between runs and writes valid_from / valid_to rows.

This is the spot most likely to be over- or under-engineered. The pattern is: static-source-as-time-series via vars + orchestration script. Don't reach for alternatives unless the acceptance criteria can't be met.

### Steps
1. `snapshots/suppliers_snapshot.sql`:
   - Strategy: `timestamp`, using `updated_at`.
   - `unique_key`: `supplier_id`.
   - `target_schema`: `snapshots`.
   - Source: `select * from {{ ref('stg_suppliers') }} where snapshot_loaded_at = '{{ var("snapshot_ts") }}'`.
2. `scripts/build_history.sh` (and `Makefile` target `make build-history`):
   - `dbt snapshot --vars '{"snapshot_ts": "<ts1>"}'` — seeds snapshot 1 as historical state.
   - `dbt snapshot --vars '{"snapshot_ts": "<ts2>"}'` — applies snapshot 2's drift.
3. Document the approach in `snapshots/_snapshots.yml` and add a "How SCD2 is built" subsection to CLAUDE.md.

### Do not touch
- Marts.
- Product master snapshot — v1 is suppliers only. Product master change data is preserved in fixtures for v2.

### Acceptance criteria
- [ ] `make build-history` runs both `dbt snapshot` invocations cleanly.
- [ ] `snapshots.suppliers_snapshot` table exists with `dbt_valid_from`, `dbt_valid_to`, `dbt_updated_at` columns.
- [ ] Multiple rows exist per `supplier_id` (historical + current).
- [ ] 3–5 attributes show changes between historical and current rows.
- [ ] Commit: `Phase 4: suppliers SCD2 via dbt snapshots.`

### Append to NOTES.md
- SCD2 mechanism (dbt snapshots) and the orchestration approach.
- Sample output: pick one supplier, show its valid_from/valid_to rows side by side.

---

## Phase 5 — Dim models

**Day:** May 15 morning
**Goal:** Dimensional models in `marts/dims/`. Materialized as tables.

### Prereq
Install `dbt-utils`. Create `packages.yml`, run `dbt deps`.

### Models
- `dim_supplier.sql` — read from `snapshots.suppliers_snapshot`.
  - Surrogate key `supplier_sk` via `dbt_utils.generate_surrogate_key(['supplier_id', 'dbt_valid_from'])`.
  - Expose all attributes, `dbt_valid_from`, `dbt_valid_to`, `is_current` (`dbt_valid_to is null`).
- `dim_product.sql` — read latest snapshot of `stg_products`. Type 1 dim (no history in v1). Surrogate `product_sk` on `product_id`.
- `dim_date.sql` — generated date dim spanning the fixture window + 6 months buffer either side. Columns: date_day, date_sk (YYYYMMDD int), year, quarter, month, month_name, week_of_year, day_of_week, is_weekend, is_business_day.

`models/marts/dims/_dims.yml`:
- Every model described.
- Every column documented (marts are public surface).
- Tests: `unique` on every `_sk`, `not_null` on natural keys and `_sk`s.

### Do not touch
- Facts (Phase 6 next).
- Staging / intermediate / snapshots.

### Acceptance criteria
- [ ] `dbt run --select marts.dims` runs cleanly.
- [ ] `dbt test --select marts.dims` passes.
- [ ] `dim_supplier` has multiple rows per `supplier_id` (Type 2 history visible).
- [ ] `dim_date` has continuous coverage, no gaps.
- [ ] Commit: `Phase 5: dim models including SCD2 dim_supplier.`

---

## Phase 6 — Fact model

**Day:** May 15 afternoon
**Goal:** Fact table joining dims via surrogate keys, including the SCD2 historical lookup.

### Model: `fct_quote_line_items.sql`
- Grain: one row per quote line item.
- Source: `int_quote_line_items_enriched`.
- Joins (this is the portfolio centerpiece — get it right):
  - To `dim_supplier`: on `supplier_id` AND `quote_date BETWEEN dbt_valid_from AND COALESCE(dbt_valid_to, current_date)`. SCD2 historical lookup — `supplier_sk` reflects supplier state at the time of the quote, not current state.
  - To `dim_product`: on `product_id` → `product_sk`.
  - To `dim_date`: on `quote_date` → `date_sk`.
- Measures: `unit_price`, `quantity`, `extended_price` (computed).
- Surrogate FKs: `supplier_sk`, `product_sk`, `date_sk`.
- Natural keys preserved: `supplier_id`, `product_id`, `quote_id`, `line_item_id`.

`models/marts/facts/_facts.yml`:
- Description calls out the SCD2 join pattern.
- Every column documented.
- Tests: `unique` on `line_item_id`, `not_null` on all `_sk`s, `relationships` from each `_sk` to its dim.

### Do not touch
- Dims (done).
- Test scaffolding beyond _facts.yml — Phase 7 expands.

### Acceptance criteria
- [ ] `dbt run --select marts.facts` runs cleanly.
- [ ] `dbt test --select marts.facts` passes.
- [ ] Spot-check: pick a supplier with attribute drift, find a quote from before the drift, verify `supplier_sk` points to the historical row (not current).
- [ ] Commit: `Phase 6: fct_quote_line_items with SCD2 join.`

### Append to NOTES.md
- Exact SCD2 join SQL snippet for the README.
- Spot-check example: "supplier X changed lead time from N to M on date Y; quote on date Z < Y correctly resolves to historical row."

---

## Phase 7 — Tests + data quality

**Day:** May 16 morning
**Goal:** Comprehensive test coverage. Custom data-quality tests including the SKU-recycling flag.

### Scope
**This phase:** test additions only. No new models.
**Not this phase:** docs polish (Phase 8), CI (Phase 9).

### Steps
1. Audit every layer's yml for test coverage:
   - Every PK and SK: `unique` + `not_null`.
   - Every FK in marts: `relationships` test.
   - `accepted_values` on enum-like fields (e.g., `payment_terms`).
2. Source freshness: configure `freshness` on `raw_procurement.quotes` if it has a `loaded_at_field`. warn_after 7d, error_after 14d.
3. Custom singular test — `tests/sku_spec_consistency.sql`:
   - Returns rows from `int_products_spec_changes` where `changed = true`.
   - Severity: **`warn`** (not error). This test WILL fire by design. It surfaces the SKU-recycling case as a data-quality concern, not a build failure.
   - Inline comment: this is the BuildASoil postmortem made testable; v2 will wrap product master in SCD2.
4. Custom singular test — `tests/scd2_coverage.sql`:
   - For every `quote_date` in `fct_quote_line_items`, verify a corresponding `dim_supplier` row exists where `quote_date BETWEEN dbt_valid_from AND COALESCE(dbt_valid_to, current_date)`. Return violations.
   - Severity: `error`. SCD2 integrity check.

### Do not touch
- Models (Phases 1–6 done).

### Acceptance criteria
- [ ] `dbt test` runs all tests. `sku_spec_consistency` warns by design; everything else passes.
- [ ] `dbt source freshness` runs without error.
- [ ] Commit: `Phase 7: comprehensive tests + SKU-recycling data-quality flag.`

### Append to NOTES.md
- `sku_spec_consistency` test is the BuildASoil postmortem made testable — README's operator-substrate hook.
- `scd2_coverage` test as evidence of careful SCD2 modeling.

---

## Phase 8 — Docs + lineage

**Day:** May 16 afternoon
**Goal:** dbt docs complete, lineage clean, DAG screenshots captured.

### Steps
1. Audit yml files across all layers:
   - Every model: description (1–2 sentences).
   - Every mart column: documented.
   - Every staging/intermediate key column: documented.
2. `dbt docs generate && dbt docs serve`. Walk the lineage graph. Verify:
   - No orphan models.
   - Clean flow: sources → staging → intermediate → marts.
   - Snapshots show lineage from staging.
3. Screenshots:
   - Full DAG → `docs/lineage.png`.
   - `dim_supplier` detail view → `docs/dim_supplier_lineage.png`.
   - `fct_quote_line_items` detail view → `docs/fact_lineage.png`.

### Do not touch
- Models, tests.

### Acceptance criteria
- [ ] `dbt docs generate` runs cleanly.
- [ ] Every marts model has description + every column documented.
- [ ] Three screenshots in `docs/`.
- [ ] Commit: `Phase 8: dbt docs and lineage screenshots.`

---

## Phase 9 — CI/CD

**Day:** May 17 morning
**Goal:** GitHub Actions runs `dbt build` on every PR. Tests required to merge.

### Steps
1. `.github/workflows/dbt_ci.yml`:
   - Triggers: `pull_request`, `push` to main.
   - Steps: checkout → setup Python 3.11 → cache pip + dbt_packages → install dbt-bigquery (pin to CLAUDE.md version) → decode `GCP_SERVICE_ACCOUNT_JSON` (base64 secret) to temp file → write profiles.yml inline pointing at temp keyfile and CI dataset `dbt_ci_${{ github.run_id }}` → `dbt deps` → `dbt seed --target ci` → `make build-history` → `dbt build --target ci`.
   - Cleanup: drop the CI dataset on completion (success or failure).
2. Decide: commit seeds or regenerate in CI? At ~2,500 rows the CSVs are small (<1MB) — default to committing them, simpler. If you change your mind later it's a one-line workflow edit. Document the decision in CLAUDE.md.
3. Document required GitHub secrets in CLAUDE.md and README:
   - `GCP_SERVICE_ACCOUNT_JSON` (base64-encoded).
   - `GCP_PROJECT_ID`.
4. CI status badge at the top of README.md.

### Do not touch
- Models, tests, docs.

### Acceptance criteria
- [ ] Workflow file valid (lint with `actionlint` if available, or push and observe).
- [ ] Test branch push runs CI to completion against BigQuery.
- [ ] CI dataset torn down on completion.
- [ ] CI status badge renders.
- [ ] Commit: `Phase 9: GitHub Actions CI for dbt build.`

### Append to NOTES.md
- Decision: seeds committed vs regenerated, with rationale.

---

## Phase 10 — README + portfolio framing

**Day:** May 17 afternoon
**Goal:** README that frames the project clearly for a recruiter or technical reviewer. Pulls from `NOTES.md`.

### Sections (in order)

1. **What this is** — 1 paragraph. dbt + BigQuery warehouse on synthetic procurement data; Kimball modeling; SCD2 on suppliers.
2. **Why it exists** — 1 paragraph. Learning + portfolio + foundation. Brief operator-substrate note (procurement domain authenticity grounded in 5+ years operator history at BuildASoil + Leroux Creek). Don't overclaim.
3. **Tech stack** — table with pinned versions: dbt Core, dbt-bigquery, Python, GitHub Actions.
4. **Architecture** — embed `docs/lineage.png`. Brief callouts per layer: staging (1:1 cleanup), intermediate (joins, drift detection), marts (Kimball star), snapshots (SCD2 source).
5. **The SCD2 join — portfolio centerpiece** — show the join snippet from `fct_quote_line_items` (in NOTES.md). Explain why historical accuracy matters: a March quote shouldn't show a June address.
6. **Data quality — the SKU-recycling case** — explain the BuildASoil postmortem in 2–3 sentences. Show the test surfacing it. Explain why `warn` severity is the right shape (data-quality artifact, not a build-breaker). v2 hook: wrap product master in SCD2.
7. **How to run** — clone, venv, install, configure profiles, `dbt deps && dbt seed && make build-history && dbt build`. Link to CLAUDE.md.
8. **Fixture generator** — link to `fixtures/README.md`, brief description, config knobs.
9. **Tests** — list test categories and counts. Mention `scd2_coverage` and `sku_spec_consistency` by name.
10. **Roadmap (v2)** — bullet list from handoff.md "v2 hooks."
11. **What I'd do differently with more time** — short, honest, reflective.

### Do not touch
- Models, tests, CI, CLAUDE.md (locked at this point).

### Acceptance criteria
- [ ] README renders cleanly on GitHub.
- [ ] DAG screenshot embedded and visible.
- [ ] SCD2 join SQL snippet included as a fenced code block.
- [ ] Every NOTES.md item addressed.
- [ ] CI status badge at top.
- [ ] Commit: `Phase 10: README and portfolio framing.`

---

## Phase 11 (stretch) — Evidence.dev page

**Day:** May 17 evening if slack, or May 18.

**Goal:** One semantic chart over the marts. Screenshot for README.

Decide go/no-go at the end of Phase 10. Only run if the README is solid and time remains. Draft the phase specifics closer to the date when scope is clear.

---

## May 18 — buffer / polish / ship

No phase prompts reserved. Use for:
- Bug fixes surfaced in final review.
- Evidence stretch if approved.
- Final commits, push, share.

---

## Stretch decisions to revisit

- **Snapshot count (2 vs 3–4):** decide May 12 when generator is built. ~1 hour to add more.
- **Evidence.dev page:** decide end of May 17 after Phase 10 ships.
- **Elementary tests:** only if everything else ships clean.
