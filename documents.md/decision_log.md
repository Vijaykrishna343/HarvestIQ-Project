# HarvestIQ — Decision Log

**Client:** Sri Lakshmi Chilli Traders, Guntur  
**Project:** HarvestIQ Phase 1 — Dry Chilli Trading Analytics  
**Owner / Single Point of Contact (SPOC):** Vijay Krishna  
**Last updated:** 28 December 2026 (9:36 am client acknowledgement)  
**Document status:** Working project record; design approval is pending

## 1. Purpose and status definitions

This log records client decisions and working assumptions that affect the Phase 1 data model, calculations, validation, and reporting. It is the change-controlled reference for these items and must be kept in sync with `design.md`, implementation, and tests.

- **Confirmed** — explicitly answered or accepted by the client in writing.
- **Provisional working assumption** — not decided by the client, but the client has instructed the team to use the recorded assumption for current work. It must not be described as a confirmed client requirement.
- **Open** — no decision or working assumption has yet been recorded; clarification or an explicit project decision is required before the affected work proceeds.

## 2. Decision register

| ID | Topic | Decision / working assumption | Status | Evidence / implementation note |
|---|---|---|---|---|
| D-001 | Storage name without lot code | Where a ledger row identifies a storage name but has no lot code, match it to the **oldest stock of the same variety** associated with that storage name (FIFO). | Confirmed | Sravani Koneru's written reply, 24 Dec 2026. Apply storage-name and variety matching before FIFO allocation. Preserve the allocation trace. |
| D-002 | Variety 341 market benchmark | Compare variety **341** with Guntur's **Byadgi** benchmark where Guntur publishes it; otherwise use **Other**. | Confirmed | Sravani's written reply, 24 Dec 2026. Record the actual source label used for each comparison. |
| D-003 | Tallu market benchmark | Compare **Tallu** sales, including sales to masala companies, against the Guntur market **minimum price**. | Confirmed | Sravani's written reply, 24 Dec 2026. Use the minimum-price benchmark for this grade. |
| D-004 | Sale receipt date | For sales, `PAY_DATE` is the date payment was received. Receipt delay is `PAY_DATE - TXN_DATE`, measured in calendar days. If `PAY_DATE` is missing or invalid, receipt delay is unavailable; do not impute a date. | Confirmed | Sravani's written reply, 24 Dec 2026. Retain missing/invalid-date status in the quality output. |
| D-005 | Amount reconciliation tolerance | Preserve the source `AMOUNT`. Separately calculate a derived amount from normalized quantity × normalized rate. Flag a transaction when the absolute difference between source and derived amount is **greater than ₹1.00**. Do not overwrite the source amount or reject a transaction solely because of this difference. | Confirmed | Sravani accepted the ₹1.00 per-transaction tolerance on 24 Dec 2026. Keep source and derived values separately traceable. |
| D-006 | Weight loss | Apply 1% compounded monthly, prorated using actual holding days divided by 30. Remaining-weight factor: `0.99 ** (holding_days / 30)`. | Provisional working assumption | Sravani has not decided this rule and instructed the team to use the recorded assumption for now. Clearly label it provisional in calculations and reports. |
| D-007 | Interest | Calculate simple interest at 12% per annum on buying value using actual holding days divided by 365: `buying_value * 0.12 * holding_days / 365`. | Provisional working assumption | Sravani has not decided this rule and instructed the team to use the recorded assumption for now. Clearly label it provisional in calculations and reports. |
| D-008 | Rent after nine months | Apply one seasonal charge of **₹180 per bag per lot**, capped at one season of up to nine months; do not apply a second seasonal charge. Flag lots held for more than nine months. | Provisional working assumption | Sravani has not decided this rule and instructed the team to use the recorded assumption for now. Clearly label it provisional; retain a flag for holding periods beyond the cap. |
| D-009 | Stemless adjustment | Apply an 8% uplift to the selected grade/market benchmark: `selected_benchmark * 1.08`. Round the adjusted benchmark to two decimal places and retain both the original and adjusted benchmark values. | Provisional working assumption | Sravani has not decided this rule and instructed the team to use the recorded assumption for now. Clearly label it provisional in calculations and reports. |
| D-010 | Public variety and market mapping | Use exact Guntur APMC source market and variety labels and document all mappings. For variety 341, use Byadgi where published, otherwise Other. For other varieties, if multiple candidates remain plausible and no documented mapping resolves them, flag the comparison as unresolved; do not average candidates or silently select one. | Confirmed | Sravani accepted this handling on 24 Dec 2026. Retain source labels and mapping evidence for auditability. |
| D-011 | Purchase payment date | Provisionally treat purchase `PAY_DATE` as the date payment was made to the farmer/supplier. Calculate purchase payment delay as `PAY_DATE - TXN_DATE` in calendar days. If `PAY_DATE` is missing or invalid, mark the delay unavailable; do not impute a date. | Provisional working assumption | Sravani's replies, 26 Dec 2026, 9:29 am and 9:36 am: not decided; instructed the team to retain this as provisional and identify exactly which assumption is used in each calculation. Use this convention for current calculations, clearly labelled provisional. |
| D-012 | Sale without lot code or storage name | If a sale has neither a usable lot code nor a storage name, do not allocate it across storage locations. Mark its lot allocation as unresolved and exclude it from lot-specific profitability calculations until a reliable match is available. Retain it in transaction-level sales reporting where otherwise valid. | Provisional working assumption | Sravani's replies, 26 Dec 2026, 9:29 am and 9:36 am: not decided; instructed the team to retain this as provisional and identify exactly which assumption is used in each calculation. Preserve the unresolved reason and do not silently assign stock. |
| D-013 | Cold-storage stock sheet month and entry date | Treat the stock sheet `Month` field as the sheet's reporting month, not automatically as the stock entry month. Use a matched purchase transaction date as the storage entry date only when the match is reliable and traceable; otherwise mark entry date and holding duration unavailable. | Provisional working assumption | Sravani's replies, 26 Dec 2026, 9:29 am and 9:36 am: not decided; instructed the team to retain this as provisional and identify exactly which assumption is used in each calculation. Retain the source month and the basis for any matched entry date. |
| D-014 | Monetary valuation of weight loss | Calculate physical lost quantity separately. Provisionally estimate its monetary value at the original normalized purchase rate: `lost_quantity_qtl * original_purchase_rate_per_qtl`. Show physical loss and this estimated value separately in lot economics; do not obscure it inside rent or interest. | Provisional working assumption | Sravani's replies, 26 Dec 2026, 9:29 am and 9:36 am: not decided; instructed the team to retain this as provisional and identify exactly which assumption is used in each calculation. This valuation depends on D-006's provisional remaining-weight calculation and must be labelled as an estimate. |
| D-015 | Unmapped ledger grades | Retain observed grades such as A, B, C, Super, Fancy, Avg, Seconds and Discoloured without automatically mapping them to Best, Medium or Tallu. Unless an explicit mapping is available, mark the market benchmark comparison unresolved; retain the original grade. | Provisional working assumption | Sravani's replies, 26 Dec 2026, 9:29 am and 9:36 am: not decided; instructed the team to retain this as provisional and identify exactly which assumption is used in each calculation. Do not infer grade equivalence. |
| D-016 | Missing exact-date public market price | Use an exact-date Guntur market observation for the primary comparison. If no valid observation exists for the transaction date and mapped variety, mark the benchmark unavailable; do not carry forward a previous trading day's price in the primary result. Record missing dates. | Provisional working assumption | Sravani's replies, 26 Dec 2026, 9:29 am and 9:36 am: not decided; instructed the team to retain this as provisional and identify exactly which assumption is used in each calculation. No silent price substitution; any separately approved proxy analysis must be labelled separately. |
| D-017 | Valuation of unsold stock at reporting cut-off | Provisionally value open lots using the latest available mapped Guntur benchmark on or before the reporting cut-off, applying the applicable grade benchmark and any applicable stalk treatment. Record the benchmark date, source, mapping and age. If no reliable mapping/benchmark exists, leave the valuation unavailable rather than infer one. | Provisional working assumption | Sravani's replies, 26 Dec 2026, 9:29 am and 9:36 am: not decided; instructed the team to retain this as provisional and identify exactly which assumption is used in each calculation. This is a provisional closing-valuation convention, not a confirmed client policy. |

| D-018 | White-patch lot treatment | BRD does not define grade mapping, benchmark, discount/premium or rejection rule. Proposed safe handling: retain indicator separately; do not invent grade or price adjustment; if recorded grade is Tallu, apply confirmed D-003 minimum benchmark; otherwise require approved mapping or mark comparison unresolved. | Open — client direction required | Raised in Sravani's design review, 28 Dec 2026. Not confirmed and not authorized as a provisional pricing assumption. |

## 3. Implementation and traceability requirements

1. Preserve raw source values. Standardized or derived values must be stored separately and traceable to the source transaction.
2. Every calculation affected by D-006 through D-009 and D-011 through D-017 must expose or document the provisional assumption used. Do not present these assumptions as client-confirmed policy.
3. Keep both original and adjusted benchmark values where the Stemless adjustment is applied.
4. Record unresolved market/variety comparisons as unresolved; do not silently substitute, average, or infer a benchmark.
5. Retain the reason and allocation trace for FIFO storage matching, including the storage name and variety used.
6. Keep the decision IDs in the design document, measure definitions, relevant tests, and any change notes so a later client change can be implemented consistently.

## 4. Change control

- Do not change a **Provisional working assumption** to **Confirmed** without written client evidence.
- When the client provides a new or revised decision, record the response date, exact decision, affected calculations/tables, and implementation change here.
- If an assumption or decision changes, update this log, `design.md`, measure definitions, implementation, and tests together.
- Preserve the previous decision and its evidence in the project history rather than silently replacing it.

## 5. Design approval gate

Clarification answers and permission to use provisional assumptions are **not** formal approval of the complete design document. As of 26 December 2026, formal design approval remains pending. Work beyond the authorized first data slice must remain paused until written design approval or explicit written authorization is received.

## 6. Client communication record

The decisions above reflect Sravani Koneru's written replies received on 24 and 26 December 2026. D-001 through D-005 and D-010 are confirmed. D-006 through D-009 remain provisional working assumptions: the client has not decided them but has instructed the team to use the recorded conventions for current work.

On 26 December 2026 at 9:29 am, Sravani replied to the consolidated follow-up questions 1–7 that she had not decided any of them, and asked that each be recorded as a provisional assumption and that the team tell her what it is using. In a subsequent reply, she reiterated that D-011 through D-017 must remain provisional and that she will confirm or correct them when she decides. Therefore, D-011 through D-017 are to be used as the current working conventions only, not as confirmed client requirements.

At 9:36 am on 26 December 2026, Sravani reiterated that D-011 through D-017 remain undecided and provisional. She specifically instructed the team to continue showing exactly which assumption was used in each calculation and stated that she will confirm or correct the assumptions when she decides.

**Current register status:** D-001–D-005 and D-010 are Confirmed. D-006–D-009 and D-011–D-017 are Provisional working assumptions. Formal design approval remains pending.

## 7. Client design review — 28 December 2026

Sravani explicitly stated that the design is not approved. She requested a per-lot current-value comparison with rent, weight loss and interest as separate deductions; reiterated confirmed FIFO matching by storage name and variety; reiterated the variety 341 Byadgi/Other rule and Tallu minimum-price rule; requested an explicit white-patch rule; required every provisional assumption and its application to be recorded; and requested first-slice row accounting and risks. She also said she had not seen the full design document and had judged only the summary.

Design version 0.4 addresses the requested revisions. D-018 remains open because the BRD does not define a white-patch pricing rule. Formal approval remains pending.
