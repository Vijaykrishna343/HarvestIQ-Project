# HarvestIQ — Phase 1 Design Document

**Client:** Sri Lakshmi Chilli Traders, Guntur  
**Project:** Dry Chilli Trading Analytics  
**Release:** 1.0.0  
**Design version:** 0.4 (revised after client design review on 28 December 2026; approval pending)  
**Prepared:** 24 December 2026  
**Status:** Revised 28 December 2026 after client review. D-001–D-005 and D-010 are confirmed; D-006–D-009 and D-011–D-017 remain provisional; D-018 is open. Formal design approval remains pending.  
**Requirements baseline:** LogicVeda BRD LV/DEL/BRD/2026-251 v1.0; public market data delivery note LV/DEL/NOTE/2026-151 v1.0

> This document is a proposed implementation design, not evidence of client approval. The first data slice is limited to its authorized scope; work beyond it remains paused until written design approval or explicit written authorization is recorded.

## 1. Purpose and scope

Build a reproducible, checked view of Sri Lakshmi Chilli Traders' dry-chilli purchases, sales and cold-storage lots for **1 December 2025 through 30 November 2026**, and compare client prices with public Guntur APMC market prices for matching dates and varieties/grades where an approved mapping permits.

Release 1.0 includes ingestion of all twelve monthly ledger exports, row-level accounting and validation, public market prices and arrivals, documented clean tables and measures, lot-level cold-storage analysis, a Streamlit dashboard, a findings report (maximum six pages), and a data-quality note.

Forecasting is excluded from Release 1.0 and belongs to Release 2.0. Export documentation is out of scope because it is not present in the supplied files. Cold-storage rent invoices are out of scope; the BRD specifies a standard rent rule instead.

## 2. Data flow

### Input files

Twelve monthly CSV ledger exports (December 2025–November 2026) in `SLCT_ledger_Dec25_Nov26.zip`, plus the client's report formats; public daily dry-chilli prices (minimum, maximum and modal) and arrivals for Guntur APMC from Agmarknet, with source/download metadata and coverage/missing-day records.

### Cleaning steps

Preserve all received files unchanged; ingest each month with source-file and row provenance; standardize dates, transaction types, variety/grade/stalk labels and units using documented rules; normalize rates and quantities; validate every column and business rule; set exact duplicates, test rows and invalid/unresolved rows aside with explicit reasons; reconcile every source row.

### Output tables

Write immutable raw snapshots and validated/rejected Parquet outputs; use DuckDB SQL to build documented facts and dimensions for purchases, sales, cold-storage lots, coded farmers and buyers, varieties, calendar and daily public market data; publish single-definition measure views for market comparison, payment timing, margins and storage economics.

## 3. Inputs and source handling

### 3.1 Client ledger

The supplied archive contains twelve monthly CSVs, from `SLCT_ledger_2025_12.csv` through `SLCT_ledger_2026_11.csv`. Metadata inspection found **4,350 data rows** and the same 18 columns in every monthly file:

`TXN_NO, TXN_DATE, TYPE, PARTY_CODE, PARTY_NAME, MOBILE, VILLAGE, VARIETY, GRADE, QTY, UNIT, RATE, AMOUNT, MARKET, PAY_DATE, REMARKS, COLD_STORAGE, STALK`.

The initial archive inventory produced the following row counts (these are source-file counts, not accepted/cleaned counts):

| Month file | Rows |
|---|---:|
| December 2025 | 379 |
| January 2026 | 526 |
| February 2026 | 626 |
| March 2026 | 575 |
| April 2026 | 605 |
| May 2026 | 501 |
| June 2026 | 347 |
| July 2026 | 213 |
| August 2026 | 124 |
| September 2026 | 86 |
| October 2026 | 115 |
| November 2026 | 253 |
| **Total** | **4,350** |

A preliminary full-row duplicate check across the supplied data identified 53 exact duplicate rows. This is an initial profiling result only; the coded pipeline must re-check duplicates on every run, list the affected source rows and assign the required set-aside disposition.

The BRD's first-look description notes mixed date formats; transaction synonyms; aliases in variety and grade; Bag/Qtl/Kg quantities; and rates that may be per kg or per quintal. A metadata-only profile also found these distinct observed values (case/spelling retained as received):

- `TYPE`: Purchase, PUR, Kharidu, Ammakam, SALE, Sale.
- `UNIT`: Bag, Qtl, Kg.
- `VARIETY`: TEJA, Teja, Teja (S17), S17, Sannam, Sannam 334, S4, 334, 341, 341 Byadgi, Byadgi type, Kaddi.
- `GRADE`: Best, Super, Fancy, A, B, C, Medium, Avg, Seconds, Tallu, Discoloured.
- `STALK`: Stemless, SL, With stalk, with, and blank.
- `COLD_STORAGE`: Y, named storage/lot references such as Sri Venkateswara CS and CS-2, and blank.
- `MARKET`: Guntur yard, Guntur APMC, Guntur, Farm gate, Direct, Cold storage sale, Export, and blank.

These are observed source values, not approved canonical mappings. The final mapping and treatment of every field will be recorded in a data dictionary and decision log. In particular, do not collapse `341`/`Byadgi` or other variety aliases without the required decision.

**Privacy:** Raw client files are confidential and must never be committed to Git or included in build artifacts, logs, screenshots, dashboard exports or reports. Names and mobile numbers must not appear outside raw source storage. Outputs identify farmers and buyers only through stable pseudonymous codes. Do not log raw row contents. Village-level reporting must be aggregated to avoid exposing individuals.

### 3.2 Public market data

The BRD requires daily dry-chilli **modal price and arrivals** for Guntur APMC over the same twelve months. The LogicVeda delivery note asks the team to collect minimum, maximum and modal prices in Rs/quintal as well as arrivals. The note identifies three acquisition routes:

- **CEDA Agri Market Data** — a cleaned Agmarknet copy with downloadable files by commodity, state and period; updates monthly, so recent weeks may be missing; credit CEDA and document its README/cleaning.
- **Agmarknet portal** — original reports by commodity, market and date range; useful for recent weeks and checking a number against the original.
- **data.gov.in, “Variety-wise Daily Market Prices Data of Commodity”** — a secondary check; the current-day dataset may hold only recent days and an API may not be available for every resource.

Use one main source for the year and the others only to fill gaps or check. Preserve every download exactly as received; do not open and re-save public data in a spreadsheet. Store download date, source/dataset/report identification, original filename, checksum, period, filters, market-name mapping and import status. Record which source each day came from, and list missing days for Guntur. Do not fill missing observations silently. If a previous trading day's quote is used for comparison, flag the method and count its use.

Validate one row per market/variety/day, positive prices, and `minimum <= modal <= maximum`. Preserve and verify arrival units (which may vary by source). Public data must never be edited by hand.

## 4. Proposed architecture

1. **Raw zone:** read-only original monthly client CSVs and downloaded market files, plus source manifest and SHA-256 checksums. Raw files stay in controlled local storage and are excluded from version control.
2. **Ingestion/staging:** Python 3.11+ with Pandas or Polars; attach source filename, source row number, ingestion run ID and stable internal row key.
3. **Validation:** Pandera or Great Expectations schemas plus explicit business-rule checks. Every column is checked on every run. Row-level exceptions are recorded and assigned a disposition. Validation failure must stop the run with a clear message as required by BRD R3; the run should preserve safe validation/reconciliation evidence before exiting non-zero, rather than silently continuing to publish analytics.
4. **Storage/query:** Parquet datasets queried with DuckDB. SQL transformations are version-controlled and documented.
5. **Analytics:** canonical measure definitions in documented SQL views/models, with automated tests for each measure.
6. **Presentation:** Streamlit dashboard designed for partner mobile use and ordinary laptops.
7. **Reproducibility:** Docker environment and GitHub Actions tests. One documented command rebuilds outputs from the received client inputs and preserved public downloads.

## 5. Proposed analytical model and tables

| Table / view | Grain and key contents | Purpose |
|---|---|---|
| `stg_ledger_rows` | One row per source row; source file, source row number, original fields | Traceability; raw values restricted |
| `row_validation_results` | One row per source row/check; check ID, result, reason | Audit of every validation |
| `row_disposition` | One row per source row; loaded/corrected/set-aside, reason, corrected-field list | Complete reconciliation |
| `fact_purchases` | One row per accepted purchase; transaction/date, farmer code, variety, grade, normalized quantity/rate/value, stalk, storage reference | Purchase analytics |
| `fact_sales` | One row per accepted sale; transaction/date, buyer code, variety, grade, normalized quantity/rate/value, stalk, lot allocation | Sales and lot realization |
| `fact_storage_lots` | One row per cold-storage lot; lot reference, variety, source purchase, in/out quantity, dates | Lot holding economics |
| `dim_party` | Party code and permitted party type only; no name/mobile | Pseudonymous farmer/buyer dimension |
| `dim_variety` | Canonical variety, observed aliases, approved mapping | Consistent variety comparisons |
| `dim_grade_stalk` | Grade and stalk categories/mappings | Benchmark selection and price adjustment |
| `dim_date` | Calendar date, month, week and year attributes | Time analysis |
| `fact_market_daily` | Market/date/commodity/variety; min/max/modal price, arrivals, units, source metadata | Public benchmark and arrivals |
| `mart_purchase_market` | Purchase joined to same-day benchmark and selected benchmark type | Paid-versus-market analysis |
| `mart_storage_lot_result` | Lot-level buying value, holding period/costs, sale or closing valuation, counterfactual and result | Cold-storage return analysis |
| `mart_monthly_metrics` | Month/variety/grade measures | Dashboard and report |

Final column types, primary keys, constraints and join cardinalities will be confirmed after profiling and client answers. Farmer/buyer names and mobile numbers are excluded from all non-raw tables and outputs.

## 6. Standardization and business rules

The following rules are stated in BRD v1.0 and are the current requirements baseline. They will be implemented as explicit, tested transformations, not ad hoc edits:

1. **Quantity unit:** canonical unit is quintal (qtl). One bag = 40 kg = 0.4 qtl; kg converts to qtl by dividing by 100; qtl remains qtl.
2. **Rate unit:** rate below Rs 1,000 is per kg; otherwise per quintal. Convert per-kg rates to Rs/qtl by multiplying by 100. Preserve original rate and inferred unit alongside normalized rate.
3. **Market benchmark by grade:** Best -> Guntur maximum; Medium -> Guntur modal; Tallu -> Guntur minimum, including sales to masala companies (client-confirmed 24 Dec 2026). Variety 341 uses Guntur “Byadgi” where published; otherwise “Other” (client-confirmed 24 Dec 2026).
4. **Stalk adjustment:** Stemless chilli is about 8% more valuable than with-stalk chilli; provisional calculation applies an 8% uplift to the selected grade benchmark and rounds to two decimal places. This remains a client-unconfirmed working assumption.
5. **Holding cost:** rent = Rs 180 per bag per season (up to 9 months); weight loss = 1% per month; interest = 12% per annum on buying value. Provisional conventions are documented in Section 12: compounded monthly weight loss prorated by holding days / 30; simple interest using actual holding days / 365; one rent charge capped at nine months. These three conventions remain unconfirmed by the client.
6. **Sales-to-lot allocation:** use the written lot reference where present; otherwise match by storage name and variety to the oldest stock (FIFO), as confirmed by the client on 24 Dec 2026. Flag ambiguous candidate matches rather than guessing.
7. **Farmer/buyer identity:** map parties to stable codes in all analytical outputs. Names and phone numbers remain restricted to raw source storage only.

Observed aliases and uncertain labels are not silently collapsed. Proposed canonical mappings will list observed value, proposed target, affected row count, rule and decision/approval reference. For variety 341, use Byadgi where published, otherwise Other. For other varieties, document exact source labels and flag unresolved comparisons where multiple candidates remain plausible; do not average or silently select a benchmark. Both approaches were accepted by the client on 24 Dec 2026.

## 7. Measures and definitions

All measures will be defined once in documented SQL and reused by dashboard, report and exports. The formulas below are proposed definitions; items marked for confirmation must not be treated as settled client rules.

| Measure | Definition |
|---|---|
| Purchase quantity (qtl) | Sum of normalized accepted purchase quantities. |
| Sales quantity (qtl) | Sum of normalized accepted sale quantities. |
| Purchase value (Rs) | Accepted purchase quantity (qtl) × normalized purchase rate (Rs/qtl), aggregated and reconciled against source `AMOUNT`; flag an absolute difference greater than ₹1.00 per transaction. Preserve source `AMOUNT`; do not reject a transaction solely due to this difference (client-confirmed tolerance). |
| Selling value (Rs) | Accepted sale quantity (qtl) × normalized sale rate (Rs/qtl), aggregated and reconciled against source `AMOUNT`; flag an absolute difference greater than ₹1.00 per transaction. Preserve source `AMOUNT`; do not reject a transaction solely due to this difference (client-confirmed tolerance). |
| Purchase price vs market | Normalized purchase rate minus same-day mapped Guntur benchmark, with grade/stalk treatment applied; also show percentage difference. |
| Gross margin on sales (Rs/qtl) | Sale rate less average buying rate for the same variety that month, as specified in BRD R13. |
| Gross margin (Rs) | Gross margin (Rs/qtl) × matched sale quantity (qtl); show the matching method. |
| Purchase payment delay | Purchase `PAY_DATE` minus purchase `TXN_DATE`, in calendar days; missing/invalid dates reported separately. |
| Sale receipt delay | Sale `PAY_DATE` minus sale `TXN_DATE` in calendar days; client confirmed `PAY_DATE` is the receipt date. Missing/invalid dates mean unavailable; do not impute. |
| Lot holding duration | Sale/valuation date minus lot entry date, reported in days and months under a documented convention. |
| Lot rent | Rs 180 × applicable bag count for one season, provisionally capped at nine months with no second seasonal charge; this remains unconfirmed by the client. |
| Lot weight loss | Provisional assumption: 1% compounded monthly, prorated by actual holding days / 30; remaining weight factor = `0.99 ** (holding_days / 30)`. This remains unconfirmed by the client. |
| Lot interest | Provisional assumption: simple interest = buying value × 0.12 × actual holding days / 365. This remains unconfirmed by the client. |
| Lot net result | Sale value (or approved closing valuation for open lots) less buying value and the applicable rent, interest and weight-loss cost. The exact weight-loss valuation treatment must be agreed/documented. |
| Storage counterfactual | Compare actual lot outcome with selling on purchase day at the corresponding yard price, as required by BRD R17. |
| Open stock valuation | Latest available mapped Guntur yard price, if approved; BRD R18 is priority S. |

A lot result must expose its components and allocation lineage. Do not label storage profitable merely by comparing sale and purchase prices while omitting rent, weight loss and interest.

### 7.1 Per-lot current-value comparison (revised 28 December 2026)

For each open lot, show separate lines for:

- Current gross benchmark value = original lot quantity (qtl) × applicable Guntur benchmark on the reporting cut-off date.
- Physical weight loss = original quantity − estimated remaining quantity.
- Estimated monetary weight-loss cost = lost quantity (qtl) × original normalized purchase rate (₹/qtl), under provisional D-014.
- Cold-storage rent = applicable bags × ₹180, one seasonal charge per lot, capped at one season of up to nine months, under provisional D-008.
- Interest = buying value × 0.12 × actual holding days / 365, under provisional D-007.
- Net current value after holding costs = current gross benchmark value − estimated monetary weight-loss cost − rent − interest.
- Net holding outcome = net current value after holding costs − original buying value.

Remaining quantity and physical loss use provisional D-006: `remaining_quantity_qtl = original_quantity_qtl * 0.99 ** (holding_days / 30)`. Do not deduct weight loss twice. The gross benchmark value above is based on original quantity; the monetary value of the lost quantity is deducted once using D-014. Show all inputs, valuation date, benchmark source/mapping, formula and D-IDs per lot. For sold lots, show actual sale proceeds and itemized holding costs separately. Keep the purchase-day sell-now counterfactual distinct from current valuation.

### 7.2 White-patch lots — open client decision D-018

The BRD says staff inspect white patches visually but does not define a grade mapping, benchmark, price discount/premium or rejection rule. Preserve any white-patch indicator separately. Do not invent a grade or price adjustment. If the recorded ledger grade is Tallu, apply confirmed D-003 (Guntur minimum price); otherwise use only an explicitly approved grade mapping, and mark the comparison unresolved if none exists. This proposed handling is open for client direction and is not a confirmed pricing rule.


## 8. Validation, exceptions and reconciliation

### 8.1 File and row accounting

- Assert that the expected twelve monthly files exist and cover December 2025–November 2026.
- Record per-file byte size, checksum, row count, parsed count and ingestion status.
- Assign every source row exactly one disposition: loaded unchanged, loaded with documented correction, or set aside with reason.
- Reconciliation invariant per month and overall: `source data rows = loaded unchanged + loaded with correction + set aside`. A corrected row is counted once, not in both loaded categories.
- Exact duplicates and test rows are set aside and listed, with trace-back identifiers but no personal data in reports/logs.
- Never discard malformed rows without a disposition and reason.

### 8.2 Column and business checks (run every time)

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

### 8.3 Failure and exception policy

BRD R3 says a failed check stops the run with a clear message. The pipeline will therefore record the failed check and safe reconciliation evidence, then exit non-zero and block publication of downstream analytical outputs until the issue is resolved or an approved disposition is applied. This preserves R2's requirement that every row be accounted for without silently treating failed data as accepted. The exact operational distinction between row-level quarantine and run-stopping checks should be confirmed with LogicVeda/client during design approval.

## 9. Dashboard and report

### Streamlit dashboard

Audience: two partners, accountant and godown/cold-storage in-charge. Phone usability is required; the BRD target is opening in under five seconds on an ordinary laptop. Measure and report the load time rather than assuming it is met.

Proposed views:
- Executive year summary and monthly purchase/sales trends.
- Purchase rates versus same-day Guntur benchmark by variety, grade and stalk category.
- Gross margin by month and variety.
- Payment and receipt delays.
- Cold-storage lot drill-down: bags/quantity, holding duration, rent, weight loss, interest, sale/closing value and net result versus sell-on-purchase-day counterfactual.
- Data quality/reconciliation summary for the accountant.

Use only pseudonymous party codes or appropriately aggregated village-level data. No farmer names or phone numbers.

### Findings report

Maximum six pages. Every finding must trace to a named table/view and calculation. State data coverage, limitations, missing market days, mapping decisions and assumptions. Do not claim causal conclusions from descriptive data.

### Data quality note

List every issue, validation rule, affected row count, correction or set-aside treatment, monthly reconciliation, market source/download date, market-name/variety mappings, unit conversions and missing market days.

## 10. Reproducibility, security and repository practice

- Python 3.11+; DuckDB over Parquet; Pandas or Polars; Pandera or Great Expectations; Streamlit; Docker; GitHub Actions.
- One command rebuilds all outputs from unchanged source files and preserved public downloads.
- Same inputs and code must produce the same analytical tables and reconciled row counts on repeated clean-machine runs.
- Automated tests run on every pull request, including tests for each validation rule and each measure.
- Work through reviewed pull requests; maintain a decision log.
- Keep raw CSVs, public raw downloads when large, secrets and personally identifiable information out of Git. Add ignore rules before any data is copied into the repository.
- Use environment variables/secrets for credentials; no secrets in code or logs.
- Store farmer and buyer codes only in outputs. Ensure screenshots, logs, reports, dashboard and demo contain no names or mobile numbers.

## 11. First data slice, row accounting, risks and approval gate

The first slice is limited to reconciling all twelve monthly ledger files and joining one month of public market prices. Work beyond this slice remains blocked pending written design approval or explicit written authorization.

### 11.1 Row accounting
The BRD reports 4,350 source data rows across the twelve monthly files. A preliminary full-row duplicate check identified 53 exact duplicates; the pipeline must re-check these and list affected source-row references before assigning disposition. These figures are initial profile results, not accepted-row totals.

Every source row receives a unique lineage key (source file + source row number) and exactly one disposition:
- `LOADED_UNCHANGED`
- `LOADED_CORRECTED` (with original value, corrected value, field, reason and rule/decision ID)
- `SET_ASIDE` (with safe reason code)

Reconciliation per file and overall: `source_data_rows = loaded_unchanged + loaded_corrected + set_aside`. A corrected row is counted once. No row is silently dropped. Reports show monthly and total counts, exception reasons and safe row references, never personal data.

### 11.2 First-slice risks and mitigations
| Risk | Mitigation / evidence |
|---|---|
| Missing or malformed monthly files | Verify all 12 expected files, headers, checksums and row counts. |
| Duplicate or test rows | Re-detect, list source references and set aside with reason. |
| Mixed units and inconsistent labels | Profile all values; explicit mappings only; unknown units remain exceptions. |
| Ambiguous transaction/date parsing | Preserve original values; record parse failures; do not guess. |
| Personal-data leakage | Restrict raw identity data; pseudonymize clean tables; scan outputs, logs and repository. |
| Uncertain lot matching | Apply D-001 only when storage name and variety match; preserve FIFO trace; leave ambiguous matches unresolved. |
| Market-data gaps or ambiguous mappings | Preserve source metadata; list missing dates; use exact-date observations; unresolved comparisons stay unavailable. |
| Provisional assumptions later change | Record D-IDs, formulas and inputs per lot; version and rerun affected calculations/tests. |
| One-month join mistaken for full-year results | Label coverage clearly; do not generalize one month to the full year. |

### 11.3 Approval gate
Sravani's 28 December 2026 review explicitly withholds approval. This revised document is submitted for review only. Do not expand implementation beyond the authorized first slice until written approval or explicit authorization is recorded.

## 12. Client decisions, provisional assumptions and open item

### 12.1 Confirmed decisions
- **D-001:** Where a lot code is absent but storage name is present, match by storage name and variety to the oldest stock (FIFO); retain allocation trace.
- **D-002:** Variety 341 uses Guntur Byadgi where published; otherwise Other.
- **D-003:** Tallu sales, including masala-company sales, use Guntur minimum price.
- **D-004:** Sale `PAY_DATE` is receipt date; receipt delay is `PAY_DATE - TXN_DATE`; missing/invalid dates are unavailable.
- **D-005:** Preserve source `AMOUNT`; flag absolute difference greater than ₹1.00 between source and derived amount; do not reject solely for this difference.
- **D-010:** Use exact Guntur APMC market and variety labels with documented mappings; unresolved ambiguous mappings remain unresolved.

### 12.2 Provisional working assumptions
These are not confirmed client rules. Sravani asked the team to use them for current calculations and show exactly where each is used.

- **D-006 — Weight loss:** 1% compounded monthly, prorated by actual holding days / 30; remaining factor `0.99 ** (holding_days / 30)`. Applied to lot remaining quantity and physical loss.
- **D-007 — Interest:** simple interest `buying_value * 0.12 * holding_days / 365`. Applied as a separate lot cost.
- **D-008 — Rent:** ₹180 per bag per lot, one seasonal charge capped at nine months; flag holds over nine months. Applied as a separate lot cost.
- **D-009 — Stemless:** selected benchmark × 1.08, rounded to two decimals; retain original and adjusted benchmark. Applied only where Stemless is reliably identified.
- **D-011 — Purchase payment date:** provisionally treat purchase `PAY_DATE` as date paid; delay is `PAY_DATE - TXN_DATE`; missing/invalid is unavailable.
- **D-012 — Sale without lot code or storage name:** do not allocate to a lot; retain valid sale in transaction-level reporting but exclude from lot-specific profitability.
- **D-013 — Stock sheet dates:** Month is reporting month; use matched purchase date as entry date only when reliable; otherwise holding duration unavailable.
- **D-014 — Monetary weight loss:** lost quantity × original normalized purchase rate; show physical loss and estimated value separately.
- **D-015 — Other grades:** retain A/B/C/Super/Fancy/Avg/Seconds/Discoloured; do not map to Best/Medium/Tallu without explicit mapping; benchmark unresolved.
- **D-016 — Missing exact-date market price:** use exact-date Guntur observation; if missing, mark unavailable; no previous-day carry-forward.
- **D-017 — Unsold stock valuation:** latest available mapped Guntur benchmark on or before reporting cut-off, with benchmark date/source/mapping/age; unavailable if mapping is unreliable.

Every affected calculation must show D-ID, provisional status, formula and inputs. Update this document, decision log, code and tests together when a client decision changes.

### 12.3 Open item
- **D-018 — White-patch lots:** no white-patch grade or pricing rule is defined in the BRD. Proposed handling is to preserve the indicator separately, apply D-003 only where recorded grade is Tallu, and otherwise leave the benchmark unresolved unless an approved mapping exists. No invented discount, premium or grade conversion. Client direction required.

## 13. Approval and change record

| Item | Status / record |
|---|---|
| Design drafted | 24 December 2026 |
| Client review received; approval withheld pending revisions | 28 December 2026 |
| Design version 0.4 prepared for review | 28 December 2026 |
| Client clarifications D-001–D-005 and D-010 received/confirmed | 24 December 2026 |
| D-006–D-009 disclosed as provisional working assumptions | 24 December 2026 |
| Client instructed team to use D-006–D-009 for current calculations and keep them traceable | 24 December 2026 |
| Client acknowledged the treatment at 10:55 am and stated there are no new questions to add at this stage | 24 December 2026 |
| Submitted to client for design approval | Pending |
| Submission channel | Team Workspace; client contact: Sravani Koneru |
| Client written design approval | **Pending — explicitly not approved on 28 December 2026** |
| Approval date / evidence | Pending |
| First-slice authorization | Pending |
| Permission to proceed beyond first slice | **No — blocked pending written design approval or explicit written authorization** |

Changes requested by the client will be logged with impact, effort and risk; the BRD states one Week 2 change request should receive a response within two working days. Friday status notes are due by 6 pm and must state completed work, next work, blockers and pending client questions.

## 14. References

- LogicVeda Technologies, *Business Requirements Document — Dry Chilli Trading Analytics for Sri Lakshmi Chilli Traders, Guntur*, LV/DEL/BRD/2026-251, v1.0.
- LogicVeda Technologies, *Getting the Public Market Data — Prices and Arrivals from Agmarknet, for Release 1.0*, LV/DEL/NOTE/2026-151, v1.0.
- *SriLakshmiChilli_report_formats.pdf* (supplied cold-storage stock sheet format).