# Domain 4: Taxation

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

> **Bottom line up front:** Taxation for construction contractors is unlike any other industry. The combination of long-term contract methods, look-back interest, multi-state nexus, and entity selection creates a web of interrelated rules that the CCIFP exam tests thoroughly. Official exam weight: **Taxes is 6%, about 12 of 200 questions** ([exam content](https://ccifp.cfma.org/examcontent)). Learn the decision tree and the core calculations here, then put more time into accounting, revenue recognition, budgeting, and risk. ("Domain 4" is this repo's module number, not an official domain number.)

> **Which year?** Figures here are for **tax year 2026** unless labeled, per [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf). The exam can lag the law. If a question gives a year or a threshold, use what it gives. Older study material may show $25M or $29M receipts limits, bonus depreciation at 60%, or a QBI sunset; all are out of date for 2026.

---

## Table of Contents

1. [Long-Term Contract Methods for Tax](#1-long-term-contract-methods-for-tax)
2. [Look-Back Interest Computation (Section 460)](#2-look-back-interest-computation-section-460)
3. [Tax Entity Selection for Contractors](#3-tax-entity-selection-for-contractors)
4. [TCJA Impacts on Construction](#4-tcja-impacts-on-construction)
5. [Research & Development Credits](#5-research--development-credits)
6. [State & Local Tax Considerations](#6-state--local-tax-considerations)
7. [AMT (Alternative Minimum Tax)](#7-amt-alternative-minimum-tax)
8. [Partnership/S-Corp K-1 Issues for Construction JVs](#8-partnerships-corp-k-1-issues-for-construction-jvs)
9. [Accounting Method Changes (Form 3115)](#9-accounting-method-changes-form-3115)
10. [Practice Questions](#10-practice-questions)

---

## 1. Long-Term Contract Methods for Tax

### What Is a Long-Term Contract?

A **long-term contract** for tax purposes is any contract for the manufacture, building, installation, or construction of property that is **not completed within the taxable year it is entered into** (i.e., it spans 2 or more tax years). This is defined under IRC Section 460.

> **Exam Alert:** The definition is about the *tax year*, not calendar months. A contract signed December 1 and completed January 15 is a long-term contract -- it spans two tax years even though it lasted only 46 days.

### The Three Tax Methods

Construction contractors have three possible methods for recognizing income on long-term contracts for tax purposes:

#### A. Percentage-of-Completion Method (PCM) for Tax

Under PCM, income is recognized each year based on the percentage of the contract completed during that year.

**Formula:**

```
Cumulative Income = Total Contract Price x (Cumulative Costs Incurred / Total Estimated Costs)
Current Year Income = Cumulative Income - Income Recognized in Prior Years
```

**Key rules:**
- Costs are compared to total *estimated* costs (the cost-to-cost method)
- "Costs incurred" follows the tax cost-allocation rules. Direct materials count once they are **dedicated to the contract**, even if not yet installed ([Reg. §1.460-5(b)(2)](https://www.law.cornell.edu/cfr/text/26/1.460-5)). This can differ from GAAP
- Income is reported regardless of whether cash has been received
- This is the **required** method for "large" contractors (see threshold below)

**Why This Matters:** PCM accelerates income recognition. A contractor halfway through a profitable job must report half the profit this year, even if the customer has not paid yet. This creates real cash flow pressure.

#### B. Completed Contract Method (CCM) for Tax

Under CCM, **all income and expenses** are deferred until the contract is complete.

**Key rules:**
- "Complete" means the **earlier** of (1) final completion and acceptance, or (2) the customer using the property for its intended purpose **once at least 95%** of the allocable costs have been incurred ([Reg. §1.460-1(c)(3)](https://www.law.cornell.edu/cfr/text/26/1.460-1)). Reaching 95% of cost without customer use is not completion
- All direct and allocable indirect costs are accumulated and deducted in the year of completion
- This method provides **maximum tax deferral** -- no income until the job is done

**Why This Matters:** CCM is the holy grail of tax planning for eligible contractors. A contractor with a 3-year project generally pays no regular tax on that project's income until year 3. This is a large cash flow advantage, though individual owners may still face AMT (Section 7).

> **Exam Alert:** CCM for tax is NOT the same as the old completed-contract method under GAAP. For financial reporting, ASC 606 governs revenue recognition (over time or at a point in time). For tax, CCM may still be available to exempt contractors. The exam loves to test this distinction.

#### C. The 10% Method (Simplified PCM Deferral)

The 10% method is a **simplified cost deferral election** available to contractors using PCM. Under this method:

- No income is recognized until at least **10% of total estimated contract costs** have been incurred
- It applies only to contracts on PCM, and once elected it covers all such contracts entered into in that year and later
- Once the 10% threshold is crossed, regular PCM applies retroactively to all costs incurred
- This prevents reporting income on a contract that is barely started (e.g., only mobilization costs incurred)

**Why This Matters:** Without the 10% method, a contractor might recognize income on a job where they have only incurred 2% of costs (perhaps just bond premiums and mobilization). The 10% method prevents this distortion.

### Who Must Use Which Method?

#### The "Large Contractor" Threshold

A contractor is considered "large" (and **required** to use PCM) if its **average annual gross receipts for the 3 prior tax years exceed $32 million** (tax year 2026 threshold; adjusted annually for inflation). The test is applied for the year each contract is **entered into**. The current year is not part of the average, related entities may have to be combined, and an average exactly equal to the threshold passes.

| Tax year contract is entered into | 2023 | 2024 | 2025 | 2026 | 2027 |
|---|---|---|---|---|---|
| §448(c) threshold | $29M | $30M | $31M | **$32M** | $33M |

*Sources: [Rev. Proc. 2024-40](https://www.irs.gov/pub/irs-drop/rp-24-40.pdf) (2025), [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026), [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027).*

**The 3-year average test:**

```
Average = (Year 1 Gross Receipts + Year 2 Gross Receipts + Year 3 Gross Receipts) / 3
```

| Average Annual Gross Receipts | Required Method | Alternatives Available |
|-------------------------------|----------------|----------------------|
| **Over $32M** (2026) | PCM required (unless a home or residential construction exception applies) | 10% method election |
| **$32M or under** (2026), and contract expected to finish within 2 years | Exempt -- choose | CCM, PCM, cash, or accrual |
| **$32M or under** (2026), but contract expected to take **more than 2 years** | PCM required for that contract (unless a home or residential exception applies) | 10% method election |

> **Exam Alert:** The threshold was $25M when TCJA was enacted in 2017 and is $32M for 2026. It is adjusted for inflation annually. The exam may reference $25M (the statutory amount) or the current inflation-adjusted figure. Know both numbers.

#### Small Contractor Exemption

The exemption has **two** requirements: (1) average annual gross receipts of **$32M or less** (2026), AND (2) at signing, the contractor expects the contract to be completed **within 2 years** of its start. (The 3-year period in the 2025 law is not part of this test. It decides whether a residential contract that is not a home construction contract must capitalize costs under Section 263A; see [Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf).) Qualifying contracts may use:

- **CCM** (maximum deferral)
- **PCM** (if they choose)
- **Cash or accrual method** (switching methods requires following the Form 3115 rules in Section 9)
- Exempt from UNICAP (Uniform Capitalization) rules for construction contracts
- Exempt from mandatory PCM

This is one of the most valuable tax benefits available to mid-size contractors.

#### Home Construction Contract Exception

A **home construction contract** is a contract where 80% or more of estimated total costs are for:
- Dwelling units in buildings with **4 or fewer** units
- Improvements to real property directly related to those units and located on their site

Home construction contracts may use CCM **regardless of the contractor's size**. Even a $500M revenue homebuilder can use CCM on qualifying contracts.

#### Residential Construction Exception

**Current rule (new):** For contracts entered into in tax years beginning after July 4, 2025 (**2026 and later** for calendar-year contractors), a **residential construction contract** is exempt from PCM **regardless of the contractor's size**. These contracts meet the same 80% cost test, but the building can have **more than 4 units** (apartments, condominiums). Large contractors can use CCM on them, though UNICAP (Section 263A) still applies unless the small-business test is met. [Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf) provides automatic consent to switch, on a cut-off basis.

**Older contracts:** For residential contracts entered into before that change (buildings with more than 4 units), large contractors could use the **70/30 method**:
- 70% of the contract is reported under PCM
- 30% of the contract is reported under the contractor's exempt method, such as CCM

The 70/30 method is repealed for new contracts, but it still matters for contracts already under way and may still appear in study material.

### Decision Tree: Which Tax Method Applies?

```
START: Is this a long-term contract (spans 2+ tax years)?
  |
  NO --> Regular accounting method applies (no special rules)
  |
  YES --> Is it a home construction contract (80%+ of costs for
          dwelling units in buildings with 4 or fewer units)?
           |
           YES --> CCM available regardless of size
           |
           NO --> Is it a residential construction contract (same 80% test,
                  more than 4 units)?
                  |
                  YES --> Entered into in a tax year beginning after 7/4/2025:
                  |         CCM available regardless of size
                  |       Entered into earlier, large contractor:
                  |         70/30 method available (70% PCM / 30% CCM)
                  |
                  NO --> Does the contractor pass BOTH small contractor tests?
                         - 3-year average gross receipts <= $32M (2026), and
                         - completion expected within 2 years
                         |
                         YES --> Choose: CCM, PCM, cash, accrual (exempt from PCM)
                         |
                         NO --> PCM required (may elect 10% method)
```

### Tax PCM vs. GAAP Revenue Recognition (ASC 606)

| Feature | Tax PCM (Section 460) | GAAP (ASC 606) |
|---------|----------------------|----------------|
| **Governing authority** | IRC Section 460 | FASB ASC 606 |
| **Method name** | Percentage-of-completion | Revenue recognized "over time" |
| **Progress measure** | Cost-to-cost only | Cost-to-cost, output methods, or other measures |
| **Completion definition** | Customer use plus 95% of costs, or final acceptance if earlier | Based on transfer of control, not a fixed test |
| **Look-back interest** | Required on PCM contracts | Not applicable |
| **CCM alternative** | Available for exempt contractors | Not available (ASC 606 eliminated it) |
| **10% deferral** | Elective for PCM contracts | No equivalent |
| **Materials** | Included once dedicated to the contract, even if uninstalled | Depends on control and facts (may be excluded) |

> **Exam Alert:** The exam frequently tests whether you can distinguish tax accounting from financial reporting. Remember: ASC 606 eliminated the completed-contract method for GAAP, but CCM is still alive and well for tax purposes for qualifying contractors.

---

## 2. Look-Back Interest Computation (Section 460)

### What Is Look-Back Interest?

The look-back provision is a mechanism to **reconcile the difference between estimated and actual contract profitability** on completed long-term contracts accounted for under PCM.

**The core idea:** During a multi-year contract, you report income based on *estimated* total costs and profit. When the contract is complete, you know the *actual* numbers. If the estimates were wrong, you either overpaid or underpaid tax in earlier years. The look-back interest calculation charges (or credits) interest to account for the timing difference.

**Why This Matters:** Look-back interest is one of the more unusual concepts in construction taxation. It applies to long-term contracts on PCM (including some manufacturing contracts), so few people outside construction see it. The exam expects you to understand the mechanics and be able to work through a basic calculation.

### When Does Look-Back Apply?

- **Only to contracts reported under PCM** (tax PCM, not GAAP)
- Applied in the year the contract is **completed**
- Both the taxpayer and the IRS can owe interest

### Step-by-Step Calculation

The look-back computation involves recomputing tax for each prior year of the contract using actual (not estimated) results:

**Step 1:** Calculate the **hypothetical tax liability** for each prior year -- what you *would have owed* if you had used the actual contract results from the beginning.

**Step 2:** Calculate the **actual tax liability** for each prior year -- what you *actually reported* based on estimates at the time.

**Step 3:** Compute the **difference** for each year:
- If hypothetical > actual: You **underpaid** --> you owe look-back interest to the IRS
- If hypothetical < actual: You **overpaid** --> the IRS owes you look-back interest

**Step 4:** Apply the federal **overpayment** rate (one rate in both directions, compounded daily; [Form 8697 instructions](https://www.irs.gov/instructions/i8697)) to each year's difference from the original due date to the filing date of the look-back return.

### Worked Example

**Facts:**
- Baxter Construction enters a $10,000,000 fixed-price contract in Year 1
- Estimated total costs: $8,000,000 (estimated profit: $2,000,000)
- Contract spans Years 1 and 2
- Baxter's marginal tax rate: 21% (C-Corp)

**Year 1 (during construction):**

| Item | Estimated Basis | Actual Basis (known later) |
|------|----------------|---------------------------|
| Costs incurred Year 1 | $4,000,000 | $4,000,000 |
| Total estimated costs | $8,000,000 | $9,000,000 (actual) |
| % complete | 50% | 44.4% ($4M / $9M) |
| Cumulative revenue | $5,000,000 | $4,444,444 |
| Cumulative costs | $4,000,000 | $4,000,000 |
| Cumulative gross profit | $1,000,000 | $444,444 |

**Year 1 tax impact:**

| | Estimated | Actual |
|---|-----------|--------|
| Gross profit reported | $1,000,000 | $444,444 |
| Tax at 21% | $210,000 | $93,333 |
| **Difference** | | **$116,667 overpaid** |

**Result:** Baxter overpaid $116,667 in Year 1 taxes because cost overruns reduced profitability. The IRS owes Baxter look-back interest on $116,667, calculated from the Year 1 filing due date to the Year 2 filing due date.

If the applicable IRS overpayment rate is 7% (an assumption; rates change quarterly), and the interest period is roughly 1 year:

```
Look-back interest receivable (approximate) = $116,667 x 7% = ~$8,167
```

> **Exam Alert:** You will NOT need to compute compound daily interest on the exam. Know the conceptual framework: who owes whom, and the direction of the adjustment. If estimates were too optimistic (actual costs higher), the contractor overpaid early-year taxes and receives interest back.

### De Minimis Exception

A contractor is **exempt from the look-back computation** if the contract meets BOTH conditions:

1. The contract is completed within **2 years** of the start date (the December 2025 [Form 8697 instructions](https://www.irs.gov/pub/irs-pdf/i8697.pdf) mention 3 years for contracts entered into after July 4, 2025, but [Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf) does not list a change to the look-back rule; use 2 years for study and check with a tax advisor on a real contract)
2. The **gross contract price does not exceed the lesser of**:
   - $1,000,000 (fixed by statute, not indexed), OR
   - 1% of the contractor's average annual gross receipts for the 3 preceding tax years

This exemption spares small, short-duration contracts from the administrative burden of look-back calculations.

### Form 8697

The look-back computation is reported on **IRS Form 8697** ("Interest Computation Under the Look-Back Method for Completed Long-Term Contracts"). Key points:

- If interest is owed, it is attached to the tax return for the year the contract is completed; if a refund is due, it has been filed separately (check the current instructions)
- Reports each recomputed year separately
- Net interest is either paid to or received from the IRS
- For **closely held** pass-through entities, look-back applies at the **owner** level. Other pass-through entities compute it at the entity level using the simplified marginal impact method

---

## 3. Tax Entity Selection for Contractors

### Why Entity Selection Matters More in Construction

Construction companies have unique characteristics that make entity selection more consequential than in most industries:

- **Large project-based revenue** with significant timing differences
- **Joint ventures** requiring flexible allocation structures
- **Bonding requirements** that favor certain entity types
- **Multi-state operations** creating nexus complexity
- **Owner compensation** structures (salary vs. distributions vs. guaranteed payments)
- **Succession planning** needs for family-owned contractors

### Entity Comparison

#### C-Corporation

**How it works:** Separate taxable entity. Pays corporate tax on income. Shareholders pay tax again on dividends.

**Advantages for contractors:**
- **Flat 21% corporate rate** (post-TCJA) -- lower than top individual rate (37%)
- **Full fringe benefit deductions** -- health insurance, group term life, education assistance are deductible by the corp and tax-free to owner-employees
- **Retained earnings** can be accumulated to build bonding capacity and working capital
- **Unlimited shareholders** -- no restrictions on number or type
- **Fiscal year flexibility** -- can choose any fiscal year-end

**Disadvantages for contractors:**
- **Double taxation** -- corporate tax + dividend tax on distributions (combined rate can reach ~39.8%)
- **No loss pass-through** -- operating losses stay trapped in the corporation
- **Accumulated earnings tax** -- penalty tax if retaining earnings beyond reasonable business needs (currently 20%)
- **Personal holding company risk** -- if passive-type income is at least 60% of adjusted ordinary gross income and five or fewer individuals own more than half the stock

#### S-Corporation

**How it works:** Pass-through entity. No entity-level federal tax. Income flows to shareholders on K-1s.

**Advantages for contractors:**
- **Single level of tax** -- income taxed only at shareholder level
- **Self-employment tax savings** -- only "reasonable compensation" (W-2 salary) is subject to FICA; distributions are not subject to SE tax
- **Loss pass-through** (subject to basis, at-risk, and passive activity limitations)
- **Section 199A QBI deduction** available (20% deduction on qualifying income)
- **No accumulated earnings tax risk**

**Disadvantages for contractors:**
- **100-shareholder limit** -- limits growth and outside investment
- **Single class of stock** -- cannot create preferred equity or special allocations
- **Shareholder restrictions** -- no nonresident aliens, no entity shareholders (with limited exceptions)
- **Reasonable compensation requirement** -- IRS scrutinizes S-Corp officer compensation; too-low salaries trigger audit risk
- **Calendar year required** (with limited exceptions)
- **Reduced fringe benefits** -- >2% shareholders cannot receive tax-free fringe benefits

#### LLC (Taxed as Partnership)

**How it works:** Pass-through entity with maximum structural flexibility. Taxed as a partnership by default (if multi-member) or disregarded entity (if single-member).

**Advantages for contractors:**
- **Special allocations** -- can allocate income, deductions, gains, and losses differently than ownership percentages (must have substantial economic effect)
- **Flexible capital structure** -- multiple classes of interests, profit-only interests, preferred returns
- **No entity-level tax** (generally)
- **Loss pass-through** -- members can deduct losses (subject to basis, at-risk, passive activity)
- **Section 199A QBI deduction** available
- **Ideal for JVs** -- the dominant structure for construction joint ventures
- **No shareholder limits or restrictions**

**Disadvantages for contractors:**
- **Self-employment tax exposure** -- general partners/managing members owe SE tax on their share of operating income (unlike S-Corp distributions)
- **Complexity** -- partnership tax returns (Form 1065) are among the most complex in the tax code
- **Guaranteed payments** are ordinary income subject to SE tax
- **Varying state treatment** -- some states impose entity-level taxes on LLCs

#### Partnership (General or Limited)

Similar to LLC taxation, but with different liability exposure:

- **General partners** have unlimited personal liability
- **Limited partners** have liability limited to their investment but may be restricted from management
- **Limited partners** are generally exempt from SE tax on their distributive share, other than guaranteed payments for services (a key distinction from LLC managing members). Courts disagree on who counts as a "limited partner" when the partner works in the business: the Fifth Circuit ([*Sirius Solutions*, January 2026](https://law.justia.com/cases/federal/appellate-courts/ca5/24-60240/24-60240-2026-01-16.html)) looks to state-law limited liability, while the Tax Court and Second Circuit (*Soroban*) look to what the partner actually does
- Special allocations and guaranteed payments operate the same as LLCs
- Largely replaced by LLCs in modern practice, but still tested on the exam

#### Sole Proprietorship

**How it works:** No separate entity. Reported on Schedule C of the owner's Form 1040.

**Advantages:** Simplest structure. No separate tax return. Complete owner control.

**Disadvantages:** Unlimited personal liability. Full SE tax on all net income. No entity-level credibility for bonding. Difficult to transfer or sell. No separation between business and personal assets.

> **Exam Alert:** Sole proprietorships are rarely appropriate for construction companies of any meaningful size due to liability exposure and bonding limitations. The exam may include a sole proprietorship as a distractor answer.

### Entity Selection Comparison Table

| Factor | C-Corp | S-Corp | LLC/Partnership | Sole Prop |
|--------|--------|--------|-----------------|-----------|
| **Tax rate** | 21% flat + dividend tax | Individual rates (up to 37%) | Individual rates (up to 37%) | Individual rates (up to 37%) |
| **Double taxation** | Yes | No | No | No |
| **SE tax on distributions** | N/A (wages only) | No (distributions exempt) | Yes (managing members) | Yes (all income) |
| **Loss pass-through** | No | Yes (with limits) | Yes (with limits) | Yes |
| **Special allocations** | No | No (single class of stock) | Yes | N/A |
| **QBI deduction (199A)** | No | Yes | Yes | Yes |
| **Fringe benefits** | Full deduction | Limited (>2% shareholders) | Limited | Limited |
| **Number of owners** | Unlimited | Max 100 | Unlimited | 1 |
| **JV suitability** | Poor | Poor | Excellent | N/A |
| **Bonding perception** | Strong | Moderate | Moderate | Weak |
| **Succession planning** | Moderate | Limited (single class) | Excellent (flexible interests) | Poor |

### When Each Structure Is Optimal

- **C-Corp:** Large contractor retaining significant earnings for growth/bonding; heavy fringe benefit needs; planning for public offering
- **S-Corp:** Owner-operator wanting SE tax savings on distributions; single-owner or small group; straightforward ownership
- **LLC (Partnership):** Joint ventures; multiple owners wanting flexible allocations; family succession planning; projects with multiple investors
- **Sole Proprietorship:** Very small, startup-phase contractor with minimal liability exposure (transition to LLC or S-Corp quickly)

**Why This Matters:** Entity selection is typically a one-time decision with long-term consequences. Changing entity type triggers tax consequences (potential gain recognition, recapture). The exam tests your ability to recommend the right structure based on a contractor's specific circumstances.

---

## 4. TCJA Impacts on Construction

The Tax Cuts and Jobs Act of 2017 (TCJA) made sweeping changes that significantly affect construction contractors. The 2025 tax law ([P.L. 119-21](https://www.congress.gov/119/plaws/publ21/PLAW-119publ21.pdf), often called OBBBA) then made many of them permanent and changed others. This section shows current law.

### 4A. Section 199A -- Qualified Business Income (QBI) Deduction

#### How It Works

Pass-through business owners (S-Corp shareholders, partners, LLC members, sole proprietors) may deduct up to **20% of their qualified business income** from their taxable income. The deduction was due to expire after 2025; it is now **permanent at 20%**.

**Basic formula:**

```
QBI Deduction = the LESSER of:
  20% x Qualified Business Income, capped at the W-2/UBIA limit below
    (when it applies), or
  20% x (Taxable Income before this deduction - Net Capital Gain)
```

The second line is the **overall taxable income limit**. It applies at every income level and is easy to forget. For 2026 there is also a minimum deduction of $400 for owners who are active in the business and have at least $1,000 of QBI from it.

**But subject to limitations based on taxable income:**

| Taxable Income (2026, MFJ) | W-2 wage/UBIA limitation |
|---------------------------|------------|
| **$403,500 or less** | Does not apply |
| **$403,500 - $553,500** | Phases in |
| **Over $553,500** | Applies in full |

*(Single filers, 2026: $201,750 / $276,750. For 2027 the starting points are $416,600 MFJ / $208,300 single.)*

#### W-2 Wage and UBIA Limitations

For taxpayers above the threshold, the QBI deduction is limited to the **greater of**:

1. **50% of W-2 wages** paid by the business, OR
2. **25% of W-2 wages** PLUS **2.5% of the unadjusted basis immediately after acquisition (UBIA)** of qualified property

**Why the UBIA component matters for construction:** Contractors typically own significant depreciable property (equipment, vehicles, buildings). The UBIA of this property can increase the QBI deduction even if the business does not pay high W-2 wages.

#### SSTB Classification

**Specified Service Trade or Business (SSTB)** categories -- health, law, accounting, consulting, athletics, financial services, etc. -- face additional restrictions:

- Above the upper threshold, the QBI deduction is **completely eliminated** for SSTBs

**Construction is generally NOT an SSTB.** This is a significant advantage. Construction contractors can claim the full QBI deduction even at high income levels, subject only to the W-2/UBIA limitations.

> **Exam Alert:** The exam may try to trick you into classifying construction as an SSTB. It is not. **Architecture and engineering are not SSTBs either**; the statute specifically leaves them out. A separate consulting, legal, or accounting business owned by the contractor could be one.

#### Worked Example: QBI Deduction

**Facts:**
- Martinez Heavy Civil, LLC (taxed as partnership)
- Owner Maria Martinez, married filing jointly
- QBI from the LLC: $800,000
- W-2 wages paid by LLC: $1,200,000
- UBIA of qualified property: $3,000,000
- Maria's taxable income before the QBI deduction: $1,000,000, with no net capital gain (above the 2026 full phase-in threshold)

**Calculation:**

Step 1 -- Basic QBI deduction: 20% x $800,000 = **$160,000**

Step 2 -- W-2/UBIA limitation (greater of):
- Option A: 50% x $1,200,000 = **$600,000**
- Option B: (25% x $1,200,000) + (2.5% x $3,000,000) = $300,000 + $75,000 = **$375,000**
- Greater of A and B = **$600,000**

Step 3 -- Lesser of Step 1 and Step 2 = **$160,000**

Step 4 -- Overall limit: 20% x $1,000,000 taxable income = **$200,000**. This is more than $160,000, so it does not reduce the deduction.

QBI deduction = **$160,000**

Maria deducts $160,000 from her taxable income. At a 37% marginal rate, this saves about $59,200 in federal tax.

**What if** her taxable income were only $600,000? Then the overall limit would be 20% x $600,000 = $120,000, and she could deduct only $120,000.

### 4B. Bonus Depreciation

TCJA provided **100% first-year bonus depreciation**, then phased it down. The 2025 law **permanently restored 100%** for property **acquired after January 19, 2025**. What counts is the **acquisition date** (generally the date of the binding written contract), not just the date placed in service ([Notice 2026-11](https://www.irs.gov/pub/irs-drop/n-26-11.pdf)).

| When acquired | Placed in service | Bonus rate |
|----------|------------------------|---|
| **After January 19, 2025** | Any later date | **100%** |
| Before January 20, 2025 | September 28, 2017 - 2022 | 100% |
| Before January 20, 2025 | 2023 | 80% |
| Before January 20, 2025 | 2024 | 60% |
| Before January 20, 2025 | 2025 | 40% |
| Before January 20, 2025 | 2026 | 20% |
| Before January 20, 2025 | 2027+ | 0% |

*(Certain long-production-period property and aircraft follow a schedule one year later. Many states do not follow federal bonus depreciation.)*

#### Application to Construction Equipment

Bonus depreciation applies to:
- New AND used equipment (TCJA expanded to used property for the first time)
- Excavators, cranes, dozers, trucks, trailers
- Office furniture and computers
- Certain land improvements (site work, parking lots, fencing) with a recovery period of 20 years or less

**Does NOT apply to:**
- Buildings and structural components (unless qualified improvement property)
- Land
- Property used predominantly outside the U.S.

#### Section 179 Interaction

**Section 179** allows immediate expensing of qualifying assets up to an annual dollar limit:

| Tax Year | Section 179 Limit | Phase-out Threshold |
|----------|-------------------|-------------------|
| 2024 | $1,220,000 | Begins at $3,050,000 |
| 2025 | $2,500,000 | Begins at $4,000,000 |
| **2026** | **$2,560,000** | **Begins at $4,090,000** |
| 2027 | $2,640,000 | Begins at $4,230,000 |

**Key differences from bonus depreciation:**
- Section 179 has a dollar cap; bonus depreciation does not
- Section 179 is limited to taxable business income, so it cannot create a loss (the excess carries forward); bonus depreciation can create a loss
- Section 179 is elected per asset; bonus depreciation is all-or-nothing per class
- Both can apply to the same asset (Section 179 first, then bonus on remainder)

**Strategy for contractors:** With 100% bonus back, many purchases are fully deducted without Section 179. Section 179 still matters for property that gets less than 100% bonus (such as equipment under a contract signed before January 20, 2025), for states that allow 179 but not bonus, for certain nonresidential roofs, HVAC, fire, and security systems, and when an owner wants to choose asset by asset. When both apply, take Section 179 first, then bonus on the rest.

> **Exam Alert:** Check the **acquisition date** first. Equipment acquired after January 19, 2025 gets 100%. The phase-down percentages (80/60/40/20) apply only to property acquired before then. Older practice questions may still use the phase-down as if it applied to everything.

### 4C. Interest Limitation -- Section 163(j)

#### The Rule

Business interest expense is limited to:

```
Business Interest Income + 30% of Adjusted Taxable Income (ATI)
```

**Adjusted Taxable Income (ATI):** Roughly tax-basis **EBITDA** for tax years beginning after December 31, 2024: depreciation, amortization, and depletion are added back ([IRS Q&A](https://www.irs.gov/newsroom/questions-and-answers-about-the-limitation-on-the-deduction-for-business-interest-expense)). ATI was closer to EBIT only for 2022-2024. (Floor plan financing interest is also deductible outside the 30% cap.)

#### Small Business Exception

Businesses with **average annual gross receipts of $32M or less** (2026, prior 3-year average) are **exempt** from the Section 163(j) limitation.

> **Exam Alert:** Notice this is the SAME Section 448(c) threshold ($32M for 2026) as the small contractor exemption for PCM. The exam loves to connect these -- a contractor under the threshold gets BOTH benefits.

#### Impact on Leveraged Contractors

Large contractors that finance equipment or projects with significant debt may find their interest deductions limited. The disallowed interest carries forward indefinitely.

#### Real Property Trade or Business Election

A construction contractor may elect to be treated as a **real property trade or business** under Section 163(j). This election:

- **Exempts** the business from the 30% ATI limitation on interest
- **Requires** using the Alternative Depreciation System (ADS) for real property (longer recovery periods, and no bonus depreciation on qualified improvement property)
- Is generally **irrevocable** once made (a special IRS window to withdraw 2022-2024 elections closed October 15, 2026)

**When this makes sense:** When interest expense is large and the contractor has minimal real property to depreciate (so the ADS trade-off is small).

### 4D. Small Contractor Exemption Enhancement

TCJA raised the small contractor exemption threshold from **$10M to $25M** (inflation-adjusted to **$32M for 2026**). This was a massive expansion that exempted many mid-size contractors from:

| Requirement | Exempt If At or Under $32M (2026) |
|------------|---------------------|
| Mandatory PCM | Yes -- can use CCM on contracts expected to finish within 2 years |
| UNICAP (Section 263A) | Yes -- no cost capitalization required |
| Inventory accounting | Yes -- can treat as non-incidental materials and supplies |
| Section 163(j) interest limitation | Yes |
| Limits on using the overall cash method (Section 448) | Yes |

**Why This Matters:** Before TCJA, the threshold was $10M. A contractor with $20M in revenue was forced to use PCM. After TCJA, that same contractor can use CCM, creating significant tax deferral opportunities.

---

## 5. Research & Development Credits

### Construction Activities That Qualify

Many contractors do not realize that construction activities can qualify for the R&D tax credit (IRC Section 41). Qualifying activities must meet a **four-part test**:

1. **Permitted purpose:** Developing a new or improved product, process, technique, formula, or software
2. **Technological uncertainty:** Uncertainty about capability, method, or design at the outset
3. **Process of experimentation:** Systematic evaluation of alternatives (modeling, simulation, testing)
4. **Technological in nature:** Relies on principles of engineering, physics, chemistry, biology, or computer science

#### Construction Activities That Often Qualify

- **Design-build projects** with novel engineering solutions
- **Value engineering** to find alternative construction methods or materials
- **BIM modeling** and coordination to resolve constructability issues
- **New construction techniques** (e.g., tilt-up innovations, prefabrication processes)
- **Environmental remediation** using untested approaches
- **Testing new materials** or material combinations
- **Developing proprietary software** for estimating, scheduling, or project management
- **Prototyping** structural or mechanical systems

#### Activities That Do NOT Qualify

- Routine construction using established methods
- Cosmetic design or aesthetic choices
- Market research or customer surveys
- Quality control testing (unless part of experimentation)
- Activities after technical uncertainty is resolved
- **Funded research:** Work where the customer pays regardless of success, or where the contractor keeps no substantial rights in the results. This is the main barrier for contractors on cost-plus and T&M work; fixed-price contracts are more likely to put the research risk on the contractor

### Calculating the Credit

Two methods:

**Regular Credit:**
```
Credit = 20% x (Current Year QREs - Base Amount)
Base Amount = Fixed-Base Percentage x Average Gross Receipts (4 prior years)
```

**Simplified Alternative Credit (more commonly used):**
```
Credit = 14% x (Current Year QREs - 50% of Average QREs for 3 Prior Years)
```

Where **QREs** = Qualified Research Expenses (wages for research activities, supplies, contract research costs)

**Interaction with deductions:** For tax years beginning after December 31, 2024, domestic research costs are again deductible as incurred (Section 174A). If you claim the credit, you must reduce that deduction by the credit or elect a reduced credit on a timely filed original return (Section 280C(c)).

### Documentation Requirements

The IRS requires **contemporaneous documentation**:

- Project narratives describing the technological uncertainty
- Time records showing hours spent on qualifying activities
- Financial records linking costs to specific projects
- Technical documents (plans, specs, test results, meeting notes)

> **Exam Alert:** The R&D credit is a relatively small portion of the exam, but know that construction CAN qualify, know the four-part test, and understand that documentation is critical. The most common exam question tests whether you can identify qualifying vs. non-qualifying activities.

---

## 6. State & Local Tax Considerations

### Nexus for Multi-State Contractors

**Nexus** is the minimum connection between a taxpayer and a state that gives the state the right to impose tax. For construction contractors, nexus is created by:

#### Physical Presence Nexus (Traditional)
- Having employees working at a jobsite in the state
- Owning or leasing equipment in the state
- Maintaining an office or storage yard
- Having a project manager or superintendent in the state

#### Economic Nexus (Post-Wayfair)
- Exceeding revenue thresholds from customers in the state (typically $100K-$500K)
- Exceeding transaction count thresholds (200 transactions in some states; a number of states have dropped this test)
- Note: *South Dakota v. Wayfair* (2018) originally applied to sales tax, but many states have extended economic nexus concepts to income tax

**Why This Matters:** A contractor that sends a crew to another state for a 2-week project may have created nexus in that state, triggering filing obligations, withholding requirements, and potential income tax liability.

### Income Apportionment Methods

When a contractor has nexus in multiple states, income must be apportioned. Common methods:

| Method | Formula | Used By |
|--------|---------|---------|
| **Single-factor (sales)** | 100% weight on sales/revenue sourced to each state | Increasingly common |
| **Three-factor** | Equal weight: Sales + Property + Payroll, each divided by total | Traditional approach |
| **Three-factor (double-weighted sales)** | Sales weighted 50%, Property 25%, Payroll 25% | Many states |
| **Special construction rules** | Some states source revenue to the location of the project | Varies by state |

**For construction:** Most states source revenue to the **location of the construction project**, not the contractor's home state. This means a Texas-based contractor building a project in Louisiana will have Louisiana-sourced income from that project.

### Withholding Requirements

Multi-state contractors face withholding obligations:

- **Employee withholding:** Must withhold income tax for the state where the employee works, not where they live (some states have reciprocity agreements)
- **Nonresident withholding:** Some states require withholding on payments to nonresident subcontractors or pass-through entity owners
- **Form 1099-NEC/MISC:** The reporting threshold rose from $600 to **$2,000 for payments made in 2026** and is **$2,100 for 2027** ([IRS Pub. 15](https://www.irs.gov/publications/p15)). This covers nonemployee compensation and most other payments, such as rents; royalties stay at $10 and gross proceeds paid to attorneys at $600 on Form 1099-MISC ([IRS instructions](https://www.irs.gov/pub/irs-pdf/i1099mec.pdf)). Some states keep lower thresholds. Still collect a W-9 before the first payment to any subcontractor
- **Per diem and travel:** Generally not subject to withholding, but misclassification is an audit risk

### Sales and Use Tax on Construction Materials

Construction materials are subject to sales/use tax, but the rules vary dramatically by state:

| State Approach | How It Works | Examples |
|---------------|-------------|---------|
| **Tax on materials at purchase** | Contractor pays sales tax when buying materials; no tax on the construction contract | Most common approach |
| **Tax on the contract** | Tax applies to the contractor's receipts from the contract; materials that become part of the project may be bought at a reduced rate or without tax if the state's rules and paperwork are met | Some states (e.g., HI general excise tax and NM gross receipts tax, which are taxes on the business's receipts rather than true sales taxes) |
| **Hybrid** | Tax on materials only; installation labor exempt | Varies |
| **Exemptions** | Government projects, certain infrastructure, affordable housing | Common |

> **Exam Alert:** The exam tests the conceptual framework (who pays, when, on what) rather than specific state rules. Know the two main approaches: tax on materials at purchase vs. tax on the contract.

### Property Tax on Construction Equipment

- Mobile construction equipment (cranes, excavators) may be subject to **personal property tax** in the state where it is located
- Some states prorate property tax based on the percentage of time the equipment is in the state
- Equipment stored at a permanent yard is taxed where the yard is located
- Some states exempt certain types of construction equipment

### Registration Requirements

Multi-state contractors typically must:
- **Register as a foreign entity** in each state where they work
- **Obtain a contractor's license** (varies by state and trade)
- **Register for sales/use tax** if purchasing materials in the state
- **Register for employer withholding** if employees work in the state
- **File annual reports** and pay franchise/privilege taxes

---

## 7. AMT (Alternative Minimum Tax)

### What Is the AMT?

The Alternative Minimum Tax is a parallel tax system designed to ensure that taxpayers with significant deductions still pay a minimum amount of tax. Taxpayers compute both regular tax and AMT, and pay the **higher** of the two.

### AMT for Individuals (Partnership/S-Corp Owners)

Partners and S-Corp shareholders who own construction businesses may be affected by AMT at the individual level. Key AMT adjustments relevant to construction:

#### Construction-Specific AMT Adjustments

**Timing difference -- CCM vs. PCM:**
- If a contractor uses **CCM for regular tax** under the small contractor exemption, its individual owners must use **PCM for AMT purposes** (Section 56(a)(3))
- **Exception:** home construction contracts, and residential construction contracts entered into in tax years beginning after July 4, 2025, may stay on CCM for AMT too
- This creates a timing difference: income that is deferred under CCM for regular tax must be recognized under PCM for AMT
- This is one of the most significant AMT adjustments for construction contractors

**Example:**
- A contractor defers $500,000 of income under CCM for regular tax
- For AMT, $500,000 must be recognized under PCM
- This additional $500,000 of AMT income could trigger AMT liability

**Other AMT adjustments affecting contractor owners:**
- Depreciation differences on property that did not take bonus depreciation
- State and local taxes deducted for regular tax (added back for AMT)
- Incentive stock options (if the contractor offers them)
- Tax-exempt interest from private activity bonds

#### TCJA Changes to Individual AMT

TCJA significantly reduced the impact of AMT for individuals and **eliminated the old AMT for C-Corporations** (but see CAMT below). The 2025 law kept the higher exemptions but tightened the phase-out starting in 2026:

| | 2025 | 2026 | 2027 |
|---|---|---|---|
| Exemption (single / MFJ) | $88,100 / $137,000 | **$90,100 / $140,200** | $93,000 / $144,700 |
| Phase-out starts (single / MFJ) | $626,350 / $1,252,700 | **$500,000 / $1,000,000** | $515,950 / $1,031,900 |
| Phase-out rate | 25% | **50%** | 50% |

**Result:** Most individuals still avoid AMT, but from 2026 the exemption disappears faster (completely at $680,200 single / $1,280,400 MFJ of AMT income in 2026). High-income contractor owners using CCM are more exposed than they were in 2018-2025.

### Corporate AMT (CAMT) -- Post-Inflation Reduction Act

The Inflation Reduction Act of 2022 introduced a new **Corporate Alternative Minimum Tax (CAMT)** effective for tax years beginning after December 31, 2022:

- Applies to C-Corporations with **average annual adjusted financial statement income (AFSI) exceeding $1 billion**
- Imposes a **15% minimum tax** on AFSI
- Most construction C-Corps will NOT meet the $1B threshold, but very large ENR-ranked firms may

> **Exam Alert:** The old corporate AMT was repealed by TCJA. The new CAMT (IRA 2022) applies only to the largest corporations ($1B+ AFSI). For exam purposes, focus on individual AMT and the CCM-to-PCM adjustment. That is the most commonly tested AMT topic in construction.

### AMT Credit Carryforward

When a taxpayer pays AMT, the part caused by timing differences (such as CCM vs. PCM) may generate an **AMT credit** that carries forward to future years. The credit can offset regular tax liability in future years when regular tax exceeds AMT.

**For construction:** AMT paid due to CCM/PCM timing differences often reverses when contracts complete (because the deferred income is eventually recognized for regular tax). The AMT credit carryforward ensures the contractor is not permanently double-taxed.

### Small Contractor Exemption and AMT

Here is the critical interaction:
- Small contractors (at or under $32M for 2026) can use CCM for **regular tax**
- But their individual owners must use PCM for **AMT** on those contracts, unless the home or residential exception applies (creating timing differences)
- A small contractor that is a **C corporation** has no individual-style AMT, so this adjustment does not arise
- Many owners still avoid AMT because of the exemption, but the lower 2026 phase-out thresholds pull in more owners with large deferred income

---

## 8. Partnership/S-Corp K-1 Issues for Construction JVs

### The Construction JV Landscape

Construction joint ventures (JVs) are extremely common. Two or more contractors form a JV to bid on a large project that neither could handle alone. Most JVs are structured as partnerships or LLCs taxed as partnerships.

Each JV partner receives a **Schedule K-1** reporting their share of JV income, deductions, credits, and other items.

### Allocating Income and Loss

Partnership/LLC operating agreements control how income and loss are allocated:

- **Pro-rata allocations:** Based on ownership percentage (simplest)
- **Special allocations:** Different percentages for different items (e.g., 60/40 on profits, 50/50 on losses). Must have **substantial economic effect** under IRC Section 704(b)
- **Targeted allocations:** Designed to produce a specific economic result, then reverse-engineered to meet 704(b) requirements

**Construction-specific considerations:**
- A JV partner who contributes equipment may receive a **guaranteed payment** or special allocation for equipment use
- A JV partner who provides management may receive a **guaranteed payment** for services
- Profits and losses may be allocated differently during construction vs. upon completion

### At-Risk Rules (Section 465)

A partner can only deduct losses to the extent they are **at risk** in the activity:

**At-risk amount includes:**
- Cash contributed to the JV
- Adjusted basis of property contributed
- Amounts borrowed for which the partner is personally liable (recourse debt)
- Qualified nonrecourse financing secured by real property

**At-risk amount does NOT include:**
- Nonrecourse debt (except qualified real property financing)
- Amounts protected by guarantees, stop-loss agreements, or similar arrangements

**Why This Matters:** A JV partner who contributes no cash and has no personal liability for JV debts may have zero at-risk basis, meaning they cannot deduct any JV losses currently. The losses are suspended until the at-risk amount increases.

### Passive Activity Rules (Section 469)

Losses from **passive activities** can only offset income from passive activities:

- A JV interest is passive if the partner does **not materially participate** in the JV
- Material participation requires meeting one of 7 tests (most commonly: 500+ hours of participation during the year)
- A contractor who is actively managing the JV project generally materially participates
- A silent investor/partner who contributed only capital is likely passive

**Passive losses** from the JV are suspended and can only be used to offset:
- Passive income from the same or other passive activities
- All suspended passive losses are released when the entire interest is disposed of in a fully taxable transaction

### Self-Employment Tax on JV Income

| Entity Type | SE Tax Treatment |
|------------|-----------------|
| **General partnership** | General partners owe SE tax on their entire distributive share |
| **LLC** | Managing members generally owe SE tax (IRS position; case law evolving) |
| **Limited partnership** | Limited partners are generally exempt from SE tax on distributive share (not on guaranteed payments for services); courts are split where the limited partner is active in the business |
| **S-Corp JV** | Uncommon structure; SE tax applies only to W-2 wages, not K-1 income |

> **Exam Alert:** The distinction between general/managing members (SE tax applies) and limited partners (generally SE tax exempt) is worth knowing cold. LLC managing members are generally treated like general partners for SE tax purposes.

### Basis Limitations

A partner cannot deduct losses in excess of their **tax basis** in the partnership:

**Tax basis calculation:**

```
Starting basis (cash + ADJUSTED BASIS of property contributed, not FMV)
+ Share of partnership liabilities (increases basis)
+ Distributive share of income (including tax-exempt income)
- Distributions received
- Distributive share of losses
= Ending basis (cannot go below zero)
```

**Key point for JVs:** A partner's share of partnership liabilities increases their tax basis. For construction JVs with significant debt (equipment loans, lines of credit), this can be substantial.

**Order of loss limitation rules:**
1. **Basis limitation** (Section 704(d)) -- first hurdle
2. **At-risk limitation** (Section 465) -- second hurdle
3. **Passive activity limitation** (Section 469) -- third hurdle
4. **Excess business loss limitation** (Section 461(l)) -- final hurdle ($256,000 single / $512,000 MFJ for 2026; the excess becomes a net operating loss carryforward)

Losses must pass ALL four tests to be currently deductible.

---

## 9. Accounting Method Changes (Form 3115)

### When a Contractor Needs to Change Methods

Common triggers for method changes in construction:

- **Growing past the gross receipts threshold ($32M for 2026):** Must use PCM for non-exempt long-term contracts entered into from that year on; contracts already started stay on their existing method
- **Falling back under the threshold:** May use an exempt method such as CCM for new qualifying contracts
- **Cash to accrual conversion:** Required when exceeding gross receipts thresholds or when financial statement users demand accrual-basis reporting
- **Changing from overall cash to overall accrual method**
- **Adopting or revoking the 10% method** (adopted by election on a timely original return)
- **IRS audit adjustment:** IRS determines the taxpayer is using an improper method

### Automatic vs. Non-Automatic Changes

| Type | Description | Process |
|------|-------------|---------|
| **Automatic** | IRS has pre-approved the change (listed in [Rev. Proc. 2025-23](https://www.irs.gov/irb/2025-24_IRB), as modified by Rev. Proc. 2026-32, or successor) | File Form 3115 with the tax return; no user fee; IRS consent is automatic |
| **Non-automatic** | Change not listed as automatic | File Form 3115 during the year of change; pay user fee ($13,225 for 2026, lower for smaller taxpayers); wait for IRS consent letter |

Many common construction method changes (such as overall cash to accrual, and certain changes between exempt long-term contract methods) are on the **automatic** list, but check the current list and its eligibility rules for the specific change.

### Section 481(a) Adjustment

> **Two different transition rules.** Taxpayer-initiated changes in **long-term contract methods** (such as CCM to PCM) are generally made on a **cut-off basis**: the new method applies only to contracts entered into in or after the year of change, old contracts finish on the old method, and there is **no Section 481(a) adjustment** ([Reg. §1.460-4(g)](https://www.law.cornell.edu/cfr/text/26/1.460-4)). Changes in the **overall** method (such as cash to accrual) do use a Section 481(a) adjustment. Some study material shows a 481(a) spread for CCM to PCM; know that the regulations use cut-off.

When changing accounting methods, the taxpayer must compute a **Section 481(a) adjustment** to prevent income from being duplicated or omitted during the transition.

**How it works:**
1. Compute income under the **old method** as if it continued
2. Compute income under the **new method** as if it had always been used
3. The difference is the **481(a) adjustment**

**Spread period:**
- **Positive adjustment** (income increases): Spread over **4 tax years** (25% each year). A taxpayer may elect to take a positive adjustment under $50,000 in one year
- **Negative adjustment** (income decreases): Taken entirely in the **year of change** (year 1)

> **Exam Alert:** The asymmetric spread period is frequently tested. Positive adjustments get 4 years to soften the blow. Negative adjustments are taken immediately (a benefit to the taxpayer). This asymmetry favors the taxpayer.

### Common Construction Method Changes

| From | To | Typical Trigger | 481(a) Direction |
|------|----|-----------------|-----------------|
| CCM | PCM | Grew past threshold ($32M for 2026) | None -- cut-off basis, new contracts only |
| PCM | CCM | Back under threshold | None -- cut-off basis, new contracts only |
| Cash | Accrual | Exceeding gross receipts thresholds | Positive (receivables recognized) |
| Accrual | Cash | Qualifying under the Section 448 gross receipts test | Usually negative (receivables deferred, net of payables) |
| Not using 10% method | 10% method | Electing deferral on barely-started contracts | None -- applies to contracts entered into from the election year on |

### Worked Example: CCM to PCM Transition

**Facts:**
- Granite Contractors' prior 3-year average gross receipts first exceed the threshold in 2026
- It has been using CCM
- At January 1, 2026 it has 3 open contracts with $2,000,000 of income deferred under CCM
- If those contracts had been on PCM, $1,200,000 would have been recognized already

**Result:** No Section 481(a) adjustment. The 3 open contracts were entered into when Granite qualified, so they stay on CCM and their income is reported when each is completed. Non-exempt long-term contracts Granite signs in 2026 or later use PCM. Granite does **not** pick up the $1,200,000 in 2026 or spread it over four years.

**Planning point:** The first years after crossing the threshold can be heavy, because old CCM jobs close out while new jobs report income under PCM at the same time.

### Worked Example: Cash to Accrual (Section 481(a))

**Facts:**
- A contractor changes its overall method from cash to accrual
- At the start of the year of change it has $2,000,000 of receivables not yet taxed and $800,000 of payables not yet deducted

**481(a) adjustment:** $2,000,000 - $800,000 = $1,200,000 (positive -- income increases)

**Spread:** $300,000 (25%) in each of Years 1 through 4

This prevents the contractor from being hit with $1,200,000 of additional income in a single year.

---

## Key Thresholds Reference (2024-2026)

*Amounts are for tax year 2026 unless noted. Main sources: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026) and [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027).*

| Threshold | Amount | What It Controls |
|-----------|--------|-----------------|
| **Small contractor exemption** | $32M (2026); $30M (2024), $31M (2025), $33M (2027) | PCM exemption, UNICAP exemption, 163(j) exemption |
| **Statutory small contractor amount** | $25M (TCJA 2017, before inflation) | Base amount before annual adjustment |
| **QBI deduction phase-in (MFJ)** | $403,500 - $553,500 (2026) | When W-2/UBIA limitations begin |
| **QBI deduction phase-in (Single)** | $201,750 - $276,750 (2026) | When W-2/UBIA limitations begin |
| **Section 179 limit** | $2,560,000 (2026); $2,640,000 (2027) | Maximum immediate expensing per year |
| **Section 179 phase-out** | $4,090,000 (2026); $4,230,000 (2027) | Dollar-for-dollar reduction begins |
| **Bonus depreciation** | 100%, permanent, if acquired after January 19, 2025 | First-year depreciation percentage |
| **AMT exemption (MFJ)** | $140,200 (2026) | Individual AMT exemption |
| **AMT exemption (Single)** | $90,100 (2026) | Individual AMT exemption |
| **CAMT threshold** | $1B average AFSI | Corporate AMT (IRA 2022) |
| **Look-back de minimis** | Completed within 2 years AND price not over the lesser of $1M or 1% of average receipts | Exemption from look-back computation |
| **Excess business loss** | $256,000 single / $512,000 MFJ (2026) | Cap on net business losses against other income |
| **Form 1099-NEC/MISC** | $2,000 (2026 payments); $2,100 (2027). Royalties $10; attorney gross proceeds $600 | Reporting of payments to unincorporated subs and others |

---

## 10. Practice Questions

### Question 1: Long-Term Contract Method Selection

Apex Construction has average annual gross receipts of $35 million over the 3 prior tax years. In 2026 they sign a contract for a commercial office building, at a fixed price of $12 million, that will take 18 months. Which method must Apex use for this contract?

**A.** Completed Contract Method (CCM)
**B.** Percentage-of-Completion Method (PCM)
**C.** Cash method
**D.** Either PCM or CCM at the contractor's election

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- Percentage-of-Completion Method (PCM)**

Apex exceeds the 2026 small contractor threshold ($35M average > $32M). The contract spans at least 2 tax years (18 months), making it a long-term contract. The project is commercial (not residential or home construction), so no special exceptions apply. Large contractors must use PCM for non-exempt long-term contracts. CCM is available only for contracts of contractors at or under the threshold that are expected to finish within 2 years, for home construction contracts, and for residential construction contracts entered into in tax years beginning after July 4, 2025.
</details>

---

### Question 2: Small Contractor Exemption

Ridgeline Builders has the following gross receipts: 2023: $26M, 2024: $31M, 2025: $36M. In 2026 it signs a commercial contract that it expects to finish in 20 months. Can Ridgeline use the Completed Contract Method for this contract? (The 2026 threshold is $32M.)

**A.** Yes, because it was under $32M in 2023 and 2024
**B.** Yes, because its 3-year average is not more than $32M and the contract is expected to finish within 2 years
**C.** No, because its 3-year average exceeds $32M
**D.** No, because it exceeded $32M in one of the three years

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- Yes, because its 3-year average is not more than $32M and the contract is expected to finish within 2 years**

The 3-year average is ($26M + $31M + $36M) / 3 = $31M, which is under the $32M threshold for 2026. The test uses the AVERAGE of the 3 prior years, not any single year. Even though Ridgeline exceeded $32M in 2025, the average keeps it under the threshold. The second requirement (completion expected within 2 years) is also met, so Ridgeline can use CCM on this contract.

This illustrates why the 3-year average test matters: it smooths out revenue fluctuations. A contractor that has one big year does not automatically lose the exemption.
</details>

---

### Question 3: Look-Back Interest

Palmer Paving completed a 3-year PCM contract in Year 3. During Year 1, Palmer estimated total costs of $6,000,000 and incurred $2,000,000 in costs. The contract price was $8,000,000. Actual total costs turned out to be $7,000,000. What is the direction of the look-back adjustment for Year 1?

**A.** Palmer owes interest to the IRS (underpaid in Year 1)
**B.** The IRS owes interest to Palmer (Palmer overpaid in Year 1)
**C.** No adjustment needed because the contract was profitable
**D.** No adjustment because the de minimis exception applies

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- The IRS owes interest to Palmer**

**Year 1 under original estimates:**
- % complete = $2M / $6M = 33.3%
- Revenue recognized = $8M x 33.3% = $2,666,667
- Gross profit = $2,666,667 - $2,000,000 = $666,667

**Year 1 under actual results:**
- % complete = $2M / $7M = 28.6%
- Revenue recognized = $8M x 28.6% = $2,285,714
- Gross profit = $2,285,714 - $2,000,000 = $285,714

Palmer reported **$666,667** in gross profit but should have reported only **$285,714**. Palmer overpaid taxes in Year 1 by the tax on the difference ($380,952). The IRS owes Palmer interest on the overpayment.

**Why?** Actual costs were higher than estimated ($7M vs. $6M), meaning the project was less profitable than originally thought. This caused Palmer to over-recognize income in Year 1.
</details>

---

### Question 4: QBI Deduction Calculation

Sarah Chen is the sole owner of Chen Mechanical, Inc. (S-Corp). Her QBI from the S-Corp is $500,000. The S-Corp pays total W-2 wages of $400,000 and has $600,000 of UBIA in qualified property. Sarah's 2026 taxable income before the QBI deduction is $450,000 (MFJ), with no net capital gain. Is she subject to the W-2/UBIA limitation?

**A.** No, her income is below the lower threshold
**B.** Yes, her income is in the phase-in range
**C.** Yes, her income is above the upper threshold and fully limited
**D.** The QBI deduction does not apply to S-Corps

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- Her income is in the phase-in range**

For 2026 MFJ filers, the phase-in range is $403,500 to $553,500. Sarah's taxable income of $450,000 falls within this range, so the W-2/UBIA limitation is partially phased in.

Without the limitation, her QBI deduction would be: 20% x $500,000 = $100,000.

The W-2/UBIA limitation (greater of):
- 50% x $400,000 = $200,000
- (25% x $400,000) + (2.5% x $600,000) = $100,000 + $15,000 = $115,000
- Greater = $200,000

Since the limitation ($200,000) exceeds the basic deduction ($100,000), the W-2/UBIA limitation does not reduce the deduction in this case even at full phase-in.

But the **overall taxable income limit** does: 20% x $450,000 = $90,000. Sarah's QBI deduction is the lesser amount, **$90,000**.

Note: The QBI deduction absolutely applies to S-Corps (it is claimed by the shareholder; answer D is a distractor). Construction is not an SSTB, so there is no SSTB restriction.
</details>

---

### Question 5: Entity Selection

Two contractors are forming a 50/50 joint venture for a $40 million highway project. Partner A wants to contribute equipment valued at $2 million and receive a preferential return on that equipment. Partner B wants to contribute management services. They want flexibility to allocate profits 60/40 in favor of Partner A. Which entity structure is most appropriate?

**A.** S-Corporation
**B.** C-Corporation
**C.** LLC taxed as a partnership
**D.** Two separate sole proprietorships

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: C -- LLC taxed as a partnership**

This is the classic JV scenario that demands partnership taxation:
- **Special allocations** (60/40 profit split different from 50/50 ownership) are only possible in partnerships/LLCs. S-Corps require pro-rata allocations based on a single class of stock.
- **Guaranteed payments** can compensate Partner A for equipment use and Partner B for management services.
- **Flexible capital structure** accommodates the different types of contributions.
- S-Corps cannot have special allocations or multiple stock classes. C-Corps would create double taxation on JV profits. Separate sole proprietorships do not create a joint venture entity.
</details>

---

### Question 6: Bonus Depreciation

In 2026, Delta Earthworks signs a contract for, buys, and places in service a used excavator (never used by Delta before) for $800,000, for use entirely in its business. What is the maximum first-year depreciation deduction (combining Section 179 and bonus depreciation)?

**A.** $320,000
**B.** $800,000
**C.** $480,000
**D.** $500,000

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- $800,000**

The excavator was acquired after January 19, 2025, so **100% bonus depreciation** applies, and used equipment qualifies. Delta can deduct the **entire $800,000** in the first year.

Section 179 would reach the same answer if Delta has enough business income: $800,000 is under the 2026 limit of $2,560,000.

**Contrast (older rule):** If Delta had been bound by a written contract signed **before January 20, 2025** and placed the machine in service in 2025, bonus alone would be 40%, or $320,000. It could still have reached $800,000 by using Section 179 (2025 limit: $2,500,000).

**Key takeaway:** Check the acquisition date before choosing a bonus rate, and consider Section 179 AND bonus depreciation together.
</details>

---

### Question 7: Section 163(j) Interest Limitation

Titan Construction (C-Corp) has the following for 2026: Adjusted Taxable Income (ATI) of $10,000,000, business interest expense of $4,000,000, and business interest income of $200,000. Titan's average annual gross receipts exceed $32M. What is Titan's allowable interest deduction?

**A.** $3,000,000
**B.** $3,200,000
**C.** $4,000,000
**D.** $3,500,000

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- $3,200,000**

Section 163(j) limits the business interest deduction to:

Business Interest Income + 30% of ATI
= $200,000 + (30% x $10,000,000)
= $200,000 + $3,000,000
= **$3,200,000**

Titan's actual interest expense is $4,000,000, but only $3,200,000 is deductible. The remaining $800,000 is **carried forward** indefinitely and can be deducted in future years when the limitation permits.

Note: Titan exceeds $32M in average gross receipts (the 2026 threshold), so the small business exception does NOT apply. If Titan were at or under $32M, the entire $4,000,000 would be deductible.
</details>

---

### Question 8: AMT and CCM

Greenfield General Contractors (a partnership owned by individuals) builds commercial projects, qualifies for the small contractor exemption, and uses CCM for regular tax purposes. In 2026, Greenfield defers $1,500,000 of income on uncompleted contracts that would have been recognized under PCM. For AMT purposes, how is this $1,500,000 treated?

**A.** It is also deferred under CCM for AMT
**B.** It must be recognized under PCM for AMT, creating an AMT adjustment
**C.** It is exempt from AMT because of the small contractor exemption
**D.** AMT does not apply to partnerships

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- It must be recognized under PCM for AMT**

Even though Greenfield qualifies for the small contractor exemption and can use CCM for regular tax, **AMT requires the use of PCM**. The difference between CCM income ($0 on the uncompleted contracts) and PCM income ($1,500,000) is an AMT adjustment. (Home construction contracts, and residential construction contracts entered into in tax years beginning after July 4, 2025, are excepted.)

This adjustment flows through to the individual partners on their K-1s and may trigger AMT at the individual level. The AMT exemption ($140,200 MFJ for 2026) keeps many partners from owing AMT, but it now phases out at 50 cents per dollar above $1,000,000 of AMT income (MFJ), so large deferrals deserve a projection.

Answer D is wrong because while partnerships do not pay AMT at the entity level, the AMT adjustments flow through to partners who compute AMT on their individual returns.
</details>

---

### Question 9: Form 3115 and 481(a) Adjustment

Sterling Construction has been using the cash method. Due to growth, they must change to the accrual method. The Section 481(a) adjustment is a positive $3,200,000. How is this adjustment recognized?

**A.** Entirely in the year of change
**B.** Over 2 years ($1,600,000 per year)
**C.** Over 4 years ($800,000 per year)
**D.** Over 10 years ($320,000 per year)

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: C -- Over 4 years ($800,000 per year)**

Positive Section 481(a) adjustments are spread over **4 tax years** (25% each year). This prevents the entire $3,200,000 from hitting taxable income in a single year, which would create a severe tax burden.

If the adjustment had been **negative** (income decreasing), it would have been taken entirely in Year 1 -- the asymmetric treatment that favors the taxpayer.

(Compare a CCM-to-PCM change, which is made on a cut-off basis with no Section 481(a) adjustment.)

Sterling will include $800,000 of additional income in each of the next 4 years on top of its regular accrual-method income.

**Acceleration rule:** If the business ceases to exist during the 4-year spread period (e.g., dissolution, sale), the remaining adjustment is accelerated into the final year.
</details>

---

### Question 10: Multi-State Tax and Nexus

Pacific Mechanical, based in Oregon, sends a crew of 5 employees to Idaho for a 3-month construction project valued at $2,000,000. Which of the following is TRUE?

**A.** Pacific has no Idaho tax obligations because Oregon and Idaho have a reciprocity agreement
**B.** Pacific must withhold Idaho income tax from the employees working in Idaho and file an Idaho income tax return
**C.** Pacific only needs to file in Idaho if revenue exceeds $500,000
**D.** Pacific's income is taxed only in Oregon because that is where the company is headquartered

<details>
<summary><strong>Answer and Explanation</strong></summary>

**Answer: B -- Pacific must withhold Idaho income tax and file an Idaho return**

Pacific has created **physical presence nexus** in Idaho by having employees working at a jobsite for 3 months. This triggers several obligations:

1. **Employee withholding:** Pacific must withhold Idaho income tax from wages for [services performed in Idaho](https://tax.idaho.gov/taxes/income-tax/withholding/income-you-must-withhold-on/)
2. **Income tax filing:** Pacific must file an Idaho income tax return and apportion income to Idaho based on the project revenue (and possibly payroll/property factors)
3. **Business registration:** Pacific likely needs to register as a foreign entity in Idaho

Answer A is incorrect -- reciprocity agreements, where states have them, cover tax on employees' wages; they do not remove the company's own income tax filing duty in the state where it works. Answer C is incorrect -- physical presence creates nexus regardless of revenue amount (economic nexus thresholds are for businesses without physical presence). Answer D is incorrect -- multi-state contractors owe tax in states where they perform work, not just their home state.

**Key principle:** Construction activity in a state almost always creates nexus in that state.
</details>

---

## Final Review Checklist

Before the exam, make sure you can:

- [ ] Define a long-term contract for tax purposes
- [ ] Explain the difference between PCM and CCM for tax
- [ ] State the small contractor gross receipts threshold ($32M for 2026), the 2-year completion test, and what they exempt
- [ ] Identify the home construction and residential construction exceptions
- [ ] Walk through a look-back interest calculation (direction and concept)
- [ ] Complete Form 8697 conceptually
- [ ] Compare C-Corp, S-Corp, LLC, and partnership for a construction company
- [ ] Calculate a basic QBI deduction with W-2/UBIA limitations
- [ ] Apply the bonus depreciation acquisition-date rule (100% after January 19, 2025; phase-down only for older acquisitions)
- [ ] Explain Section 163(j) and the small business exception
- [ ] Identify qualifying vs. non-qualifying R&D activities in construction
- [ ] Explain nexus (physical and economic) for multi-state contractors
- [ ] Describe the CCM-to-PCM AMT adjustment
- [ ] Explain the Section 481(a) adjustment and spread periods, and when the cut-off basis applies instead
- [ ] Navigate K-1 loss limitation rules: basis, at-risk, passive activity (in order)

---

*Last Updated: December 2026. Tax thresholds are 2026 inflation-adjusted amounts unless labeled. Verify current-year thresholds at IRS.gov before applying to actual tax situations.*
