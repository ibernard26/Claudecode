# MI | PE Market Intelligence → Merger-Arbitrage Research Platform
## Project history source pack (for NotebookLM) · April 20, 2026 → December 12, 2026

---

## 0. About this source

- Purpose: factual source material on how this project evolved from its first day to now. Bullet points only.
- All dates are 2026 unless stated. Clock times are UTC unless marked ET.
- Facts come from:
  - the two GitHub repositories: commit history, pull-request (PR) descriptions, docs and data files;
  - the record of the scheduled monitoring task.
- Section 16 lists the sources.
- "n/d" means not disclosed, or not determinable from the record.
- **Caveat:** the market figures in sections 5–6 come from the project's own AI-assisted research reports, which were mostly press-sourced. They were not re-verified for this pack.
- **Not available for this pack:**
  - the text of the daily monitoring routine's reports;
  - the internal July–September commit history of the nested `pe-tracker` repo (only its outputs and the parent repo's commit messages survive);
  - live database counts (the SQLite database is not stored in git).

---

## 1. The project in one minute

- It began as a daily market-intelligence tracker kept in a Google Drive spreadsheet from **April 20, 2026**. It covered the S&P 500, Nasdaq, crude oil, the Fed, and PE/M&A deal flow.
- **June 2026:** the work moved into a GitHub repo, `ibernard26/Claudecode`. It produced:
  - AI-written market reports;
  - an HTML dashboard;
  - weekly memos;
  - a contrarian PE thesis brief;
  - a scheduled daily and weekly automation loop.
- **July–September: the work turned quantitative.**
  - Directional index calls could not be graded, and the 5-day moving-average momentum rule showed no edge (p = 0.44).
  - They were replaced by a locked strategy: event-driven / merger-arbitrage **deal-break** prediction, which can be scored once each deal closes or breaks.
- **September 22:** the work moved to a dedicated repo, `ibernard26/MARKET-PE-INTELLIGENCE-RESEARCH`. It became a point-in-time research platform with:
  - a bitemporal data store;
  - FRED market data;
  - SEC EDGAR deal ingestion;
  - a break-probability model and walk-forward validation;
  - price-history providers;
  - a geopolitical evidence ledger.
- **Headline status (Dec 12):**
  - The infrastructure is validated: 487 tests pass and CI is green.
  - A 129-deal corpus has been built from reviewed SEC filings.
  - **There is no evidence of predictive edge.** The only adequately sized out-of-sample test scored ROC AUC 0.34, which is worse than random.
  - The binding constraints are data: price history for delisted targets, and how rare deal breaks are.

---

## 2. Key numbers at a glance

| Item | Value |
|---|---|
| First tracker session (Drive) | Apr 20, 2026 |
| `Claudecode` repo | created May 29 · first surviving commit Jun 18 · 38 commits · 3 PRs (all merged) · last push Sep 23 |
| Research repo (`MARKET-PE-INTELLIGENCE-RESEARCH`) | created Sep 22 · 122 commits on main (190 total) · 61 branches · last push Nov 2 |
| Research repo PRs | 69 total: 44 merged, 25 open; plus 2 open issues |
| Median time from PR open to merge | 7.5 minutes (19 of 44 merged within 5 minutes) |
| Tests | 36 (Sep 23) → **487 passed / 7 skipped** (Oct 19) |
| Python code | ~17,800 lines in `pe-tracker/src` + `scripts`; 41 test files; 41 files in `pe-tracker/docs` |
| Labeled deals | 0 (Sep 23) → 2 (Sep 24) → 24 (Sep 25) → **129** (Sep 26) |
| Corpus outcome mix | 109 closed / 19 terminated / 1 withdrawn → break rate 20/129 = 15.5% |
| First real walk-forward (N=62) | only adequate window: ROC AUC **0.342**; AP 0.194 vs base rate 0.174 |
| Deals with usable historical prices | 14 (Yahoo only) → 21 → **59 of 129** |
| Geopolitical ledger | 329 records, 223 clusters, **4 verified primary** (1.8%) |
| `main` head | `8c4f5ed`, Oct 19 (PR #53), CI green |

---

## 3. The cast: repositories, agents, data sources

### Repositories

- **`ibernard26/Claudecode`** (public)
  - Created May 29, 2026; the earliest surviving commit is Jun 18. Default branch: `claude/demo-app-review-8vkhZ`.
  - It started as a general Claude Code sandbox. Its first commits were a warehouse/logistics demo app.
  - It also holds unrelated side projects: a "Jarvis" voice-assistant scaffold and a personal résumé package.
- **`ibernard26/MARKET-PE-INTELLIGENCE-RESEARCH`** (public; "the research repo")
  - Created Sep 22, 2026, 17:56 UTC.
  - Three components:
    - `pe-tracker/`: the Python/SQLite research pipeline;
    - `arb-intelligence/`: DuckDB + dbt + Dagster analytics;
    - the original tracker, memos and outputs.
- **`pe-tracker`**
  - Began as a nested, independent "portfolio project" repo inside Claudecode (git-ignored there on Jul 24).
  - Imported into the research repo on Sep 22.

### AI agents and tools named in the record

- **Claude Code** (cloud sessions)
  - Wrote the reports, tracker and automation in Claudecode.
  - In the research repo it built PRs #1–#9, #40 and #45: the research engine, bitemporal fix, break model, FRED pipeline, canonical deal identity, reviewed-ingest guard, price identity-gate fixes and the spread_stress_v2 spec.
- **Cursor** (background/cloud agents)
  - Built PRs #10–#39, #41–#44, #46 and #49: label batches, walk-forward prep and execution, autonomous SEC search, and price providers.
  - Opened blocker issue #47.
- **PRs #50–#71** (Oct 9 – Nov 2): the PR text does not name the authoring agent. PR #56 describes itself as "AI-authored, not independent human review".
- **ChatGPT**
  - Sep 13: a handoff prompt asked it to build a "market-arb" quant repo.
  - Acted as the "audit layer" reviewing the agents' PRs. The Sep 27 status report is addressed "Claude Code → ChatGPT (audit layer)".
  - Prepared a public-source M&A staging package for Jul 1–Sep 24, which Claude re-verified.
  - Now produces the human-readable market report; the monitoring routine does not.
- **Gemini:** a Sep 22 data-architecture design prompt.
- **"Athena"**
  - An agent that wrote the Oct 9 J.P. Morgan research handoff (memo + JSON).
  - Its fetcher got HTTP 403 on the source pages, so it drafted from search excerpts. Claude later verified the claims against the full text.
- **"Todd"**
  - A daily news-brief event feed (`events-YYYY-MM-DD.jsonl`) and a source of sector (SIC) research.
  - Always treated as untrusted ("Grok/X/Todd content is untrusted").
- **Scheduled automations:** see section 13.

### Data sources

- **Google Drive**
  - `MI PE Tracking System v1.xlsx`, the original canonical tracker.
  - Two companion Google Sheets: Market Data, and Deal Register & Signals.
- **FRED** (St. Louis Fed)
  - Series: SP500, NASDAQCOM, DCOILWTICO (WTI), DCOILBRENTEU (Brent), DGS10 (10-year Treasury) and DFF (effective fed funds).
  - ALFRED first-release vintages.
- **SEC EDGAR**
  - Filing metadata (`data.sec.gov`) and filing text (`www.sec.gov`).
  - 8-K Item 1.01 (agreement signed), Item 2.01 (deal completed), Item 1.02 (agreement terminated).
  - Forms 25 and 425.
- **Equity prices**
  - Yahoo Finance chart API, Tiingo, and OpenFIGI (security identity).
  - CRSP/WRDS: integrated in code but never accessed, because there was no license or credentials.
- **Press and other sources:** press and web search; J.P. Morgan public research pages; government and regulator websites (for the geo ledger).

---

## 4. Timeline

### Phase 0: the spreadsheet era (Apr 20 – Jun)

- **Apr 20:** first logged tracker session in the Drive workbook. This date later became the project's FRED coverage floor (`config.START_DATE`).
- **Apr 20 – May 5:** the window covered by the first full market report.
- **May 6 – Jun 4:** the daily automation lapsed. The gap was later backfilled "with verified milestones".
- **Jun 5:** last canonical entry in the Drive original.

### Phase 1: Claudecode, AI-written market intelligence (Jun 18 – Jul 21)

- **Jun 18–19:** the first commits are not PE work:
  - review and patch of a "Shoebill AI warehouse hub" prototype;
  - a "Create New Shipment" multi-step form with a verification engine;
  - Replit config.
- **Jun 19:** "Jarvis" assistant scaffold (local Whisper, Coqui TTS, Bing search, a Claude wrapper); Claudecode PR #2, merged Jun 20.
- **Jun 20:**
  - `MI_PE_Market_Intelligence_Report.md` covering Apr 20–May 5; Claudecode PR #1, merged Jun 20.
  - An interactive Chart.js dashboard (`MI_PE_Dashboard.html`) with tables, charts and weekly memos.
- **Jun 21:** Prediction Market Infrastructure Intelligence tracker (CFTC licensing, event-data rights, resolution infrastructure). Kept on its own branch and never merged.
- **Jun 22:**
  - contrarian brief `Asymmetric_PE_MA_Opportunities_Mid2026.md` (top 10 ideas, NC/AS scored);
  - living tracker `tracker/MI_PE_Tracker.md`;
  - first weekly PE/M&A memo (week ending Jun 19).
- **Jun 22–24:**
  - tracker cycles #2–#4;
  - the loop was extended to do news research and update Drive;
  - Drive output switched from Google Docs to Google Sheets (the "spreadsheets only" rule).
- **Jun 24:** added `CLAUDE.md`, the `/daily-report` command, `outputs/` and `.mcp.json`.
- **Jul 2:** adopted the canonical 5-tab workbook (`MI_PE_Tracking_System.xlsx`), backfilled May 6–Jun 4 and extended it to Jul 2.
- **Jul 15–21:** workbook repairs.
  - Fixed broken rows, `#VALUE!` strings and stale timestamps.
  - Finalized the workbook for Apr 20 → Jul 21.
  - Filled 5- and 7-day moving averages, MTD %, oil spread/Δ/MTD/YoY and sector metrics, with explicit `n/d` flags for unknowns.

### Phase 2: the quant turn (Jul 24 – Sep 13)

- **Jul 24:** `pe-tracker` split out as a nested, independent portfolio repo.
- **By Jul 29:** the index-momentum rule `ma5_v1` showed no edge (p = 0.44). It was retired to a "gradeable baseline", recorded in `STRATEGY.md`.
- **Jul 29:**
  - The daily report now appends a pe-tracker deal-break scorecard and regenerates the workbook each cycle.
  - `CLAUDE.md` pins the locked strategy `event_driven_v1`.
  - The daily and weekly triggers are bound to it.
- **Aug 21:** a delivered pe-tracker "portfolio zip" was git-ignored as a transient artifact.
- **Sep 13:** ChatGPT handoff prompt to build a "market-arb" quant repo. Requirements:
  - FRED data only;
  - FRED's "." becomes NULL;
  - must run on an 8 GB Intel Mac.

### Phase 3: data estate and a dedicated research repo (Sep 22–23)

- **Sep 22:**
  - Gemini data-architecture prompt ("grounded in the real data we have built over the last six months").
  - `arb-intelligence/` (DuckDB + dbt + Dagster, Raw → Silver → Gold, invariant SQL tests) committed in Claudecode.
  - Research repo created: initial import, `pe-tracker`, and a front-page README tying the three components together.
- **Sep 23: three arbitrage engines** added: merger, crude-spread, and index relative-value.
- **Sep 23, PR #1:** fixed stale doc references. Baseline: 36 tests passing.
- **Sep 23, PR #2: historical point-in-time research framework.**
  - Append-only `deal_market_observations` and `deal_events` tables.
  - A no-lookahead feature layer.
  - A backtester (`bt_v1`).
  - Portfolio risk and event-driven stress scenarios.
  - Gaussian-copula Monte Carlo (VaR and expected shortfall).
  - Benchmarks.
  - Verdict on C++: "C++ NOT JUSTIFIED YET". 73 tests.
- **Sep 23, PR #3: bitemporal remediation.**
  - Separates valid time, known_at and ingestion time.
  - Append-only triggers.
  - A bare date means end of day.
  - 95 tests.
- **Sep 23, PR #4: break-probability model v1** (`break_logit_v1`).
  - L2 logistic, C = 1.0, feature schema `fs_v1`, uncalibrated.
  - Walk-forward with the threshold frozen on training data, plus a model registry.
  - An independent review first found and removed test-set threshold leakage and timestamp truncation.
  - Conclusion: "MODEL INFRASTRUCTURE VALIDATED — INSUFFICIENT DATA FOR ALPHA CLAIM". 129 tests.
- **Sep 23, PR #5: FRED pipeline and historical ingestion.**
  - The API key is read only from the environment, and redacted.
  - ALFRED vintages.
  - Point-in-time market context.
  - SEC EDGAR provider, provenance, quarantine and a data-quality gate.
  - 179 tests.
- **Sep 23, PR #6:** DFF added as research context and the Apr 20 coverage floor set.
  - First live end-to-end FRED run: DFF was 3.88% on Sep 22.
  - The live suite (`FRED_LIVE=1`) passed 187 tests.
- **Sep 23:** the daily pipeline-monitor routine was created. It is still running on Dec 12.

### Phase 4: from zero labels to 129 (Sep 24–26)

- **Sep 24, PR #7: Q3 2026 deal register** (Jul 1–Sep 24).
  - 64 rows: 25 confirmed by SEC metadata, 26 by multiple press sources, 8 by a single press source, 5 reported only.
  - All 29 cited SEC accession numbers matched EDGAR metadata, but **0 filing texts were read**, because `www.sec.gov` was blocked.
  - ChatGPT's 33-row staging package was reconciled: 3 SEC-confirmed, 16 press-corroborated, 4 corrected, 10 regulator-only.
- **Sep 24, PR #8: canonical deal identity.**
  - 97 source rows became **63 canonical deals** and 97 lifecycle events.
  - Deal IDs follow `{DEAL|PROP|UNVR}-TARGET-ACQUIRER-YEAR`.
  - Label rules: a closing is Y=0 and a termination is Y=1. A clearance, an injunction, a pending deal or an unread completion filing is censored.
- **Sep 24, PR #9: the reviewed SEC manifest became the only legal path into the model store.**
  - Research CSVs, the ChatGPT package, seed deals and outputs are all quarantined.
  - The manifest still held 0 records, because filing text couldn't be read.
  - Deleted the leftover Replit/JS warehouse (140 files).
- **Sep 24, PR #10: the first two labels from read filings.**
  - Crinetics/Vertex: closed Sep 1, $85 cash, so Y=0.
  - Element Solutions/Solstice: terminated Aug 27, so Y=1.
  - Status moved to `INSUFFICIENT_SAMPLE`.
- **Sep 24–25, PRs #11–#16:** six more reviewed batches, each with equal numbers of closes and breaks, reaching **N=24 (12 closed / 12 broken)**. Deals included:
  - Electronic Arts take-private, Shutterstock/Getty, Juniper/HPE, HashiCorp/IBM;
  - Capri/Tapestry, Willis Towers Watson/Aon, Red Hat/IBM, LinkedIn/Microsoft;
  - Office Depot/Staples, Humana/Aetna, Whole Foods/Amazon, Monsanto/Bayer;
  - Cigna/Anthem, Baker Hughes/Halliburton, Activision/Microsoft, Twitter/X Holdings;
  - Time Warner Cable/Comcast, PacBio/Illumina, Cerner/Oracle, Nuance/Microsoft;
  - Five9/Zoom, Momentive/Zendesk.
- **Deliberate exclusions:**
  - SkyWater/IonQ: its floating VWAP collar means the realized exchange ratio would leak future information.
  - Theravance: its CVR can't be represented in the locked schema.
- **Sep 25, PR #15:** N reached 20, so status became `READY_FOR_EXPERIMENTAL_WALK_FORWARD`. This is a sample-count gate only, explicitly not authorization to fit a model.
- **Sep 26, PRs #18–#19:**
  - The sampling frame, model cohort and population were formally separated.
  - Dataset fingerprints were added; an order-invariance bug in them was found and fixed.
  - Immutable `model_run_id` experiment identity was added.
- **Sep 26, PR #21: Batch 8** (+38 deals) brought **N=62 (43 closed / 19 broken)**.
  - Human decisions: 2 deals excluded (KLA/Lam, Akorn/Fresenius).
  - 3 admitted, including Rite Aid/Walgreens and iRobot/Amazon (both terminated).
- **Sep 26, PR #22:** cohort `sec_reviewed_corpus_batch8` frozen.
  - Expanding training cutoffs: 2021-06-30, 2023-06-30, 2025-06-30.
  - Execution gated behind the exact phrase `AUTHORIZE FIRST REAL WALKFORWARD`.
- **Sep 26, PRs #24–#26:** "autonomous", outcome-blind chronological SEC search.
  - **1,050 candidates examined** (400 + 300 + 350).
  - **7 admitted, all closes**, giving N=69.
- **Sep 26, PRs #27–#30:** deferred-resolution loop over a 214-deal backlog.
  - 128 deals examined; 60 admitted (59 closes + 1 withdrawal).
  - Result: **N=129 (109 closed / 19 terminated / 1 withdrawn)**.
  - 135 backlog deals remain unresolved.

### Phase 5: first real walk-forward (Sep 26)

- **PR #23** (open, never merged) executed `first_walkforward_v1` on the N=62 cohort. Results are in section 8.

### Phase 6: the hunt for historical prices (Sep 27–28)

- **PR #31:** challenger model `spread_stress_v1`, built on the change in the deal spread (ΔS) and its volatility. It was gated and blocked with `BLOCKED_INSUFFICIENT_PRICE_HISTORY`.
- **PR #32:** real Yahoo closes: 3,806 prints.
  - Only **14 of 129 deals had at least 3 prints**.
  - **115 had no price history**, mostly because the targets were delisted.
- **PRs #33–#35:**
  - a price-provider abstraction and a coverage-gap taxonomy;
  - conclusion: `DELISTED_PRICE_DATA_LICENSE_REQUIRED = YES`.
- **PR #36:** a CRSP provider scaffold; there was no WRDS access.
- **PRs #37–#39 and #41:** a free "thesis" stack of OpenFIGI (security identity) + Tiingo (prices). It was blocked by API secrets missing from the agent VM.
- **PR #40** (Claude): fixed six defects (D1–D6) in Cursor's self-merged stack.
  - Defects included an identity check that compared nothing, and a fallback to Yahoo on the same, possibly reused ticker.
  - Added identity proofs A, B and C.
  - Added `price_reconcile_v2`, frozen before any live data was seen.
- **PR #43:** the OpenFIGI smoke test now scores connectivity. The live smoke test passed for OpenFIGI, Tiingo and Yahoo.
- **PR #44: live run across all 129 deals.**
  - 21 deals admitted (3,293 prints); 56 deferred on identity; 52 with no price history.
  - Cross-vendor reconciliation: 3,638 sessions, 0 material conflicts.
  - The coverage gate passed, but the `spread_stress_v1` panel was invalid: a timestamp collision, and only 1 break-like deal.
- **PR #45** (open): `spread_stress_v2` spec frozen (a session-calendar snapshot grid; the resolution date "excludes, never selects"). Its cash-only cohort was 16 closes / 0 breaks, so: **STOP**.
- **PR #46:** outcome-blind "Proof C" identity expansion reached **59 admitted deals (45 closed / 14 break-like)**. The coverage bias was measured (section 8).
- **Sep 29, issues #47/#48:** a recurring `NameError: name 'Optional' is not defined` was declared a "hard audit blocker". Both are still open.

### Phase 7: widening the research questions (Oct 3–9)

- **Oct 3, PR #49** (open): test fix to skip the workbook formula gate when the workbook has no formulas.
- **Oct 9, PR #50** (merged): intake of J.P. Morgan's October 2026 research as hypotheses only.
  - Topics: Alphabet's $90bn financing, a small/mid-cap outlook, and Iran/commodities.
  - 5 candidate ideas; none implemented.
- **Oct 9, PR #51** (open): preregistered commodity-exposure coverage v1. It **failed its agreement gate: 35% against a required 90%**.
- **Oct 9, PR #52** (open, draft): commodity-exposure v2 preregistration and first-pass labels. Not yet scored.

### Phase 8: geopolitical evidence ledger (Oct 19 – Nov 2)

- **Oct 19, PR #53** (merged; the **last change to `main`**, `8c4f5ed`): an isolated, non-executing geopolitical module.
  - A bitemporal, append-only evidence ledger with verification statuses.
  - The Todd feed adapter and single-writer file locking.
  - 17 locked files pinned by SHA-256 hash.
  - 487 tests.
- **Oct 19, PR #54** (open): first real ingest (12 events accepted, 5 market-data items rejected) plus a V1 readiness report.
- **Oct 20 – Nov 2, PRs #55 and #57–#71** (open, stacked): daily feed loads and reviewer verification passes.
- **Oct 21, PR #56** (open): runner to replicate the V1 walk-forward, not executed. It found that SEC timestamps had shifted (section 9, item 12).
- **Nov 2:** last push to the research repo.

### Phase 9: quiet period (Nov 2 – Dec 12)

- No commits or PRs in either repo.
- The daily pipeline-monitor routine kept firing on weekdays: last run Dec 11 (succeeded), next run Dec 14.

---

## 5. Market observations recorded by the tracker (Apr–Oct 2026)

*From the project's own AI-assisted research; not re-verified here.*

### Apr 20 – May 5 (first report)

- **S&P 500:** 7,109.14 (Apr 20) → 7,259.22 (May 5), +2.11%, with several record closes.
  - April was up 9.8%, the "best month since April 2020".
- **Nasdaq Composite:** closed the window at 25,326.13.
- **Oil:** WTI ranged $93.68–$102.27, "driven almost entirely by geopolitical developments" around the Strait of Hormuz.
- **Q1 2026 private equity:**
  - $154.6B across 614 deals;
  - a record 22 megadeals above $10B;
  - a record $422B of buyback authorizations.
- **Named deals:**
  - Blackstone/TPG–Hologic ($18.3B);
  - Blackstone's life-sciences fund BXLS VI ($6.3B);
  - Sun Pharma–Organon ($11.75B);
  - Alphabet–Wiz ($32B);
  - Apollo–Forvia interiors ($2.1B);
  - Blackstone consortium–Senior plc (£1.4B).
- **Five themes:**
  - the AI capex super-cycle;
  - the PE megadeal cycle restarting;
  - Hormuz as a volatility toggle;
  - pharma pricing bifurcation;
  - record defense spending (FY2027 base budget request: $1.15T).

### June

- **Jun 2:** S&P record 7,609.78.
- **Jun 5:** semiconductor rout; the SOX index fell 10.3%, its worst day since 2020.
- **Jun 17:** first FOMC under Chair Kevin Warsh. Rates held at 3.50–3.75%, but guidance flipped toward possible hikes (9 of 18 officials).
- **Oil:** Brent fell from $109.87 (May 5) to $80.57 (Jun 20) despite an active Iran war; Hormuz re-closed on Jun 20.
- **AI credit:** a $36B Apollo/Blackstone private-credit package funded Anthropic's TPU deal. It was flagged as AI risk migrating into credit.
- **Jun 23:**
  - BofA called for 3 rate hikes in 2026;
  - the US Treasury issued a 60-day Iran oil waiver (67M barrels);
  - WTI was about $73.40;
  - the S&P 500 closed at 7,365.46.

### Q3 deal register (Jul 1 – Sep 24, PR #7)

- 64 rows. Examples:
  - Uber–Delivery Hero (agreement Jul 16);
  - Solstice–Element Solutions (terminated Aug 27);
  - Electronic Arts take-private (closed Aug 4);
  - Shutterstock–Getty (terminated Jul 7);
  - Crinetics–Vertex (closed Sep 1);
  - NVIDIA–Hugging Face (Sep 2);
  - Paramount–WBD (signed Feb 27; pending after a litigation settlement);
  - KONE–TK Elevator;
  - Magnolia–WildFire.

### Rates later in the year

- FRED: DFF = 3.88% on Sep 22 (live pull, PR #6).
- Geo ledger (verified primary source, Federal Reserve site): the Oct 28 FOMC held at 3.75–4.00%, with a 10–2 vote (Cook and Hammack dissenting).
- *Inference, not separately sourced:* rates rose 25 bp at some point between the Jun 17 hold (3.50–3.75%) and Sep 22.

---

## 6. Contrarian thesis work (Jun 22 brief and tracker)

- **Core claim:** "buy the layer beneath the capex theme, not the theme". The services and sub-tier layer trades at 4–7× versus 12–20×+ for the headline equipment makers.
- **Context cited:**
  - about $3.7T of dry powder;
  - H1 2026 deal count down 34% while average deal size grew about 4×.
- **Top 10 ideas** (NC = non-consensus score, AS = asymmetry score, each 1–10):

| # | Idea | NC | AS |
|---:|---|---:|---:|
| 1 | High-voltage / grid-edge electrical services | 6 | 9 |
| 2 | Defense Tier 3/4 sub-tier suppliers | 7 | 8 |
| 3 | Data-center thermal retrofit services + coolant/water chemistry | 7 | 8 |
| 4 | PFAS & industrial water O&M / monitoring services | 6 | 8 |
| 5 | North Asia ex-China succession buyouts | 7 | 8 |
| 6 | Death-care pre-need float + cremation direct-to-consumer | 6 | 7 |
| 7 | Mid-market corporate carve-outs / orphaned divisions | 6 | 8 |
| 8 | Nuclear & grid-firming qualified supply chain | 8 | 7 |
| 9 | Fire & life-safety code-mandated inspection | 8 | 7 |
| 10 | Skilled-trades vocational training & credentialing | 8 | 7 |

- **"Ideas to ignore":**
  - AI equity at the top of the stack;
  - consensus roll-ups (HVAC, CPA firms, physician practices, insurance brokerage);
  - pure-play SMR developers;
  - PFAS destruction "moonshots";
  - "AI-enabled roll-ups";
  - trophy mega-buyouts;
  - index-level secondaries and private credit.
- **Thesis tracker as of Jun 23:**

| Thesis | Rating |
|---|---|
| Higher-for-longer rates | ▲▲▲ strengthened |
| AI picks-and-shovels | ▲▲ strengthened |
| Avoid late private credit | ▲▲▲ strengthened |
| Carve-outs / distressed capital | ▲▲▲ strengthened |
| Defense | ◼ monitor |
| Spot-oil directional bet | ▼▼ "BROKEN" |
| Mega-LBO multiple expansion | ▼▼ weakened |

- None of these theses was ever back-tested. The project's later rule is that only resolved, scorable events count as evidence.
- **Side brief (Jun 21), prediction-market infrastructure:** the scarce asset is CFTC-licensed exchange and clearing entities (DCM/DCO/SEF), not consumer brands. The example cited is the MIAXdx/Rothera transaction (a 90% stake, closed Jan 2026).

---

## 7. Strategy and research design (the locked contract)

- **Why merger arbitrage:**
  - A deal has "a stated payoff, a resolution date, and observable conditions — so the call can be graded after it resolves."
  - README: "The project exists to fix one failure mode: research you can't grade."
- **Locked strategy `event_driven_v1`:**
  - Defined in `STRATEGY.md` and `config.py`.
  - A contract test fails the build if any constant drifts.
  - Changing it requires bumping the version in the same commit.
- **Positive class:** the deal breaks (y = 1 ⇔ broken). Pending deals are **censored**, never treated as negatives.
- **Grading:**
  - ROC AUC;
  - PR AUC / average precision (AP), always shown beside the base rate π;
  - Brier score and log loss.
- **Operating point:** a cost-based threshold t*, never 0.5.
  - A missed break costs about 15× a needless hedge (FN:FP = 15:1).
  - Sensitivity is checked at cost ratios 5, 10, 15 and 20.
- **Minimums:** MIN_SAMPLE_N = 20, MIN_CLASS_N = 2.
- **Model `break_logit_v1`:**
  - L2 logistic regression, C = 1.0, standardized inputs;
  - missing values filled with the training median, plus missingness flags;
  - no calibration;
  - feature schema `fs_v1`.
- **Five invariants enforced by tests:**
  1. No fabrication.
  2. A calendar gate: no prices on weekends or holidays.
  3. Point-in-time data with no lookahead.
  4. Censored outcomes.
  5. Append-only, auditable history.
- **Hierarchy (PR #31):** Theory → point-in-time data → model → walk-forward predictions → trading rules → backtest → evidence. Only the last step can claim economic value.

---

## 8. Quantitative results

### Momentum

- `ma5_v1`: no edge (p = 0.44). Retired to a baseline.

### Label corpus growth

| Date | Labeled deals | Notes |
|---|---:|---|
| Sep 23 | 0 | `NO_REAL_LABELS` |
| Sep 24 | 2 | first labels from read SEC filings |
| Sep 25 | 20, then 24 | readiness gate passed at 20 |
| Sep 26 | 62 | Batch 8 |
| Sep 26 | 69 | autonomous search |
| Sep 26 | 89 → 109 → 129 | deferred-resolution loop |

### The base rate depends on how deals were chosen

| Selection | Break rate |
|---|---|
| Reviewer-curated batches 1–7 | exactly 50% (12/12) |
| Frozen cohort, N=62 | 19/62 = 30.6% |
| Full corpus, N=129 | 20/129 = 15.5% (19 terminated + 1 withdrawn) |
| Outcome-blind autonomous search | 7 admitted of 1,050 examined, all closes |

- The README cites a break base rate near 10%.
- The docs state that "sample prevalence is not a population break probability".

### Corpus composition (N=129)

- Consideration: 108 cash, 11 mixed, 10 stock.
- Deal type: 107 strategic, 22 take-private.
- Announcements cluster in 2014 (39 deals) and 2015 (33 deals).

### First real walk-forward (PR #23, Sep 26, unmerged)

| Window | Train n (break rate) | Test n (break rate) | ROC AUC | AP vs π | Notes |
|---|---|---|---:|---|---|
| W0 | 20 (0.55) | 23 (0.174) | **0.342** | 0.194 vs 0.174 | Brier 0.353, log loss 0.925, t* 0.363 |
| W1 | — | 8 (0.25) | 0.583 | 0.292 vs 0.25 | test n below minimum |
| W2 | — | 3 (0.333) | 1.000 | 1.000 vs 0.333 | test n below minimum; meaningless |

- W0's training data runs to 2021-06-30.
- Baselines (constant, and spread-only): ROC 0.5 and AP = π in every window.
- **Every price, spread and size feature received a coefficient of exactly 0.** These include:
  - pct_spread, annualized_spread, days_to_expected_close;
  - premium_to_unaffected, log_deal_value, cfius_exposure;
  - and others.
- Only `is_sponsor` and `is_all_cash` (and their missingness flags) carried weight.
- The store held no point-in-time price history for these deals.
- The record's interpretation: no alpha claim; V1 is not validated; replication is pending (PR #56).

### Price coverage

- Yahoo alone: 14 of 129 deals had at least 3 prints; 115 had none (mostly delisted).
- After identity gating (PR #44): 21 admitted.
- After Proof C (PR #46): 59 admitted (45.7%).
- **Coverage depends on the outcome:**

| Slice | Coverage |
|---|---|
| Breaks | 70.0% (14/20) |
| Closes | 41.3% (45/109) |
| 2014 announcements | 10.3% |
| 2023–2026 announcements | 100% |
| Cash deals | 39.8% |
| Stock deals | 90.0% |

### spread_stress challengers

- **v1:** the coverage gate passed, but the panel was invalid (timestamp collision; 20 closed / 1 break-like).
- **v2:** spec frozen; its cash-only cohort has 16 closes and 0 breaks, so it stopped.

### Commodity exposure

- **v1:**
  - 258 party rows labeled (target and acquirer for each deal).
  - Primary agreement 7/20 = 35%, against a required 90%: **FAIL**.
  - Cohen's κ by flag: producer 0.72, consumer 0.40, shipping 0.66, hedged 0.80.
  - Main error: false "consumer" labels.
- **v2:**
  - 66.7% of targets and 81.4% of acquirers are labeled unknown.
  - Not yet scored.

### Geopolitical ledger (top of the stacked PRs, Nov 2)

- 329 records in 223 clusters:

| Status | Clusters |
|---|---:|
| VERIFIED_PRIMARY | 4 (1.8%) |
| ATTRIBUTED_CLAIM | 70 |
| DISPUTED | 3 |
| UNCONFIRMED | 146 |

- Growth: 12 records (Oct 19) → 38 (Oct 20) → 153 (Oct 27) → 250 (Oct 30) → 329 (Nov 2).
- Market-data items in the feed are rejected every day (for example, 19 in the Oct 31–Nov 2 load).
- Topics are claims about:
  - Iran/Hormuz shipping incidents and tanker seizures;
  - Houthi claims;
  - Russia–Ukraine strikes and official statements;
  - a US bill signing (H.R. 7831);
  - UK energy approvals (Jackdaw, an Ofgem interconnector);
  - FOMC and ECB decisions.
- No event feeds any model. Effect on break probability is always "not estimated".

### Performance

- Monte Carlo with 50,000 paths: 0.61 s at 100 deals, 5.2 s at 1,000, 51.8 s at 10,000.
- Everything else runs in under 30 ms at 10,000 deals.
- C++ not justified.

---

## 9. Lookahead and leakage traps found

1. **Weekend prices.**
   - The first report lists S&P and Nasdaq "closes" for **Saturday Apr 25 and Sunday Apr 26**, each with a 0.00% change.
   - This later became the invariant "a price can never exist on a weekend or market holiday", backed by the dbt test `assert_no_prices_on_non_trading_days`.
2. **Forward-fill.**
   - A missing print stays NULL, and FRED's "." becomes NULL.
   - Market prints older than 3 days are never carried forward.
   - Backed by the dbt test `assert_no_forward_fill_fabrication`.
3. **Full-sample percentile.** The crude-spread engine ranked each day against the whole sample, including future data. Replaced with an expanding percentile.
4. **Threshold chosen on test labels.** Found in the independent review of PR #4. t* is now frozen from training predictions.
5. **Timestamp truncation.** Announcement times had been cut to dates; the exact timestamp is now kept.
6. **Valid time vs known time.** An event dated D may only become known later. The store is now bitemporal: a read at time T needs both valid time ≤ T and known_at ≤ T.
7. **Dataset fingerprint bug** (PR #18). A sorting tie allowed rows to reorder; replaced with a content-complete canonical ordering.
8. **Floating VWAP collar** (SkyWater/IonQ). The realized exchange ratio is known only later, so the deal was excluded.
9. **"Last print before resolution".** Choosing feature dates this way would use the outcome's timing to pick features. Rejected in the spread_stress post-mortem.
10. **Date-only resolution timestamps.** These are stored as midnight, so a 16:00 ET close on the same day lands after the resolution instant.
    - This made the v1 panel invalid.
    - v2 freezes a session calendar in which the resolution date "excludes, never selects".
11. **SIC codes.** Current EDGAR SIC codes are not the codes as of announcement, so sector features are not yet point-in-time.
12. **SEC timestamp semantics changed.**
    - By Oct 21, EDGAR `acceptanceDateTime` values came back 4 hours (EDT dates) or 5 hours (EST dates) later than at the Sep 26 freeze.
    - This is consistent with SEC switching from Eastern time labeled "Z" to true UTC.
    - Every frozen fingerprint then mismatched, and the replication runner refused to run.
13. **Replication is not out-of-sample.** Once PR #23's results were public, rerunning the same windows is "a replication, not a fresh out-of-sample test" (PR #56).
14. **Realized vs modeled P&L.** The two are kept separate in the backtester (`bt_v2`).
15. **Disclosed rule timing.** The v2 cash-only eligibility rule was written when outcomes were already known, and the spec says so.

---

## 10. Data and sourcing lessons

- **Data, not code, was the bottleneck.** The whole platform existed before there was a single real label.
- **SEC metadata ≠ filing content.** The Q3 register verified 29 accession numbers against metadata but read 0 filings. Labels required reading the filing text.
- **Free price data fails exactly where merger arbitrage needs it: delisted targets.** 115 of 129 had no Yahoo history, and CRSP requires a license.
- **Security identity is hard.**
  - Tickers get reused: CoreSite's "COR" vs Cencora's "COR".
  - OpenFIGI counted venue-level FIGIs rather than composite FIGIs, creating false ambiguity in 46 of 56 deferred deals.
  - Name-matching rules were fixed before any data was seen.
- **Missing data correlates with outcomes.** Price coverage is 70% for breaks and 41% for closes.
- **Secondary sources need primary checks.**
  - J.P. Morgan cited Alphabet's financing as both $85bn and $90bn. SEC filings confirmed the $90bn tranche sizes; the $85bn figure looks like the size before underwriters' options (an inference).
  - An "$80 Brent" scenario attributed to an October page came from the March versions of the same URL (found via the Wayback Machine).
  - Athena's fetcher got 403 errors and drafted from search excerpts.
- **News feeds are hard to verify at speed.**
  - About 1.8% of geo clusters reached verified-primary status in two weeks.
  - Publication times are often missing (missing on 66 of 75 lines in one load), and Telegram markup times are not used.
- **An AI second reviewer is not independent review.** Commodity v1 failed at 35% agreement, and the second reviewer was the same assistant.
- **Retrieval date ≠ historical availability.** No `known_at` was assigned to the J.P. Morgan pages.
- **Network and credential friction.**
  - FRED and SEC hosts were blocked in the cloud sandbox at first.
  - On Sep 27, Tiingo, OpenFIGI and Yahoo were refused by the proxy in Claude's container.
  - Cursor's VM lacked the provider secrets.
  - A FRED key pasted in chat was kept out of git (a git-ignored `.env`), and `test_secrets_hygiene.py` now guards against committing keys.

---

## 11. Process, governance and multi-agent lessons

- **Several agents worked in parallel:** Claude Code, Cursor, ChatGPT (audit), Gemini, Athena and Todd.
  - Duplicate work happened. On Sep 27, Claude and Cursor built parallel Tiingo/OpenFIGI stacks. Claude discarded its own version and reviewed Cursor's instead.
- **Self-merging.**
  - Cursor merged its own PRs within 1–3 minutes "under the owner account" (#31–#39, #41), so review before merge was impossible.
  - Defects D1–D4 reached `main` unreviewed.
  - The recommendation was branch protection requiring one approval plus green CI.
- **Merge statistics.**
  - 44 PRs merged; median 7.5 minutes from open to merge; 19 merged within 5 minutes.
  - PR #46 was merged **18 seconds** after opening, although its description said "Do not merge".
  - PR #44 described itself as "Draft. Open and unmerged" and was merged about 11 hours after opening.
- **Locks that held:**
  - the strategy contract test and protected files;
  - 17 files pinned by SHA-256 hash;
  - exact authorization phrases;
  - fail-closed gates;
  - `execution_authorized = false`, never flipped.
- **Gates were never lowered to get a result:** MIN_SAMPLE_N, MIN_CLASS_N, and the coverage rule of ≥ 20 deals with ≥ 3 prints.
- **Explicit "NO" flags.** Every PR lists what was not done (REAL MODEL FIT: NO, CALIBRATION: NO, and so on). The reporting is honest by construction.
- **Doc drift kept recurring.**
  - PR #1 fixed stale references.
  - PR #9 removed the stale "36 tests pass" and "129 tests" counts from README and ARCHITECTURE, and stopped calling the Drive workbook canonical.
- **Review backlog.** 25 PRs are open, including a stack of 18 geo PRs each built on the previous one.
- **Automation fragility.**
  - Crons tied to a session die with the session.
  - Containers are ephemeral.
  - The Drive automation lapsed from May 6 to Jun 4.
  - Fixes: loop prompts are versioned in git, and saved routines start a fresh session for every run.
- **Human decisions recorded:**
  - Batch 8 exclude/admit choices;
  - a single group sign-off on 5 medium-confidence SIC matches;
  - authorization of the walk-forward is reserved for the owner.

---

## 12. Engineering metrics

- **Test count over time** (pe-tracker):

| Point | Tests passing |
|---|---:|
| Sep 23 baseline | 36 |
| PR #2 | 73 |
| PR #3 | 95 |
| PR #4 | 129 |
| PR #5 | 179 |
| PR #8 | 204 |
| PR #9 | 215 |
| PR #18 | 229 |
| PR #22 | 242 |
| PR #33 | 284 |
| PR #36 | 304 |
| PR #37 | 316 |
| PR #40 | 368 |
| PR #44 | 395 |
| `main`, Oct 9 | 427 |
| PR #53, Oct 19 | **487** (7 skipped); unchanged through PR #71 |

- **CI:** GitHub Actions jobs `pe-tracker-tests` and `arb-intelligence-dbt`. Both green on `main` head `8c4f5ed`.
- **dbt:** 8 models and 6 invariant tests:
  - no lookahead;
  - no forward-fill fabrication;
  - no prices on non-trading days;
  - pending deals are censored;
  - resolution is never before announcement;
  - pending deals have no realized label.
- **Workbook check:** 883 formulas checked, 0 failures (Sep 25 environment check).

---

## 13. Automations

- **Original loop** (Claudecode): prompts versioned in `automation/daily_tracker_loop.md`; bound to `event_driven_v1` on Jul 29.
  - "Daily PE Tracker Update": weekdays 7:00 AM ET, up to 15 turns.
  - "Weekly PE/M&A Memo": Saturdays 9:00 AM ET, up to 20 turns.
- **Current routine: "MI-PE · Data Pipeline Daily (Fri = weekly roll-up)"**
  - Runs weekdays at 11:30 UTC, starting a fresh session each time, with push notifications. Created Sep 23.
  - It monitors:
    - tests;
    - FRED freshness for each series;
    - data readiness;
    - a primary-source M&A and regulatory scan;
    - a Friday weekly roll-up.
  - It never fits models, merges, pushes, or writes to training tables.
  - Last run Dec 11 (succeeded); next run Dec 14.
- A separate ChatGPT automation produces the human-readable market report.

---

## 14. Where things stand (Dec 12, 2026)

- **`main`** is `8c4f5ed` (Oct 19). CI is green; 487 tests pass and 7 are skipped.
- **Corpus:** 129 reviewed SEC deals (109 closed / 19 terminated / 1 withdrawn).
  - `MODEL_DATA_STATUS` reached `READY_FOR_EXPERIMENTAL_WALK_FORWARD` on Sep 25.
  - The database is not in git, so a fresh clone cannot recompute the status (PR #50 noted this).
- **Model:**
  - Specified and tested as software.
  - One walk-forward has been run (PR #23, unmerged), with no evidence of skill.
  - Replicating it is blocked by the SEC timestamp change. The owner must choose between a conversion rule and re-freezing the plan.
- **Nothing has been authorized or claimed:** `execution_authorized = false`; no calibration, backtest or trading; no alpha claim.
- **Prices:** 59 of 129 deals have admitted price history. spread_stress v1 is invalid; v2 is a draft and stopped.
- **Open PRs (25):**
  - #17 Cursor dev environment;
  - #23 walk-forward results;
  - #42 Yahoo smoke test;
  - #45 spread_stress_v2 spec;
  - #49 test fix;
  - #51 and #52 commodity exposure;
  - #54–#71 geo ledger stack and V1 readiness report;
  - #56 replication runner.
- **Open issues:** #47 and #48 (the `NameError: Optional` blocker).
- **Decisions waiting on the owner:**
  - merge or close the PR stacks;
  - a rule for the SEC timestamp change;
  - authorization of the walk-forward;
  - licensed price data for delisted targets (CRSP);
  - a policy for staging market data;
  - historical (as-of-announcement) SIC codes.
- **Spot check in this session's container (Dec 12):** the FRED host is reachable, but no FRED API key is set here. Bare requests to sec.gov returned 403; this was not diagnosed further.

---

## 15. Recurring themes visible in the record

- From research that tells a story to research that can be graded: narrative reports → scorable deal outcomes.
- "Infrastructure validated, data insufficient."
- Time is the hardest variable: valid vs known vs ingested time, date-only vs intraday timestamps, and a data vendor changing its timestamp format.
- Honesty mechanisms: `n/d` instead of guesses, censoring, explicit "NO" flags, and gates that are never lowered.
- Selection and survivorship: which data exists depends on the outcome.
- Many agents, one contract: speed versus review.
- The project's own early output became a test case: weekend prices in the first report led to the calendar gate.

---

## 16. Glossary

### Scoring and statistics

- **NC / AS:** non-consensus and asymmetry scores (1–10) in the contrarian brief.
- **π (pi):** base rate, the share of deals in a sample that broke.
- **ROC AUC:** the probability that a random break is ranked above a random close. 0.5 is random; below 0.5 is worse than random.
- **AP (average precision) / PR AUC:** precision–recall summary, judged against π.
- **Brier score:** mean squared error of the predicted probabilities.
- **Log loss:** penalizes confident wrong predictions.
- **t\*:** a decision threshold chosen by minimizing misclassification cost (FN:FP = 15:1).
- **Censored:** an unresolved deal, excluded from evaluation and never counted as a non-break.
- **Y=0 / Y=1:** closed / broken (terminated or withdrawn).
- **κ (kappa):** agreement between reviewers, corrected for chance.

### Time and data handling

- **Point-in-time / lookahead:** only information knowable at a given moment may be used; using later information is lookahead.
- **Bitemporal:**
  - valid time: when something happened;
  - known_at: when it became public;
  - ingestion time: when the system stored it.
- **Walk-forward (expanding window):** train on everything before a cutoff, test on the next period, then move the cutoff forward.
- **Sampling frame vs corpus vs cohort vs population:**
  - sampling frame: how deals were chosen;
  - corpus: every reviewed deal;
  - cohort: the frozen subset used in an experiment;
  - population: all real deals.
- **Dataset fingerprint / `model_run_id`:** hashes that pin exactly which data, code and settings produced a result.

### Project names and statuses

- **`event_driven_v1`:** the locked strategy.
- **`break_logit_v1`:** the model.
- **`fs_v1`:** the model's feature set.
- **`first_walkforward_v1`:** the frozen first experiment.
- **`spread_stress_v1` / `v2`:** price-based challenger models.
- **`price_reconcile_v2`:** the cross-vendor price tolerance rule (frozen before any live data was seen).
- **MODEL_DATA_STATUS states:** `NO_REAL_LABELS` → `INSUFFICIENT_SAMPLE` → `INSUFFICIENT_POSITIVE_CLASS` → `READY_FOR_EXPERIMENTAL_WALK_FORWARD`. "Ready" means an experiment may be run, not that a model is valid.
- **Proof A / B / C (security identity):**
  - A: an OpenFIGI match;
  - B: the Tiingo name and listing window agree with the SEC target;
  - C: the target's own SEC filing names the ticker within the deal window.
- **Geo statuses:** `VERIFIED_PRIMARY` (an official primary source), `ATTRIBUTED_CLAIM` (a claim attributed to a party), `DISPUTED` (contradicted by another source), `UNCONFIRMED`.

### Deals and filings

- **8-K Items:** 1.01 = agreement signed; 2.01 = deal completed; 1.02 = agreement terminated.
- **Form 25:** delisting notice. **Form 425:** merger communications.
- **Accession number:** SEC filing ID. **acceptanceDateTime:** when SEC accepted the filing.
- **CVR:** contingent value right.
- **VWAP collar:** a stock exchange ratio that floats with the average price.
- **Take-private:** a buyout of a public company.
- **Go-shop:** a window in which the target may seek a better offer.
- **DCM / DCO / SEF:** CFTC-licensed exchange, clearinghouse and swap facility.

### Infrastructure

- **DuckDB / dbt / Dagster:** analytics database, transformation and testing framework, and orchestrator.
- **SCD2 / Data Vault:** versioned-history data modeling patterns.

---

## 17. Source index

- **Claudecode repo** (`ibernard26/Claudecode`, branch `claude/eloquent-pasteur-id8nr1`):
  - `MI_PE_Market_Intelligence_Report.md`;
  - `Asymmetric_PE_MA_Opportunities_Mid2026.md`;
  - `tracker/MI_PE_Tracker.md`;
  - `memos/Weekly_Memo_2026-06-22.md`;
  - `outputs/daily-brief-2026-06-24.md`;
  - `automation/daily_tracker_loop.md`;
  - `outputs/quant_arb_chatgpt_prompt.md`;
  - `outputs/gemini_data_architecture_prompt.md`;
  - `MI_PE_Dashboard.html`;
  - `CLAUDE.md`;
  - branch `feat/prediction-market-infrastructure-intel` (`Prediction_Market_Infrastructure_Intel.md`);
  - Claudecode PRs #1–#3.
- **Research repo** (`ibernard26/MARKET-PE-INTELLIGENCE-RESEARCH`):
  - `README.md`;
  - `pe-tracker/STRATEGY.md`;
  - `outputs/Claude_Report_to_ChatGPT_2026-09-27.md`;
  - `outputs/Deal_Research_2026Q3.md`;
  - `memos/JPM_Research_Intake_2026-10-09.md`;
  - docs in `pe-tracker/docs/`:
    - `FIRST_WALKFORWARD_EXPERIMENT_V1.md`;
    - `DEFERRED_RESOLUTION_LOOP_COMPLETE.md`;
    - `SPREAD_STRESS_V1_POSTMORTEM.md`;
    - `HISTORICAL_PRICE_AVAILABILITY_BIAS_AUDIT.md`;
    - `SAMPLING_FRAME.md`;
    - `CPP_QUANT_CORE_CRITERIA.md`;
    - `GEOPOLITICAL_INTELLIGENCE_PLAN.md`;
  - `pe-tracker/data/sec_deal_manifest.json` (129 deals).
- **Unmerged branches:**
  - PR #23 results: `pe-tracker/data/experiments/first_walkforward_v1/RESULTS.md` and `results.json`;
  - PR #54: `pe-tracker/docs/V1_READINESS_REPORT.md`;
  - PR #71 tip: `pe-tracker/data/geopolitical/evidence_ledger.jsonl` (329 lines).
- **Research repo PRs #1–#71 and issues #47/#48:** descriptions, merge times, and CI check runs.
- **Scheduled-task record:** "MI-PE · Data Pipeline Daily" (created Sep 23; last run Dec 11).
