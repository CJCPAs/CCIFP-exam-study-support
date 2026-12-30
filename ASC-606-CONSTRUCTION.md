# ASC 606 Revenue Recognition for Construction: Complete Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

## Table of Contents

1. [Background and Transition](#1-background-and-transition)
2. [The 5-Step Model — Construction Application](#2-the-5-step-model--construction-application)
3. [Contract Modifications](#3-contract-modifications)
4. [Special Construction Topics Under ASC 606](#4-special-construction-topics-under-asc-606)
5. [Key Journal Entries](#5-key-journal-entries)
6. [ASC 606 Disclosures for Construction](#6-asc-606-disclosures-for-construction)
7. [Comparison: ASC 606 vs Legacy Standards](#7-comparison-asc-606-vs-legacy-standards)
8. [Common Exam Traps](#8-common-exam-traps)
9. [Practice Questions](#9-practice-questions)

---

## 1. Background and Transition

### What ASC 606 Replaced

ASC 606, *Revenue from Contracts with Customers*, replaced a patchwork of industry-specific revenue recognition guidance (IAS 11 is shown for comparison; it was replaced by IFRS 15, not by ASC 606):

| Legacy Standard | Scope | Key Approach |
|---|---|---|
| **ASC 605** (FAS 48, SAB 104) | General revenue recognition | Four criteria (persuasive evidence, delivery, fixed price, collectibility) |
| **SOP 81-1** (ASC 605-35) | Construction-type contracts | Percentage-of-completion (POC) and completed-contract methods |
| **SOP 97-2** (ASC 985-605) | Software revenue | VSOE of fair value allocation |
| **IAS 11** (IFRS) | Construction contracts | POC method (IFRS equivalent) |

For construction contractors, **SOP 81-1** was the dominant standard. It had been in effect since 1981 and was deeply embedded in industry practice. Under SOP 81-1, contractors chose between:

- **Percentage-of-completion method** — recognize revenue as work progresses (the norm)
- **Completed-contract method** — recognize all revenue upon project completion (permitted when estimates were unreliable)

> **Exam Alert:** The completed-contract method does NOT exist under ASC 606. If the over-time criteria are met (and they almost always are in construction), you MUST recognize revenue over time. There is no option to defer all revenue to completion.

### Why FASB Changed It

The old framework had several problems:

1. **Inconsistency across industries** — A company building software for a customer used different rules than a company building a building for the same customer, even when the economic substance was similar.
2. **Rule-based vs. principle-based** — Legacy standards were a maze of industry-specific rules. ASC 606 provides a single, principle-based framework for ALL industries.
3. **Inadequate disclosures** — Old standards required minimal disclosure about revenue, despite it being the most important line item on the income statement.
4. **IFRS convergence** — ASC 606 was developed jointly with IFRS 15 to achieve global consistency.

### Effective Dates and Transition Methods

| Entity Type | Effective Date |
|---|---|
| Public business entities | Fiscal years beginning after December 15, 2017 |
| All other entities (private companies) | Fiscal years beginning after December 15, 2018 (optional one-year deferral under ASU 2020-05, to years beginning after December 15, 2019, for entities that had not yet issued financial statements by June 3, 2020) |

**Transition methods available:**

- **Full retrospective** — Restate all prior periods presented as if ASC 606 had always been in effect. More comparable, but more work.
- **Modified retrospective** — Apply ASC 606 only to contracts not yet complete at the adoption date. Record cumulative adjustment to opening retained earnings. No restatement of prior periods.

Most construction contractors used the **modified retrospective** approach because it was simpler.

### What Changed for Construction Contractors

The good news: **less changed than the industry feared.** The fundamental outcome — recognizing revenue over time using cost-to-cost — remained largely the same. But there are important differences:

| Area | Impact Level | Summary |
|---|---|---|
| Over-time recognition | Low | Construction still qualifies for over-time recognition in nearly all cases |
| Cost-to-cost method | Low | Still the most common input method |
| Completed-contract method | **High** | Eliminated — no longer permitted |
| Change orders | **Medium** | Approved changes follow the contract modification rules. If the price is not agreed, estimate it as variable consideration subject to the constraint. Unapproved changes first need an enforceable right |
| Claims | **Medium-High** | Variable consideration; include only to the extent it is probable that a significant reversal will not occur |
| Combining/segmenting contracts | Medium | New criteria; different from SOP 81-1 |
| Disclosures | **High** | Significantly expanded requirements |
| Terminology | Medium | New terms (performance obligation, contract asset/liability) |

### Key ASUs

| ASU | Topic | Relevance to Construction |
|---|---|---|
| **ASU 2014-09** | Revenue from Contracts with Customers (Topic 606) | The core standard |
| ASU 2015-14 | Deferral of effective date | Pushed effective dates back one year |
| ASU 2016-08 | Principal vs. Agent | Relevant for GC/subcontractor relationships |
| ASU 2016-10 | Identifying Performance Obligations and Licensing | Clarified when promises are "distinct" |
| ASU 2016-12 | Narrow-Scope Improvements and Practical Expedients | Transition relief |
| ASU 2016-20 | Technical Corrections and Improvements | Clarifications, including provisions for losses on construction-type contracts (ASC 605-35) |
| [ASU 2020-05](https://www.wipfli.com/insights/articles/aa-covid-19-summarizing-the-fasb-2020-accounting-standard-updates) | Optional effective date deferral | Extra year for certain private companies |
| ASU 2021-08 | Contract assets and liabilities acquired in a business combination | The acquirer measures them under ASC 606, not at fair value |
| [ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf) | Credit losses on current receivables and current contract assets | Optional CECL relief; effective for annual periods beginning after December 15, 2025 |
| ASU 2025-07 | Derivative scope refinements; share-based noncash consideration from a customer | Limited relevance; annual periods beginning after December 15, 2026 |

Also read the [FASB Staff Educational Paper on contractor retainage (April 2025)](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf). It does not change GAAP, but it explains when retainage is a receivable and when it is part of the contract asset or liability.

---

## 2. The 5-Step Model — Construction Application

ASC 606 uses a single 5-step model for all revenue recognition. Here is how each step applies to construction:

```
Step 1: Identify the Contract
         ↓
Step 2: Identify Performance Obligations
         ↓
Step 3: Determine the Transaction Price
         ↓
Step 4: Allocate Transaction Price to Performance Obligations
         ↓
Step 5: Recognize Revenue as Performance Obligations Are Satisfied
```

---

### Step 1: Identify the Contract

A **contract** exists when ALL five criteria are met:

| Criterion | Description | Construction Application |
|---|---|---|
| **Approval** | Parties have approved the contract (written, oral, or implied) | Signed construction agreement, AIA contract, or equivalent |
| **Rights identified** | Each party's rights regarding goods/services can be identified | Scope of work, plans, specifications |
| **Payment terms** | Payment terms can be identified | Payment schedule, retainage terms, milestone billing |
| **Commercial substance** | Contract has commercial substance (risk, timing, or amount of cash flows will change) | Almost always met in construction |
| **Collectibility** | It is probable the entity will collect substantially all consideration | Assess customer creditworthiness; if not probable, do NOT recognize revenue |

#### Construction-Specific: When Does a "Contract" Exist?

| Scenario | Contract Under ASC 606? |
|---|---|
| Signed AIA or similar agreement | Yes — clearly meets all criteria |
| Signed letter of intent (LOI) with defined scope and price | Usually yes — if enforceable and all 5 criteria met |
| Verbal agreement to proceed | Possibly — depends on enforceability under applicable law |
| Handshake deal, no documentation | Risky — may not meet approval and rights criteria |
| Winning bid not yet signed | No — until contract is executed |
| Owner says "go ahead" but no signed contract | Judgment required — document carefully |

> **Exam Alert:** A contract does NOT have to be written. ASC 606 recognizes oral and implied contracts. However, the entity must be able to identify rights, obligations, and payment terms — which is much harder without a written agreement.

#### Combining Contracts

Multiple contracts entered into at or near the same time with the same customer (or related parties) must be **combined** and treated as a single contract if ANY of the following are met:

1. **Negotiated as a package** with a single commercial objective
2. **Consideration in one contract depends** on the price or performance of the other contract
3. **Goods or services** promised across the contracts are a **single performance obligation**

*Example:* A contractor signs separate contracts with a developer for site work and building construction on the same project, negotiated together with pricing that assumes both will be awarded. These should be combined.

#### Pre-Contract Costs and Mobilization

Costs incurred before a contract exists (bid preparation, estimating, mobilization) are generally **expensed as incurred** unless they meet the capitalization criteria under ASC 340-40 (discussed in Section 4).

---

### Step 2: Identify Performance Obligations

A **performance obligation** is a promise to transfer a distinct good or service (or a series of distinct goods or services that are substantially the same and have the same pattern of transfer) to the customer.

A good or service is **distinct** if BOTH criteria are met:

1. **Capable of being distinct** — The customer can benefit from it on its own or with other readily available resources
2. **Distinct within the context of the contract** — The promise is separately identifiable from other promises in the contract

#### Construction: Usually a Single Performance Obligation

In most construction contracts, the entire project is a **single performance obligation** because:

- The contractor provides a **significant integration service** — combining inputs (labor, materials, subcontractors) into a single integrated output (the building/structure)
- Individual components are **highly interdependent and interrelated** — you cannot meaningfully separate the foundation from the framing from the mechanical systems
- The customer contracted for the **combined output**, not the individual inputs

> **Exam Alert:** The fact that a contractor can identify many individual activities (excavation, concrete, steel, electrical, plumbing) does NOT mean there are multiple performance obligations. The question is whether those activities are **distinct within the context of the contract** — and for an integrated construction project, they are not.

#### When Multiple Performance Obligations Might Exist

| Scenario | Likely POs |
|---|---|
| Design-build contract where design can stand alone | Design (PO 1) + Construction (PO 2) |
| Construction + multi-year maintenance agreement | Construction (PO 1) + Maintenance (PO 2) |
| Phased construction of independent buildings | Each building could be a separate PO |
| General contractor building + furnishing/equipping | Construction (PO 1) + FF&E (PO 2) if equipment is distinct |
| Construction + extended warranty beyond standard | Construction (PO 1) + Extended warranty (PO 2) |

#### Series Guidance

When a contractor promises a **series of distinct services** that are substantially the same and transferred over time with the same measure of progress, those services are treated as a **single performance obligation**. This is most common in:

- Facilities maintenance contracts
- Grounds keeping/janitorial services
- Road maintenance agreements

#### Immaterial Promises

Not every promise creates a separate performance obligation. **Immaterial promises** that are perfunctory or administrative do NOT need to be separately identified:

- **Mobilization** — moving equipment to the job site (setup activity, not a deliverable)
- **Warranty** — standard assurance-type workmanship warranty
- **Demobilization** — cleanup and equipment removal
- **Administrative tasks** — scheduling, permitting, safety plans

---

### Step 3: Determine the Transaction Price

The **transaction price** is the amount of consideration the contractor expects to be entitled to in exchange for transferring goods or services to the customer. It includes:

#### Fixed Price

The base contract price — straightforward.

#### Variable Consideration

This is where construction gets complex. Variable consideration includes ANY amount that is contingent on future events:

| Type | Description | Example |
|---|---|---|
| **Approved but unpriced change orders** | Scope agreed, price still open. This is a contract modification, and its *price* is estimated as variable consideration. If the price is also agreed, there is nothing variable to estimate (see Section 3) | Owner directs a conference room to be added, price to follow |
| **Pending change orders** | Scope changes submitted but not yet approved | Contractor submitted change order, owner reviewing |
| **Unapproved change orders/claims** | Disputes over additional work or changed conditions | Contractor claims differing site conditions entitled it to extra compensation |
| **Incentive/bonus payments** | Bonuses for early completion or performance targets | $500,000 bonus for completing 30 days early |
| **Liquidated damages** | Penalties for late completion | $5,000/day penalty for each day past the deadline |
| **Award fees** | Government contracts with subjective performance evaluations | CPAF contract with fee determination board |
| **Claims against owner** | Formal claims for additional compensation | Claim for owner-caused delays or acceleration costs |

*Retainage is not normally variable consideration.* It is part of the fixed price whose payment is withheld, so it affects balance sheet classification and timing of cash, not the transaction price.

#### Estimating Variable Consideration

ASC 606 provides two approaches:

| Method | When to Use | How It Works |
|---|---|---|
| **Expected value** | Large number of similar contracts or outcomes | Probability-weighted average of possible amounts |
| **Most likely amount** | Binary outcome (you get it or you don't) | The single most likely amount in the range |

For construction, the **most likely amount** is typically used because outcomes tend to be binary — the change order is either approved or it isn't.

#### Constraining Variable Consideration

This is a critical concept. Variable consideration is included in the transaction price ONLY to the extent that it is **probable** (US GAAP, ASC 606-10-32-11) that a **significant reversal** of cumulative revenue recognized will NOT occur when the uncertainty is resolved. IFRS 15 uses the words "highly probable" for the same test. Under US GAAP, "probable" means *likely to occur*, and [Deloitte's roadmap](https://dart.deloitte.com/USDART/home/codification/revenue/asc606-10/roadmap-revenue-recognition/chapter-1-overview/1-6-step-3-determine-transaction) treats the two terms as having the same meaning. Neither standard gives a percentage.

Factors that increase the risk of reversal (and thus call for MORE constraint):

- Susceptibility to factors outside the entity's influence (owner's decision, third-party ruling)
- Long period before uncertainty is resolved
- Limited experience with similar contracts
- Broad range of possible outcomes
- Practice of offering concessions or changing payment terms

> **Exam Alert:** "Probable that a significant reversal will not occur" is a DOUBLE NEGATIVE. In plain English: it must be likely that you will not have to take the revenue back later. The test is about reversal of *revenue*, not about whether the customer can pay. Include the amount that passes the test, which can be part of the total. Older study material may say "highly probable"; that is the IFRS 15 wording.

*Example:* A contractor submits a $2 million claim for differing site conditions. The owner has not acknowledged the claim. Even if the contractor believes the claim is meritorious, it should likely be **constrained** (excluded from the transaction price) until there is stronger evidence the owner will pay — such as ongoing negotiations, partial agreement, or legal opinion.

#### Time Value of Money (Significant Financing Component)

If the time between payment and performance transfer is more than one year AND the financing component is significant, adjust the transaction price. In construction, this is **rarely applicable** because:

- Progress billings typically follow the work schedule
- Retainage withheld to protect the owner against non-performance, rather than to provide financing, does not create a significant financing component
- ASC 606 provides a practical expedient: if the period between transfer and payment is one year or less, no adjustment is needed

#### Non-Cash Consideration

Owner-provided materials (e.g., owner purchases and furnishes steel to the GC) are included in the transaction price at **fair value** at contract inception **only if the contractor obtains control of them**. If the owner keeps control, leave them out of both the price and the costs.

---

### Step 4: Allocate the Transaction Price

When a contract has **multiple performance obligations**, the transaction price must be allocated to each PO based on **relative standalone selling prices (SSP)**.

#### Construction Application: Usually Simple

Since most construction contracts have a **single performance obligation**, the entire transaction price is allocated to that one PO. No allocation is needed.

#### When Allocation Is Required

If there are multiple POs (e.g., construction + maintenance), determine standalone selling price using:

| Method | Description | When to Use |
|---|---|---|
| **Adjusted market assessment** | What would the market pay for it? | When market data is available |
| **Expected cost plus margin** | Estimated cost + reasonable margin | When entity can estimate costs but no market data |
| **Residual approach** | Transaction price minus known SSPs of other POs | Only when SSP is highly variable or uncertain |

*Example:* A $10 million design-build contract includes design (PO 1) and construction (PO 2). If the design SSP is $800,000 and construction SSP is $9,600,000, allocate proportionally:

- Design: $10M x ($800K / $10.4M) = $769,231
- Construction: $10M x ($9.6M / $10.4M) = $9,230,769

---

### Step 5: Recognize Revenue — Over Time vs. Point in Time

This is the most important step for construction. Revenue is recognized **over time** if ANY ONE of the following criteria is met:

| Criterion | Test | Construction Application |
|---|---|---|
| **(a) Simultaneous receipt and consumption** | Customer simultaneously receives and consumes benefits as entity performs | Not typically applicable to construction |
| **(b) Customer controls asset as created** | Entity's performance creates or enhances an asset the customer controls as it's created | **Key criterion for construction** — owner owns the land and the building under construction on it |
| **(c) No alternative use + right to payment** | Asset has no alternative use to the entity AND entity has an enforceable right to payment for performance completed to date | **Backup criterion** — custom construction with contractual right to payment for work performed |

> **Exam Alert:** Construction almost ALWAYS qualifies for over-time recognition under criterion (b) or (c). Criterion (b) is met when the owner controls the land and the structure being built on it. Criterion (c) is met for custom assets (a custom-designed building has no alternative use to the contractor) with contractual right to payment including a reasonable profit margin for work performed to date.

#### If NONE of the over-time criteria are met → Point in time

Point-in-time recognition is rare in construction but might apply to:

- Speculative (spec) construction where the builder owns the land and there is no buyer under contract
- Prefabricated units built in the contractor's facility with no identified buyer
- Manufacturing of standard components not yet delivered

#### Measuring Progress: Input Method (Cost-to-Cost)

The **cost-to-cost method** is the most widely used measure of progress in construction:

```
                    Costs Incurred to Date
% Complete = ────────────────────────────────────────
              Total Estimated Costs at Completion

Revenue to Date = % Complete × Transaction Price

Current Period Revenue = Revenue to Date − Revenue Previously Recognized
```

**Include in costs incurred:**

- Direct labor (own forces)
- Materials (installed)
- Subcontractor costs (for work performed)
- Equipment costs (owned and rented)
- Direct job overhead (job-site supervision, temporary facilities)

**Exclude from costs incurred (they distort the measure of progress):**

| Exclusion | Reason |
|---|---|
| **Uninstalled materials that meet the ASC 606-10-55-21(b) conditions** (Section 4) | Their cost is not proportionate to progress. Take them out of costs incurred, total estimated costs, *and* the price used for the percentage; recognize their revenue at cost |
| **Wasted materials** | Unexpected waste not reflected in the price is not progress |
| **Unexpected inefficiencies** | Labor or other cost overruns not reflected in the contract price (ASC 606-10-55-21(a)). Start-up inefficiency that was planned and priced is a normal contract cost |
| **Subcontractor mobilization payments** | Advance payments before work is performed |

> **Exam Alert:** This is a favorite exam topic. If a contractor buys $1 million of off-the-shelf equipment and has not yet installed it, including that $1 million in cost-to-cost can inflate the percentage of completion and front-load profit. When the conditions in Section 4 are met, **exclude** it from the percentage and recognize revenue on it equal to its cost.

**One method, not two:** excluding the materials from the percentage and recognizing revenue on them at cost (zero margin) are two halves of the same method — see Section 4.

#### Measuring Progress: Output Method

Output methods measure progress based on results achieved rather than inputs consumed:

| Output Measure | Description |
|---|---|
| **Survey of work performed** | Engineer or architect measures physical completion |
| **Milestones reached** | Revenue recognized as defined milestones are achieved |
| **Units delivered** | Revenue based on units produced/delivered (e.g., miles of road paved) |
| **Appraisals of results** | Third-party assessment of value transferred |

**When to use output vs. input:**

- **Output is better** when costs do NOT correlate well with progress (e.g., significant material cost early in project, subcontractor cost spikes)
- **Input (cost-to-cost) is better** when costs DO correlate well with progress and the entity has reliable cost estimates — this is the more common situation in construction

---

## 3. Contract Modifications

Contract modifications are changes in scope, price, or both to an existing contract. In construction, these are frequent — change orders, amendments, supplemental agreements.

### How to Account for Modifications

```
                     Does the modification add
                     distinct goods/services?
                            │
                    ┌───────┴───────┐
                   YES              NO
                    │                │
        Is the price increase    Account as part of
        reflective of SSP?      existing contract
                    │                │
            ┌───────┴───────┐       │
           YES              NO     Cumulative
            │                │     catch-up
     Separate new         Combine  adjustment
     contract            with existing
     (prospective)       contract
```

### Treatment Options

| Scenario | Accounting Treatment | Example |
|---|---|---|
| **Modification adds distinct goods/services at SSP** | **Separate contract** — account prospectively as a new contract | Owner adds a detached garage to the project at market price |
| **Modification adds distinct goods/services NOT at SSP** | **Combined prospectively** — terminate old, create new combined contract | Owner adds scope at a discount because of existing relationship |
| **Modification does NOT add distinct goods/services** | **Cumulative catch-up** — adjust transaction price and % complete; record cumulative adjustment | Change order changes the spec of existing work (e.g., upgrade from vinyl to hardwood flooring throughout) |

### Cumulative Catch-Up in Practice

When a modification is accounted for as part of the existing contract:

1. Update the **transaction price** (add change order amount)
2. Update the **total estimated costs** (add cost of additional/changed work)
3. Recalculate **% complete** using new totals
4. Calculate **revised revenue to date** = New % Complete × New Transaction Price
5. Record the difference between revised revenue to date and revenue previously recognized as **current period revenue** (this is the "catch-up")

*Example:*

| | Before Modification | After Modification |
|---|---|---|
| Transaction price | $5,000,000 | $5,400,000 |
| Total estimated costs | $4,200,000 | $4,500,000 |
| Costs incurred to date | $2,100,000 | $2,100,000 |
| % Complete | 50.00% | 46.67% |
| Revenue to date | $2,500,000 | $2,520,000 |
| Cumulative catch-up | — | $20,000 |

The $20,000 catch-up is recognized in the current period.

### Unapproved Change Orders

Under ASC 606, unapproved change orders are treated as **variable consideration**:

1. Estimate the amount using expected value or most likely amount
2. Apply the **constraint** — include only to the extent it is probable that a significant reversal will not occur
3. Reassess each reporting period

This differs from SOP 81-1, which had separate guidance for "priced" vs. "unpriced" change orders and generally allowed recognition of costs but not profit on unapproved changes if recovery was probable.

---

## 4. Special Construction Topics Under ASC 606

### Loss Contracts

When total estimated costs exceed the transaction price, a loss is expected. The loss provision rules in **ASC 605-35-25-45 to -47** survived ASC 606 and still apply:

> **The ENTIRE estimated loss must be recognized IMMEDIATELY in the period it is identified — not just the proportionate share earned to date.**

This is an exception to the normal percentage-of-completion approach. Even if the project is only 20% complete, 100% of the expected loss is recognized.

**Calculation:**

```
Expected Loss = Total Estimated Costs − Transaction Price

Provision for Loss = Expected Loss − Loss Already Recognized Through Normal Revenue Recognition
```

*Example:*

| | Amount |
|---|---|
| Transaction price | $8,000,000 |
| Total estimated costs | $9,200,000 |
| **Expected loss** | **($1,200,000)** |
| Costs incurred to date | $3,680,000 |
| % Complete | 40% (3,680,000 / 9,200,000) |
| Revenue recognized (40% × $8M) | $3,200,000 |
| Loss recognized through normal method | ($480,000) (costs $3,680K − revenue $3,200K) |
| **Additional loss provision needed** | **($720,000)** ($1,200K − $480K) |

The provision also equals Expected Loss × (1 − % Complete): $1,200,000 × 60% = $720,000.

**Journal entry for loss provision:**

```
Dr. Loss on Construction Contracts          $720,000
    Cr. Estimated Liability on Contracts (or Provision for Losses)    $720,000
```

> **Exam Alert:** This is one of the most commonly tested topics. You MUST recognize the FULL loss immediately. The additional provision equals the total expected loss MINUS the loss already flowing through the normal cost-to-cost calculation. When you measure the loss, estimate the consideration *without* applying the variable consideration constraint (ASC 605-35-25-46A). An entity may choose, and must apply consistently, whether to test at the contract or the performance obligation level (25-47).

### Uninstalled Materials

**Rule (ASC 606-10-55-21(b)):** when the cost of a good is not proportionate to progress, the best depiction may be to leave it out of the measure of progress and recognize revenue on it only up to its cost (zero margin). This applies when, at contract inception, **all four** conditions are expected to be met:

1. The good is not distinct
2. The customer is expected to obtain **control** of the good significantly before receiving the related services
3. Its cost is **significant** relative to total expected costs
4. The contractor buys it from a **third party** and is not significantly involved in designing and manufacturing it

**It is not a blanket exclusion.** Sort uninstalled materials like this:

| Situation | Treatment |
|---|---|
| All four conditions met (e.g., elevators delivered to the owner's site) | Remove the cost from the numerator, the denominator, **and** the transaction price; add revenue equal to that cost |
| Customer controls the material but the conditions are not met (e.g., small or custom-fabricated items) | Ordinary contract cost; include in cost-to-cost |
| Control has **not** passed (e.g., stock in the contractor's own warehouse that could go to another job) | **Inventory**; no cost of revenue and no revenue yet |

*Example (all four conditions met):* $10,000,000 contract; total estimated costs $8,000,000, including $2,000,000 of HVAC equipment. The equipment has been delivered to the owner's site but not installed. Other costs incurred: $1,500,000.

```
% Complete = 1,500,000 / (8,000,000 - 2,000,000)              = 25%
Revenue    = 25% x (10,000,000 - 2,000,000) + 2,000,000       = 4,000,000
Cost       = 1,500,000 + 2,000,000                            = 3,500,000
Gross profit                                                  =   500,000
```

The equipment stays at zero margin after installation; the profit is earned on the rest of the work. This follows the FASB's own example (ASC 606-10-55-187 to -192). See [Grant Thornton](https://www.grantthornton.com/content/dam/grantthornton/website/assets/content-page-files/audit/pdfs/2022/revenue-from-contracts-with-customers-updated-220124.pdf) and [Baker Tilly](https://www.bakertilly.com/insights/revenue-recognition-uninstalled-materials) for discussion.

> **Exam Alert:** If the question says significant purchased materials are on site but not installed and should not drive progress, exclude them from **both** the numerator and the denominator, take their cost out of the price before applying the percentage, then add revenue equal to their cost.

### Claims

Under ASC 606, claims against the owner (for differing site conditions, delays, acceleration, etc.) are treated as **variable consideration**:

1. **Estimate** the claim amount
2. **Constrain** — include in the transaction price only to the extent it is probable that a significant reversal will not occur
3. **Reassess** each reporting period

**Comparison with SOP 81-1:**

| Factor | SOP 81-1 | ASC 606 |
|---|---|---|
| Question asked | Is it "probable" that the claim will result in additional revenue, and can the amount be reliably estimated? | Do we have an enforceable basis for the claim, and is it "probable" that a significant reversal of cumulative revenue will not occur? |
| Practical effect | Focus on recovery of the claim | Focus on **reversal** of revenue. Some or all of a claim can be included; disputed claims are often still constrained |
| Documentation | Required | Required (and more scrutiny expected) |

**When claims can typically be included (constraint lifted):**

- Written agreement or settlement with the owner
- Legal ruling in the contractor's favor
- Strong supporting evidence (independent expert opinions, clear contract language)
- History of successful claims of similar nature

**When claims should be constrained (excluded):**

- Owner disputes the claim
- No negotiations have occurred
- Outcome depends on litigation
- Broad range of possible settlement amounts

### Warranties

ASC 606 distinguishes between two types:

| Warranty Type | Description | Accounting Treatment |
|---|---|---|
| **Assurance-type** | Guarantees the product/work meets agreed-upon specifications; standard industry workmanship warranty | **Not a separate PO** — accrue estimated warranty costs as an expense (ASC 460) |
| **Service-type** | Provides a service beyond fixing defects; extended warranty or maintenance beyond standard scope | **Separate PO** — allocate portion of transaction price; recognize revenue over warranty period |

**How to distinguish:**

- Is the warranty **required by law or industry standard**? → Assurance-type
- Can the customer **purchase the warranty separately**? → Service-type
- Does the warranty cover anything **beyond defects** (e.g., maintenance, upgrades)? → Service-type

*Construction application:* Most construction warranties are **assurance-type** (1-year general warranty, workmanship guarantees). Extended warranty programs or maintenance agreements are service-type.

### Pre-Contract Costs

#### Costs to Obtain a Contract (ASC 340-40-25)

| Cost | Treatment | Rationale |
|---|---|---|
| Bid preparation costs | **Expense as incurred** | Incurred regardless of whether contract is won |
| Estimating costs | **Expense as incurred** | Not incremental to winning the contract |
| Sales commissions on won contract | **Capitalize** (if incremental) | Would not have been incurred if contract was not obtained |
| Legal fees to negotiate or draft the contract | **Expense as incurred** | Normally incurred whether or not the contract is signed, so not incremental. A fee payable *only* on award would be incremental |

**Practical expedient:** If amortization period would be one year or less, the entity may expense incremental costs to obtain a contract as incurred. The expedient covers costs to *obtain* only, not costs to fulfill.

#### Costs to Fulfill a Contract (ASC 340-40-25)

Capitalize costs to fulfill a contract if ALL three criteria are met:

1. Costs relate **directly** to the contract (or a specific anticipated contract)
2. Costs generate or enhance **resources** that will be used to satisfy **future** performance obligations
3. Costs are expected to be **recovered**

Ordinary labor, material, and subcontract cost for work already performed on an over-time contract is expensed as cost of revenue, not capitalized.

*Examples in construction:*

| Cost | Capitalize or Expense? |
|---|---|
| Mobilization costs (moving equipment, setting up temporary facilities) | **Capitalize** if criteria met |
| Engineering/design work before construction starts | **Capitalize** if directly related to specific contract |
| General pre-construction planning | **Expense** — not related to a specific contract |
| Prototype development for a specific project | **Capitalize** if recovery is expected |

---

## 5. Key Journal Entries

### Setting Up a Construction Contract

When a $10,000,000 contract is signed with estimated costs of $8,500,000:

*No journal entry at contract signing — revenue is recognized as performance obligations are satisfied, not at contract inception.*

### Recognizing Revenue Over Time (Cost-to-Cost Method)

**Given:**
- Contract price: $10,000,000
- Total estimated costs: $8,500,000
- Costs incurred in Year 1: $3,400,000
- % Complete: 40% ($3,400,000 / $8,500,000)
- Revenue to recognize: $4,000,000 (40% × $10,000,000)

**Record costs incurred:**

```
Dr. Construction in Progress (CIP)       $3,400,000
    Cr. Materials, Cash, Payables, etc.               $3,400,000
```

**Recognize revenue:**

```
Dr. Contract Asset (or Accounts Receivable)   $4,000,000
    Cr. Construction Revenue                              $4,000,000
```

**Recognize cost of revenue:**

```
Dr. Construction Cost of Revenue          $3,400,000
    Cr. Construction in Progress (CIP)                    $3,400,000
```

*Alternatively, many contractors skip the CIP account and post job costs directly to the income statement:*

```
Dr. Construction Costs                    $3,400,000
    Cr. Cash/Payables                                     $3,400,000

Dr. Accounts Receivable/Contract Asset    $4,000,000
    Cr. Revenue                                           $4,000,000
```

### Recording Billings (Progress Billings)

**Billings of $3,800,000 issued to the owner:**

```
Dr. Accounts Receivable                   $3,800,000
    Cr. Billings on Construction (or Contract Liability)  $3,800,000
```

### Recording Cash Receipts

**Owner pays $3,500,000:**

```
Dr. Cash                                  $3,500,000
    Cr. Accounts Receivable                               $3,500,000
```

### Over-Billing Situation (Contract Liability)

When billings exceed revenue recognized (the contractor has billed MORE than the work performed):

| | Amount |
|---|---|
| Revenue recognized to date | $4,000,000 |
| Billings to date | $4,500,000 |
| **Over-billing (Contract Liability)** | **$500,000** |

**Balance sheet presentation:**

```
Current Liabilities:
    Contract Liabilities (billings in excess of revenue)    $500,000
```

> **Exam Alert:** Over-billings are reported as a LIABILITY (contract liability). Under ASC 606 terminology, this is a "contract liability" — the entity has received consideration but has not yet earned it by transferring goods/services.

### Under-Billing Situation (Contract Asset)

When revenue recognized exceeds billings (the contractor has earned MORE than billed):

| | Amount |
|---|---|
| Revenue recognized to date | $4,000,000 |
| Billings to date | $3,200,000 |
| **Under-billing (Contract Asset)** | **$800,000** |

**Balance sheet presentation:**

```
Current Assets:
    Contract Assets (revenue in excess of billings)    $800,000
```

> **Exam Alert:** Under-billings are reported as an ASSET (contract asset). Under ASC 606 terminology, this is a "contract asset" — the entity has earned revenue by transferring goods/services but does not yet have an unconditional right to payment (that would be accounts receivable).

### Distinguishing Contract Asset from Accounts Receivable

| Term | Definition | Condition |
|---|---|---|
| **Accounts Receivable** (billed amounts, and retainage where only time remains) | Right to consideration that is **unconditional** | Only the passage of time is required before payment is due |
| **Contract Asset** | Right to consideration in exchange for goods/services transferred, but right is **conditional** | Something other than the passage of time must occur (e.g., further performance, billing milestone) |
| **Contract Liability** | Obligation to transfer goods/services for which consideration has been received | Billings exceed revenue earned |

**Retainage** (FASB staff paper, April 2025): if release depends on further performance, completion, or acceptance, it belongs in the contract's **net contract asset or contract liability** even though it has been billed. If only the passage of time remains, it is a **receivable**.

**Presentation:** each contract is shown *net* as one contract asset or one contract liability (ASC 606-10-45-1). Do not offset one contract against a different contract.

### Loss Contract Provision

**Contract becomes a loss contract mid-project:**

| | Amount |
|---|---|
| Contract price | $5,000,000 |
| Revised total estimated costs | $5,600,000 |
| Total expected loss | ($600,000) |
| Costs incurred to date | $2,240,000 |
| % Complete | 40% |
| Revenue recognized (40% × $5M) | $2,000,000 |
| Cost recognized through normal method | $2,240,000 |
| Loss recognized through normal method | ($240,000) |
| Additional provision needed | ($360,000) |

```
Dr. Loss on Construction Contracts          $360,000
    Cr. Provision for Losses on Contracts               $360,000
```

*The total loss recognized is $600,000: $240,000 through normal cost-to-cost and $360,000 through the additional provision.*

### Approved Change Order

**Owner approves a $300,000 change order with estimated additional costs of $200,000:**

```
Update transaction price: $10,000,000 + $300,000 = $10,300,000
Update estimated costs: $8,500,000 + $200,000 = $8,700,000
Recalculate % complete and recognize cumulative catch-up adjustment
```

*No separate journal entry for the change order itself — it flows through the revised revenue calculation.*

### Unapproved Change Order (Variable Consideration — Constrained)

**Contractor believes it is entitled to $500,000 for differing site conditions. The claim is not yet acknowledged by the owner.**

- **If constrained (not probable that a significant reversal will be avoided):** Do not include in transaction price. No revenue entry. Continue to recognize costs as incurred.
- **If constraint is partially lifted** (e.g., owner acknowledges $200,000 is reasonable): Include $200,000 in the transaction price and recalculate.

### Contract Completion and Final Settlement

**At completion, all costs are incurred, final billing issued, and retainage released:**

**Final cost recognition:**

```
Dr. Construction Costs                    $XXX
    Cr. Cash/Payables                                 $XXX
```

**Final revenue recognition (bringing cumulative to 100%):**

```
Dr. Contract Asset / Accounts Receivable  $XXX
    Cr. Revenue                                       $XXX
```

**Retainage release:**

```
Dr. Cash                                  $XXX
    Cr. Retainage Receivable                          $XXX
```

**Close out CIP and Billings (only under the traditional method in which CIP is *not* relieved each period but accumulates costs *plus* recognized gross profit, so that it equals the contract price at completion):**

```
Dr. Billings on Construction              $10,000,000
    Cr. Construction in Progress                      $10,000,000
```

---

## 6. ASC 606 Disclosures for Construction

ASC 606 significantly expanded disclosure requirements compared to SOP 81-1. The full (public company) requirements are below.

> **Nonpublic contractors** may elect to leave much of this out: remaining performance obligations entirely (ASC 606-10-50-16), quantitative disaggregation if revenue is still split by timing of transfer with an explanation of economic factors (50-7), most contract balance detail as long as opening and closing receivables, contract assets, and contract liabilities are given (50-11), some judgments (50-21), and contract cost disclosures (340-40-50-4). See [Deloitte's summary](https://dart.deloitte.com/USDART/home/codification/revenue/asc606-10/roadmap-revenue-recognition/chapter-16-nonpublic-entity-elections/16-2-disclosure-elections).

### Disaggregation of Revenue

Revenue disaggregated into categories that depict how the nature, amount, timing, and uncertainty of revenue and cash flows are affected by economic factors:

| Disaggregation Category | Examples |
|---|---|
| **Type of contract** | Fixed-price, cost-plus, time-and-materials, unit-price |
| **Geography** | By state, region, or market area |
| **Timing of recognition** | Over time vs. point in time |
| **Type of customer** | Public/government, private commercial, residential |
| **Type of work** | Building, highway/infrastructure, industrial, specialty |

### Contract Balances

Disclose the following as of each reporting date:

- **Accounts receivable** (unconditional right to payment)
- **Contract assets** (revenue earned but not yet billed / conditional right)
- **Contract liabilities** (billings in excess of revenue earned)
- **Revenue recognized from amounts in contract liabilities at the beginning of the period**
- **Significant changes in contract balances** with explanations

### Performance Obligations

- **Remaining performance obligations** (backlog): aggregate amount of transaction price allocated to unsatisfied (or partially unsatisfied) POs
- **Expected timing** of when remaining POs will be satisfied (e.g., within 1 year, 1-2 years, beyond 2 years)
- **Practical expedient**: Entities may elect NOT to disclose remaining POs if the PO is part of a contract with an original expected duration of one year or less, or if revenue is recognized based on the amount the entity has a right to invoice

### Significant Judgments

Disclose information about judgments and changes in judgments that significantly affect the determination of the amount and timing of revenue:

- **Determining the transaction price** — methods used to estimate variable consideration, assess the constraint, and determine SSP
- **Determining when POs are satisfied** — output vs. input methods and why chosen
- **Determining the transaction price allocated to each PO**

### Contract Costs

- Amount of costs **capitalized** under ASC 340-40 (costs to obtain and fulfill contracts)
- **Amortization** recognized in the period
- **Impairment** losses recognized
- **Method of amortization** (e.g., consistent with the pattern of transfer)

---

## 7. Comparison: ASC 606 vs Legacy Standards

| Topic | SOP 81-1 / ASC 605 | ASC 606 |
|---|---|---|
| **Framework** | Industry-specific rules for construction | Single principle-based model for all industries |
| **Terminology** | "Estimated gross profit," "billings in excess," "costs in excess" | "Transaction price," "contract liability," "contract asset," "performance obligation" |
| **Revenue recognition methods** | Percentage-of-completion (POC) or completed-contract | Over-time or point-in-time (no completed-contract method) |
| **When to use POC/over-time** | When estimates are reliable | When ANY one of three over-time criteria is met |
| **Completed-contract availability** | Available when estimates were unreliable | **Eliminated** — not an option under ASC 606 |
| **% Complete measurement** | Cost-to-cost, units-of-work, etc. | Input methods (cost-to-cost) or output methods |
| **Combining contracts** | Combine if "essentially the same as a single project" | Combine if negotiated as package, consideration depends on other, or single PO |
| **Segmenting contracts** | Segment if separable phases with separate proposals/pricing | Identify distinct performance obligations |
| **Change orders (approved)** | Add to contract price | Add to transaction price |
| **Change orders (unapproved)** | Include costs, include revenue only if recovery probable and amount estimable | Treat as variable consideration; include in transaction price only to the extent it is "probable" that no significant reversal will occur |
| **Claims** | Recognize if recovery is probable and the amount is reliably estimable | Variable consideration with constraint (probable that no significant reversal will occur) |
| **Loss contracts** | Recognize entire loss immediately | Same — ASC 605-35 loss guidance was retained |
| **Uninstalled materials** | Costs not reflecting progress, such as standard materials not yet installed, could be disregarded | Specific four-condition test; if met, excluded from % complete with revenue recognized at cost |
| **Warranties** | Accrue costs | Distinguish assurance-type (accrue costs) vs. service-type (separate PO) |
| **Pre-contract costs** | Generally expensed | Capitalize only incremental costs of obtaining a contract, or fulfillment costs meeting all three ASC 340-40 criteria |
| **Disclosures** | Relatively limited | **Significantly expanded** — disaggregation, contract balances, remaining POs, judgments |
| **Balance sheet presentation** | "Costs and estimated earnings in excess of billings" / "Billings in excess of costs and estimated earnings" | "Contract assets" / "Contract liabilities" |

---

## 8. Common Exam Traps

### Trap 1: Confusing GAAP Revenue Recognition with Tax Methods

GAAP (ASC 606) and tax (IRC Section 460) are **completely separate** frameworks:

| | GAAP (ASC 606) | Tax (IRC § 460) |
|---|---|---|
| Method | Over-time (cost-to-cost) or point-in-time | Percentage-of-completion (mandatory for larger contractors' non-exempt contracts) or completed-contract and other methods for exempt contracts |
| Small contractor exception | None — ASC 606 applies to all entities | Exemption for contracts expected to be completed within 2 years by contractors whose average gross receipts for the 3 **prior** tax years are at or under the § 448(c) amount: $31M (2025), **$32M (2026)**, $33M (2027), per [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) and [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf). Home construction contracts, and residential construction contracts entered into in tax years beginning after July 4, 2025, are exempt at any contractor size |
| Completed-contract | **Not available** | Available for exempt contracts |

> **Exam Alert:** The exam may describe a scenario using language that sounds like the completed-contract method. Remember: under GAAP/ASC 606, if the over-time criteria are met, you MUST recognize revenue over time.

### Trap 2: Forgetting to Recognize the Entire Loss on Loss Contracts

When a project becomes a loss contract, candidates often make one of two errors:

- **Error 1:** Recognizing only the proportionate share of the loss (e.g., if 40% complete, recognizing only 40% of the loss). **WRONG** — recognize 100%.
- **Error 2:** Forgetting to subtract the loss already recognized through the normal cost-to-cost calculation. The additional provision is Total Loss MINUS Loss Already Recognized.

### Trap 3: Including Uninstalled Materials in % Complete

If the exam describes a scenario where significant materials have been purchased but not yet installed:

- Check the four conditions in ASC 606-10-55-21(b), including whether the customer controls the materials
- If they are met, remove the cost from the numerator, the denominator, **and** the transaction price, then add revenue equal to the cost
- Removing it from the numerator only is a mistake: it understates progress on the work actually being measured
- If the contractor still controls the materials, they are inventory, not contract cost

### Trap 4: Not Constraining Variable Consideration Properly

The constraint requires that it be **probable** that a significant reversal will NOT occur. Common mistakes:

- Including disputed claims in the transaction price because the contractor "believes" the claim is valid
- Including bonus/incentive payments before the milestones are likely to be achieved
- Failing to constrain liquidated damages (they should be estimated and reduce the transaction price if exposure exists)

### Trap 5: Confusing Contract Asset/Liability with Accounts Receivable

| If the Question Asks About... | The Answer Is... |
|---|---|
| Amount billed but not yet collected | **Accounts Receivable** |
| Revenue earned but not yet billed (conditional right) | **Contract Asset** |
| Amount billed but not yet earned | **Contract Liability** |
| Revenue earned and billed but not collected | **Accounts Receivable** |

### Trap 6: Assuming Multiple Performance Obligations

Just because a construction project has many activities (excavation, foundation, framing, MEP, finishes) does NOT mean there are multiple POs. In an integrated construction project, the entire scope is typically a **single performance obligation**.

### Trap 7: Confusing "Probable" with "Highly Probable"

- US GAAP (ASC 606-10-32-11) says **"probable"**; IFRS 15 says **"highly probable."** They are treated as having the same meaning, because US GAAP "probable" already means *likely to occur*
- Neither standard sets a percentage, so "more than 75%" is a house policy at best, not a rule
- What changed from SOP 81-1 is the **question**: from "is recovery of the claim probable?" to "is it probable that recognized revenue will not have to be reversed?"
- On a US GAAP question, do not reject an amount merely because the facts say "probable" rather than "highly probable"

### Trap 8: Forgetting the Completed-Contract Method Is Gone

If the exam presents a scenario where estimates are unreliable, the answer is NOT to use the completed-contract method. Under ASC 606:

- If the entity cannot reasonably measure progress, it may recognize revenue only to the extent of costs incurred (zero-margin approach) until it can measure progress
- It does NOT defer all revenue to completion

---

## 9. Practice Questions

### Question 1: Identifying the Step

*A contractor is evaluating whether the design and construction phases of a design-build contract should be combined into a single unit or treated separately for revenue recognition purposes.*

**Which step of the 5-step model is the contractor performing?**

A) Step 1 — Identify the contract
B) Step 2 — Identify performance obligations
C) Step 3 — Determine the transaction price
D) Step 4 — Allocate the transaction price

<details>
<summary><strong>Answer</strong></summary>

**B) Step 2 — Identify performance obligations**

The contractor is evaluating whether the design and construction are distinct — meaning whether they constitute one or two performance obligations. This is the core question in Step 2.

Step 1 would involve determining whether a contract exists (the five criteria). Step 3 involves quantifying the price. Step 4 is about allocating to POs once identified.

</details>

---

### Question 2: Cost-to-Cost Calculation

*Baxter Construction has a $12,000,000 fixed-price contract. At year-end:*
- *Costs incurred to date: $4,500,000*
- *Estimated costs to complete: $5,500,000*
- *Billings to date: $5,000,000*
- *Collections to date: $4,200,000*

**How much revenue should Baxter recognize to date?**

A) $4,500,000
B) $5,000,000
C) $5,400,000
D) $12,000,000

<details>
<summary><strong>Answer</strong></summary>

**C) $5,400,000**

Total estimated costs = $4,500,000 + $5,500,000 = $10,000,000

% Complete = $4,500,000 / $10,000,000 = 45%

Revenue to date = 45% × $12,000,000 = **$5,400,000**

Note that billings and collections are irrelevant to the revenue calculation under cost-to-cost. Revenue is based on percentage of completion, not billing activity.

</details>

---

### Question 3: Over-Billing vs. Under-Billing

*Using the facts from Question 2, what is the contract asset or contract liability balance?*

A) Contract asset of $400,000
B) Contract liability of $400,000
C) Contract asset of $800,000
D) Contract liability of $500,000

<details>
<summary><strong>Answer</strong></summary>

**A) Contract asset of $400,000**

Revenue recognized to date: $5,400,000
Billings to date: $5,000,000

Revenue exceeds billings by $400,000, which means the contractor has earned more than billed → this is an under-billing → **Contract Asset of $400,000**.

If billings had exceeded revenue, it would be a contract liability (over-billing).

</details>

---

### Question 4: Loss Contract

*Henderson Builders has a contract for $6,000,000. At the end of Year 1:*
- *Costs incurred to date: $2,400,000*
- *Estimated costs to complete: $4,800,000*

**What total loss should Henderson recognize in Year 1?**

A) $480,000
B) $720,000
C) $1,200,000
D) $2,400,000

<details>
<summary><strong>Answer</strong></summary>

**C) $1,200,000**

Total estimated costs = $2,400,000 + $4,800,000 = $7,200,000

Expected loss = $7,200,000 − $6,000,000 = **$1,200,000**

The ENTIRE expected loss must be recognized immediately, regardless of the percentage of completion. Even though only one-third of the costs have been incurred, the full $1,200,000 loss is recognized in Year 1.

**Breakdown:**
- % Complete: $2,400,000 / $7,200,000 = 33.33%
- Revenue to date: 33.33% × $6,000,000 = $2,000,000
- Loss through normal method: $2,400,000 − $2,000,000 = $400,000
- Additional loss provision: $1,200,000 − $400,000 = $800,000
- Total loss recognized: $400,000 + $800,000 = **$1,200,000**

</details>

---

### Question 5: Change Order Treatment

*A contractor has a $20,000,000 contract that is 60% complete. The owner requests additional work and submits an approved change order for $1,500,000 with estimated additional costs of $1,200,000. The change order does not create a new distinct performance obligation.*

**How should the contractor account for this change order?**

A) Treat as a separate contract and account prospectively
B) Cumulative catch-up — adjust transaction price and remeasure % complete
C) Defer the change order revenue until the additional work is complete
D) Recognize the entire $1,500,000 immediately

<details>
<summary><strong>Answer</strong></summary>

**B) Cumulative catch-up — adjust transaction price and remeasure % complete**

Because the change order does NOT create a new distinct performance obligation, it is accounted for as a modification of the existing contract using the cumulative catch-up approach.

The contractor would:
1. Update transaction price: $20,000,000 + $1,500,000 = $21,500,000
2. Update estimated costs: Original estimated costs + $1,200,000
3. Recalculate % complete with updated figures
4. Determine revised revenue to date and record catch-up

Option A would apply only if the modification added distinct goods/services at standalone selling price. Options C and D are not valid treatments under ASC 606.

</details>

---

### Question 6: Uninstalled Materials

*Parker Construction has a $15,000,000 contract. Costs incurred to date are $6,000,000, which includes $1,500,000 of structural steel purchased and stored at the job site but not yet installed. The steel was bought from a third-party fabricator with no design involvement by Parker, the owner already controls it, and its cost is significant to the contract. Total estimated costs are $12,000,000 (including the steel).*

**What % complete should Parker use for revenue recognition?**

A) 37.5%
B) 42.9%
C) 50.0%
D) 57.1%

<details>
<summary><strong>Answer</strong></summary>

**B) 42.9%**

The steel meets the ASC 606-10-55-21(b) conditions, so it is removed from **both** sides of the fraction:

- Costs contributing to progress: $6,000,000 − $1,500,000 = $4,500,000
- Total estimated costs excluding the steel: $12,000,000 − $1,500,000 = $10,500,000
- % Complete: $4,500,000 / $10,500,000 = **42.9%**

**Revenue to date:** 42.857% × ($15,000,000 − $1,500,000) + $1,500,000 = **$7,285,714**. Costs to date are $6,000,000, so gross profit is $1,285,714.

- **A (37.5%)** removes the steel from the numerator only ($4.5M / $12M).
- **C (50.0%)** ignores the issue ($6M / $12M) and overstates progress.
- **D (57.1%)** removes the steel from the denominator only ($6M / $10.5M).

</details>

---

### Question 7: Variable Consideration Constraint

*Rivera Constructors is building a water treatment plant under a $25,000,000 contract. The contract includes a $2,000,000 bonus for completing the project by December 31. As of the reporting date, the project is 70% complete and on schedule. However, Rivera has limited experience with this type of project and weather delays are common in the region.*

**Should Rivera include the $2,000,000 bonus in the transaction price?**

A) Yes — the project is on schedule and 70% complete
B) Yes — but only 70% of the bonus ($1,400,000)
C) No — the bonus should be constrained due to uncertainty
D) Yes — but only if the contract is profitable

<details>
<summary><strong>Answer</strong></summary>

**C) No — the bonus should be constrained due to uncertainty**

Even though the project is currently on schedule, the constraint analysis requires the entity to consider whether it is "probable" that a significant reversal will not occur. Key factors supporting constraint:

- Limited experience with this type of project
- Weather delays are common in the region (factor outside the entity's influence)
- 30% of the project remains (significant work left)
- The entire $2,000,000 could be reversed if the deadline is missed

The bonus should be constrained (excluded from the transaction price) until the entity has greater confidence the deadline will be met. It should be reassessed each reporting period.

</details>

---

### Question 8: Over-Time vs. Point-in-Time

*A contractor builds custom homes on lots owned by the homebuyers. Each home is built to the buyer's specifications and cannot readily be directed to another buyer.*

**Should revenue be recognized over time or at a point in time?**

A) Point in time — revenue recognized at closing
B) Over time — customer controls the asset as it's created
C) Over time — but only if the contract requires progress payments
D) Point in time — until the certificate of occupancy is issued

<details>
<summary><strong>Answer</strong></summary>

**B) Over time — customer controls the asset as it's created**

Two criteria support over-time recognition:

**Criterion (b):** The buyer owns the land, and the home is being constructed on the buyer's property. The customer controls the asset (land + building) as it is being created.

**Criterion (c):** The custom home has no alternative use to the contractor (it's built to the buyer's specs on the buyer's lot), and the contractor would typically have an enforceable right to payment for work performed to date.

Either criterion alone is sufficient. The presence of progress payments is not a requirement for over-time recognition.

</details>

---

### Question 9: Contract Modification — Separate Contract

*A GC has a $30,000,000 contract to build an office building (PO 1). The owner later requests the GC build a parking garage on an adjacent lot for $5,000,000, which represents the standalone selling price for the parking garage. The parking garage is distinct from the office building.*

**How should this modification be accounted for?**

A) Cumulative catch-up adjustment
B) As a separate contract
C) Combined prospective treatment
D) Recognize $5,000,000 immediately

<details>
<summary><strong>Answer</strong></summary>

**B) As a separate contract**

The modification meets BOTH criteria for treatment as a separate contract:
1. The additional goods/services (parking garage) are **distinct** from the office building
2. The price ($5,000,000) reflects the **standalone selling price**

When both criteria are met, the modification is accounted for as a separate, independent contract. The original $30,000,000 contract continues unchanged.

</details>

---

### Question 10: Warranty Classification

*A construction contract includes a standard 1-year workmanship warranty. Additionally, the owner can purchase a 5-year extended maintenance program for $200,000.*

**How should the warranties be treated?**

A) Both are assurance-type — accrue estimated costs
B) Both are service-type — separate performance obligations
C) 1-year warranty is assurance-type (accrue costs); 5-year program is service-type (separate PO)
D) Neither requires separate accounting

<details>
<summary><strong>Answer</strong></summary>

**C) 1-year warranty is assurance-type (accrue costs); 5-year program is service-type (separate PO)**

The 1-year workmanship warranty is **assurance-type** because:
- It guarantees the work meets specifications
- It is standard in the industry
- The customer cannot purchase it separately (it's included)

The 5-year extended maintenance program is **service-type** because:
- It provides a service beyond fixing defects
- The customer can purchase it separately
- It extends beyond the standard warranty scope

The 5-year program is a separate performance obligation. A portion of the transaction price must be allocated to it and recognized over the 5-year service period.

</details>

---

### Question 11: Combining Contracts

*A developer hires a contractor under three separate contracts:*
1. *Site work — $2,000,000*
2. *Building shell — $8,000,000*
3. *Tenant improvements — $3,000,000*

*All three were negotiated simultaneously as a package deal. The pricing of each contract reflects concessions made because the contractor was awarded all three.*

**Should these contracts be combined?**

A) No — they are separate signed contracts
B) Yes — they were negotiated as a package with interdependent pricing
C) Only if they involve the same subcontractors
D) Only contracts 1 and 2 should be combined

<details>
<summary><strong>Answer</strong></summary>

**B) Yes — they were negotiated as a package with interdependent pricing**

Under ASC 606, contracts entered into at or near the same time with the same customer (or related parties) must be combined if ANY of these criteria are met:
- Negotiated as a package with a single commercial objective (**met here**)
- Consideration in one contract depends on the other (**met here** — pricing reflects concessions)
- A single performance obligation spans contracts

All three contracts should be combined and treated as a single contract for revenue recognition purposes. The combined transaction price is $13,000,000.

</details>

---

### Question 12: Pre-Contract Costs

*Meridian Construction spent $150,000 preparing a bid for a hospital project. They also paid a $50,000 commission to a business development consultant, payable only if the contract was won. Meridian won the contract.*

**How should these costs be treated?**

A) Capitalize both the bid costs and the commission
B) Expense both as period costs
C) Expense the bid costs; capitalize the commission
D) Capitalize the bid costs; expense the commission

<details>
<summary><strong>Answer</strong></summary>

**C) Expense the bid costs; capitalize the commission**

**Bid costs ($150,000):** Expensed as incurred. Bid preparation costs are NOT incremental to obtaining the contract — they would have been incurred regardless of whether the contract was won. (The company would have spent the $150,000 even if it lost the bid.)

**Commission ($50,000):** Capitalized as an incremental cost to obtain the contract. This cost would NOT have been incurred if the contract was not obtained (it's only payable upon winning). It meets the ASC 340-40 criteria for capitalization.

The capitalized commission would be amortized on a systematic basis consistent with the pattern of transfer of the goods or services to the customer (typically over the life of the contract).

</details>

---

### Question 13: Multi-Year Calculation

*Apex Builders has a 3-year contract for $20,000,000. The following data is available:*

| | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Costs incurred during year | $4,000,000 | $6,000,000 | $5,500,000 |
| Estimated costs to complete (at year-end) | $12,000,000 | $5,500,000 | — |

**Calculate revenue recognized in each year.**

<details>
<summary><strong>Answer</strong></summary>

**Year 1:**
- Costs incurred to date: $4,000,000
- Total estimated costs: $4,000,000 + $12,000,000 = $16,000,000
- % Complete: $4,000,000 / $16,000,000 = 25%
- Revenue to date: 25% × $20,000,000 = $5,000,000
- **Year 1 revenue: $5,000,000**

**Year 2:**
- Costs incurred to date: $4,000,000 + $6,000,000 = $10,000,000
- Total estimated costs: $10,000,000 + $5,500,000 = $15,500,000
- % Complete: $10,000,000 / $15,500,000 = 64.52%
- Revenue to date: 64.52% × $20,000,000 = $12,903,226
- Previously recognized: $5,000,000
- **Year 2 revenue: $7,903,226**

**Year 3:**
- Costs incurred to date: $10,000,000 + $5,500,000 = $15,500,000
- Total estimated costs: $15,500,000 (actual = estimate)
- % Complete: 100%
- Revenue to date: 100% × $20,000,000 = $20,000,000
- Previously recognized: $12,903,226
- **Year 3 revenue: $7,096,774**

**Verification:**
$5,000,000 + $7,903,226 + $7,096,774 = **$20,000,000** (total contract price)

Note how the revised estimate in Year 2 (total costs decreased from $16M to $15.5M) created a more favorable margin, resulting in a larger catch-up of revenue in Year 2.

</details>

---

### Question 14: Collectibility Assessment

*A contractor enters into a $4,000,000 contract with a property developer. Before starting work, the contractor learns that the developer is experiencing severe financial difficulties and may not be able to pay. The contractor has already mobilized equipment to the site.*

**How should the contractor account for this contract?**

A) Recognize revenue using cost-to-cost but add an allowance for doubtful accounts
B) Do not recognize the contract under ASC 606 until collectibility is probable
C) Use the completed-contract method
D) Recognize revenue but limit it to costs incurred

<details>
<summary><strong>Answer</strong></summary>

**B) Do not recognize the contract under ASC 606 until collectibility is probable**

One of the five criteria in Step 1 is that it must be **probable** that the entity will collect substantially all of the consideration to which it is entitled. If this criterion is not met, a contract does not exist under ASC 606.

**What happens to cash received?** If the developer makes any payments, the contractor recognizes them as a liability (deferred revenue) until:
- The collectibility criterion is met (and remaining Step 1 criteria are met), OR
- The entity has no remaining obligations AND has received substantially all consideration (which is nonrefundable), OR
- The contract has been terminated and consideration received is nonrefundable

The completed-contract method (Option C) does not exist under ASC 606. Option A is incorrect because ASC 606 does not allow revenue recognition when collectibility is not probable — this is a gating criterion, not an estimation issue.

</details>

---

### Question 15: Comprehensive Scenario

*Sterling Construction enters into a $50,000,000 fixed-price contract to build a manufacturing facility on land owned by the customer. The contract includes:*
- *A $3,000,000 early completion bonus if the project is done by March 31 (Sterling believes this is unlikely to be achieved)*
- *Liquidated damages of $10,000/day for delays beyond June 30 (Sterling expects to finish by May 15)*
- *A standard 1-year workmanship warranty*

*At year-end, Sterling has incurred $18,000,000 of costs. Total estimated costs are $42,000,000. Included in both amounts is $3,000,000 of curtain wall materials, bought from a third party without Sterling's involvement in design or manufacture, controlled by the owner, and stored on site but not yet installed. Assume the ASC 606-10-55-21(b) conditions are met.*

**Determine: (a) the transaction price, (b) the % complete, and (c) the revenue to recognize.**

<details>
<summary><strong>Answer</strong></summary>

**(a) Transaction Price: $50,000,000**

- Base contract: $50,000,000
- Early completion bonus: **$0** — Sterling believes it is unlikely to be achieved, so it is not probable that a significant reversal would be avoided. Constrained/excluded.
- Liquidated damages: **$0 adjustment** — Sterling expects to finish by May 15, well before the June 30 deadline. It is probable that no significant reversal from liquidated damages will occur, so no reduction to the transaction price is needed. (If there were risk of delay, the estimated damages would REDUCE the transaction price.)
- Warranty: Standard assurance-type — NOT a separate performance obligation. Accrue estimated warranty costs as an expense.

**Transaction price = $50,000,000**

**(b) % Complete: 38.46%**

Remove the uninstalled materials from both numerator and denominator:
- Adjusted costs incurred: $18,000,000 − $3,000,000 = $15,000,000
- Adjusted total estimated costs: $42,000,000 − $3,000,000 = $39,000,000
- % Complete: $15,000,000 / $39,000,000 = **38.46%**

**(c) Revenue to Recognize: $21,076,923**

- Revenue from progress: 38.4615% × ($50,000,000 − $3,000,000) = $18,076,923
- Revenue on the curtain wall at cost (zero margin): $3,000,000
- **Total revenue to date: $21,076,923**

**Gross profit to date:**
- Revenue: $21,076,923
- Costs recognized: $18,000,000 (including the $3,000,000 of materials)
- Gross profit: **$3,076,923**

*Common mistakes:* dividing $15,000,000 by the full $42,000,000 (35.71%), or applying the 38.46% to the full $50,000,000 price and then adding $3,000,000 as well, which counts the materials' revenue twice.

</details>

---

## Key Takeaways for the CCIFP Exam

1. **ASC 606 uses a single 5-step model** — know each step and how it applies to construction
2. **Construction almost always qualifies for over-time recognition** — the completed-contract method is gone
3. **Cost-to-cost is the dominant method** — know how to calculate % complete and current period revenue
4. **Variable consideration must be constrained** — include only what is probable not to reverse; watch for the IFRS wording "highly probable"
5. **Loss contracts require FULL immediate recognition** — not just the proportionate share
6. **Uninstalled materials** that meet the four conditions come out of the numerator, the denominator, and the price, with revenue recognized at cost
7. **Terminology changed** — contract asset, contract liability, performance obligation
8. **Disclosures expanded dramatically** — disaggregation, contract balances, remaining POs, judgments
9. **Claims are variable consideration** — the question is now whether recognized revenue would have to be reversed
10. **Contract modifications** — learn the decision tree (separate contract vs. cumulative catch-up)

---

*This guide covers ASC 606 as codified in FASB Accounting Standards Codification Topic 606, Revenue from Contracts with Customers, and the later updates listed in Section 1, as of December 2026. Codification references come from published summaries and firm guidance. For the most current guidance, consult the FASB Codification directly.*
