---
jenis: plan
topik: kalkulator biaya proyek internal
pemilik: finance
klien: internal
ringkas: implementation plan for synthetic internal costing pending calculation policy
---

# Internal project costing implementation plan

**Status:** DRAFT, MENUNGGU REVISI kebijakan rumus costing (konfirmasi pengguna 2026-12-04); belum disetujui untuk implementasi.

**Goal:** calculate a reproducible synthetic project cost estimate without posting records or issuing quotations.
**Architecture:** one pure Python calculation module, one developer test module, explicit inputs and structured validation errors. No persistence, runtime AI, external service, or automatic official-price selection.
**Tech stack:** Python standard library Decimal, dataclasses and unittest; no installation required.
**Spec:** [Finance reconciliation](usulan-pengembangan.md), sections 4–7.
**Execution:** after the calculation gate is resolved, use executing-plans and test-driven-development; developer tests are not independent QC.

## Authorization state

The user replied `ya lanjut` to the explicit Option C / 61–94 person-hours / documented deferrals question. Record this as the user's scope selection. It does not approve every accounting decision or identify the user as Richard. Formal named approver: [BELUM TAHU: nama dan kewenangan pengguna]. Do not replace the package's DRAFT status with a blanket approval.

On 2026-12-04 the user explicitly confirmed that the costing formula policy is awaiting revision. All formulas, rounding choices, limits and expected results below remain draft proposals, not approved requirements. Obtain the requested revisions and the applicable explicit policy approval before implementing affected calculations. Scope C selection does not approve this policy.

## Proposed financial contract

Inputs are synthetic only. No default rates, official prices, budget allocations or inferred missing costs. All monetary values and hours are Decimal instances or decimal strings, never floats/bools. Reject non-finite and negative values. Explicit zero is allowed; missing required fields are errors. Caller supplies direct and indirect cost totals explicitly, including zero if none. Internal rate is caller-supplied and not a price-list entry.

Proposed precision: local Decimal context of 28 significant digits, independent of caller/global context; HALF_UP to whole rupiah for each cost component, total equals the sum of those rounded components. Margin displayed to two decimal percentage points. Raw supplied inputs remain in the result for traceability. Reject values with more than two fractional digits and values greater than 1,000,000,000,000 for money, 1,000,000 for hours; limits are implementation proposals, not official business limits. Reject unsupported currency (only IDR). Intermediate multiplication has sufficient headroom for these bounds. Distinguish modeled labor cost from actual cash expense in the result description.

total_cost = rounded(hours × hourly_rate) + rounded(other_direct_cost) + rounded(allocated_indirect_cost).
estimated_profit = rounded(synthetic_price) − total_cost.
margin_percent = estimated_profit / rounded(synthetic_price) ×100; null with an explicit reason when rounded price is zero. Losses are valid outputs. Zero price does not cause division by zero. No claim that input price is an approved quotation.

## Files and interfaces

Proposed new files (no files currently created by this plan):
- `finance/costing.py`: `estimate_project_cost(*, hours, hourly_rate, other_direct_cost, allocated_indirect_cost, synthetic_price, currency="IDR") -> CostEstimate` and `CostingInputError` with stable `code` and `field`.
- `finance/test_costing.py`: standard-library developer unit tests, literal expected outputs derived from specification, not the function under test.
- `finance/README.md`: invocation and limitations, linking this plan and the main package rather than copying policies.

CostEstimate contains currency, status=`DRAFT_SYNTHETIC`, original normalized inputs, labor_cost, other_direct_cost, allocated_indirect_cost, total_cost, synthetic_price, estimated_profit, margin_percent and margin_reason. Error messages omit raw financial payload. Output is an internal estimate, not an invoice, accounting record or commercial quotation.

## Task 1 — Core costing and input boundaries

- [ ] Obtain policy decision and independently authored/adopted reference cases from Gugu Engineering or another non-maker; record absence of independent fixtures honestly.
- [ ] Create isolated branch `<owner>/finance-costing` after named owner is known; inspect applicable instructions using using-git-worktrees. No implementation on main. Follow repository PR workflow.
- [ ] Write developer tests for baseline `10`, `100000`, `200000`, `300000`, `2000000`: labor 1,000,000; total 1,500,000; profit 500,000; margin 25.00.
- [ ] Write tests for explicit zero costs, missing required argument/input, bool/float/NaN/infinity, negative costs/hours, wrong currency, oversize values and excessive precision. Assert structured code/field, never silent zero.
- [ ] Run `python3 -B -m unittest discover -s finance -p 'test_costing.py' -v`; capture expected red evidence before implementing.
- [ ] Implement the smallest pure function and result/error types. No authorization bypass is implied: only synthetic local inputs, no sensitive data access or financial writes.
- [ ] Rerun same tests and capture actual output.

## Task 2 — Rounding, losses and reproducibility

- [ ] Write tests: 0.5 hours ×1 IDR rounds labor to1; direct 2.5→3; indirect 3.5→4; total8. Synthetic price10 gives profit2/margin20.00.
- [ ] Write tests: baseline total1,500,000 with price1,000,000 gives loss−500,000/margin−50.00; price0 gives profit−1,500,000 and undefined margin with reason.
- [ ] Write tests with caller Decimal precision set to6 and rounding set differently; results must remain identical and caller context must be unchanged.
- [ ] Write tests ensuring result remains DRAFT_SYNTHETIC, has input traceability, and makes no file/database/network writes.
- [ ] Run and record failing cases; implement required rounding/context behavior; rerun.
- [ ] Document formulas and show one synthetic example; never invent official rates or claim independent verification.

## Review focus and completion

Missing values must differ from explicit zero (Task1); floats/nonfinite values must be rejected (Task1); global Decimal settings must not alter output (Task2); round component totals consistently (Task2); zero/negative profitability must not be misreported (Task2).

Run the Finance test command and repository CI commands from the current workflow. Run git diff --check and Gugu checks. Developer checks are regression evidence only. Prepare PR and reference calculations for non-maker review; do not merge or mark independent QC yourself. Append one Catatan Log with actual test counts, known gaps and next reviewer. Do not modify price-list.md, protected skill sources, AGENTS.md or other departments.

This module is only the first slice of Internal Finance. Price-list integration, controlled draft quotation output and the Client Finance workflow remain separate later tasks. Approving the scope does not waive accounting, authorization or QC gates.
