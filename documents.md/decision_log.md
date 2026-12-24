# HarvestIQ — Decision Log

**Client:** Sri Lakshmi Chilli Traders, Guntur  
**Project:** HarvestIQ Phase 1 — Dry Chilli Trading Analytics  
**Owner / SPOC:** Vijay Krishna  
**Last updated:** 24 December 2026 (after latest client reply)

Status meanings: **Confirmed** = explicitly answered by the client in writing; **Proposed** = working assumption sent or awaiting client confirmation; **Open** = decision still required.

| ID | Topic | Decision / working assumption | Status | Evidence / next action |
|---|---|---|---|---|
| D-001 | Storage name without lot code | Match by storage name and variety to the oldest stock (FIFO). | Confirmed | Sravani's written reply, 24 Dec 2026. |
| D-002 | Variety 341 market benchmark | Use Guntur “Byadgi” where published; otherwise use “Other”. | Confirmed | Sravani's written reply, 24 Dec 2026. |
| D-003 | Tallu market benchmark | Compare Tallu, including sales to masala companies, against Guntur minimum price. | Confirmed | Sravani's written reply, 24 Dec 2026. |
| D-004 | Sale receipt date | `PAY_DATE` is the date payment was received. Receipt delay = `PAY_DATE - TXN_DATE` in calendar days; missing/invalid date means unavailable, with no imputation. | Confirmed | Sravani's written reply, 24 Dec 2026. |
| D-005 | Amount reconciliation tolerance | Preserve source `AMOUNT`; derive normalized quantity × normalized rate separately. Flag absolute difference greater than **₹1.00 per transaction**. Do not overwrite the source amount or reject the transaction solely because of this difference. | Confirmed | Sravani accepted ₹1.00 tolerance on 24 Dec 2026. |
| D-006 | Weight loss | 1% compounded monthly, prorated by actual holding days / 30: remaining weight factor = `0.99 ** (holding_days / 30)`. | Proposed | Sravani has not decided; retain this as the explicit working assumption and disclose the convention: 1% compounded monthly, prorated by actual holding days / 30. |
| D-007 | Interest | Simple interest at 12% p.a. on buying value using actual days / 365: `buying_value × 0.12 × holding_days / 365`. | Proposed | Sravani has not decided; retain this as the explicit working assumption: simple interest at 12% p.a. using actual holding days / 365. |
| D-008 | Rent after nine months | One charge of ₹180 per bag per lot, capped at one season of up to nine months; no second seasonal charge. Flag lots exceeding nine months. | Proposed | Sravani has not decided; retain this as the explicit working assumption: one ₹180/bag seasonal charge per lot, capped at nine months; flag longer holds. |
| D-009 | Stemless adjustment | Apply 8% to selected grade benchmark: `selected_benchmark × 1.08`; round to two decimal places and retain both benchmark values. | Proposed | Sravani has not decided; retain this as the explicit working assumption: apply 8% to the selected benchmark and round to two decimal places. |
| D-010 | Public variety mapping | Use exact Guntur APMC source market/variety labels with documented mappings. For 341, use Byadgi where published, otherwise Other. For other varieties, if multiple candidates remain plausible and no mapping resolves them, flag the comparison unresolved; do not average or choose silently. | Confirmed | Sravani accepted this handling on 24 Dec 2026. |

## Change control

- Do not replace a proposed assumption with a confirmed decision without written client evidence.
- Record the response date, exact decision, affected calculation/table, and any implementation change when the client replies.
- If an assumption changes, update `design.md`, tests, measure definitions and this log together.
- Design approval is separate from answers to clarification questions. Work beyond the first data slice remains paused until written design approval or written authorization is received. On 24 Dec 2026, Sravani confirmed D-005 and D-010, and confirmed D-004; D-006 through D-009 remain provisional assumptions because she has not decided them. The exact conventions currently used are recorded above and must be visible in calculations until she confirms or corrects them.
