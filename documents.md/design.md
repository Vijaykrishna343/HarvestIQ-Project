HarvestIQ — Phase 1 Design Document
Client: Sri Lakshmi Chilli Traders, Guntur
Project: Dry Chilli Trading Analytics
Release: 1.0.0
Design version: 0.1 (draft for client approval)
Prepared: 24 December 2026
Status: Pending written client approval
Requirements baseline: LogicVeda BRD LV/DEL/BRD/2026-251 v1.0; public market data delivery note LV/DEL/NOTE/2026-151 v1.0
This document is a proposed implementation design, not evidence of client approval. Work beyond the first data slice remains paused until written approval or written authorization is recorded.

1. Purpose and scope
Build a reproducible, checked view of Sri Lakshmi Chilli Traders' dry-chilli purchases, sales and cold-storage lots for 1 December 2025 through 30 November 2026, and compare client prices with public Guntur APMC market prices for matching dates and varieties/grades where an approved mapping permits.

Release 1.0 includes ingestion of all twelve monthly ledger exports, row-level accounting and validation, public market prices and arrivals, documented clean tables and measures, lot-level cold-storage analysis, a Streamlit dashboard, a findings report (maximum six pages), and a data-quality note.

Forecasting is excluded from Release 1.0 and belongs to Release 2.0. Export documentation is out of scope because it is not present in the supplied files. Cold-storage rent invoices are out of scope; the BRD specifies a standard rent rule instead.
2. Data flow
Input files
Twelve monthly CSV ledger exports (December 2025–November 2026) in SLCT_ledger_Dec25_Nov26.zip, plus the client's report formats; public daily dry-chilli prices (minimum, maximum and modal) and arrivals for Guntur APMC from Agmarknet, with source/download metadata and coverage/missing-day records.
Cleaning steps
Preserve all received files unchanged; ingest each month with source-file and row provenance; standardize dates, transaction types, variety/grade/stalk labels and units using documented rules; normalize rates and quantities; validate every column and business rule; set exact duplicates, test rows and invalid/unresolved rows aside with explicit reasons; reconcile every source row.
Output tables
Write immutable raw snapshots and validated/rejected Parquet outputs; use DuckDB SQL to build documented facts and dimensions for purchases, sales, cold-storage lots, coded farmers and buyers, varieties, calendar and daily public market data; publish single-definition measure views for market comparison, payment timing, margins and storage economics.
3. Inputs and source handling
3.1 Client ledger
The supplied archive contains twelve monthly CSVs, from SLCT_ledger_2025_12.csv through SLCT_ledger_2026_11.csv. Metadata inspection found 4,350 data rows and the same 18 columns in every monthly file:

TXN_NO, TXN_DATE, TYPE, PARTY_CODE, PARTY_NAME, MOBILE, VILLAGE, VARIETY, GRADE, QTY, UNIT, RATE, AMOUNT, MARKET, PAY_DATE, REMARKS, COLD_STORAGE, STALK.

The initial archive inventory produced the following row counts (these are source-file counts, not accepted/cleaned counts):
Month file	Rows
December 2025	379
January 2026	526
February 2026	626
March 2026	575
April 2026	605
May 2026	501
June 2026	347
July 2026	213
August 2026	124
September 2026	86
October 2026	115
November 2026	253
Total	4,350
A preliminary full-row duplicate check across the supplied data identified 53 exact duplicate rows. This is an initial profiling result only; the coded pipeline must re-check duplicates on every run, list the affected source rows and assign the required set-aside disposition.

The BRD's first-look description notes mixed date formats; transaction synonyms; aliases in variety and grade; Bag/Qtl/Kg quantities; and rates that may be per kg or per quintal. A metadata-only profile also found these distinct observed values (case/spelling retained as received):
- TYPE: Purchase, PUR, Kharidu, Ammakam, SALE, Sale.
- UNIT: Bag, Qtl, Kg.
- VARIETY: TEJA, Teja, Teja (S17), S17, Sannam, Sannam 334, S4, 334, 341, 341 Byadgi, Byadgi type, Kaddi.
- GRADE: Best, Super, Fancy, A, B, C, Medium, Avg, Seconds, Tallu, Discoloured.
- STALK: Stemless, SL, With stalk, with, and blank.
- COLD_STORAGE: Y, named storage/lot references such as Sri Venkateswara CS and CS-2, and blank.
- MARKET: Guntur yard, Guntur APMC, Guntur, Farm gate, Direct, Cold storage sale, Export, and blank.
These are observed source values, not approved canonical mappings. The final mapping and treatment of every field will be recorded in a data dictionary and decision log. In particular, do not collapse 341/Byadgi or other variety aliases without the required decision.

Privacy: Raw client files are confidential and must never be committed to Git or included in build artifacts, logs, screenshots, dashboard exports or reports. Names and mobile numbers must not appear outside raw source storage. Outputs identify farmers and buyers only through stable pseudonymous codes. Do not log raw row contents. Village-level reporting must be aggregated to avoid exposing individuals.
3.2 Public market data
The BRD requires daily dry-chilli modal price and arrivals for Guntur APMC over the same twelve months. The LogicVeda delivery note asks the team to collect minimum, maximum and modal prices in Rs/quintal as well as arrivals. The note identifies three acquisition routes:
- CEDA Agri Market Data — a cleaned Agmarknet copy with downloadable files by commodity, state and period; updates monthly, so recent weeks may be missing; credit CEDA and document its README/cleaning.
- Agmarknet portal — original reports by commodity, market and date range; useful for recent weeks and checking a number against the original.
- data.gov.in, “Variety-wise Daily Market Prices Data of Commodity” — a secondary check; the current-day dataset may hold only recent days and an API may not be available for every resource.
Use one main source for the year and the others only to fill gaps or check. Preserve every download exactly as received; do not open and re-save public data in a spreadsheet. Store download date, source/dataset/report identification, original filename, checksum, period, filters, market-name mapping and import status. Record which source each day came from, and list missing days for Guntur. Do not fill missing observations silently. If a previous trading day's quote is used for comparison, flag the method and count its use.

Validate one row per market/variety/day, positive prices, and minimum <= modal <= maximum. Preserve and verify arrival units (which may vary by source). Public data must never be edited by hand.
4. Proposed architecture
1. Raw zone: read-only original monthly client CSVs and downloaded market files, plus source manifest and SHA-256 checksums. Raw files stay in controlled local storage and are excluded from version control.
2. Ingestion/staging: Python 3.11+ with Pandas or Polars; attach source filename, source row number, ingestion run ID and stable internal row key.
3. Validation: Pandera or Great Expectations schemas plus explicit business-rule checks. Every column is checked on every run. Row-level exceptions are recorded and assigned a disposition. Validation failure must stop the run with a clear message as required by BRD R3; the run should preserve safe validation/reconciliation evidence before exiting non-zero, rather than silently continuing to publish analytics.
4. Storage/query: Parquet datasets queried with DuckDB. SQL transformations are version-controlled and documented.
5. Analytics: canonical measure definitions in documented SQL views/models, with automated tests for each measure.
6. Presentation: Streamlit dashboard designed for partner mobile use and ordinary laptops.
7. Reproducibility: Docker environment and GitHub Actions tests. One documented command rebuilds outputs from the received client inputs and preserved public downloads.
5. Proposed analytical model and tables
Table / view	Grain and key contents	Purpose
stg_ledger_rows	One row per source row; source file, source row number, original fields	Traceability; raw values restricted
row_validation_results	One row per source row/check; check ID, result, reason	Audit of every validation
row_disposition	One row per source row; loaded/corrected/set-aside, reason, corrected-field list	Complete reconciliation
fact_purchases	One row per accepted purchase; transaction/date, farmer code, variety, grade, normalized quantity/rate/value, stalk, storage reference	Purchase analytics
fact_sales	One row per accepted sale; transaction/date, buyer code, variety, grade, normalized quantity/rate/value, stalk, lot allocation	Sales and lot realization
fact_storage_lots	One row per cold-storage lot; lot reference, variety, source purchase, in/out quantity, dates	Lot holding economics
dim_party	Party code and permitted party type only; no name/mobile	Pseudonymous farmer/buyer dimension
dim_variety	Canonical variety, observed aliases, approved mapping	Consistent variety comparisons
dim_grade_stalk	Grade and stalk categories/mappings	Benchmark selection and price adjustment
dim_date	Calendar date, month, week and year attributes	Time analysis
fact_market_daily	Market/date/commodity/variety; min/max/modal price, arrivals, units, source metadata	Public benchmark and arrivals
mart_purchase_market	Purchase joined to same-day benchmark and selected benchmark type	Paid-versus-market analysis
mart_storage_lot_result	Lot-level buying value, holding period/costs, sale or closing valuation, counterfactual and result	Cold-storage return analysis
mart_monthly_metrics	Month/variety/grade measures	Dashboard and report
Final column types, primary keys, constraints and join cardinalities will be confirmed after profiling and client answers. Farmer/buyer names and mobile numbers are excluded from all non-raw tables and outputs.
6. Standardization and business rules
The following rules are stated in BRD v1.0 and are the current requirements baseline. They will be implemented as explicit, tested transformations, not ad hoc edits:
1. Quantity unit: canonical unit is quintal (qtl). One bag = 40 kg = 0.4 qtl; kg converts to qtl by dividing by 100; qtl remains qtl.
2. Rate unit: rate below Rs 1,000 is per kg; otherwise per quintal. Convert per-kg rates to Rs/qtl by multiplying by 100. Preserve original rate and inferred unit alongside normalized rate.
3. Market benchmark by grade: Best -> Guntur maximum; Medium -> Guntur modal; Tallu -> Guntur minimum. Whether Tallu sales to masala companies should be benchmarked remains an explicit BRD open point.
4. Stalk adjustment: Stemless chilli is about 8% more valuable than with-stalk chilli; compare its rate with the market price plus 8%. Precise application and rounding should be recorded in the calculation specification.
5. Holding cost: rent = Rs 180 per bag per season (up to 9 months); weight loss = 1% per month; interest = 12% per annum on buying value. Do not invent a simple-versus-compounded convention or partial-month rounding rule; resolve these where the BRD is silent.
6. Sales-to-lot allocation: use the written lot reference where present; otherwise allocate to the oldest stock of the same variety (FIFO). Storage name without lot code is an explicit open point and must not be guessed.
7. Farmer/buyer identity: map parties to stable codes in all analytical outputs. Names and phone numbers remain restricted to raw source storage only.
Observed aliases and uncertain labels are not silently collapsed. Proposed canonical mappings will list observed value, proposed target, affected row count, rule and decision/approval reference. The BRD's open point for variety 341 must be resolved before its market benchmark is assigned.
7. Measures and definitions
All measures will be defined once in documented SQL and reused by dashboard, report and exports. The formulas below are proposed definitions; items marked for confirmation must not be treated as settled client rules.
Measure	Definition
Purchase quantity (qtl)	Sum of normalized accepted purchase quantities.
Sales quantity (qtl)	Sum of normalized accepted sale quantities.
Purchase value (Rs)	Accepted purchase quantity (qtl) × normalized purchase rate (Rs/qtl), aggregated and reconciled against source AMOUNT under an agreed tolerance.
Selling value (Rs)	Accepted sale quantity (qtl) × normalized sale rate (Rs/qtl), aggregated and reconciled against source AMOUNT under an agreed tolerance.
Purchase price vs market	Normalized purchase rate minus same-day mapped Guntur benchmark, with grade/stalk treatment applied; also show percentage difference.
Gross margin on sales (Rs/qtl)	Sale rate less average buying rate for the same variety that month, as specified in BRD R13.
Gross margin (Rs)	Gross margin (Rs/qtl) × matched sale quantity (qtl); show the matching method.
Purchase payment delay	Purchase PAY_DATE minus purchase TXN_DATE, in calendar days; missing/invalid dates reported separately.
Sale receipt delay	Receipt date minus sale TXN_DATE; confirm whether PAY_DATE represents receipts for sale rows.
Lot holding duration	Sale/valuation date minus lot entry date, reported in days and months under a documented convention.
Lot rent	Rs 180 × applicable bag count for the season, following the BRD's up-to-nine-month rule; treatment beyond that needs confirmation.
Lot weight loss	1% per month. Simple/compound treatment and partial-month convention require a decision; show input quantity, calculated loss and resulting saleable quantity.
Lot interest	Buying value × 12% × holding time in years; day-count convention to be documented.
Lot net result	Sale value (or approved closing valuation for open lots) less buying value and the applicable rent, interest and weight-loss cost. The exact weight-loss valuation treatment must be agreed/documented.
Storage counterfactual	Compare actual lot outcome with selling on purchase day at the corresponding yard price, as required by BRD R17.
Open stock valuation	Latest available mapped Guntur yard price, if approved; BRD R18 is priority S.
A lot result must expose its components and allocation lineage. Do not label storage profitable merely by comparing sale and purchase prices while omitting rent, weight loss and interest.
8. Validation, exceptions and reconciliation
8.1 File and row accounting
- Assert that the expected twelve monthly files exist and cover December 2025–November 2026.
- Record per-file byte size, checksum, row count, parsed count and ingestion status.
- Assign every source row exactly one disposition: loaded unchanged, loaded with documented correction, or set aside with reason.
- Reconciliation invariant per month and overall: source data rows = loaded unchanged + loaded with correction + set aside. A corrected row is counted once, not in both loaded categories.
- Exact duplicates and test rows are set aside and listed, with trace-back identifiers but no personal data in reports/logs.
- Never discard malformed rows without a disposition and reason.
8.2 Column and business checks (run every time)
- Required headers and expected schema; missing or unexpected columns.
- Transaction number presence and uniqueness rules; date parseability and period plausibility.
- Transaction type maps to purchase or sale; unknown values are explicit exceptions.
- Quantity is numeric and positive; unit is recognized; canonical conversion is valid.
- Rate is numeric and positive; rate-unit inference follows the BRD threshold; normalized rate is valid.
- Amount is numeric/non-negative and reconciles with normalized quantity × rate within a client-approved tolerance.
- Variety, grade and stalk values map to approved canonical values or remain unresolved; no silent mapping.
- Party code is present or a deterministic, privacy-safe pseudonymous code is generated under an approved rule; no direct identifiers in outputs.
- Payment date is valid and not earlier than transaction date unless explicitly explained.
- Cold-storage references and lot quantities reconcile; no unexplained negative balance.
- Market rows are unique by market/date/commodity/variety; prices are positive and minimum <= modal <= maximum; arrival is numeric/non-negative with source unit preserved.
- Each comparison uses compatible date, variety/grade, stalk treatment and units. Missing benchmark is surfaced, not silently imputed.
8.3 Failure and exception policy
BRD R3 says a failed check stops the run with a clear message. The pipeline will therefore record the failed check and safe reconciliation evidence, then exit non-zero and block publication of downstream analytical outputs until the issue is resolved or an approved disposition is applied. This preserves R2's requirement that every row be accounted for without silently treating failed data as accepted. The exact operational distinction between row-level quarantine and run-stopping checks should be confirmed with LogicVeda/client during design approval.
9. Dashboard and report
Streamlit dashboard
Audience: two partners, accountant and godown/cold-storage in-charge. Phone usability is required; the BRD target is opening in under five seconds on an ordinary laptop. Measure and report the load time rather than assuming it is met.

Proposed views:
- Executive year summary and monthly purchase/sales trends.
- Purchase rates versus same-day Guntur benchmark by variety, grade and stalk category.
- Gross margin by month and variety.
- Payment and receipt delays.
- Cold-storage lot drill-down: bags/quantity, holding duration, rent, weight loss, interest, sale/closing value and net result versus sell-on-purchase-day counterfactual.
- Data quality/reconciliation summary for the accountant.
Use only pseudonymous party codes or appropriately aggregated village-level data. No farmer names or phone numbers.
Findings report
Maximum six pages. Every finding must trace to a named table/view and calculation. State data coverage, limitations, missing market days, mapping decisions and assumptions. Do not claim causal conclusions from descriptive data.
Data quality note
List every issue, validation rule, affected row count, correction or set-aside treatment, monthly reconciliation, market source/download date, market-name/variety mappings, unit conversions and missing market days.
10. Reproducibility, security and repository practice
- Python 3.11+; DuckDB over Parquet; Pandas or Polars; Pandera or Great Expectations; Streamlit; Docker; GitHub Actions.
- One command rebuilds all outputs from unchanged source files and preserved public downloads.
- Same inputs and code must produce the same analytical tables and reconciled row counts on repeated clean-machine runs.
- Automated tests run on every pull request, including tests for each validation rule and each measure.
- Work through reviewed pull requests; maintain a decision log.
- Keep raw CSVs, public raw downloads when large, secrets and personally identifiable information out of Git. Add ignore rules before any data is copied into the repository.
- Use environment variables/secrets for credentials; no secrets in code or logs.
- Store farmer and buyer codes only in outputs. Ensure screenshots, logs, reports, dashboard and demo contain no names or mobile numbers.
11. First data slice and approval gate
The BRD timeline calls for a first working slice by Day 10: all twelve files loaded with counts reconciled, and one month of public prices joined. This is a controlled first slice, not permission to proceed with the full build.

Submit this design for written approval before implementing the first slice. After approval/authorization, implement the smallest end-to-end slice using all twelve file row counts plus one month of public market data, and present the reconciliation and one benchmark join for review. Do not expand beyond the approved slice until written approval/authorization is recorded.
12. Open questions for client decision
The BRD explicitly lists these open points:
1. Storage name without lot code: how should such lots be identified and matched to sales? Assigned in the BRD to the godown/cold-storage in-charge; due before loading.
2. Variety 341: should it be compared with Guntur “Byadgi” price or “Other”? Assigned to the partner; BRD Day 5.
3. Tallu sold to masala companies: should these sales be compared with market prices at all? If yes, which benchmark rule? Assigned to the senior partner; BRD Day 7.
Additional calculation/interface points proposed for confirmation:
4. Does PAY_DATE on sale rows represent the date cash was received, and is it populated consistently?
5. Should a source AMOUNT mismatch be corrected from quantity × normalized rate, or set aside for review? What tolerance is acceptable?
6. For weight loss, is 1% per month simple or compounded, and how should partial months be rounded?
7. What day-count/month convention should be used for holding duration and 12% annual interest?
8. For lots held beyond nine months, is rent capped at one season or charged again?
9. For the Stemless adjustment, should the 8% uplift apply to all grade benchmark types, and how should rounding be handled?
10. Which public-data variety/grade should be selected when Agmarknet reports multiple varieties for a market/day, and what exact Agmarknet market label should represent Guntur APMC?
Questions 4–10 are proposed clarifications, not claims that the client has already agreed to new rules.
13. Approval and change record
Item	Status / record
Design drafted	24 December 2026
Submitted to client	Pending
Submission channel	Team Workspace; client contact: Sravani Koneru
Client written approval	Pending
Approval date / evidence	Pending
First-slice authorization	Pending
Permission to proceed beyond first slice	No — blocked pending written approval/OK
Changes requested by the client will be logged with impact, effort and risk; the BRD states one Week 2 change request should receive a response within two working days. Friday status notes are due by 6 pm and must state completed work, next work, blockers and pending client questions.
14. References
- LogicVeda Technologies, Business Requirements Document — Dry Chilli Trading Analytics for Sri Lakshmi Chilli Traders, Guntur, LV/DEL/BRD/2026-251, v1.0.
- LogicVeda Technologies, Getting the Public Market Data — Prices and Arrivals from Agmarknet, for Release 1.0, LV/DEL/NOTE/2026-151, v1.0.
- SriLakshmiChilli_report_formats.pdf (supplied cold-storage stock sheet format).
