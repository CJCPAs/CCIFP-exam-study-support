# Tax Guide for Construction Contractors: Complete CCIFP Reference

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

> A study reference covering long-term contract accounting for tax, entity selection, federal tax law changes, multi-state issues, and more. Thresholds are shown by tax year; examples use **2026** figures unless they say otherwise. See the Quick Reference table at the end for all key thresholds with sources.
>
> **What changed since older editions of this guide:** the One Big Beautiful Bill Act ([P.L. 119-21](https://www.congress.gov/119/plaws/publ21/PLAW-119publ21.pdf), July 4, 2025, "OBBBA") made 100% bonus depreciation and the 20% QBI deduction permanent, restored the EBITDA-style Section 163(j) base, raised Section 179 limits, and widened the Section 460 home construction exception to residential construction. The gross receipts threshold is **$32M for 2026** and **$33M for 2027**. Exam items can lag the law: older study material may still use $29M (the 2023 figure) or 60% bonus (2024).
>
> **Taxes are 6% of the current CCIFP exam** ([exam content](https://ccifp.cfma.org/examcontent)). This guide goes deeper than the exam needs because contractors also use it in practice.

---

## Table of Contents

1. [Long-Term Contract Methods Decision Tree](#1-long-term-contract-methods-decision-tree)
2. [Percentage-of-Completion Method (PCM) for Tax](#2-percentage-of-completion-method-pcm-for-tax)
3. [Completed Contract Method (CCM) for Tax](#3-completed-contract-method-ccm-for-tax)
4. [10% Method](#4-10-method)
5. [Small Contractor Exemption -- Complete Guide](#5-small-contractor-exemption----complete-guide)
6. [Look-Back Interest -- Complete Walkthrough](#6-look-back-interest----complete-walkthrough)
7. [TCJA Impact on Construction -- Complete Analysis](#7-tcja-impact-on-construction----complete-analysis)
8. [Entity Selection Comparison Chart](#8-entity-selection-comparison-chart)
9. [Multi-State Tax Issues](#9-multi-state-tax-issues)
10. [R&D Tax Credits in Construction](#10-rd-tax-credits-in-construction)
11. [Accounting Method Changes (Form 3115)](#11-accounting-method-changes-form-3115)
12. [K-1 Issues for Construction JVs](#12-k-1-issues-for-construction-jvs)
13. [Practice Questions](#13-practice-questions)

---

## 1. Long-Term Contract Methods Decision Tree

Use this decision tree to determine the correct tax accounting method for any construction contract:

```
START: Is this a long-term contract?
(A contract NOT completed within the tax year it is entered into -- i.e., it spans 2+ tax years)
|
+-- NO --> Use normal method (cash or accrual, depending on taxpayer's overall method)
|          No special long-term contract rules apply.
|
+-- YES --> Is it a HOME or RESIDENTIAL CONSTRUCTION CONTRACT?
            (80%+ of estimated total contract costs are for dwelling units.
             Home construction = buildings with 4 or fewer units.
             Residential construction = no 4-unit limit, but only for contracts
             entered into in tax years beginning after July 4, 2025)
            |
            +-- YES --> PCM is not required, whatever the contractor's size
            |           (CCM, exempt-contract PCM, or another permissible method)
            |           - Large contractors: Section 263A (UNICAP) still applies
            |
            +-- NO --> Does the contractor pass the gross receipts test for the
                       year the contract is ENTERED INTO?
                       (Average of the 3 prior tax years at or under
                        $30M for 2024, $31M for 2025, $32M for 2026, $33M for 2027;
                        related entities aggregated; not a tax shelter)
                       |
                       +-- NO --> MUST use PCM for that contract
                       |          - Section 460(c) cost allocation
                       |          - Look-back interest (Form 8697)
                       |          - May ELECT the 10% method
                       |
                       +-- YES --> Is the contract expected to be completed
                                   within 2 years of the contract commencement date?
                                   |
                                   +-- YES --> Exempt small construction contract:
                                   |           CCM, exempt-contract PCM, cash or accrual
                                   |
                                   +-- NO --> PCM required (10% method may be elected)
                                              (CCM is NOT available)
```

**Exam Alert:** Memorize the branch points: (1) Is it long-term? (2) Is it home or residential construction? (3) Does the contractor pass the gross receipts test? (4) Is completion expected within 2 years? The home/residential exception applies to ALL contractors regardless of size -- this is a common trap. Both size and duration are tested contract by contract, for the year the contract is entered into ([IRC Section 460(e)](https://www.law.cornell.edu/uscode/text/26/460)).

**Key Definitions:**

| Term | Definition |
|------|-----------|
| Long-term contract | A contract for manufacture, building, installation, or construction NOT completed within the tax year entered into |
| Large contractor | Average annual gross receipts over the 3 prior tax years above the Section 448(c) amount: $30M (2024), $31M (2025), $32M (2026), $33M (2027) |
| Home construction contract | 80%+ of estimated total contract costs allocable to dwelling units in buildings containing 4 or fewer dwelling units |
| Residential construction contract | Same 80% test without the 4-unit limit (apartments, condominiums, and similar). Exempt from required PCM for contracts entered into in tax years beginning after July 4, 2025 -- contracts from January 1, 2026 for calendar-year contractors ([Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf)) |
| Contract commencement date | The date the taxpayer first incurs allocable contract costs (not the date the contract is signed) |

---

## 2. Percentage-of-Completion Method (PCM) for Tax

### How It Works

Under PCM, the taxpayer recognizes income from a long-term contract each year based on the percentage of the contract completed during that year. The percentage is determined using the **cost-to-cost method**.

**Formula:**

```
                    Cumulative Allocable Contract Costs Incurred
% Complete = -------------------------------------------------------
                    Total Estimated Allocable Contract Costs

Revenue Recognized (cumulative) = Contract Price x % Complete

Current Year Revenue = Cumulative Revenue - Revenue Recognized in Prior Years
```

### What Costs Are Included

**Allocable contract costs for tax PCM include:**

- Direct materials
- Direct labor (including payroll taxes, benefits)
- Subcontractor costs
- Equipment costs (depreciation, rental, maintenance)
- Insurance directly related to the contract
- Bond premiums
- Certain indirect costs (see UNICAP below)

**Costs NOT included:**

- Selling and marketing costs
- General and administrative expenses (unless required by UNICAP)
- Bidding costs on contracts not awarded
- Research and development costs
- Interest expense, other than production-period interest that Section 460(c)(3) requires to be allocated to the contract

### Tax PCM vs. GAAP ASC 606 Input Method -- Key Differences

| Feature | Tax PCM (IRC Section 460) | GAAP ASC 606 Input Method |
|---------|--------------------------|---------------------------|
| Cost basis | Allocable contract costs per Section 460 | Costs that depict transfer of control |
| Indirect cost allocation | Prescribed by Section 460(c) and Reg. 1.460-5, which broadly follow Section 263A principles | Based on ASC 340-40 and the entity's consistent cost allocation policies |
| Contract grouping | Generally contract-by-contract | Performance obligation level |
| Variable consideration | Included in contract price once the taxpayer can reasonably predict it will be earned ([Reg. 1.460-4(b)(4)](https://www.law.cornell.edu/cfr/text/26/1.460-4)) | Included only to the extent it is probable that a significant reversal of cumulative revenue will not occur |
| Change orders | Include when agreed, or when the added amount can be reasonably predicted | Include when the modification is approved/enforceable; an approved but unpriced change is variable consideration |
| Claims | Disputed amounts are included when the taxpayer can reasonably predict the dispute will be resolved in its favor | Include when enforceable and within the variable consideration constraint |
| Look-back interest | Required (Form 8697) | Not applicable |
| Loss recognition | **No provision for anticipated losses**; losses enter taxable income only as contract costs are incurred | **Entire anticipated loss** provided for as soon as it is evident (ASC 605-35-25-45 to 46) |
| Contract combining/segmenting | Specific rules under Reg. 1.460-1(e) | Based on performance obligations |

**Exam Alert:** Know the differences between tax PCM and GAAP revenue recognition. Three to remember: (1) GAAP books the whole expected loss now, tax does not, which creates a temporary difference; (2) tax PCM uses "allocable contract costs," which have a specific regulatory definition; (3) look-back interest exists only for tax.

### UNICAP Rules (Section 263A)

Study materials often say that large contractors must capitalize indirect costs "under UNICAP." The precise rule has two parts:

- **Contracts on PCM:** property produced under a long-term contract is carved out of Section 263A by Section 263A(c)(4). Indirect costs are instead allocated under **Section 460(c)** and [Reg. 1.460-5](https://www.law.cornell.edu/cfr/text/26/1.460-5), which use much the same list of costs.
- **Large contractors' home and residential contracts that are exempt from PCM:** **Section 263A does apply** (Section 460(e)(1), flush language).

Section 263A also applies to a large contractor's own inventory and self-constructed assets. For 2026 "large" means average receipts above $32M.

**Costs that must be capitalized under UNICAP:**

- Factory/site overhead
- Officers' compensation allocable to production
- Storage and handling costs
- Purchasing costs
- Repair and maintenance of production equipment
- Quality control
- Taxes (property, payroll) related to production
- Certain administrative costs (portion allocable to production)

**Simplified allocation methods available:**

1. **Simplified production method** (Section 263A inventory) -- allocates additional Section 263A costs using the ratio of additional Section 263A costs incurred to Section 471 costs incurred
2. **Simplified service cost method** (Section 263A) -- allocates mixed service costs using a labor-based or production-cost ratio
3. **Modified simplified production method** (Section 263A) -- uses separate pre-production and production ratios
4. **Simplified cost-to-cost method** (Section 460(b)(3), elective for PCM contracts) -- measures percent complete using only direct materials, direct labor, and depreciation on equipment used on the job

**Exam Alert:** Small contractors (average receipts at or under $32M for 2026) are exempt from UNICAP. This is one of the biggest advantages of the small contractor exemption.

### Interaction with AMT (Alternative Minimum Tax)

- The corporate AMT was repealed for years after 2017. A separate 15% corporate AMT (CAMT) applies from 2023 to very large corporations (generally over $1 billion of average book income)
- The individual AMT remains, so it reaches owners of S corporations and partnerships
- Section 56(a)(3) requires PCM for AMT on long-term contracts, **including contracts that qualify for the small contractor exemption for regular tax**. A pass-through contractor on CCM therefore gives its owners an AMT adjustment ([Marcum summary](https://www.marcumllp.com/insights/tax-reform-increases-long-term-construction-contract-exception-limit); [Section 56](https://www.law.cornell.edu/uscode/text/26/56))
- Exception: home construction contracts, and residential construction contracts under the OBBBA change, are not subject to the AMT PCM requirement
- The AMT adjustment equals the difference between PCM income and the income reported under the taxpayer's regular method
- For 2026 the AMT exemption is $90,100 single / $140,200 joint, phasing out at 50 cents per dollar above $500,000 / $1,000,000 ([Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf)), so more owners are exposed than in 2018-2025

**Numerical Example -- Tax PCM:**

Contract price: $10,000,000
Estimated total costs: $8,000,000

| | Year 1 | Year 2 | Year 3 |
|--|--------|--------|--------|
| Costs incurred (current year) | $2,400,000 | $3,200,000 | $2,800,000 |
| Cumulative costs | $2,400,000 | $5,600,000 | $8,400,000 |
| Total estimated costs | $8,000,000 | $8,000,000 | $8,400,000 |
| % Complete | 30% | 70% | 100% |
| Cumulative revenue | $3,000,000 | $7,000,000 | $10,000,000 |
| Current year revenue | $3,000,000 | $4,000,000 | $3,000,000 |
| Current year costs | $2,400,000 | $3,200,000 | $2,800,000 |
| Current year gross profit | $600,000 | $800,000 | $200,000 |

Note: In Year 3, actual total costs ($8,400,000) exceeded estimates, reducing the final year's profit. The look-back interest calculation (Section 6) would apply to recalculate prior years.

---

## 3. Completed Contract Method (CCM) for Tax

### How It Works

Under CCM, **all revenue and costs** from a long-term contract are deferred until the contract is **complete**. No income is reported -- and no deductions are taken -- until completion.

**The result:** Massive tax deferral. A 3-year contract generates zero taxable income in Years 1 and 2, then recognizes all profit in Year 3.

### When Is a Contract "Complete"?

This is a critical and often misstated concept. Under [Reg. 1.460-1(c)(3)](https://www.law.cornell.edu/cfr/text/26/1.460-1), a contract is complete on the **earlier** of:

1. **Use plus 95%:** the customer uses the subject matter for its intended purpose (other than testing) **AND** at least 95% of the total allocable contract costs have been incurred, OR

2. **Final completion and acceptance** of the subject matter

**The 95% Test in Detail:**

- The 95% test does not stand alone. A job that is 97% cost-complete but not yet in use by the customer (and not finally accepted) is **not** complete
- Likewise, a customer who moves in when only 90% of costs have been incurred does not trigger completion
- Costs incurred after the completion year are taken into account as incurred
- The rule prevents taxpayers from keeping contracts "open" by leaving trivial punch list work
- Retainage held by the customer does NOT prevent a contract from being complete

**Retainage:**

- Retainage (amounts held back by the customer, typically 5-10%) does NOT defer contract completion
- The full contract price, including retainage, is included in income upon completion
- Retainage is only relevant for cash/accrual method timing, not for determining "completion"

**Exam Alert:** The trap is treating "customer use" and "95% of costs" as alternatives. The regulation needs **both**, unless there has been final completion and acceptance. Retainage does NOT delay completion.

### Advantages of CCM

1. **Maximum tax deferral** -- no income until completion
2. **Simplicity** -- no annual percentage calculations
3. **Cash flow benefit** -- defer tax payments on multi-year projects
4. **No look-back interest for regular tax** -- look-back applies to contracts accounted for under required PCM
5. **No UNICAP** -- small contractors are exempt from Section 263A (large contractors with exempt home or residential contracts are not)

### Who Can Use CCM

| Contractor Type | Can Use CCM? | Conditions |
|-----------------|-------------|------------|
| Small contractor (average receipts at or under $32M for 2026) | Yes | For contracts expected to complete within 2 years OR home/residential construction contracts |
| Small contractor -- home or residential construction | Yes | For ALL such contracts regardless of duration |
| Large contractor (over $32M for 2026) | No | Must use PCM (except home/residential construction) |
| Large contractor -- home or residential construction | Yes | Home: any year. Buildings over 4 units: contracts entered into in tax years beginning after July 4, 2025 |

### Home Construction Contract Exception

This exception is uniquely powerful because it applies regardless of contractor size:

- **Definition:** 80%+ of estimated total contract costs allocable to dwelling units in buildings with 4 or fewer dwelling units
- **Includes:** Single-family homes, duplexes, triplexes, fourplexes
- **Residential expansion (OBBBA Section 70430):** contracts for apartments, condominiums, and similar buildings with **more than 4 units** are also exempt from required PCM if entered into in a tax year beginning after July 4, 2025. Automatic change procedures (cut-off basis) are in [Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf)
- **Older apartment contracts:** a large contractor uses PCM, or the 70/30 percentage-of-completion/capitalized-cost method that was available for those contracts
- **Excludes:** Commercial, highway, and industrial construction, and mixed-use projects below the 80% dwelling unit test
- **Available methods:** CCM, exempt-contract PCM, or another permissible method

**Numerical Example -- CCM:**

Contract price: $5,000,000
Contract duration: 3 years

| | Year 1 | Year 2 | Year 3 |
|--|--------|--------|--------|
| Costs incurred | $1,200,000 | $1,800,000 | $1,500,000 |
| Revenue recognized | $0 | $0 | $5,000,000 |
| Costs recognized | $0 | $0 | $4,500,000 |
| Gross profit recognized | $0 | $0 | $500,000 |

All $500,000 of gross profit hits in Year 3. Compare to PCM where the profit would be spread across all three years.

**Exam Alert:** If a question asks "which method provides the greatest tax deferral?", the answer is almost always CCM. But verify the contract qualifies (small contractor with a contract of 2 years or less, or home/residential construction).

---

## 4. 10% Method

### What It Is

The 10% method is a hybrid approach that **defers all income recognition until 10% of estimated total allocable contract costs have been incurred**. After the 10% threshold is crossed, the taxpayer switches to PCM for the remainder of the contract.

The method is found in Section 460(b)(5). Do not confuse it with the percentage-of-completion/capitalized-cost method (the "70/30" method for residential contracts), which is a different rule. Both the income **and the costs** from years before the 10% year are deferred into the 10% year.

### When It Is Useful

The 10% method is most advantageous when:

- The contractor has **front-loaded billing** (receiving large progress payments early)
- Significant mobilization costs occur before meaningful work begins
- The contractor wants some deferral but does not qualify for full CCM
- Contracts have long start-up periods with minimal costs

### Who Can Use It

- It is an **election** within PCM. The statute makes it available for long-term contracts accounted for under Section 460 and does not limit it by contractor size ([Section 460(b)(5)](https://www.law.cornell.edu/uscode/text/26/460))
- Large contractors can therefore elect it, as can small contractors whose contracts are expected to run more than 2 years
- It is made for all long-term contracts entered into in the election year and later years, and it is not available to a taxpayer using the simplified cost-to-cost method
- A contract that qualifies for CCM normally has no need for it

### Calculation Example

Contract price: $8,000,000
Estimated total costs: $6,400,000
10% threshold: $640,000

| | Year 1 | Year 2 | Year 3 | Year 4 |
|--|--------|--------|--------|--------|
| Costs incurred (current year) | $500,000 | $1,900,000 | $2,400,000 | $1,800,000 |
| Cumulative costs | $500,000 | $2,400,000 | $4,800,000 | $6,600,000 |
| 10% threshold met? | No ($500K < $640K) | Yes | Yes | Yes (complete) |
| % Complete (after threshold) | N/A | $2,400,000 / $6,400,000 = 37.5% | $4,800,000 / $6,400,000 = 75% | 100% |
| Cumulative revenue | $0 | $3,000,000 | $6,000,000 | $8,000,000 |
| Current year revenue | **$0** | **$3,000,000** | **$3,000,000** | **$2,000,000** |

**Key points:**

- In Year 1, costs ($500K) are below 10% of estimated total ($640K), so **zero revenue** is recognized
- In Year 2, the threshold is crossed, so PCM kicks in -- but the cumulative calculation includes Year 1 costs
- The "catch-up" in Year 2 includes the deferred Year 1 activity

**Exam Alert:** The 10% method is less commonly tested than PCM and CCM, but when it appears, the question usually involves calculating the threshold and identifying when PCM begins. Remember: 10% of estimated COSTS, not 10% of contract PRICE.

---

## 5. Small Contractor Exemption -- Complete Guide

### The Threshold

**$32 million** average annual gross receipts for tax years beginning in **2026**, and **$33 million** for 2027 (indexed annually from the TCJA base of $25 million). Sources: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026) and [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027).

The test uses a **3-year rolling average** of gross receipts:

```
                  Year N-3 Gross Receipts + Year N-2 Gross Receipts + Year N-1 Gross Receipts
Average = -----------------------------------------------------------------------------------------
                                                    3
```

If this average is at or under the amount for Year N, the contractor qualifies as a "small contractor" for contracts entered into in Year N. The current year is **not** part of the average. For 2026, average 2023, 2024, and 2025 and compare with $32M.

### Historical Context -- TCJA Enhancement

| Period | Threshold | Notes |
|--------|-----------|-------|
| Pre-TCJA (before 2018) | $10 million | Very restrictive; many mid-size contractors were "large" |
| TCJA (2018) | $25 million | Dramatically expanded the exemption |
| 2019-2021 | $26 million | |
| 2022 | $27 million | |
| 2023 | $29 million | Still quoted in older study material |
| 2024 | $30 million | |
| 2025 | $31 million | [Rev. Proc. 2024-40](https://www.irs.gov/pub/irs-drop/rp-24-40.pdf) |
| 2026 | **$32 million** | [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) |
| 2027 | **$33 million** | [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) |

### What the Exemption Provides

The small contractor exemption simultaneously unlocks several benefits:

| Benefit | Without Exemption | With Exemption |
|---------|------------------|----------------|
| Contract method | Must use PCM (10% method elective) | Contracts of 2 years or less: CCM, exempt-contract PCM, cash, or accrual. Longer non-residential contracts still need PCM |
| Cost capitalization | Section 460(c) allocation; Section 263A for inventory, self-constructed assets, and exempt residential contracts | Exempt from UNICAP |
| Inventory method | Section 471 inventories | May treat inventory as non-incidental materials or follow its books |
| Look-back interest | Required for PCM contracts | Not required for exempt contracts (regular tax) |
| Overall accounting method | C corporations, and partnerships with a C corporation partner, must use accrual | Can use cash method |

S corporations and partnerships without C corporation partners are not covered by the Section 448 cash method ban in the first place, whatever their size (tax shelters excepted). Their long-term contracts still need PCM once they are large.

### The 3-Year Gross Receipts Test -- Details

**What counts as "gross receipts":**

- Total sales (net of returns and allowances)
- Service revenue (including contract revenue)
- Interest, dividends, rents, royalties
- Net gains from sales of capital assets (proceeds less adjusted basis)
- Tax-exempt interest
- ALL revenue from ALL trades or businesses

**What does NOT count:**

- Loan proceeds and repayments of loan principal
- Sales tax collected from customers and passed on to the state, where the tax is legally imposed on the customer

**Short tax years:** Annualize by multiplying actual receipts by 12 and dividing by the number of months in the short year.

**New businesses:** If the business has not been in existence for 3 years, use the years it has existed. A brand-new business automatically qualifies (zero prior-year receipts).

### Aggregation Rules

**This is a critical exam topic.** Related entities must aggregate their gross receipts:

- **Controlled groups of corporations** (Section 52(a)): parent-subsidiary groups at **more than 50%** ownership
- **Businesses under common control, including partnerships, LLCs, and proprietorships** (Section 52(b)): parent-subsidiary groups at more than 50%, and **brother-sister groups**, where the same five or fewer individuals, estates, or trusts (a) together own at least 80% of each business, counting only people who own part of every business, and (b) have more than 50% identical ownership
- **Affiliated service groups** (Section 414(m)) and arrangements covered by Section 414(o)

See the IRS [aggregation FAQs](https://www.irs.gov/node/82166). Attribution between family members can change the answer, so confirm actual ownership charts before relying on a conclusion.

**Example (2026 tax year):**

Construction Co. A has $20M average gross receipts
Construction Co. B has $14M average gross receipts
Both are owned 100% by the same individual (brother-sister group)
Combined: $34M -- EXCEEDS the $32M threshold for 2026
Result: Neither company qualifies for the small contractor exemption

If the combined average had been exactly $32M, both would have passed: the test is "does not exceed."

**Exam Alert:** Aggregation is a classic trap in small contractor exemption questions. Always check for related entities. A contractor with $15M in gross receipts might be a "large contractor" if its related entities push the combined average over the threshold.

### Planning Opportunities

1. **Monitor the threshold annually** -- being close to the limit ($32M for 2026, $33M for 2027) requires careful planning
2. **Separate unrelated businesses** -- if genuinely unrelated, separate entities may each qualify
3. **Year-end timing** -- deferring a project close to year-end can keep receipts below the threshold
4. **Entity restructuring** -- but be wary of anti-abuse rules and substance-over-form challenges

---

## 6. Look-Back Interest -- Complete Walkthrough

### What It Is

When a long-term contract accounted for under PCM is completed, the taxpayer must **"look back"** and recalculate the tax that **would have been owed** each year if the taxpayer had used the **actual** (final) total contract costs and price instead of the **estimated** amounts used during the contract.

**The logic:** During the contract, you estimated costs and recognized income based on those estimates. After the contract is done, you know the real numbers. The IRS wants to know: did you under-report or over-report income in each prior year?

- If you **under-reported** income in a prior year (because actual costs were lower, meaning actual % complete was higher), you **owe interest** to the IRS
- If you **over-reported** income in a prior year, the IRS **owes you interest**

### Step-by-Step Calculation

**Step 1:** Determine actual total allocable contract costs (known at completion)

**Step 2:** Recalculate the percentage of completion for each prior year using actual costs:

```
Actual % Complete (Year X) = Cumulative Costs Through Year X / Actual Total Contract Costs
```

**Step 3:** Recalculate cumulative revenue for each prior year:

```
Actual Revenue (Year X) = Actual Contract Price x Actual % Complete (Year X)
```

**Step 4:** Determine the difference between actual revenue and originally reported revenue for each year

**Step 5:** Calculate the tax effect of the difference (multiply by marginal tax rate)

**Step 6:** Apply the IRS **overpayment** rate, compounded daily, from the due date (without extensions) of each prior year's return to the due date of the return for the completion year, or its filing date if earlier

**Step 7:** Net the interest owed and interest receivable on Form 8697

### Worked Example

**Contract:** $5,000,000 fixed price, 3-year duration (Year 1, Year 2, Year 3)

**Original estimates and reporting:**

| | Year 1 | Year 2 | Year 3 |
|--|--------|--------|--------|
| Costs incurred (current year) | $1,200,000 | $1,740,000 | $1,460,000 |
| Cumulative costs | $1,200,000 | $2,940,000 | $4,400,000 |
| Estimated total costs (at year-end) | $4,000,000 | $4,200,000 | $4,400,000 (actual) |
| Original % complete | 30.00% | 70.00% | 100% |
| Cumulative revenue (as reported) | $1,500,000 | $3,500,000 | $5,000,000 |
| Current year revenue (as reported) | $1,500,000 | $2,000,000 | $1,500,000 |

**Now look back using actual total costs ($4,400,000):**

| | Year 1 | Year 2 |
|--|--------|--------|
| Cumulative costs | $1,200,000 | $2,940,000 |
| **Actual** total costs | $4,400,000 | $4,400,000 |
| **Actual** % complete | 27.27% | 66.82% |
| **Actual** cumulative revenue | $1,363,636 | $3,340,909 |
| **Originally reported** cumulative revenue | $1,500,000 | $3,500,000 |
| **Difference** | ($136,364) over-reported | ($159,091) over-reported |

**Year 1 Analysis:**
- Over-reported revenue by $136,364
- Assuming 21% corporate tax rate: $136,364 x 21% = **$28,636 tax overpayment**
- IRS owes the taxpayer interest on $28,636 from the due date of Year 1's return to the due date of Year 3's return

**Year 2 Analysis:**
- Over-reported current year revenue. Cumulative was over-reported by $159,091, but Year 1 was already over by $136,364.
- Year 2 incremental over-reporting: $159,091 - $136,364 = $22,727
- Tax effect: $22,727 x 21% = **$4,773 tax overpayment**
- IRS owes interest on $4,773 from due date of Year 2's return to due date of Year 3's return

**Year 3 (Completion Year) -- Self-Correcting:**
- Revenue reported in Year 3: $1,500,000
- Year 3 revenue using actual costs: $5,000,000 - $3,340,909 = $1,659,091
- Reported Year 3 revenue was $159,091 **lower** than the actual-cost figure, which exactly reverses the $159,091 over-reported by the end of Year 2. Total income is the same either way; only the timing differed. That is why look-back charges interest, not tax, and only for pre-completion years

**Interest Calculation (Simplified):**

Assume an IRS overpayment rate of 5% (illustrative; the rate changes quarterly) and simple interest:
- Year 1 return due date to Year 3 return due date = 2 years
- Year 2 return due date to Year 3 return due date = 1 year

Interest owed TO taxpayer:
- Year 1: $28,636 x 5% x 2 years = **$2,864**
- Year 2: $4,773 x 5% x 1 year = **$239**
- **Total interest receivable: $3,103**

The taxpayer files Form 8697 for the Year 3 completion year and claims $3,103 in look-back interest. A form that claims a refund is filed separately from the income tax return; see the [Form 8697 instructions](https://www.irs.gov/instructions/i8697).

**Exam Alert:** In this example, costs came in HIGHER than estimated, so the taxpayer OVER-reported income in early years and receives interest BACK. If costs had come in LOWER, the taxpayer would have UNDER-reported and would OWE interest. The direction of the adjustment depends on whether actual costs were higher or lower than estimates.

### Form 8697

- Filed for the tax year the contract is completed: attached to the return if interest is owed, filed separately if a refund is due
- Reports each year's hypothetical tax recalculation
- Nets interest owed and receivable across all years and all contracts completed that year
- **One rate runs both ways:** the overpayment rate under Section 6621(a)(1), compounded daily. The higher underpayment rate is not used ([Form 8697 instructions](https://www.irs.gov/pub/irs-pdf/i8697.pdf))

### De Minimis Exceptions

**1. Small contract exception (mandatory).** Look-back does not apply if **both** are true:

- The contract is completed within 2 years of the contract commencement date (the December 2025 [Form 8697 instructions](https://www.irs.gov/pub/irs-pdf/i8697.pdf) mention 3 years for contracts entered into after July 4, 2025, but [Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf) does not list a change to the look-back rule; use 2 years for study and check with a tax advisor on a real contract), **and**
- The gross contract price does not exceed the **lesser of** $1,000,000 **or** 1% of the contractor's average annual gross receipts for the 3 prior tax years

The $1,000,000 figure is **not** indexed for inflation.

**2. 10% rule (elective).** A taxpayer may elect not to apply look-back to a contract if, for each prior contract year, cumulative taxable income as reported is within 10% of the cumulative income recomputed with actual figures.

**Exam Alert:** Check every condition before you calculate. A $900,000 contract finished in 18 months escapes look-back only if 1% of average gross receipts is at least $900,000, meaning average receipts of $90M or more. A contractor averaging $50M has a $500,000 ceiling, so look-back **does** apply to that contract. And a $900,000 contract that takes 3 years to finish fails the 2-year condition.

---

## 7. TCJA Impact on Construction -- Complete Analysis

The Tax Cuts and Jobs Act (TCJA, 2017) significantly changed the tax landscape for construction contractors, and the One Big Beautiful Bill Act (OBBBA, 2025) made most of those changes permanent. Three provisions are especially important.

### Section 199A -- Qualified Business Income (QBI) Deduction

**What it is:** A 20% deduction on "qualified business income" (QBI) from pass-through entities (S-Corps, partnerships, sole proprietorships). Effectively reduces the top individual rate on business income from 37% to 29.6%.

**Good news for construction:** Construction is **NOT** a Specified Service Trade or Business (SSTB). SSTBs include health, law, accounting, actuarial science, performing arts, consulting, athletics, financial services, brokerage, and businesses built on endorsements or a personality's name and likeness (the regulations read the "reputation or skill" category that narrowly).

- **Engineering and architecture firms** are excluded from the SSTB list by statute
- **General contractors, specialty subcontractors, heavy civil** -- NOT SSTBs
- A separate **consulting** business (for example, stand-alone construction consulting) can be an SSTB

**W-2 Wages and UBIA Limitation:**

For taxpayers above the phase-in threshold, the QBI deduction is limited to the GREATER of:

- **50% of W-2 wages** paid by the qualified trade or business, OR
- **25% of W-2 wages** paid + **2.5% of the unadjusted basis immediately after acquisition (UBIA)** of qualified property

**Phase-in thresholds (taxable income before the QBI deduction):**

| Tax year | Filing Status | Phase-in Begins | Phase-in Ends |
|----------|--------------|----------------|---------------|
| **2026** | Single / Head of Household | **$201,750** | **$276,750** |
| **2026** | Married Filing Jointly | **$403,500** | **$553,500** |
| 2027 | Single / Head of Household | $208,300 | $283,300 |
| 2027 | Married Filing Jointly | $416,600 | $566,600 |
| 2025 | Single / Married Filing Jointly | $197,300 / $394,600 | $247,300 / $494,600 |

Sources: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) and [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf). OBBBA widened the range to $75,000 / $150,000 starting in 2026.

Below the phase-in: full 20% deduction, no limitations
Within the phase-in: limitations are partially applied
Above the phase-in: full W-2/UBIA limitation applies

**Worked Example -- Construction S-Corp (2026):**

```
ABC Construction, Inc. (S-Corp)
Owner: Pat (sole shareholder, MFJ, other income $50,000)
QBI from S-Corp: $600,000
W-2 wages paid (total, all employees): $1,200,000
UBIA of qualified property (equipment, vehicles): $800,000
Pat's taxable income before QBI: $650,000 (above the $553,500 top of the range)

Step 1: Calculate tentative QBI deduction
  20% x $600,000 = $120,000

Step 2: Apply W-2/UBIA limitation (since above threshold)
  Option A: 50% of W-2 wages = 50% x $1,200,000 = $600,000
  Option B: 25% of W-2 wages + 2.5% of UBIA = (25% x $1,200,000) + (2.5% x $800,000)
           = $300,000 + $20,000 = $320,000
  Greater of A or B = $600,000

Step 3: QBI deduction = lesser of Step 1 and Step 2
  Lesser of $120,000 and $600,000 = $120,000

Step 4: Overall limit = 20% x (taxable income before QBI - net capital gain)
  20% x $650,000 = $130,000 -- not binding

Pat's QBI deduction: $120,000
Tax savings at Pat's 35% marginal rate: $120,000 x 35% = $42,000
(2026 MFJ: 35% applies from $512,450 to $768,700 of taxable income)
```

**Exam Alert:** Self-performing contractors usually pass the W-2 wages test because they are labor-intensive. Watch the exceptions: a construction manager or developer that subs out nearly everything may have few W-2 wages. Also remember: the deduction cannot exceed 20% of taxable income (before the QBI deduction) reduced by net capital gain.

**Section 199A is permanent.** The scheduled expiration after December 31, 2025 was repealed by OBBBA, and the rate stays at **20%** (the 23% rate in the House bill was not enacted). See this [RSM summary](https://www.rsmus.com/insights/services/business-tax/obbba-tax-qbi-deduction).

### Bonus Depreciation -- Section 168(k)

**Current rule: 100%, permanent**, for qualified property **acquired after January 19, 2025** ([Notice 2026-11](https://www.irs.gov/pub/irs-drop/n-26-11.pdf)). The test is the acquisition date, which for purchased property is generally the date of the written binding contract -- not the date the equipment is placed in service.

| Property acquired | Placed in service | Bonus Depreciation % |
|-------------------|-------------------|---------------------|
| **After January 19, 2025** | Any later year | **100%** |
| Before January 20, 2025 | 2025 | 40% |
| Before January 20, 2025 | 2026 | 20% |
| Before January 20, 2025 | 2027 and later | 0% |
| (History) After September 27, 2017 | Through 2022 / 2023 / 2024 | 100% / 80% / 60% |

The second, third, and fourth rows are the old TCJA phase-down, which survives only for property under binding contract before January 20, 2025.

**Key TCJA change that remains:** Bonus applies to both **new AND used property** (pre-TCJA, bonus was for new property only). This is huge for construction companies that buy used equipment.

**Qualifying construction property:**

- Heavy equipment (excavators, cranes, loaders, dozers)
- Trucks and trailers (may be subject to listed property rules)
- Small tools and equipment
- Office furniture and equipment
- Computer systems
- Land improvements (paving, fencing, landscaping -- 15-year MACRS, eligible for bonus)

**NOT eligible for bonus depreciation:**

- Real property (buildings, structures) -- unless QIP (see below). A separate elective 100% deduction exists for **qualified production property** (Section 168(n)), but it is for factory-type buildings used by their owner in manufacturing, production, or refining, not for contractors' offices or shops
- Property used outside the U.S.
- Property from related parties (certain transactions)

**Qualified Improvement Property (QIP):**

- Interior improvements to nonresidential real property
- 15-year MACRS life (corrected by CARES Act from 39-year)
- Eligible for bonus depreciation
- Relevant for contractors doing tenant build-outs

**Section 179 Interaction:**

| Feature | Section 179 | Bonus Depreciation |
|---------|-------------|-------------------|
| Annual limit | $2,500,000 (2025) / **$2,560,000 (2026)** / $2,640,000 (2027) | Unlimited |
| Phase-out threshold | $4,000,000 (2025) / **$4,090,000 (2026)** / $4,230,000 (2027), dollar for dollar | No phase-out |
| Taxable income limitation | Yes (cannot create a loss) | No (can create/increase a loss) |
| State treatment | Varies widely; many states decouple | Varies; many states decouple |
| Election | Elective (property-by-property) | Automatic (opt-out available) |
| Property type | Tangible personal property + QIP + roofs, HVAC, fire protection, alarm, and security systems on nonresidential buildings | Property with a MACRS life of 20 years or less, including used property and QIP |

Section 179 sources: [Form 4562 instructions](https://www.irs.gov/instructions/i4562) (2025), [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026), [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027).

**Strategy:** For federal tax, 100% bonus alone usually gives a full write-off. Section 179 is still useful for state tax (some states follow Section 179 in whole or part but not bonus; others cap both) and for choosing assets one at a time. When both are used, Section 179 is applied first, then bonus on the remaining basis. Check each state.

**Listed Property Rules for Vehicles:**

Passenger automobiles have annual depreciation caps. For vehicles placed in service in 2026 ([Rev. Proc. 2026-15 summary](https://www.journalofaccountancy.com/news/2026/mar/irs-issues-higher-2026-depreciation-limits-for-passenger-automobiles/)):

| Year | With Bonus | Without Bonus |
|------|-------------------|---------------------|
| Year 1 | $20,300 | $12,300 |
| Year 2 | $19,800 | $19,800 |
| Year 3 | $11,900 | $11,900 |
| Year 4+ | $7,160 | $7,160 |

**Exception:** Trucks, vans, and SUVs rated over 6,000 lbs GVWR are NOT subject to the passenger auto limits. SUVs over 6,000 and up to 14,000 lbs have their own Section 179 cap ($32,000 for 2026), but bonus depreciation has no such cap. An $80,000 heavy-duty pickup acquired and placed in service in 2026 and used 100% for business can be fully expensed; business use must exceed 50%, and only the business-use share is deductible.

**Exam Alert:** Know that 100% bonus is back and that the **acquisition date** decides the rate; a question set in 2023 or 2024 may still expect 80% or 60%. Also know that Section 179 has a taxable income limitation but bonus depreciation does not -- this distinction is commonly tested.

### Section 163(j) -- Business Interest Limitation

**The rule:** Business interest deductions are limited to:

```
Business Interest Income + 30% of Adjusted Taxable Income (ATI) + Floor Plan Financing Interest
```

**Important:** For tax years beginning after December 31, 2024, ATI again **adds back** depreciation, amortization, and depletion (an EBITDA-style base). The tighter EBIT-style base applied only to 2022-2024 ([IRS Q&As](https://www.irs.gov/newsroom/questions-and-answers-about-the-limitation-on-the-deduction-for-business-interest-expense)). Disallowed interest carries forward indefinitely.

**Small business exception:** Taxpayers that pass the same gross receipts test as the small contractor exemption ($32M for 2026, $33M for 2027) are exempt from Section 163(j), unless they are tax shelters.

**Electing Real Property Trade or Business:**

Construction companies can elect to be treated as an "electing real property trade or business" to be exempt from the 163(j) limitation. However, there is a trade-off:

| | Without Election | With Election |
|--|-----------------|---------------|
| Interest deduction | Limited to 30% of ATI | Unlimited |
| Depreciation method | Regular MACRS (GDS) | Must use ADS for nonresidential real property, residential rental property, and QIP |
| Bonus depreciation | Available, including on QIP | NOT available on QIP; still available on equipment |
| Recovery periods | Nonresidential 39 yr, residential rental 27.5 yr, QIP 15 yr | Nonresidential 40 yr, residential rental 30 yr, QIP 20 yr |
| Can it be undone? | -- | Generally irrevocable. [Rev. Proc. 2026-17](https://www.bdo.com/insights/tax/irs-provides-section-163-j-guidance-on-withdrawing-real-property-trade-or-business-elections) allowed withdrawal of certain 2022-2024 elections, but that window closed October 15, 2026 |

**When the election makes sense:**

- Highly leveraged companies with significant interest expense
- Companies whose lost interest deduction is worth more than the bonus depreciation they would give up on QIP
- Companies that have already fully depreciated their real property

**When to avoid the election:**

- Companies with significant new real property acquisitions
- Companies where bonus depreciation on QIP exceeds interest limitation savings
- Companies not close to the 30% ATI limit

**Exam Alert:** Know the 163(j) election trade-off: you give up bonus depreciation on QIP, and accept longer lives on buildings, to get unlimited interest deductions. Equipment depreciation is not affected.

---

## 8. Entity Selection Comparison Chart

| Factor | C-Corp | S-Corp | Partnership/LLC | Sole Proprietorship |
|--------|--------|--------|-----------------|---------------------|
| **Federal tax rate** | Flat 21% | Pass-through (up to 37%) | Pass-through (up to 37%) | Pass-through (up to 37%) |
| **Pass-through taxation** | No (double tax on distributions) | Yes | Yes | Yes |
| **QBI deduction (199A)** | Not available (already at 21%) | Available (effective rate ~29.6%) | Available (effective rate ~29.6%) | Available (effective rate ~29.6%) |
| **Self-employment tax** | Wages only (officer comp required) | Wages only (reasonable comp required) | Generally subject to SE tax on distributive share | Subject to SE tax on all net earnings |
| **SE tax planning** | N/A | Set "reasonable comp" + distributions | Limited partners: statutory exclusion, but courts are split on who qualifies (see Section 12); general partners subject | No planning opportunity |
| **Fringe benefits** | Deductible; tax-free to shareholder-employees | >2% shareholders: NOT tax-free (health insurance, group life, etc.) | Partners: generally NOT tax-free | NOT deductible (except health insurance above-the-line) |
| **Accumulated earnings** | Subject to accumulated earnings tax (beyond $250K) | No issue (income passes through) | No issue (income passes through) | No issue (income passes through) |
| **Bonding preference** | Strong (retained earnings build balance sheet) | Moderate (pass-through can reduce retained equity) | Moderate to weak (depends on partner capital) | Weak |
| **Surety preference** | Preferred (corporate financial statements) | Acceptable | Acceptable | Least preferred |
| **Ownership flexibility** | Unlimited shareholders, multiple classes of stock | Max 100 shareholders, one class of stock; owners limited to US individuals, certain trusts and estates, and certain exempt organizations including ESOPs (no corporations or partnerships) | Unlimited partners, flexible allocations | Single owner only |
| **Estate planning** | Stock basis step-up at death; corporate assets keep old basis | Stock basis step-up at death; corporate assets keep old basis | Basis step-up, plus inside step-up with a Section 754 election | Direct basis step-up in the assets |
| **M&A flexibility** | Most flexible (stock deals, asset deals, mergers) | Limited (single class of stock, S election issues) | Flexible (units, interests, 754 elections) | Limited (asset sale only) |
| **State tax implications** | Subject to state corporate income tax | Some states tax at entity level | Some states tax at entity level | State individual income tax |
| **Conversion flexibility** | Can elect S status if eligible, but built-in gains tax applies to pre-conversion gain for 5 years | Can convert to C-Corp (but loss of S status) | Can convert (but complex) | Can incorporate |
| **Loss utilization** | Losses trapped in entity | Losses pass to shareholders (basis/at-risk/passive limits) | Losses pass to partners (basis/at-risk/passive limits) | Losses on personal return (at-risk/passive limits) |
| **Payroll tax optimization** | Officer comp must be "reasonable" | Reasonable comp required; distributions avoid payroll tax | Guaranteed payments for services subject to SE tax | All income subject to SE tax |

### Construction-Specific Considerations

**C-Corp advantages for construction:**
- Flat 21% rate locks in tax savings for profitable companies
- Retained earnings build bonding capacity
- Sureties often prefer C-Corps
- Fringe benefits (health insurance, group life) deductible and tax-free

**S-Corp advantages for construction:**
- QBI deduction reduces effective rate to ~29.6%
- SE tax savings on distributions above reasonable compensation
- No accumulated earnings tax concern
- Single layer of tax on sale of business

**Partnership/LLC advantages for construction:**
- Most flexible for joint ventures
- Special allocations of income/loss
- Section 754 step-up election
- No reasonable compensation requirement
- Best for project-specific entities

**Exam Alert:** Entity selection questions often present a scenario and ask which entity type is "best." There is rarely one right answer -- look for the specific factors the question emphasizes (bonding? SE tax? QBI? ownership flexibility?). The most commonly tested trade-off is C-Corp 21% rate vs. S-Corp pass-through with QBI deduction.

---

## 9. Multi-State Tax Issues

### Physical Presence Nexus

Construction creates nexus in nearly every state where work is performed:

- **Job sites** create physical presence nexus, usually from the first day
- **Equipment** stored or used in a state creates nexus
- **Employees** working in a state create nexus (even temporarily)
- **Subcontractors** may or may not create nexus (varies by state)

**Duration-based thresholds (some states):**

- Some states require physical presence for a minimum number of days (e.g., 15 days, 30 days)
- Others have no minimum -- any presence creates nexus
- **P.L. 86-272** protects solicitation of orders for tangible personal property, but does NOT protect service providers (i.e., contractors)

### Economic Nexus (Post-Wayfair)

The 2018 *South Dakota v. Wayfair* decision upheld economic nexus for sales tax. Many states have extended the concept to income tax:

- **Factor presence nexus:** Having property, payroll, or sales exceeding a threshold (commonly $50K-$500K) in a state
- **Construction companies** almost always exceed these thresholds when working in a state

### Income Apportionment

Multi-state contractors must apportion income among states. Most states use a formula based on some combination of:

| Factor | Description | Construction Issues |
|--------|-------------|-------------------|
| **Sales/Revenue** | Revenue sourced to each state | Contract revenue sourced to where construction occurs |
| **Payroll** | Compensation paid in each state | Workers may be in multiple states; mobile workforce issues |
| **Property** | Property owned/rented in each state | Equipment moves between states; rented vs. owned |

**Common formulas:**

- **Single sales factor:** Increasingly adopted; simplifies for out-of-state contractors (revenue where work performed)
- **Three-factor (equal weight):** Property + Payroll + Sales, each weighted 1/3
- **Three-factor (double-weighted sales):** Property + Payroll + 2x Sales, divided by 4

**Construction-specific sourcing:**

- Revenue is generally sourced to the state where the construction project is located
- If a contract spans multiple states (e.g., a pipeline), revenue may need to be allocated among states
- Cost-plus contracts may be sourced differently than fixed-price contracts in some states

### State Withholding Requirements

- Most states require withholding on employee wages earned in that state
- **Mobile workforce rules** vary -- some states have de minimis exceptions (e.g., more than 30 days)
- Reciprocal agreements between some states reduce compliance burden
- **Nonresident withholding** on pass-through entity income is required by many states

### Sales and Use Tax on Materials

This area varies **dramatically** by state:

| State Approach | Description | Examples |
|---------------|-------------|---------|
| **Contractor as consumer** | Contractor pays sales or use tax on materials; no separate tax on the contract price | A common approach for lump-sum real property improvements |
| **Contractor as retailer** | Contractor buys materials for resale and charges the customer tax on the contract price or the materials | Washington custom construction for private owners (full contract price); Texas separated contracts (materials) |
| **Depends on contract or work type** | Lump-sum vs. separated, or new construction vs. repair | Texas: lump-sum new construction = contractor pays tax on materials, but nonresidential repair and remodeling is taxable on labor **and** materials ([Pub. 94-116](https://comptroller.texas.gov/taxes/publications/94-116.php)) |

**Common issues:**

- **Fabrication vs. installation:** Materials fabricated off-site may be taxed differently
- **Real property vs. personal property:** Installation into real property often changes the tax treatment
- **Government contracts:** Do not assume an exemption. Sales *to* a government are often exempt, but many states still tax the contractor's own purchases unless a specific exemption or agency arrangement applies
- **Equipment:** Rentals and purchases of the contractor's equipment are commonly taxable even on exempt jobs
- **Interstate purchases:** Use tax applies when materials are purchased out-of-state and used in-state (usually with credit for tax already paid)

### Contractor Licensing and Registration

- Most states require contractor licensing for work performed in the state
- **Failure to register** can result in penalties, inability to enforce contracts, or criminal charges
- Some states require registration for tax purposes separate from licensing
- **Composite returns:** Some states allow or require pass-through entities to file composite returns for nonresident owners

**Exam Alert:** Multi-state questions often focus on (1) what creates nexus, (2) how revenue is apportioned, and (3) sales tax treatment of materials. Remember that a job site almost always creates physical nexus, and P.L. 86-272 does NOT protect construction or other services.

---

## 10. R&D Tax Credits in Construction

### Overview

The Research and Development (R&D) tax credit (Section 41) can apply to construction companies, but contractor claims get close IRS attention. The four-part test **and** the funded research rule below both have to be met.

**Funded research -- the main barrier for contractors.** Research is excluded to the extent it is funded by the customer. As a rule, the contractor must (1) bear the economic risk, meaning payment depends on success (many fixed-price contracts, but rarely time-and-materials or cost-plus), and (2) keep substantial rights in the results. Read the contract before computing a credit.

**Related deduction rule:** Domestic research costs are again deductible when incurred for tax years beginning after December 31, 2024 (Section 174A). They had to be amortized over 5 years for 2022-2024. A taxpayer claiming the credit must reduce the deduction or elect a reduced credit under Section 280C(c).

### Qualifying Activities

The four-part test (all must be met):

1. **Permitted purpose:** Developing or improving a product, process, technique, formula, or invention
2. **Technological uncertainty:** Uncertainty about capability, method, or design at the outset
3. **Process of experimentation:** Systematic evaluation of alternatives (modeling, simulation, trial and error)
4. **Technological in nature:** Relies on principles of engineering, physics, chemistry, biology, or computer science

**Activities that may qualify (only if all four parts are met on the facts):**

| Activity | Why It May Qualify |
|----------|-----------------|
| Developing new construction methods for unusual site conditions | Technological uncertainty about whether method will work |
| Engineering alternative structural designs | Process of experimentation to meet load, seismic, or wind requirements |
| Designing energy-efficient building systems | Uncertainty about achieving performance targets |
| Testing new materials or applications | Evaluating capability and methodology |
| Developing means and methods for complex installations | Uncertainty about constructability |
| Creating custom formwork or shoring systems | Engineering design with process of experimentation |
| BIM/VDC work to develop and test technical solutions (not routine clash detection) | Systematic evaluation using engineering principles |
| Value engineering alternatives | Process of experimentation with technological uncertainty |
| Environmental remediation methods | Uncertainty about effectiveness of approach |
| Seismic retrofit engineering | Design alternatives evaluated against performance criteria |

**Activities that do NOT qualify:**

- Routine construction using established methods
- Adapting existing designs without uncertainty
- Cosmetic changes (paint, finishes) without performance goals
- Market research or surveys
- Management studies (non-technical)
- Quality control testing of known methods

### Calculation Methods

**Regular Credit (Section 41(a)):**

```
Credit = 20% x (Current Year QREs - Base Amount)

Base Amount = Fixed-base percentage x Average Annual Gross Receipts (prior 4 years)
Fixed-base percentage = QREs / Gross Receipts for 1984-1988 (capped at 16%); start-up companies use a statutory percentage
Base Amount cannot be less than 50% of current year QREs
```

**Simplified Alternative (ASC) -- Most common for construction:**

```
Credit = 14% x (Current Year QREs - 50% of Average QREs for prior 3 years)
```

If no QREs in any of the prior 3 years: Credit = 6% x Current Year QREs

**Qualified Research Expenses (QREs):**

- Wages for employees performing or supervising qualified research
- Supplies used in qualified research
- 65% of amounts paid to outside contractors for qualified research (75% for qualified research consortia; 100% for certain energy research)

### Documentation Requirements

**Contemporaneous documentation is critical:**

- Project descriptions and technical narratives
- Time records (who worked on what, how many hours)
- Technical meeting notes
- Engineering calculations and design iterations
- Testing results and analysis
- Cost records (wages, supplies, contractor costs)
- Email/correspondence documenting technical challenges

**IRS audit approach:**

- The IRS has increased scrutiny of R&D credits
- Must demonstrate the four-part test for each activity
- "Nexus" between expenses claimed and qualified activities
- Cannot claim entire project cost -- only the portion related to qualified research

### Common Construction R&D Claims

**Example claim for a mid-size general contractor:**

| Category | QREs | Credit (ASC method) |
|----------|------|-------------------|
| Structural engineering wages | $180,000 | |
| Field engineering wages (qualifying portion) | $120,000 | |
| Outside engineering contractors (65%) | $65,000 | |
| Supplies (testing materials, prototypes) | $35,000 | |
| **Total QREs** | **$400,000** | |
| Less: 50% of 3-year average QREs ($350,000 avg) | ($175,000) | |
| Excess QREs | $225,000 | |
| **Credit (14% x $225,000), before any Section 280C(c) reduction** | | **$31,500** |

**Exam Alert:** R&D credit questions typically test whether an activity meets the four-part test. The most common trap: confusing routine construction with qualifying research. The key word is "uncertainty" -- was there genuine technical uncertainty about whether the approach would work? If the contractor has done the same thing 100 times before, it does not qualify.

---

## 11. Accounting Method Changes (Form 3115)

### When a Change Is Required

A contractor must file Form 3115 (Application for Change in Accounting Method) when:

- Switching from CCM to PCM (or vice versa)
- Switching from cash to accrual method (or vice versa)
- Changing cost allocation methods
- Changing how contract completion is determined
- Adopting or discontinuing UNICAP
- Any change in the overall method of accounting for long-term contracts

### Automatic vs. Non-Automatic Changes

| Type | Description | Examples | Process |
|------|-------------|---------|---------|
| **Automatic** | IRS pre-approved method changes | Many Section 460 contract method changes, cash to accrual, adopting UNICAP -- check the current IRS list of automatic changes for eligibility | File Form 3115 with return; no user fee |
| **Non-automatic** | Requires IRS consent | Unusual method changes, changes that do not fit automatic categories | File Form 3115 in advance; user fee ([$13,225 for 2026](https://www.irs.gov/irb/2026-01_IRB), with reduced fees for smaller taxpayers) |

**Key automatic changes for construction:**

- Change from overall cash to overall accrual method, and small taxpayers' change to the overall cash method
- Changes in method for exempt long-term contracts under Section 460, including to CCM where eligible
- Change to CCM or another exempt method for residential construction contracts ([Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf), cut-off basis)
- Change in method of accounting for UNICAP costs

### Section 481(a) Adjustment

When changing most accounting methods, a "Section 481(a) adjustment" must be calculated to prevent income from being duplicated or omitted during the transition. **Long-term contract method changes are the big exception: they are made on a cut-off basis with no Section 481(a) adjustment** (see below).

**Calculation:**

```
Section 481(a) Adjustment = Income under NEW method (as of beginning of change year)
                          - Income under OLD method (as of beginning of change year)
```

**Positive adjustment (income increases under new method):**

- Generally spread over **4 tax years** (25% per year)
- Accelerated if taxpayer ceases to exist, or substantially all assets are transferred

**Negative adjustment (income decreases under new method):**

- Recognized entirely in the **year of change** (Year 1)
- This is favorable -- immediate deduction

**Example -- Switching from Accrual to Cash Method:**

```
Accounts receivable (income already recognized under accrual): $800,000
Accounts payable (expenses already deducted under accrual): $500,000

Section 481(a) adjustment = -$800,000 + $500,000 = -$300,000 (negative)

Result: $300,000 deduction in Year 1 (favorable -- immediate recognition)
```

**Long-Term Contract Changes -- Cut-Off Basis, No Section 481(a) Adjustment:**

Under Reg. 1.460-4(g), a taxpayer-initiated change in the method used for long-term contracts is made **only on a cut-off basis**: the new method applies to contracts entered into on or after the start of the year of change, and a Section 481(a) adjustment is neither permitted nor required ([Reg. 1.460-4](https://www.law.cornell.edu/cfr/text/26/1.460-4); [IRS practice unit](https://www.eitc.irs.gov/pub/fatca/int_practice_units/MAT_C_213_01_02.pdf)).

```
A calendar-year contractor on CCM first fails the gross receipts test for 2026.

Contract A, signed in 2025 when it qualified for the exemption:
  Stays on CCM until completion. Income PCM would have reported by
  12/31/2025 ($2,000,000 revenue) is NOT picked up through Section 481(a).

Contract B, signed in 2026 (commercial):
  Must use PCM from the start.
```

**Exam caution:** Some CCIFP study materials, including earlier versions of this guide, teach that moving from CCM to PCM produces a positive Section 481(a) adjustment spread over 4 years. That spread is the general rule for changes such as **cash to accrual**. It is not how the Section 460 regulations treat long-term contracts. Read the question for whether it asks about the overall method or the contract method.

### Common Construction Industry Method Changes

1. **CCM to PCM** -- exceeding the gross receipts threshold: PCM for contracts entered into from that year on; earlier exempt contracts finish on CCM; no Section 481(a) adjustment
2. **PCM to CCM** -- falling below the threshold or newly exempt contract types: applies to new contracts only (cut-off basis); no Section 481(a) adjustment
3. **Cash to accrual** (C corporations and partnerships with C corporation partners that exceed the threshold) -- positive or negative Section 481(a) adjustment, depending on AR vs. AP
4. **Adopting UNICAP** -- exceeding the threshold: Section 481(a) adjustment, normally positive because previously deducted costs are capitalized into inventory
5. **Changing overall cash or accrual method when the taxpayer also has long-term contracts** -- the overall change has a Section 481(a) adjustment; the exempt long-term contracts follow their own rules

### Advance Consent Procedures

For non-automatic changes:

1. File Form 3115 **during the tax year** of the desired change (not with the return)
2. Pay the user fee ($13,225 for 2026; reduced fees for smaller taxpayers)
3. Include detailed explanation of current and proposed methods
4. Provide the Section 481(a) adjustment calculation
5. IRS reviews and issues a ruling letter (may take 6-12 months)

**Exam Alert:** Keep two situations apart. (1) **Overall method change, cash to accrual:** Section 481(a) adjustment; positive amounts are spread over 4 years, negative amounts are taken in Year 1. (2) **Long-term contract change, CCM to PCM:** cut-off basis, new contracts only, no Section 481(a) adjustment.

---

## 12. K-1 Issues for Construction JVs

Construction joint ventures are typically structured as partnerships (or LLCs taxed as partnerships). Each partner receives a Schedule K-1 reporting their share of income, deductions, credits, and other items.

### Allocating Income and Losses

**General rule:** Allocations must have "substantial economic effect" under Section 704(b).

**Common allocation methods in construction JVs:**

| Method | Description | When Used |
|--------|-------------|-----------|
| **Percentage interests** | Simple pro-rata based on ownership | Most common for straightforward JVs |
| **Special allocations** | Different percentages for different items | When partners contribute differently (one provides equipment, another provides labor) |
| **Targeted allocations** | Designed to achieve specific capital account balances | Complex deals with preferred returns |
| **Waterfall allocations** | Tiered returns (preferred return, then catch-up, then residual) | When one partner is the "money partner" |

### At-Risk Limitations (Section 465)

Each partner can only deduct losses to the extent they are "at risk" in the activity:

**Amounts at risk include:**
- Cash contributions
- Adjusted basis of property contributed
- Recourse debt for which the partner is personally liable
- Qualified nonrecourse financing (for real property only)

**Amounts NOT at risk:**
- Nonrecourse debt (except qualified nonrecourse financing for real property)
- Amounts protected by guarantees, stop-loss agreements, or similar arrangements
- Amounts borrowed from related parties (in certain cases)

**Example:**

```
Partner A contributes $200,000 cash to a construction JV
JV borrows $1,000,000 (nonrecourse, secured by equipment)
Partner A's share of debt: $500,000

Partner A's at-risk amount: $200,000 (cash only -- nonrecourse equipment debt is NOT at risk)
Partner A's share of JV losses: $350,000

Deductible loss: $200,000 (limited to at-risk amount)
Suspended loss: $150,000 (carries forward to future years)
```

### Passive Activity Rules (Section 469)

**Good news for construction:** A partner who **materially participates** in a construction joint venture has income or loss that is **NOT passive**.

**Material participation tests (must meet at least one):**

1. More than 500 hours of participation during the year
2. Substantially all participation is by the taxpayer
3. More than 100 hours and not less than any other individual
4. Significant participation activity (100+ hours) and aggregate of all such activities exceeds 500 hours
5. Material participation in any 5 of the prior 10 years
6. Personal service activity with material participation in any 3 prior years
7. Based on all facts and circumstances, regular, continuous, and substantial participation

**Construction JV considerations:**

- **Managing partner** almost always materially participates
- **Passive investor** (limited partner who just contributes capital) likely does NOT materially participate
- Limited partner status creates a rebuttable presumption of passive activity (can only meet tests 1, 5, or 6)
- **Real estate professional exception:** If the partner qualifies as a real estate professional (750+ hours, more than half of personal services), rental real estate activities are not automatically passive

### Basis Limitations

A partner's deduction for losses is limited to the partner's adjusted basis in the partnership interest:

```
Basis = Initial contribution
      + Share of partnership income
      + Additional contributions
      + Share of partnership liabilities (per Section 752)
      - Distributions received
      - Share of partnership losses
      - Share of nondeductible expenses
```

**Ordering of limitations:**

1. **Basis limitation** (Section 704(d)) -- first hurdle
2. **At-risk limitation** (Section 465) -- second hurdle
3. **Passive activity limitation** (Section 469) -- third hurdle
4. **Excess business loss limitation** (Section 461(l)) -- fourth hurdle (TCJA addition)

Losses denied under steps 1-3 are suspended and carried forward in that category. An excess business loss under step 4 becomes a net operating loss carryforward. Section 461(l) is now permanent; the 2026 thresholds are $256,000 single / $512,000 joint.

### Self-Employment Tax Treatment

| Partner Type | SE Tax Treatment |
|-------------|-----------------|
| **General partner** | Distributive share of ordinary income is subject to SE tax |
| **Limited partner** | Statutory exclusion for the distributive share (guaranteed payments for services are still subject). **Courts are split on who counts as a limited partner:** the Fifth Circuit in [*Sirius Solutions*](https://law.justia.com/cases/federal/appellate-courts/ca5/24-60240/24-60240-2026-01-16.html) (January 2026) looked to limited liability under state law, while the Second Circuit in *Soroban* (September 2026) [applied a functional test](https://www.debevoise.com/insights/publications/2026/11/the-limited-partner-exception-to) |
| **LLC member -- active** | Unsettled; 1997 IRS proposed regulations would treat most active members like general partners |
| **LLC member -- passive** | Likely exempt, but law is unsettled |

**Guaranteed payments:**

- Subject to SE tax when paid for **services**, regardless of partner type
- Treated as ordinary income to the recipient
- Deductible by the partnership (affects other partners' distributive shares)

### Guaranteed Payments vs. Distributive Share

| Feature | Guaranteed Payment | Distributive Share |
|---------|-------------------|-------------------|
| Determined without regard to partnership income? | Yes | No |
| Subject to SE tax? | Yes (for services) | Depends on partner type |
| Deductible by partnership? | Yes | No (allocation, not deduction) |
| Affects other partners' income? | Yes (reduces their shares) | Only through allocation percentages |
| QBI treatment | **Not QBI** when paid for services (Section 199A(c)(4)); it does reduce the partnership's QBI | Included in QBI |
| Timing | Recognized when paid or accrued | Recognized at partnership year-end |

**Exam Alert:** K-1 questions often test the ordering of loss limitations (basis, then at-risk, then passive). For construction JVs, a common issue is at-risk basis when the JV has nonrecourse debt. Also know: guaranteed payments for services are ALWAYS subject to SE tax. The traditional exam answer is that a limited partner's distributive share is not subject to SE tax; in practice the result now depends on the circuit and on what the partner does.

---

## 13. Practice Questions

### Question 1 -- Long-Term Contract Method Selection

XYZ Construction has average annual gross receipts of $22 million over the prior 3 years. They have a $3 million contract to build a commercial warehouse expected to take 30 months. What method(s) can they use for tax purposes?

<details>
<summary>Answer</summary>

**XYZ must use PCM (and may elect the 10% method), but NOT CCM.**

Analysis:
- Is it a long-term contract? YES (30-month duration, so it will not finish in the year it is signed)
- Is it a home or residential construction contract? NO (commercial warehouse)
- Is XYZ a large contractor? NO ($22M is under the $32M threshold for 2026)
- Expected completion within 2 years? NO (30 months > 24 months)

The small contractor exemption requires **both** the gross receipts test **and** expected completion within 2 years. XYZ fails the second condition, so PCM is required. The 10% method is an elective version of PCM.

**Exam trap:** Many candidates see "$22M" and assume CCM is always available for small contractors. CCM requires EITHER a home/residential construction contract OR a small contractor with expected completion within 2 years.
</details>

---

### Question 2 -- PCM Calculation

A contractor has a $6,000,000 fixed-price contract. Total estimated costs are $4,800,000. In Year 1, the contractor incurs $1,440,000 in costs. In Year 2, the contractor incurs $2,160,000 in additional costs and revises the total estimated cost to $5,000,000. How much revenue should be recognized in Year 2 under tax PCM?

<details>
<summary>Answer</summary>

**Year 2 revenue: $2,520,000**

Year 1:
- % Complete: $1,440,000 / $4,800,000 = 30%
- Cumulative and Year 1 revenue: $6,000,000 x 30% = $1,800,000

Year 2 (use the current estimate of total costs):
- Cumulative costs: $1,440,000 + $2,160,000 = $3,600,000
- % Complete: $3,600,000 / $5,000,000 = 72%
- Cumulative revenue: $6,000,000 x 72% = $4,320,000
- Less revenue recognized in Year 1: $1,800,000
- **Year 2 revenue: $4,320,000 - $1,800,000 = $2,520,000**
- Year 2 gross profit: $2,520,000 - $2,160,000 = $360,000

Note: The higher cost estimate lowers the cumulative percentage (72% instead of the 75% the original estimate would give). The full correction to prior-year income is made in Year 2, when the estimate changes. After completion, look-back interest (Section 6) compares each year with actual costs.
</details>

---

### Question 3 -- CCM Completion Determination

A contractor has incurred $4,850,000 on a contract with total allocable contract costs of $5,000,000. The building has been turned over to the customer and is being occupied, but the contractor still has $150,000 of punch list work remaining. The customer has not yet given final acceptance. Is the contract complete under CCM?

<details>
<summary>Answer</summary>

**Yes. Both parts of the "use plus 95%" test are met.**

1. **Customer use:** The building has been turned over and is being used for its intended purpose. Met.

2. **95% of costs:** $4,850,000 / $5,000,000 = 97%. Since 97% is at least 95%, met.

Reg. 1.460-1(c)(3) requires **both** conditions, or else final completion and acceptance. Because both are met, the contract is complete this year even without final acceptance, and its revenue and allocable costs are reported this year.

**Key point:** Punch list items do NOT prevent a contract from being "complete" for CCM purposes.

**Exam trap:** Change one fact and the answer flips. If the customer had moved in when only 90% of costs were incurred, or if 97% of costs were incurred but the building was neither in use nor accepted, the contract would **not** be complete.
</details>

---

### Question 4 -- Small Contractor Aggregation

Johnson Construction LLC has $18M in average annual gross receipts for 2023-2025. The sole owner, Mark Johnson, also owns 100% of Johnson Equipment Rental LLC ($10M average annual gross receipts) and 85% of Midwest Concrete Supply Inc. ($6M average annual gross receipts). Can Johnson Construction use the small contractor exemption for contracts entered into in 2026?

<details>
<summary>Answer</summary>

**No. Johnson Construction cannot use the small contractor exemption.**

Under the aggregation rules (Section 52(b), businesses under common control):

- Johnson Construction ($18M) and Johnson Equipment Rental ($10M) are a brother-sister group (the same individual owns 100% of both)
- Midwest Concrete Supply is also in the group: Mark alone owns at least 80% of all three businesses, and his identical ownership is 85%, more than 50%
- Combined average gross receipts: $18M + $10M + $6M = $34M
- $34M > $32M threshold for 2026

All three entities are treated as one for the gross receipts test, so NONE of them qualifies for the small contractor exemption in 2026.

**What if Mark owned only 60% of Midwest, and unrelated people who own nothing in the other two companies owned the rest?** He would be below the 80% controlling-interest level, so Midwest would normally be outside the group. The combined average would be $28M and Johnson would qualify.

**Exam trap:** Candidates often look only at the single entity's gross receipts. Always check for related entities and aggregation.
</details>

---

### Question 5 -- Look-Back Interest Direction

A contractor completed a 3-year PCM contract. Original estimated total costs were $3,000,000, but actual total costs were only $2,700,000. The contract price was $4,000,000. In which direction does the look-back interest flow?

<details>
<summary>Answer</summary>

**The contractor OWES interest to the IRS.**

Reasoning:
- Actual costs ($2,700,000) were LOWER than estimated costs ($3,000,000)
- This means the actual percentage of completion in each prior year was HIGHER than originally reported
- Higher actual % complete = higher actual revenue in each prior year
- The contractor UNDER-reported income in prior years
- Therefore, the contractor UNDER-paid taxes in prior years
- Interest on the underpayment is owed TO the IRS

Example for Year 1 (assume $900,000 costs incurred):
- Original % complete: $900,000 / $3,000,000 = 30%, Revenue = $1,200,000
- Actual % complete: $900,000 / $2,700,000 = 33.33%, Revenue = $1,333,333
- Under-reported by $133,333 -- owes interest on the tax effect

**Memory aid:** Lower actual costs = higher actual % complete = under-reported income = owe interest. Higher actual costs = lower actual % complete = over-reported income = receive interest.
</details>

---

### Question 6 -- Look-Back Calculation

Using the Question 5 facts: $4,000,000 contract, 3 years. Costs incurred: Year 1 = $900,000, Year 2 = $1,200,000, Year 3 = $600,000. Original estimated total costs: $3,000,000. Actual total costs: $2,700,000. Corporate tax rate: 21%. IRS interest rate: 5%. Calculate the look-back interest owed for Year 1.

<details>
<summary>Answer</summary>

**Look-back interest owed for Year 1: about $2,800**

Step-by-step:

**Originally reported (Year 1):**
- % Complete: $900,000 / $3,000,000 = 30%
- Revenue: $4,000,000 x 30% = $1,200,000

**Actual (using final costs):**
- % Complete: $900,000 / $2,700,000 = 33.33%
- Revenue: $4,000,000 x 33.33% = $1,333,333

**Difference:**
- Under-reported revenue: $1,333,333 - $1,200,000 = $133,333

**Tax effect:**
- $133,333 x 21% = $28,000 tax underpayment

**Interest:**
- Period: Due date of Year 1 return to due date of Year 3 return = 2 years
- Interest: $28,000 x 5% x 2 = **$2,800**

Note: Actual IRS interest is compounded daily, so the precise amount would be slightly higher. Simple interest is used here for illustration. Year 2 would be computed the same way on the additional difference that arose in Year 2.
</details>

---

### Question 7 -- Entity Selection

Compare a C-Corp and an S-Corp for **2026**. The business earns $800,000 before the owner's compensation and the employer payroll tax on it. The owner's reasonable compensation is $250,000. Total W-2 wages paid (including the owner's) are $2,000,000. UBIA of qualified property is $500,000. The owner materially participates, files MFJ, has no other income, and takes the $32,200 standard deduction. Assume the C-Corp distributes all after-tax earnings. Compare the total federal tax under each entity type.

<details>
<summary>Answer</summary>

**C-Corp, all earnings distributed: about $260,700**
**S-Corp: about $193,700**
**S-Corp saves about $67,000**

**Payroll tax on the $250,000 salary (same for both entities):**
- Social Security: $184,500 wage base x 6.2% = $11,439
- Medicare: $250,000 x 1.45% = $3,625
- $15,064 for the employee and $15,064 for the employer = **$30,128**
- Business income after salary and employer tax: $800,000 - $250,000 - $15,064 = **$534,936**

**C-Corp analysis:**

| Step | Computation | Tax |
|------|-------------|-----|
| Payroll taxes | As above | $30,128 |
| Corporate tax | $534,936 x 21% | $112,337 |
| Tax on salary | Taxable $250,000 - $32,200 = $217,800, at 2026 MFJ rates | $37,468 |
| Tax on dividend | $534,936 - $112,337 = $422,599; $395,900 at 15% + $26,699 at 20% | $64,725 |
| Net investment income tax | $422,599 x 3.8% | $16,059 |
| **Total if distributed** | | **$260,717** |
| Total if all earnings are retained | $30,128 + $112,337 + $37,468 | $179,933 |

**S-Corp analysis:**

| Step | Computation | Amount |
|------|-------------|--------|
| QBI | Pass-through income after the owner's salary | $534,936 |
| QBI deduction | 20% x $534,936 (wage limit 50% x $2,000,000 = $1,000,000 and income limit 20% x $752,736 = $150,547 are not binding) | $106,987 |
| Taxable income | $250,000 + $534,936 - $32,200 - $106,987 | $645,749 |
| Income tax | 2026 MFJ rates | $163,551 |
| Payroll taxes | As above | $30,128 |
| **Total** | | **$193,679** |

No SE tax applies to the K-1 income, and no net investment income tax applies because the owner materially participates.

**Reading the result:** The S-Corp wins when profits are paid out, because it has one level of tax and the QBI deduction. If the C-Corp **retains** its earnings to build working capital for bonding, its current tax ($179,933) is slightly lower than the S-Corp's, with the second level of tax deferred. That is the real trade-off for a growing contractor.

**Exam note:** This is a simplified comparison. It ignores state taxes, AMT, and the time value of deferral. Bracket and rate source: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf).
</details>

---

### Question 8 -- Section 163(j) Election

Heavy Highway Corp has $40M in average gross receipts (above the 2026 threshold), $2M in business interest expense, $5M in adjusted taxable income (already including the depreciation add-back that applies from 2025), and recently purchased a $10M office building. Should they elect to be an "electing real property trade or business"?

<details>
<summary>Answer</summary>

**It depends on the forecast. On these facts the election gives the larger deduction this year, but it is generally irrevocable and gives up bonus depreciation on QIP.**

**Without election (163(j) limitation applies):**
- Interest deduction limit: 30% x $5M ATI = $1,500,000
- Disallowed interest: $2M - $1.5M = $500,000 (carries forward, not lost)
- Building depreciation: about $10M / 39 = $256,410 per year (treating the full price as building, for simplicity). An office building is not eligible for bonus depreciation either way
- QIP, if any, stays on a 15-year life with bonus available

**With election (exempt from 163(j)):**
- Full $2M interest deduction allowed
- Added deduction this year: $500,000 x 21% = $105,000 of tax
- Building depreciation under ADS: $10M / 40 = $250,000 per year, about $6,410 less (about $1,346 of tax)
- QIP moves to a 20-year ADS life with **no bonus**
- Equipment depreciation is not affected

**Analysis:**
- Current-year numbers favor the election by about $103,700
- The $105,000 is largely a **timing** benefit if ATI will grow enough to absorb the carryforward
- The election makes sense if interest is expected to stay above 30% of ATI for years and little QIP is planned
- It is a poor choice if the interest spike is temporary or a large interior build-out is planned

**Exam Alert:** This question tests whether candidates understand the TRADE-OFF. Show both sides, and remember what is given up: bonus on QIP and slightly faster building depreciation, not equipment depreciation.
</details>

---

### Question 9 -- R&D Credit Qualification

Which of the following activities by a construction company would MOST LIKELY qualify for the R&D tax credit?

A. Painting the interior of a building using standard latex paint
B. Developing a new shoring system to support excavation in unstable soil conditions never previously encountered by the firm
C. Purchasing pre-engineered metal building components from a manufacturer
D. Preparing a bid proposal for a new project

<details>
<summary>Answer</summary>

**B. Developing a new shoring system to support excavation in unstable soil conditions.**

Analysis of each option:

**A. Painting (DOES NOT qualify):** Routine construction activity with no technological uncertainty. Standard methods, standard materials, known outcomes.

**B. Developing a new shoring system (QUALIFIES):**
- Permitted purpose: Developing a new process/technique
- Technological uncertainty: Unknown whether the design will adequately support the excavation in these specific soil conditions
- Process of experimentation: Engineering analysis, modeling, possibly field testing of alternatives
- Technological in nature: Based on principles of civil/geotechnical engineering

**C. Purchasing pre-engineered components (DOES NOT qualify):** No research or experimentation involved. Simply procuring an existing product.

**D. Preparing a bid proposal (DOES NOT qualify):** Administrative/commercial activity. Even if it involves engineering estimates, the purpose is commercial (winning a contract), not technological improvement.
</details>

---

### Question 10 -- Method Change (Section 481(a))

A calendar-year C corporation contractor has used CCM for all its commercial contracts, each expected to finish within 2 years, and the cash method overall. Its average gross receipts for the 3 prior years are $35M for 2026, above the $32M threshold for the first time. What changes, and what happens with Section 481(a)?

<details>
<summary>Answer</summary>

**New contracts go on PCM on a cut-off basis, with no Section 481(a) adjustment. The overall change from cash to accrual does have a Section 481(a) adjustment.**

Details:

1. **Long-term contracts entered into in 2026 or later** must use PCM, except home and residential construction contracts, which can stay on CCM regardless of size.

2. **Contracts entered into before 2026** qualified for the exemption when they were signed, so they stay on CCM until they are completed. The gross receipts test looks at the year the contract is entered into.

3. **No Section 481(a) adjustment for the contracts.** Reg. 1.460-4(g) requires long-term contract method changes to use the cut-off basis.

4. **Overall method:** A C corporation over the threshold must move from cash to accrual. That change uses Form 3115 and a Section 481(a) adjustment: positive amounts are spread over **4 tax years**, negative amounts are taken in the year of change. (An S corporation would not be forced off the cash method by Section 448.)

5. **Cost allocation:** PCM contracts follow Section 460(c). Section 263A applies to the company's own inventory and self-constructed assets, which can require its own method change.

6. **Other impacts:** New PCM contracts are subject to look-back interest, and Section 163(j) now applies.

**Example:**
- A 2025 contract would have shown $1,200,000 of income by December 31, 2025 under PCM. It stays on CCM, so none of that is picked up through Section 481(a); the contract's profit is reported in the completion year.
- On December 31, 2025 the company has $900,000 of accounts receivable and $500,000 of accounts payable from non-contract service work. Section 481(a) adjustment for cash to accrual: $900,000 - $500,000 = **+$400,000**, or **$100,000 a year for 4 years**.

**Exam trap:** Do not apply the 4-year spread to the CCM-to-PCM change. Some study materials do. Check whether the question asks about the contract method or the overall method.
</details>

---

### Question 11 -- K-1 Loss Limitations

Partner A has a 50% interest in a construction partnership. Partner A's basis in the partnership is $100,000. Partner A's at-risk amount is $80,000. Partner A materially participates. The partnership reports a $300,000 loss. How much can Partner A deduct?

<details>
<summary>Answer</summary>

**Partner A can deduct $80,000.**

Step-by-step application of the loss limitation ordering rules:

**Step 1 -- Basis limitation (Section 704(d)):**
- Partner A's share of loss: 50% x $300,000 = $150,000
- Partner A's basis: $100,000
- Deductible at this step: $100,000
- Suspended by basis limitation: $50,000

**Step 2 -- At-risk limitation (Section 465):**
- Amount passing through from Step 1: $100,000
- Partner A's at-risk amount: $80,000
- Deductible at this step: $80,000
- Suspended by at-risk limitation: $20,000

**Step 3 -- Passive activity limitation (Section 469):**
- Amount passing through from Step 2: $80,000
- Partner A materially participates, so this is NOT a passive activity
- No passive activity limitation applies
- Deductible: $80,000

**Step 4 -- Excess business loss limitation (Section 461(l)):**
- For 2026, the excess business loss threshold is $256,000 (single) / $512,000 (MFJ)
- $80,000 is well below these thresholds
- No limitation applies

**Total deductible loss: $80,000**
**Suspended losses:**
- $50,000 suspended at basis level (needs additional basis -- contributions or income allocation)
- $20,000 suspended at at-risk level (needs additional at-risk investment)

**Exam trap:** Candidates often forget the ordering rules and apply the lowest limitation directly to the full loss amount. The limitations must be applied in sequence: basis first, then at-risk, then passive, then excess business loss.
</details>

---

### Question 12 -- Home Construction Contract

Mega Builders Inc. has average annual gross receipts of $50M (large contractor, calendar year). In 2026 it signs three contracts: (A) a 20-story apartment building, (B) a subdivision of 40 single-family homes, and (C) a commercial office building. For which contracts can they use CCM?

<details>
<summary>Answer</summary>

**Contracts A and B. Contract C must use PCM.**

Analysis:

**Contract A -- 20-story apartment building: Can use CCM (because it was signed in 2026)**
- Is it a home construction contract? NO. The building has more than 4 dwelling units
- Is it a residential construction contract? YES, if at least 80% of estimated costs are for the dwelling units and related improvements
- OBBBA Section 70430 exempts residential construction contracts from required PCM, regardless of contractor size, if they are entered into in a tax year beginning after July 4, 2025. For a calendar-year contractor that means contracts from January 1, 2026
- **Under a contract signed in 2025 or earlier the answer is different:** Mega would have to use PCM or the former 70/30 method. Older exam material will show A as PCM-only
- As a large contractor, Mega still applies Section 263A to this contract

**Contract B -- Subdivision of 40 single-family homes: Can use CCM**
- Is it a home construction contract? YES
- Each home is a building with 1 dwelling unit (well under the 4-unit limit)
- The home construction exception applies regardless of contractor size
- Even though Mega Builders is a large contractor, they can use CCM (or PCM) for this contract

**Contract C -- Commercial office building: Must use PCM**
- Is it a home construction contract? NO (commercial, no dwelling units)
- Large contractor must use PCM

**Exam trap:** For the home construction definition, the 4-unit test applies to each BUILDING, not the total project. A subdivision of 40 homes qualifies because each home has only 1 unit. For buildings with more than 4 units, the contract date decides which rule applies.
</details>

---

### Question 13 -- QBI Deduction Calculation

Sarah owns a 100% interest in a construction LLC (taxed as S-Corp). The business has QBI of $400,000, pays $600,000 in total W-2 wages, and has $200,000 of UBIA. Sarah's taxable income (before QBI deduction) is $500,000. She files as single. Calculate her QBI deduction.

<details>
<summary>Answer</summary>

**Sarah's QBI deduction is $80,000.**

Step-by-step:

**Step 1: Tentative QBI deduction**
- 20% x $400,000 = $80,000

**Step 2: W-2/UBIA limitation** (applies in full because Sarah's taxable income of $500,000 exceeds the $276,750 upper threshold for single filers in 2026)

- Option A: 50% of W-2 wages = 50% x $600,000 = $300,000
- Option B: 25% of W-2 wages + 2.5% of UBIA = (25% x $600,000) + (2.5% x $200,000) = $150,000 + $5,000 = $155,000
- Greater of A and B = $300,000

**Step 3: QBI deduction = lesser of Step 1 and Step 2**
- Lesser of $80,000 and $300,000 = $80,000

**Step 4: Overall taxable income limitation**
- QBI deduction cannot exceed 20% of taxable income before the QBI deduction, less net capital gain (assume none)
- 20% x $500,000 = $100,000
- $80,000 < $100,000 -- not binding

**QBI deduction: $80,000**

Tax savings: $80,000 x 35% (Sarah's 2026 marginal rate; 35% runs from $256,225 to $640,600 for single filers) = $28,000

Note: Construction is NOT an SSTB, so there is no SSTB phase-out to worry about. This is one of the advantages of being in the construction industry for QBI purposes.
</details>

---

### Question 14 -- 10% Method Application

A small contractor ($15M gross receipts) has a $2,000,000 contract with estimated total costs of $1,600,000. The contract will take 3 years, so PCM applies, and the contractor has elected the 10% method. In Year 1, the contractor incurs $120,000 in costs. How much revenue is recognized in Year 1?

<details>
<summary>Answer</summary>

**Zero revenue is recognized in Year 1.**

Analysis:

10% threshold: 10% x $1,600,000 (estimated total costs) = $160,000

Year 1 cumulative costs: $120,000

Since $120,000 < $160,000, the 10% threshold has NOT been met. Under the 10% method, income and deductions are deferred until the first year in which cumulative costs reach at least 10% of estimated total costs.

**Revenue recognized in Year 1: $0**
**Costs deferred to match: $120,000 (capitalized, not deducted)**

Once the threshold is crossed (likely early in Year 2), the taxpayer switches to PCM and performs a cumulative catch-up calculation including Year 1 costs.

**Key point:** The 10% threshold is based on estimated COSTS, not the contract PRICE. The $2,000,000 contract price is irrelevant to the threshold calculation.
</details>

---

### Question 15 -- Multi-State Nexus and Apportionment

Pacific Coast Builders is headquartered in Oregon (no sales tax). In 2026 they perform a $5,000,000 lump-sum contract to build a warehouse for a **private owner** in Washington state (sales tax state). They purchase $1,500,000 in materials from an Oregon supplier and ship them to the Washington job site. What are the key tax implications?

<details>
<summary>Answer</summary>

**Multiple tax implications arise:**

**1. Washington Business Taxes:**
- Washington has no corporate income tax, so there is no income apportionment to Washington for the company
- It does have the Business & Occupation (B&O) tax, a gross receipts tax with no deduction for costs
- Construction for a private owner on the owner's land ("custom construction") is reported under the **Retailing** classification
- The retailing B&O rate is 0.471% through December 31, 2026 and [0.5% from January 1, 2027](https://taxcloud.com/sales-tax-radar/washington-bo-tax-rate-increase-2027/): about $23,550 on $5,000,000 billed in 2026

**2. Sales Tax on the Contract Price:**
- For custom construction, Washington treats the prime contractor as making a **retail sale**. The contractor must **collect retail sales tax from the owner on the full contract price**, labor included, at the job site's rate ([DOR custom construction guide](https://dor.wa.gov/education/industry-guides/construction/custom-construction))
- At an illustrative combined rate of 9%: $5,000,000 x 9% = $450,000, which must be added to the bid and collected. The Department presumes a quoted price does not include the tax unless it is separately itemized

**3. Materials and Use Tax:**
- Materials that become part of the owner's building can be bought without tax using a Washington reseller permit, because the owner pays tax on the whole price
- The contractor **does** owe sales or use tax on what it consumes itself: tools, supplies, and equipment. Items bought tax-free in Oregon and used in Washington are subject to use tax

**4. When the Answer Changes:**
- For some work, such as construction for the federal government and certain public road work, Washington treats the contractor as the **consumer** of the materials. The contractor then pays sales or use tax on the $1,500,000 (at 9%, $135,000) and does not collect sales tax on the contract price. Check the [DOR construction tax matrix](https://dor.wa.gov/education/industry-guides/construction/construction-tax-matrix) for the job type

**5. Employee Withholding:**
- Washington has no state wage income tax withholding, though it has its own payroll programs (for example, state workers' compensation and paid leave)
- Oregon may still require withholding for Oregon residents or for work done in Oregon

**6. Oregon Considerations:**
- Oregon apportions business income mainly by sales; revenue from work performed in Washington is generally sourced to Washington. Oregon-resident owners of a pass-through are still taxed on their full share of income
- Oregon also has a Corporate Activity Tax on Oregon-sourced commercial activity; confirm how it applies

**Exam Alert:** Sales tax treatment depends on the **state** and on **who the customer is**. In many states the contractor is the consumer and pays use tax on materials bought tax-free elsewhere. In others, like Washington for private work, the tax falls on the whole contract price. Missing either one can erase the job's margin.
</details>

---

## Quick Reference: Current Thresholds (2024-2027)

### Construction-Specific Thresholds

| Item | 2024 | 2025 | 2026 | 2027 |
|------|------|------|------|------|
| Gross receipts test (small contractor exemption, UNICAP, Section 163(j), cash method; average of 3 prior years) | $30M | $31M | **$32M** | **$33M** |

### Depreciation and Expensing

| Item | 2024 | 2025 | 2026 | 2027 |
|------|------|------|------|------|
| Section 179 expense limit | $1,220,000 | $2,500,000 | **$2,560,000** | **$2,640,000** |
| Section 179 phase-out threshold | $3,050,000 | $4,000,000 | **$4,090,000** | **$4,230,000** |
| Section 179 cap, SUVs over 6,000 lbs | $30,500 | $31,300 | $32,000 | $33,100 |
| Bonus rate, property acquired after 1/19/2025 | -- | 100% | **100%** | **100%** |
| Bonus rate, property acquired before 1/20/2025 (by year placed in service) | 60% | 40% | 20% | 0% |

### Pass-Through and QBI Thresholds

| Item | 2024 | 2025 | 2026 | 2027 |
|------|------|------|------|------|
| QBI phase-in begins (single) | $191,950 | $197,300 | $201,750 | $208,300 |
| QBI phase-in begins (MFJ) | $383,900 | $394,600 | $403,500 | $416,600 |
| QBI phase-in ends (single) | $241,950 | $247,300 | $276,750 | $283,300 |
| QBI phase-in ends (MFJ) | $483,900 | $494,600 | $553,500 | $566,600 |
| Excess business loss limit (single) | $305,000 | $313,000 | $256,000 | $264,000 |
| Excess business loss limit (MFJ) | $610,000 | $626,000 | $512,000 | $528,000 |

### Payroll and Estate

| Item | 2024 | 2025 | 2026 | 2027 |
|------|------|------|------|------|
| Social Security wage base | $168,600 | $176,100 | $184,500 | $192,300 |
| Form 1099-NEC/MISC reporting threshold (payments made in the year) | $600 | $600 | **$2,000** | **$2,100** |
| Estate tax exemption | $13.61M | $13.99M | $15.00M | $15.48M |

### Income Tax Rates

| Item | Rate |
|------|-----------|
| C-Corp rate | Flat 21% (no expiration date) |
| Top individual rate | 37% (made permanent in 2025; the scheduled return to 39.6% was repealed) |

**Sources:** 2025: [Rev. Proc. 2024-40](https://www.irs.gov/pub/irs-drop/rp-24-40.pdf), as changed by [P.L. 119-21](https://www.congress.gov/119/plaws/publ21/PLAW-119publ21.pdf). 2026: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf). 2027: [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf). Wage base: [SSA](https://www.ssa.gov/oact/cola/cbb.html). 1099 threshold: [IRS Pub. 15](https://www.irs.gov/publications/p15).

**Notes:**
- Figures change every year. Confirm them against the current IRS revenue procedure before using them on a return.
- The 1099 row covers nonemployee compensation and most Form 1099-MISC payments, such as rents. Exceptions: royalties stay at $10 and gross proceeds paid to attorneys at $600 ([IRS instructions](https://www.irs.gov/pub/irs-pdf/i1099mec.pdf)).
- States set their own rules. Many do not follow federal bonus depreciation, Section 179, or 1099 thresholds.

---

*This guide is for CCIFP exam preparation purposes. Tax law changes frequently. Always consult current IRS guidance and a qualified tax professional for actual tax planning decisions.*
