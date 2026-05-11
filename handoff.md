# Handoff — Database Project (dbt + BigQuery Portfolio Build)

**Locked May 11, 2026.** Supersedes `handoff_database_project_v2.md`.

## Status

7-day v1 build. Start: today, May 11, 2026. Ship: May 18, 2026. The five open questions from v2 are now locked — see "Decisions locked" below. Execution plan lives in `tasks.md`.

## Purpose, in priority order

1. **Learning** — deliberate engagement with modern data engineering and analytics engineering practice.
2. **Portfolio piece** — legible artifact for entry-level DE *and* AE hiring, evaluated through both lenses.
3. **Foundation for v2 tooling** — design so v2 can wrap this in BI / insight tool / agent / reverse-ETL. Don't let v2 ambitions creep into v1 scope; don't make v1 choices that foreclose v2.

## Operator substrate

~5.5 years of procurement-rich operator history grounds the project's data design. 4.5 years as Purchasing Director & Operations Tech Partner at BuildASoil (Jul 2019 – Jan 2024, organic soil and fertilizer manufacturer, ~$6–7M to ~$12M revenue during tenure): 50–100 concurrent POs, 200–300 suppliers, 7000-SKU master, BOM explosion across nested recipes, SKU-recycling postmortems, multi-year data-quality discipline. Then 1 year as Operations Developer at Leroux Creek Foods (Jan – Dec 2025, organic food manufacturer), which added Python-against-REST-API procurement automation authorship. Independent Software Engineer since Dec 2025.

The synthetic data should reflect this depth — names, drift patterns, edge cases pulled from the substrate, not generic Faker output.

## Decisions locked

- **Warehouse:** BigQuery. Free tier, JD prevalence among 2026 entry-level DE/AE postings, lowest payment-method friction.
- **Modeling tool:** dbt Core, local. CI/CD via GitHub Actions. dbt Cloud not used.
- **Modeling approach:** Kimball dimensional modeling — staging → intermediate → marts. SCD Type 2 on at least one dimension.
- **SCD2 mechanism:** dbt's native `snapshots`. Generator emits 2+ snapshots of state at different timestamps; `dbt snapshot` builds the SCD2 dim from them. Idiomatic dbt; portfolio-strong; avoids needing an event log upstream.
- **First SCD2 dim:** **Suppliers** (locked May 11). More immediately legible textbook SCD2 surface for an AE screener; denser version history. Product master SCD2 deferred to v2 via config flag — the generator still emits product master changes for v2 extensibility and for a v1 data-quality test (see fixture generator design below).
- **Fixture source:** standalone Python generator in the dbt repo. Procurement-realistic, parameterized.
- **Testing:** dbt's built-in tests (source, freshness, generic, custom) for v1. Elementary / Great Expectations stretch only.
- **Lineage / docs:** dbt docs (ships lineage for free). Semantic layer is stretch, not v1.
- **Orchestration:** GitHub Actions cron or manual runs. Airflow / Dagster / Prefect explicitly out of scope.
- **BI / consumption:** skip for v1, or one Evidence.dev page as stretch.
- **Repo:** fresh public repo. Not a monorepo.
- **Fixture quote volume:** ~2,500 quote line items across the window. Dense enough for aggregations to show patterns, light enough for fast dev iteration.
- **Supplier name realism:** flavored from operator substrate (organic-cert co-packers, amendment suppliers, packaging vendors), not random strings.

## Fixture generator

This is a real component, not a hack. It carries weight because it's how the warehouse story is grounded.

Standalone Python in `/fixtures/`, emits CSV files loaded via `dbt seed`. Tables:

- `products` — ~30–50 SKUs with audit columns (`created_at`, `updated_at`). At least one SKU has a materially different spec between snapshot 1 and snapshot 2 — the SKU-recycling case from the BuildASoil postmortem.
- `suppliers` — ~20–40 suppliers with audit columns and 3–5 attribute drifts per supplier across snapshots (lead time, payment terms, address, primary contact).
- `quotes` — quote headers with `quoted_at` timestamps distributed across the ~18-month window. Clustered arrivals, not uniform.
- `quote_line_items` — ~2,500 rows at fact grain, FKs to product / supplier / date. Realistic price spreads per SKU across suppliers.

Parameterized via CLI args and `fixtures/config.yml`: entity counts, snapshot count (default 2, stretch 3–4), time window, random seed.

Even though product master is not the v1 SCD2 dim, the generator still emits product master changes for two reasons: (1) v2 product-master SCD2 becomes a config flag rather than a regenerate, and (2) the SKU-recycling case is surfaced in v1 as a custom data-quality test that flags the spec change under a reused identifier. The BuildASoil postmortem becomes a portfolio artifact whether or not it has an SCD2 dim wrapping it.

Names, grain, and conventions are designed as semantic primitives — the generator should be useful to downstream consumers in v2, not just to the dbt models in front of it.

## Timeline

| Date | Deliverable |
|---|---|
| May 11 (today) | Repo init, BigQuery project + creds, dbt-bigquery installed, `dbt debug` green, CLAUDE.md scaffolded |
| May 12 | Fixture generator implementation, 2 snapshots emitted, loaded via `dbt seed` |
| May 13 | dbt sources configured, staging models |
| May 14 | Intermediate models, dbt snapshots configured for suppliers SCD2 |
| May 15 | Marts — dim and fact models |
| May 16 | Tests across all layers (incl. SKU-recycling data-quality test), dbt docs |
| May 17 | GitHub Actions CI, README, lineage walkthrough |
| May 18 | Buffer / stretch / ship |

SCD2 is in v1 as the portfolio centerpiece. First scope-cut candidate if the week runs tight, but the bar to cut it is high.

## Stretch goals, prioritized

1. **3–4 snapshots instead of 2** — ~1 hour extra in the generator. Richer SCD2 history through dbt docs. Decide May 12 when the generator is built.
2. **Evidence.dev page** — 0.5–1 day. One semantic chart over the marts. Best stretch for a portfolio screenshot. Run on May 17 if there's slack after CI lands.
3. **Elementary tests** — 0.25–0.5 day. Resume keyword for the observability surface; marginal additional learning beyond dbt built-ins. Skip unless everything else ships clean.

## v2 hooks — design for, don't build

- Product master SCD2 via config flag in the generator. Data is already emitted; v2 wraps it in `dbt snapshot`.
- BI surface beyond Evidence (Streamlit, Metabase, Hex).
- Agent-over-warehouse pattern — LLM as natural-language query interface.
- Reverse-ETL hooks — push marts back to source-system-style tables.
- Semantic layer (dbt's semantic layer or MetricFlow).

Don't make v1 choices that foreclose these. Don't build them.

## Working agreements

- **Tight scoping over comprehensive scoping.** Minimum-viable scope with extensions called out separately. If you catch yourself proposing a multi-week deep-research design, you have over-engineered it. Cut.
- **Ask clarifying questions before drafting.** When ambiguous, ask 2–3 targeted questions first. No more than 3 per turn. Do not draft prematurely.
- **Architecture for four, ship one.** Design touches that don't ship in v1 are scope creep, even if "we'd be 80% of the way there." Resist them.
- **Honest concession over defending bad work.** When you make a mistake, name it and fix it directly. No "great question," no hedging, no padding.
- **Learning is primary, portfolio secondary, foundation tertiary.** Don't optimize tool choices purely for resume-readability or v2 extensibility at v1's expense. When a more popular tool teaches the concept worse, flag the trade-off.
- **He authors architecture; you implement.** Surface trade-offs; let him pick. Do not propose decisions as faits accomplis.

## Execution

See `tasks.md` for the phased Claude Code execution plan. Each phase is its own Claude Code session — run, review (`git diff` + the relevant verification command), approve before moving to the next.
