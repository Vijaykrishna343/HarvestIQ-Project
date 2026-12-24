# HarvestIQ — Decision Log

**Client:** Sri Lakshmi Chilli Traders, Guntur  
**Project:** HarvestIQ Phase 1 — Dry Chilli Trading Analytics  
**Owner / Single Point of Contact (SPOC):** Vijay Krishna  
**Last updated:** 24 December 2026  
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

## 3. Implementation and traceability requirements

1. Preserve raw source values. Standardized or derived values must be stored separately and traceable to the source transaction.
2. Every calculation affected by D-006 through D-009 must expose or document the provisional assumption used. Do not present these assumptions as client-confirmed policy.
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

Clarification answers and permission to use provisional assumptions are **not** formal approval of the complete design document. As of 24 December 2026, formal design approval remains pending. Work beyond the authorized first data slice must remain paused until written design approval or explicit written authorization is received.

## 6. Client communication record

The decisions above reflect Sravani Koneru's written replies received on 24 December 2026. D-001 through D-005 and D-010 are confirmed. D-006 through D-009 remain provisional working assumptions: the client has not decided them but has instructed the team to use the recorded conventions for current work.
