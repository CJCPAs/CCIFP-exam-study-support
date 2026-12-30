# Domain 2: Accounting & Financial Reporting

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

> **This guide covers the two highest-weighted official domains on the CCIFP exam:** Accounting and Reporting (23%, about 46 of 200 questions) and Income (Revenue) Recognition Methods (21%, about 42 questions). Together they are **44%** of the exam ([exam content](https://ccifp.cfma.org/examcontent)). "Domain 2" is this repo's module number, not an official domain number. Give this guide the largest share of your study time.

> **Bottom line**: You must know ASC 606's five-step model cold, be able to calculate WIP schedules in your sleep, and understand how construction accounting differs from every other industry.

---

## Table of Contents

1. [ASC 606 Revenue Recognition](#1-asc-606-revenue-recognition)
2. [WIP (Work-in-Progress) Schedules](#2-wip-work-in-progress-schedules)
3. [Construction-Specific Accounting Issues](#3-construction-specific-accounting-issues)
4. [Financial Statement Presentation](#4-financial-statement-presentation)
5. [Other GAAP Updates Relevant to Construction](#5-other-gaap-updates-relevant-to-construction)
6. [Compilation, Review, and Audit Considerations](#6-compilation-review-and-audit-considerations)
7. [Key Journal Entries](#7-key-journal-entries)
8. [Practice Questions](#practice-questions)

---

## 1. ASC 606 Revenue Recognition

### Background: Why This Standard Exists

Before ASC 606 (effective for public entities in 2018 and for most others in 2019, with an optional delay to 2020 for private entities that had not yet issued statements when ASU 2020-05 came out), construction companies recognized revenue under two legacy frameworks:

- **SOP 81-1** (*Accounting for Performance of Construction-Type and Certain Production-Type Contracts*): The construction-specific standard. It prescribed the **percentage-of-completion method** as the primary method and the **completed-contract method** as an alternative when estimates were unreliable.
- **ASC 605** (*Revenue Recognition*): The general revenue standard that governed when revenue was "earned and realizable."

The FASB replaced both (along with industry-specific guidance) with a single, principles-based framework: **ASC 606, Revenue from Contracts with Customers**. The goal was to create one model that applies across all industries and all contract types.

**Why This Matters**: The exam tests your knowledge of ASC 606 as it applies to construction. You need to know the five steps, understand how the old methods map to the new framework, and recognize that the *results* for most contractors are similar (cost-to-cost input method under ASC 606 produces similar outcomes to percentage-of-completion under SOP 81-1) even though the *framework* changed.

> **Exam Alert**: Do not expect to apply SOP 81-1 or the completed-contract method for financial reporting. Do understand that ASC 606 replaced those standards (only the loss-provision guidance in ASC 605-35 survives), and be ready to identify which framework applies. Know the history, apply ASC 606.

---

### The 5-Step Model

This is the backbone of revenue recognition under ASC 606. Every revenue question on the exam can be mapped to one of these five steps. Learn them in order. Know the decision points at each step.

#### Step 1: Identify the Contract with a Customer

A contract exists when ALL five criteria are met:

1. **Approval and commitment**: Both parties have approved the contract and are committed to performing their obligations (written contract, purchase order, oral agreement with evidence).
2. **Rights identified**: Each party's rights regarding goods or services to be transferred can be identified.
3. **Payment terms identified**: Payment terms for the goods or services can be identified.
4. **Commercial substance**: The contract has commercial substance (i.e., the risk, timing, or amount of the entity's future cash flows is expected to change).
5. **Collectibility is probable**: It is probable that the entity will collect substantially all of the consideration to which it will be entitled in exchange for the goods or services.

**Construction Application**: Most formal construction contracts (AIA, ConsensusDocs, EJCDC forms) easily meet all five criteria. Issues arise with:
- Verbal change orders before formal approval
- Letters of intent before contract execution
- Contracts with financially distressed owners

**What happens if criteria are NOT met?** The entity does NOT recognize revenue. Any consideration received is recorded as a liability until either (a) the criteria are met, or (b) a termination event occurs and no further goods/services need to be transferred and the consideration received is nonrefundable.

##### Combining Contracts

You must combine two or more contracts entered into at or near the same time with the same customer (or related parties) if ANY of the following criteria are met:

1. The contracts are negotiated as a package with a single commercial objective
2. The amount of consideration in one contract depends on the price or performance of the other contract
3. The goods or services promised in the contracts are a single performance obligation

**Construction Example**: A contractor signs a contract for a building shell and a separate contract for the interior build-out, negotiated together as a package deal with a single developer. These should be combined and treated as one contract for revenue recognition purposes.

> **Exam Alert**: Combining contracts is a commonly tested concept. Look for language like "negotiated simultaneously," "pricing dependent on the other," or "single commercial objective." If any one criterion is met, you must combine.

**Common Mistake**: Confusing "combining contracts" (multiple contracts treated as one) with "segmenting a performance obligation" (one contract treated as multiple obligations). They go in opposite directions.

---

#### Step 2: Identify Performance Obligations

A **performance obligation** is a promise to transfer a distinct good or service (or a series of distinct goods or services that are substantially the same and have the same pattern of transfer) to the customer.

A good or service is **distinct** if BOTH of the following criteria are met:

1. **Capable of being distinct**: The customer can benefit from the good or service on its own or together with other readily available resources.
2. **Distinct within the context of the contract**: The promise to transfer the good or service is separately identifiable from other promises in the contract.

**Factors indicating a promise is NOT separately identifiable** (i.e., NOT distinct within the contract):

- The entity provides a significant service of integrating the goods or services into a combined output (the "integration" test)
- One or more of the goods or services significantly modifies or customizes another good or service in the contract (the "modification/customization" test)
- The goods or services are highly interdependent or highly interrelated (the "interdependence" test)

**Construction Application**: For most construction contracts, the entire project is a **single performance obligation**. Why? Because the contractor provides a significant integration service. The concrete, steel, electrical, plumbing, and finishes are all integrated into a single combined output (the building). The customer did not contract for 10,000 individual components -- they contracted for a building.

**When might there be MULTIPLE performance obligations?**
- A design-build contract where the design is delivered before construction starts and the customer could hire a different contractor to build from those plans
- A contract that includes both construction and a multi-year maintenance agreement where the maintenance is separately priced and not dependent on the construction
- Equipment procurement separate from installation (if the customer could install it themselves)

##### Series Guidance

If distinct goods or services are substantially the same AND have the same pattern of transfer (same method of measuring progress), they can be treated as a single performance obligation. This is more relevant to service contracts than construction, but may appear on the exam in maintenance or recurring services contexts.

> **Exam Alert**: Most construction contracts = one performance obligation. Know the three tests for "not separately identifiable" (integration, modification/customization, interdependence). The exam loves to give you a scenario and ask how many performance obligations exist.

---

#### Step 3: Determine the Transaction Price

The **transaction price** is the amount of consideration the entity expects to be entitled to in exchange for transferring promised goods or services. This is NOT simply the contract price. It includes adjustments for:

1. **Variable consideration** (the big one for construction)
2. Significant financing component
3. Noncash consideration
4. Consideration payable to a customer

##### Variable Consideration in Construction

Variable consideration is any amount that is contingent on future events. In construction, this includes:

| Source | Description |
|--------|-------------|
| **Change orders (unapproved)** | Work performed but not yet formally approved by the owner |
| **Claims** | Amounts above the contract price sought for owner-caused delays, specification issues, etc. |
| **Incentive/bonus payments** | Bonuses for early completion, safety milestones, etc. |
| **Liquidated damages** | Penalties for late completion (reduces transaction price) |
| **Award/penalty fees** | Performance-based fees |
| **Price escalation clauses** | Adjustments for material cost changes |
| **Unpriced change orders** | Approved scope changes without agreed pricing |

**Estimating Variable Consideration**: Two methods:

1. **Expected value**: Probability-weighted amount of possible outcomes. Best when there are a large number of contracts with similar characteristics.
2. **Most likely amount**: The single most likely outcome. Best when there are only two possible outcomes (e.g., you get the incentive or you don't).

For most construction scenarios, the **most likely amount** method is more appropriate because outcomes tend to be binary (change order approved or denied, incentive earned or not).

##### The Constraint on Variable Consideration

This is critical. Even if you estimate variable consideration, you can only include it in the transaction price to the extent that it is **probable that a significant reversal of cumulative revenue recognized will NOT occur** when the uncertainty is resolved.

Factors that increase the likelihood of a significant revenue reversal (and thus suggest constraint):

- The amount is highly susceptible to factors outside the entity's influence
- The uncertainty is not expected to be resolved for a long period
- The entity's experience with similar contracts is limited
- The contract has a broad range of possible outcomes
- The entity has a practice of offering price concessions

**Construction Application**:

- **Approved change orders with agreed pricing**: Include 100% in transaction price.
- **Approved change orders without agreed pricing**: Estimate the price using the variable consideration guidance and include what passes the constraint (often at least the cost portion).
- **Unapproved change orders**: Include only if it is probable that a significant reversal will not occur. In practice, many contractors constrain these significantly.
- **Claims**: Often heavily constrained. Include only when the contractor has an enforceable right to the amount and it is probable that including it will not lead to a significant revenue reversal.
- **Incentive payments**: Include if achievement is probable based on past experience.
- **Liquidated damages**: Estimate them like any other variable amount. Leave the price unreduced only to the extent it is probable that they will not cause a significant reversal; do not wait until damages are "probable" to reduce it.

> **Exam Alert**: The constraint concept is heavily tested. Know that variable consideration is included ONLY to the extent it won't cause a significant reversal. The exam will give you change order or claim scenarios and ask what amount to include in the transaction price.

**Common Mistake**: Including the full amount of an unapproved change order in the transaction price. Under ASC 606, you include it only to the extent it is probable that a significant revenue reversal will not occur. Most unapproved change orders are constrained until there is evidence of customer agreement.

---

#### Step 4: Allocate the Transaction Price

When a contract has **multiple performance obligations**, the transaction price must be allocated to each one based on **relative standalone selling prices**.

**Standalone selling price (SSP)** is the price at which the entity would sell the good or service separately. Methods for estimating SSP:

1. **Adjusted market assessment approach**: What would the market pay?
2. **Expected cost plus a margin approach**: What does it cost + a reasonable margin?
3. **Residual approach**: Only allowed when the SSP is highly variable or uncertain. Allocate known SSPs first, give the remainder to the uncertain obligation.

**Construction Application**: Since most construction contracts have a single performance obligation, Step 4 is often straightforward -- the entire transaction price is allocated to that single obligation. When there are multiple obligations (e.g., construction + maintenance), the expected cost plus margin approach is most common because contractors have detailed cost estimates for each component.

> **Exam Alert**: Step 4 is less heavily tested than Steps 3 and 5 for construction. But know the three methods for estimating SSP and when to use each. The residual approach is the most restricted.

---

#### Step 5: Recognize Revenue as (or When) Performance Obligations Are Satisfied

Revenue is recognized either **over time** or at a **point in time**.

##### Over Time Recognition

A performance obligation is satisfied over time if ANY ONE of these three criteria is met:

1. **Simultaneous receipt and consumption**: The customer simultaneously receives and consumes the benefits as the entity performs (e.g., routine maintenance services).
2. **Customer controls asset as created**: The entity's performance creates or enhances an asset that the customer controls as it is created or enhanced (e.g., building construction on the customer's land).
3. **No alternative use + right to payment**: The entity's performance does not create an asset with an alternative use to the entity, AND the entity has an enforceable right to payment for performance completed to date (including a reasonable profit margin).

**Construction Application**: Most construction contracts qualify for over-time recognition under **Criterion 2** (building on customer's land) or **Criterion 3** (custom asset with right to payment). This is why the outcome is similar to legacy percentage-of-completion.

##### Methods of Measuring Progress

If over time, you must select a method to measure progress toward complete satisfaction:

**Input Methods** (what the contractor puts into the project):
- **Cost-to-cost**: Costs incurred to date / Total estimated costs = % complete. THIS IS THE PRIMARY METHOD FOR CONSTRUCTION.
- Labor hours incurred / Total estimated labor hours
- Machine hours used

**Output Methods** (what the customer receives):
- Units delivered / Total contracted units
- Surveys of performance completed to date
- Milestones achieved
- Time elapsed

**Cost-to-Cost Formula**:

```
% Complete = Costs Incurred to Date / Total Estimated Costs at Completion

Earned Revenue = % Complete x Total Estimated Transaction Price

Current Period Revenue = Earned Revenue - Revenue Recognized in Prior Periods
```

> **Exam Alert**: Treat the cost-to-cost method as the core calculation for this exam. You MUST be able to calculate % complete, earned revenue, and current period revenue. Practice until it's automatic.

##### Point-in-Time Recognition

If none of the three over-time criteria are met, revenue is recognized at a point in time when control transfers. Indicators of control transfer include:

- Entity has a present right to payment
- Customer has legal title
- Customer has physical possession
- Customer has the significant risks and rewards of ownership
- Customer has accepted the asset

**Construction Application**: Point-in-time recognition is rare in construction but may apply to:
- Speculative builders (spec homes before a buyer is identified)
- Prefabricated components manufactured in the contractor's facility for potential multiple customers

---

### Contract Modifications

A **contract modification** is a change in the scope, price, or both of a contract that is approved by both parties.

Three treatments depending on the nature of the modification:

| Scenario | Treatment |
|----------|-----------|
| The modification adds distinct goods/services at their standalone selling price | Treat as a **separate contract** |
| The modification adds distinct goods/services NOT at standalone selling price | **Prospective treatment** (allocate remaining transaction price over remaining performance obligations) |
| The modification does NOT add distinct goods/services (common in construction - the change order adds work integrated into the existing project) | **Cumulative catch-up** (adjust the measure of progress and transaction price, recognize a cumulative catch-up adjustment in the current period) |

**Construction Application**: Most change orders in construction result in **cumulative catch-up** treatment because the additional work is integrated into the existing single performance obligation. The change order modifies the scope and price of the existing project, not a separable addition.

**Example**: A contractor is building a hospital. The owner approves a change order to add an additional wing. Since the wing is integrated into the same building project (single performance obligation), this is a cumulative catch-up modification. The contractor updates the total estimated costs, updates the transaction price, recalculates % complete, and recognizes any resulting adjustment in the current period.

> **Exam Alert**: Know all three modification treatments and when each applies. The exam will give you a change order scenario and ask how to account for it. The most common answer in construction is cumulative catch-up.

---

### Combining and Segmenting Contracts

#### Combining Contracts (Review)

Combine when any of the three criteria discussed in Step 1 are met. The combined contracts are treated as a single arrangement for all five steps.

#### Segmenting a Single Contract

A single contract may contain multiple performance obligations (discussed in Step 2). When a contract has multiple performance obligations, each is accounted for separately with its own measure of progress and revenue recognition pattern.

**Example of Segmenting**: A design-build contract where the design phase and construction phase are distinct performance obligations. Design is delivered first and could be used with a different contractor. Each phase has its own % complete calculation.

---

### Claims and Unapproved Change Orders Under ASC 606

This is where ASC 606 significantly changed practice from legacy GAAP.

**Under Old SOP 81-1**: Claims could only be recognized when all four criteria were met: (1) arising from acts of the owner, (2) costs can be estimated, (3) evidence is objective, (4) there is a legal basis. This was a very high bar.

**Under ASC 606**: Claims are variable consideration. They are included in the transaction price to the extent that it is probable that a significant reversal of cumulative revenue recognized will not occur. This is still a high bar, but it is a different framework.

**Practical difference**: Under ASC 606, a contractor might recognize some revenue from a claim earlier than under SOP 81-1 if the claim is well-supported and constrained appropriately. However, many contractors still take a conservative approach and do not include claim revenue until resolution is near-certain.

**Unapproved Change Orders**:
- If the scope change is approved but pricing is not agreed: Account for the modification now. Estimate the change in transaction price as variable consideration and include the amount that passes the constraint. In practice that is often cost recovery first, with margin added as pricing firms up, but ASC 606 sets no cost-only rule.
- If neither scope nor pricing is approved: First ask whether there is an enforceable right to the change under the contract or applicable law (e.g., written direction to proceed, a changes clause). If not, there is no modification to account for yet and no revenue. If so, include only what passes the constraint.

> **Exam Alert**: Distinguish between (a) approved change orders with agreed pricing, (b) approved scope/unapproved pricing, and (c) fully unapproved changes. Each has a different revenue impact under ASC 606.

---

### Uninstalled Materials

**Definition**: Materials that have been purchased for the project and delivered to the customer's site but have NOT yet been installed or used.

**Issue**: Should these costs be included in the cost-to-cost calculation of % complete?

**First question: who controls the materials?** If they sit in the contractor's own warehouse or yard and control has not passed to the customer, they are **inventory**. No revenue and no cost of revenue is recognized for them, even at zero margin.

**ASC 606 Guidance (ASC 606-10-55-21)**: If control has passed, the cost normally counts in cost-to-cost. An adjustment is appropriate when, at contract inception, ALL four conditions are expected to be met:

1. The good is not distinct
2. The customer is expected to obtain control of it significantly before receiving the related installation services
3. Its cost is significant compared with total expected costs
4. The contractor buys it from a third party and is not significantly involved in designing and manufacturing it

**The adjustment**: Remove the material cost from costs incurred, from total estimated costs, AND from the transaction price. Then recognize revenue equal to the material cost (zero margin). Excluding the cost and recognizing zero margin are two halves of one method, not alternatives.

**Example**: A mechanical contractor has a $10,000,000 contract with $8,000,000 of expected costs, including $2,000,000 of purchased HVAC equipment. The equipment reaches the job site in Month 2 but won't be installed until Month 8. Other costs to date are $1,200,000. All four conditions are met.

```
Without adjustment: % = $3,200,000 / $8,000,000 = 40%; revenue = $4,000,000; profit = $800,000

With adjustment:
  % complete = $1,200,000 / ($8,000,000 - $2,000,000)              = 20%
  Revenue    = 20% x ($10,000,000 - $2,000,000) + $2,000,000       = $3,600,000
  Costs      = $1,200,000 + $2,000,000                             = $3,200,000
  Profit                                                           = $400,000
```

> **Exam Alert**: Uninstalled materials is a favorite exam topic. Remember the key principle: including significant uninstalled materials in % complete distorts the measure of progress. If you adjust, adjust the numerator, the denominator, and the price. The exam may give you a WIP schedule and ask you to adjust for uninstalled materials.

---

### Loss Contracts

**Rule**: When the total estimated costs to complete a contract exceed the total estimated transaction price, the **entire loss must be recognized immediately** in the period it is identified, regardless of the stage of completion.

This rule is not in ASC 606 itself. It carried over from SOP 81-1 and now lives in **ASC 605-35-25-45 to 25-47**. When testing for a loss, estimate the price under ASC 606 but without applying the variable-consideration constraint. The rule is critical; know it cold.

**Calculation**:

```
Estimated Loss = Total Estimated Costs at Completion - Total Estimated Transaction Price

If estimated loss is positive:
  - Recognize the FULL loss immediately
  - The loss shows up on the WIP schedule
  - Costs in excess of billings (or billings in excess of costs) on the balance sheet will
    reflect the loss provision
```

**Example**: A contractor is 40% complete on a $5,000,000 contract. Originally estimated costs were $4,500,000 (expected profit $500,000). In the current period, estimated total costs are revised to $5,300,000.

- Estimated loss = $5,300,000 - $5,000,000 = **$300,000**
- Even though the contractor is only 40% complete, the ENTIRE $300,000 loss is recognized immediately
- Previously recognized profit must also be reversed
- At 40% complete, $120,000 of the loss (40%) comes through normal cost-to-cost, so the separate loss provision (accrued liability) is the remaining 60%, or $180,000. Together they equal $300,000. Accruing a $300,000 provision on top of the $120,000 would double count

The loss provision appears on the balance sheet as an addition to overbillings or a reduction in underbillings.

> **Exam Alert**: Remember: the FULL loss is recognized immediately, not proportionally. If a question asks "how much loss to recognize in the current period," the answer includes the reversal of any previously recognized profit PLUS the full estimated loss.

**Common Mistake**: Recognizing only the "current period's share" of the loss. Wrong. The entire estimated loss is recognized in the period it becomes evident, even if the contract is only 10% complete.

---

### Transition from Legacy Standards

**Historical Context**: The move from SOP 81-1/ASC 605 to ASC 606 was the biggest revenue recognition change in decades. Key differences:

| Topic | Legacy (SOP 81-1) | Current (ASC 606) |
|-------|-------------------|-------------------|
| Framework | Industry-specific | Principles-based, all industries |
| Primary method | Percentage-of-completion | Cost-to-cost input method (similar outcome) |
| Alternative method | Completed-contract | No equivalent (over time if any criterion is met; otherwise point in time) |
| Change orders | Specific guidance for approved/unapproved | Variable consideration with constraint |
| Claims | Four strict criteria | Variable consideration with constraint |
| Combining contracts | Limited guidance | Three explicit criteria |
| Disclosures | Minimal | Significantly expanded |

**Why it matters for the exam**: The exam tests ASC 606 exclusively for revenue recognition. But understanding the transition helps you answer questions about "what changed" and prevents confusion if you encounter legacy terminology.

> **Exam Alert**: The completed-contract method no longer exists under ASC 606. If a question presents this as an option, it is wrong under current GAAP. However, for tax purposes, certain contractors can still use the completed-contract method (that is a Domain 4 topic).

---

## 2. WIP (Work-in-Progress) Schedules

### What WIP Is and Why It Matters

The **Work-in-Progress (WIP) schedule** is the single most important financial document in construction accounting. It is:

- The bridge between the contractor's job cost records and the financial statements
- The primary tool for measuring profitability on every active project
- The document that bankers, bonding companies, and auditors scrutinize most closely
- The schedule that drives the balance sheet presentation of contract assets and contract liabilities

**Why This Matters**: Bonding companies determine bonding capacity primarily from the WIP schedule and the balance sheet. Errors or manipulation in the WIP schedule directly affect a contractor's ability to obtain surety bonds. Every user of a contractor's financial statements looks at the WIP first.

> **Exam Alert**: WIP calculations draw on both of the two largest exam domains, so expect them. Practice until you can complete a WIP schedule quickly and accurately.

---

### Cost-to-Cost Method: Step-by-Step

The cost-to-cost method involves these calculations for each contract:

**Given Information** (what the problem will give you):
- Contract price (transaction price)
- Costs incurred to date
- Total estimated costs at completion
- Billings to date

**Step 1: Calculate % Complete**
```
% Complete = Costs Incurred to Date / Total Estimated Costs at Completion
```

**Step 2: Calculate Earned Revenue**
```
Earned Revenue to Date = % Complete x Contract Price
```

**Step 3: Calculate Gross Profit (or Loss) to Date**
```
Gross Profit to Date = Earned Revenue to Date - Costs Incurred to Date
```

**Step 4: Calculate Current Period Revenue** (if multi-period)
```
Current Period Revenue = Earned Revenue to Date - Revenue Recognized in Prior Periods
```

**Step 5: Calculate Current Period Gross Profit** (if multi-period)
```
Current Period Gross Profit = Gross Profit to Date - Gross Profit Recognized in Prior Periods
```

**Step 6: Determine Over/Under Billing**
```
Over/Under Billing = Billings to Date - Earned Revenue to Date

If Billings > Earned Revenue → Over-billed (liability: "Billings in Excess of Costs and Estimated Earnings")
If Earned Revenue > Billings → Under-billed (asset: "Costs and Estimated Earnings in Excess of Billings")
```

---

### Over-Billings vs. Under-Billings

#### Over-Billings (Billings in Excess of Costs and Estimated Earnings)

- **What it means**: The contractor has billed the customer MORE than the revenue it has earned based on % complete
- **Balance sheet classification**: Current liability
- **Analogy**: Think of it as a "deferred revenue" or an "advance" from the customer. The contractor has received cash for work not yet performed.
- **Is it good or bad?**: Generally favorable from a cash flow perspective (you have the customer's money), but too much overbilling may indicate front-loading or billing irregularities

#### Under-Billings (Costs and Estimated Earnings in Excess of Billings)

- **What it means**: The contractor has earned MORE revenue (based on % complete) than it has billed the customer
- **Balance sheet classification**: Current asset (contract asset)
- **Analogy**: Think of it as "work performed but not yet billed" -- similar to an unbilled receivable
- **Is it good or bad?**: It means the contractor has invested labor and materials ahead of billing. This strains cash flow. Persistent large underbillings are a red flag.

**Key Relationship**:
```
Under-billing (asset)  = Earned Revenue - Billings    (when positive)
Over-billing (liability) = Billings - Earned Revenue   (when positive)
```

> **Exam Alert**: Know which is an asset and which is a liability. Over-billings = liability. Under-billings = asset. The exam will test this classification directly and through calculation.

---

### Fade Analysis

**Fade** is the change in estimated gross profit on a contract from one reporting period to the next.

**Positive fade** (also called "profit fade"): Estimated profit has **decreased** from the prior period estimate. The job is performing worse than expected. This is the more concerning direction.

**Negative fade** (profit improvement): Estimated profit has **increased** from the prior period estimate. The job is performing better than expected.

**Why it matters**:
- Bonding companies track fade across reporting periods. Consistent positive fade (deteriorating estimates) signals poor estimating or poor project management.
- Auditors use fade analysis to assess the reliability of management's estimates.
- Large fade in either direction may indicate untimely estimate updates.

**Fade Calculation**:
```
Fade = Prior Period Estimated Total Gross Profit - Current Period Estimated Total Gross Profit

If positive: profit has deteriorated (profit fade / unfavorable)
If negative: profit has improved (profit gain / favorable)
```

*Note: terminology varies. This guide subtracts current from prior, so a positive number means lost profit. Others subtract the other way and show fade as a negative number. In everyday use "fade" alone means deterioration, and improvement is called "gain." Read the question's sign convention, and state your answer as "unfavorable" or "favorable."*

> **Exam Alert**: Be ready to calculate fade from one period to the next and explain its significance. Bonding companies care deeply about fade.

---

### Impact of WIP on Financial Statements

The WIP schedule drives several critical financial statement items:

| WIP Output | Financial Statement Impact |
|------------|---------------------------|
| Earned revenue | Revenue on the income statement |
| Gross profit/loss | Gross profit on the income statement |
| Under-billings | Current asset on the balance sheet |
| Over-billings | Current liability on the balance sheet |
| Loss provisions | Additional liability; reduces income |
| Retention | Part of the contract asset/liability while conditional; a receivable once only time must pass |

**WIP also affects**:
- **Working capital**: Under-billings add a current asset and over-billings add a current liability. But billing ahead also adds an equal receivable or cash, so over-billing by itself does not shrink working capital; spending that cash elsewhere, or losing margin, does. Sureties often discount unsupported under-billings
- **Current ratio**: Over-billing raises current assets and current liabilities by the same amount, which pulls a ratio above 1.0 down toward 1.0
- **Debt-to-equity**: Through net income impact
- **Revenue trends**: Period-over-period revenue recognition patterns

---

### Impact of WIP on Bonding Capacity

Surety companies use a formula (varies by surety) that considers:

1. **Working capital** (heavily influenced by over/under billings)
2. **Net worth** (equity)
3. **Profitability** (margins from WIP)
4. **Backlog** (uncompleted contract values from WIP)
5. **Fade** (estimate reliability)

**Common rules of thumb** (illustrative; each surety sets its own):
```
Working capital test:  Adjusted Working Capital x about 10 (single job), x 10-20 (aggregate)
Net worth test:        Adjusted Net Worth x about 10 (aggregate)

The LOWER aggregate result usually governs. Do not add the two together.
```

**How WIP manipulation affects bonding**:
- Understating costs to complete → inflates gross profit → inflates net worth → inflates bonding capacity (dangerous and fraudulent)
- Front-loading billings → increases cash but creates large overbillings → does not increase working capital, because the liability offsets the cash
- Understating under-billings → understates assets → understates working capital

> **Exam Alert**: Understand the relationship between WIP, working capital, net worth, and bonding capacity. The exam tests this conceptually, not with specific surety formulas.

---

### Common WIP Manipulation Red Flags

| Red Flag | What It Suggests |
|----------|-----------------|
| Costs to complete dropping dramatically near period-end | Underestimating remaining costs to inflate current profit |
| Large under-billings with no reasonable explanation | Revenue recognized on work not yet billed -- possible over-recognition |
| % complete much higher than physical observation suggests | Costs may be inflated or misallocated to the project |
| Fade consistently in one direction across many projects | Systematic estimating bias |
| Multiple large adjustments at year-end | Delayed estimate updates, possible manipulation |
| Profit margins significantly above company norms | Cherry-picking favorable estimates |
| Cost overruns suddenly appearing at project end | Costs were deferred from prior periods |
| Change orders included in revenue but not in estimated costs | Overstating profit by ignoring costs associated with scope changes |

> **Exam Alert**: The exam frequently tests your ability to identify WIP red flags. You may see a scenario describing a contractor's behavior and need to identify which WIP element is being manipulated.

---

### Worked Examples

#### Example 1: Standard Profitable Contract

**Given**:
- Contract price: $10,000,000
- Costs incurred to date: $6,000,000
- Estimated total costs at completion: $8,000,000
- Billings to date: $5,500,000

**Calculations**:

```
Step 1: % Complete = $6,000,000 / $8,000,000 = 75%

Step 2: Earned Revenue = 75% x $10,000,000 = $7,500,000

Step 3: Gross Profit to Date = $7,500,000 - $6,000,000 = $1,500,000

Step 4: Over/Under Billing = $5,500,000 - $7,500,000 = -$2,000,000
         → Under-billed by $2,000,000 (asset)

Estimated total profit = $10,000,000 - $8,000,000 = $2,000,000
Profit recognized to date = 75% x $2,000,000 = $1,500,000 ✓
```

**Balance Sheet Impact**:
- Contract asset (under-billing): $2,000,000
- Accounts receivable for billings: $5,500,000 (less collections)

**Income Statement Impact**:
- Revenue: $7,500,000 (cumulative to date)
- Cost of revenue: $6,000,000
- Gross profit: $1,500,000

---

#### Example 2: Over-Billed Contract

**Given**:
- Contract price: $4,000,000
- Costs incurred to date: $1,200,000
- Estimated total costs at completion: $3,200,000
- Billings to date: $1,800,000

**Calculations**:

```
Step 1: % Complete = $1,200,000 / $3,200,000 = 37.5%

Step 2: Earned Revenue = 37.5% x $4,000,000 = $1,500,000

Step 3: Gross Profit to Date = $1,500,000 - $1,200,000 = $300,000

Step 4: Over/Under Billing = $1,800,000 - $1,500,000 = $300,000
         → Over-billed by $300,000 (liability)

Estimated total profit = $4,000,000 - $3,200,000 = $800,000
Profit recognized to date = 37.5% x $800,000 = $300,000 ✓
```

**Balance Sheet Impact**:
- Contract liability (over-billing): $300,000
- The contractor has billed $300,000 more than it has earned -- this is essentially deferred revenue

**Cash Flow Observation**: The contractor has collected (or is entitled to collect) $1,800,000 while only having earned $1,500,000. This is favorable cash management -- the customer is financing the contractor's operations.

---

#### Example 3: Loss Contract

**Given**:
- Contract price: $5,000,000
- Costs incurred to date: $3,000,000
- Estimated total costs at completion: $5,800,000
- Billings to date: $2,800,000
- In prior periods, $400,000 of gross profit was recognized (before the cost estimate was revised)

**Calculations**:

```
LOSS CONTRACT CALCULATION:

Contract price:                    $5,000,000
Total estimated costs:             $5,800,000
Estimated loss:                      ($800,000) ← FULL amount recognized immediately

% Complete = $3,000,000 / $5,800,000 = 51.72%

Revenue recognized to date:
  51.72% x $5,000,000 =             $2,586,207

Cost of revenue to date:            $3,000,000

Gross loss at % complete:             ($413,793)

PLUS: provision for remaining loss:
  Total loss $800,000 - loss at % complete $413,793 = $386,207 provision
  Check: $800,000 x (1 - 51.72%) = $386,207

Total loss recognized to date:        ($800,000)

Previously recognized profit:          $400,000

Current period charge to income:
  ($800,000) - $400,000 =           ($1,200,000)

Over/Under Billing:
  Billings to date:                  $2,800,000
  Earned revenue to date:           $2,586,207
  Over-billed:                         $213,793 (liability)
  Plus loss provision:                 $386,207 (additional liability)
  Net contract liability:              $600,000
```

**Key Takeaway**: The contractor must take a $1,200,000 hit to income in the current period: $400,000 to reverse previously recognized profit PLUS the $800,000 total estimated loss. This is the "recognize the full loss immediately" principle in action.

> **Exam Alert**: On a loss contract, the total estimated loss is recognized immediately, even if the project is only partially complete. The current period charge equals the total estimated loss minus (or plus) any previously recognized profit (or loss). Practice this type of calculation until it is routine.

---

#### Example 4: Multi-Period WIP (Year 1 and Year 2)

**Given**:
- Contract price: $6,000,000
- Year 1: Costs incurred $1,500,000; Estimated total costs $4,800,000; Billings $1,200,000
- Year 2: Costs incurred $3,600,000 (cumulative); Estimated total costs $4,800,000 (unchanged); Billings $3,800,000 (cumulative)

**Year 1 Calculations**:
```
% Complete = $1,500,000 / $4,800,000 = 31.25%
Earned Revenue = 31.25% x $6,000,000 = $1,875,000
Gross Profit = $1,875,000 - $1,500,000 = $375,000
Under-billing = $1,875,000 - $1,200,000 = $675,000 (asset)
```

**Year 2 Calculations**:
```
% Complete = $3,600,000 / $4,800,000 = 75%
Earned Revenue to Date = 75% x $6,000,000 = $4,500,000
Year 2 Revenue = $4,500,000 - $1,875,000 = $2,625,000

Gross Profit to Date = $4,500,000 - $3,600,000 = $900,000
Year 2 Gross Profit = $900,000 - $375,000 = $525,000

Over/Under Billing:
  Billings to date: $3,800,000
  Earned Revenue to date: $4,500,000
  Under-billed: $700,000 (asset)
```

**Observations**:
- Revenue recognized is NOT the same as billings. Revenue follows % complete; billings follow the billing schedule.
- Under-billing grew from $675,000 to $700,000, meaning the contractor continues to outpace its billing cycle.
- Year 2 gross profit ($525,000) is higher than Year 1 ($375,000) because more work was completed.
- Estimated total profit is $1,200,000 ($6M - $4.8M). Through Year 2, $900,000 (75%) has been recognized. The remaining $300,000 will be recognized in Year 3.

---

## 3. Construction-Specific Accounting Issues

### Joint Ventures

Construction joint ventures (JVs) are common when projects are too large, complex, or risky for a single contractor. The accounting depends on the structure and on who has control. Test for consolidation first (see ASC 810 below); the other methods apply only when no partner has a controlling financial interest.

#### Types of JV Structures

| Structure | Description | Accounting Method |
|-----------|-------------|-------------------|
| **Undivided interest** | Each venturer owns a proportionate share of assets and is liable for a proportionate share of obligations | Proportionate consolidation (each venturer records its share of assets, liabilities, revenues, and expenses on its own financial statements) |
| **Corporate JV** | A separate corporation is created | Equity method (investment shown as single line item on the balance sheet; share of income on the income statement) |
| **LLC JV** | A separate LLC is created | Depends on the LLC's terms. An LLC that keeps a specific ownership (capital) account for each member is generally analyzed like a partnership, so a contractor may be able to use proportionate consolidation; otherwise it is analyzed like a corporation (equity method) |
| **Controlling interest JV** | One venturer has a controlling financial interest | Full consolidation by the controlling venturer |

**Proportionate Consolidation**:
- Available to investors in unincorporated construction JVs (general partnerships, undivided interests, and LLCs that are partnership-like) that would otherwise use the equity method
- Each venturer records its percentage share of all JV assets, liabilities, revenues, and expenses
- Results in higher reported revenue and assets than the equity method
- Allowed under construction industry practice (ASC 810-10-45-14)

**Equity Method**:
- Applicable when the venturer has significant influence but not control (typically 20-50% ownership of a corporate entity)
- Investment shown as a single line on the balance sheet
- Share of JV income shown as a single line on the income statement
- Does NOT gross up revenue or assets

**Why This Matters**: The method chosen significantly affects a contractor's financial statements and, consequently, bonding capacity. Proportionate consolidation shows higher revenue and higher assets, but net income and equity are the same as under the equity method, and sureties look through to the JV's WIP either way.

> **Exam Alert**: Know when each method applies and how each affects the financial statements. The exam commonly presents a JV scenario and asks which method to use, or asks how a JV affects revenue or total assets.

**Common Mistake**: Assuming all JVs use the equity method. In construction, proportionate consolidation is common for unincorporated JVs (partnerships and undivided interests).

---

### Uninstalled Materials (Expanded)

Covered in detail under ASC 606 above. Key additional points:

- **Stored materials**: Materials stored off-site (at a warehouse or supplier) require even more scrutiny. Some contracts allow billing for stored materials, but being allowed to bill is not the revenue test. The key question is whether **control** (title, risk of loss, possession, ability to redirect) has passed to the customer. If not, it is inventory.
- **Impact on % complete**: If significant uninstalled materials are included in costs incurred, the % complete will be artificially high. This overstates revenue and profit.
- **Surety concern**: Sureties are wary of large material purchases near period-end that inflate % complete.

---

### Back Charges

**Definition**: A charge from one party to another for costs incurred due to the second party's failure to perform per the contract. Common examples:
- General contractor back-charges a subcontractor for cleanup the sub failed to perform
- Subcontractor back-charges the GC for delays caused by other trades

**Accounting Treatment**:
- The party issuing the back charge records a receivable and reduces the related cost (or records income)
- The party receiving the back charge records an additional cost (or reduces revenue) and a payable
- Disputed back charges are treated as variable consideration (constraint applies)
- Offsetting: A contractor may offset a back charge payable against amounts owed to the same subcontractor, but only if a legal right of offset exists

> **Exam Alert**: Back charges appear in scenarios. Know the entries from both perspectives (issuer and receiver) and when offsetting is appropriate.

---

### Retention

**Definition**: A percentage of each progress billing (typically 5-10%) that the owner withholds until the project reaches substantial completion or final completion.

**Accounting Treatment**:
- **Contract asset or receivable?** If the right to retention still depends on something other than time (more work, completion, acceptance), it is part of the contract's **net contract asset or liability**, even though it has been billed. Once only the passage of time is required, it is a **receivable** (ASC 606-10-45-1 to 45-4; [FASB staff educational paper on retainage, April 2025](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf))
- **Classification**: Non-current if not due within 12 months or the operating cycle, if longer. Many contractors use a contract-length operating cycle, keep retention in current assets, and disclose amounts due after one year
- **Impairment**: Retention receivables must be assessed for impairment under ASC 326 (CECL). If the owner is in financial difficulty, a provision may be needed.
- **Subcontractor retention**: The contractor holds retention from subcontractors, creating a retention payable (current or non-current liability)

**Cash Flow Impact**: Retention significantly affects contractor cash flow. A $10 million project with 10% retention means $1 million is held back throughout the project.

**Netting**: Conditional retention and over-billing on the **same** contract are netted into one contract position. But retention due from the owner and retention payable to subcontractors should NOT be offset on the balance sheet unless there is a legal right of offset. They are typically shown separately.

> **Exam Alert**: Know the balance sheet classification of retention (current vs. non-current), the difference between retention receivable and retention payable, and that the two should not be netted against each other.

---

### Mobilization Costs

**Definition**: Costs incurred to mobilize equipment, personnel, and materials to a job site before productive work begins. Examples: transporting cranes, setting up temporary offices, building access roads.

**Accounting Treatment under ASC 340-40**:
- Mobilization costs are **costs to fulfill a contract** if they:
  1. Relate directly to a contract
  2. Generate or enhance resources that will be used to satisfy performance obligations
  3. Are expected to be recovered
- If all three criteria are met: **capitalize** as an asset (a contract cost asset, shown separately from contract assets) and amortize over the contract term (typically using the same measure of progress as revenue)
- If criteria are NOT met: **expense** as incurred

**Construction Application**: Costs that set up for future work on a specific contract often meet all three criteria. Ordinary job costs of work already performed do not; they are expensed as incurred (ASC 340-40-25-8). General mobilization costs not tied to a specific contract are expensed.

---

### Pre-Contract Costs

**Definition**: Costs incurred before a contract is awarded, such as bid preparation, estimating, architectural/engineering work, and legal fees.

**Accounting Treatment**:
- **Costs to obtain a contract** (ASC 340-40-25-1): Incremental costs of obtaining a contract (costs that would not have been incurred if the contract had not been obtained) are capitalized if the entity expects to recover them. Example: a commission or success fee paid only if the contract is won.
- **Costs NOT incremental**: General estimating and bidding costs are expensed as incurred because they would be incurred regardless of whether the contract is won. The same goes for bid bond fees and for legal fees to negotiate or draft the contract, unless the cost is payable only on winning or can be charged to the customer regardless.
- **Pre-award work on a specifically anticipated contract** (e.g., early engineering): May be capitalized as a fulfillment cost if it meets the three criteria in ASC 340-40-25-5.
- **If the contract is NOT obtained**: Any capitalized pre-contract costs are written off immediately.

> **Exam Alert**: The key distinction is between incremental costs (capitalize if contract is obtained) and non-incremental costs (expense always). Bid preparation costs are typically NOT incremental (you'd prepare the bid regardless).

---

### Contract Costs (ASC 340-40)

This ASC topic covers two categories:

**Costs to Obtain a Contract**:
- Capitalize: Incremental costs expected to be recovered (e.g., sales commissions or success fees)
- Expense: Non-incremental costs (e.g., general marketing, estimating department salaries, bid bond fees)
- Practical expedient: If the amortization period would be one year or less, may expense immediately

**Costs to Fulfill a Contract**:
- Capitalize if: (1) directly related, (2) generate/enhance resources for future performance, (3) expected to be recovered
- Common examples: mobilization costs, setup costs, design costs that enhance the contract asset
- Amortize: On a systematic basis consistent with the pattern of transfer (typically cost-to-cost)

---

### Warranty Obligations and Accruals

**Assurance-Type Warranties** (the norm in construction):
- Promise that the completed work meets agreed-upon specifications
- NOT a separate performance obligation
- Accounted for as an **accrued liability** under ASC 460 (guarantees)
- Typical construction warranty: 1-2 years, covering defects in workmanship and materials

**Service-Type Warranties** (less common in construction):
- Provide a service beyond fixing defects (e.g., extended maintenance agreements)
- IS a separate performance obligation
- Revenue is deferred and recognized over the warranty service period

**Accrual Approach for Assurance Warranties**:
- Estimate the expected cost of warranty claims based on historical experience
- Record as a liability at the time revenue is recognized
- Adjust the accrual as actual claims are settled

> **Exam Alert**: Most construction warranties are assurance-type (not a separate performance obligation). Know the distinction because the exam may present a scenario asking whether a warranty creates a second performance obligation.

---

## Bridge: How ASC 606 Decisions Flow Into the WIP Schedule

Understanding ASC 606 and understanding WIP schedules are both necessary — but the exam tests whether you can **connect them**. Here's how each ASC 606 decision directly affects WIP line items:

| ASC 606 Decision | WIP Schedule Impact |
|------------------|-------------------|
| **Step 1: Identify the contract** | Creates a new row on the WIP schedule. Combined contracts = one row. |
| **Step 2: Performance obligations** | Usually single PO = single WIP line. Multiple POs = potentially separate WIP tracking. |
| **Step 3: Transaction price** (including variable consideration) | Sets the **Contract Price** column. Change orders, claims, and incentives that meet the constraint increase this amount. |
| **Step 4: Allocate transaction price** | Rarely affects WIP for single-PO contracts. For multiple POs, may require separate revenue tracking. |
| **Step 5: Recognize revenue** (input method) | Drives **% Complete**, **Earned Revenue**, and **Gross Profit** columns. |
| **Contract modification** (cumulative catch-up) | Changes Contract Price AND Total Estimated Cost → recalculates % Complete → adjusts Earned Revenue in current period. |
| **Contract modification** (prospective) | Separate contract → new WIP row. Distinct work not at standalone price → prior revenue stays put and remaining price is spread over remaining work. |
| **Loss contract identified** | Total Estimated Cost exceeds Contract Price → **Provision for Loss** recognized immediately for the FULL loss. |
| **Uninstalled materials** | If the ASC 606-10-55-21 conditions are met: excluded from **Costs to Date**, **Total Estimated Cost**, and **Contract Price** when computing % Complete, with revenue recognized equal to their cost (zero margin). |
| **Variable consideration constrained** | Excluded from **Contract Price** until it is probable that a significant reversal will not occur → lowers Earned Revenue, which reduces Under-Billing or increases Over-Billing. |

**How to use this on the exam:** When you see a scenario with a contract modification, change order, or claim, mentally walk through: (1) How does this change the transaction price? (2) How does this change total estimated cost? (3) Recalculate % complete. (4) What's the new earned revenue? (5) Compare to billings for over/under. This walk-through handles most WIP calculation questions.

> **Exam Alert**: The most common trap is changing one variable without recalculating the others. A change order that adds $500K to contract price AND $400K to estimated costs changes BOTH % complete (through total estimated cost) and the price that % complete is applied to. Candidates who only adjust one side get the wrong answer.

---

## 4. Financial Statement Presentation

### Balance Sheet: Construction-Specific Items

| Item | Classification | Notes |
|------|---------------|-------|
| Costs and estimated earnings in excess of billings (under-billings) | Current asset | Contract asset per ASC 606 |
| Billings in excess of costs and estimated earnings (over-billings) | Current liability | Contract liability per ASC 606 |
| Retention | Current or non-current asset | Conditional: within the contract asset/liability. Unconditional: receivable. Timing based on expected collection and operating cycle |
| Retention payable | Current or non-current liability | Based on expected payment timing |
| Equipment (owned) | Non-current asset (PP&E) | Depreciated per ASC 360 |
| Equipment under finance lease | Non-current asset (right-of-use) | Per ASC 842 |
| Contract loss provisions | Current liability | Added to over-billings or netted against under-billings |
| Mobilization costs (capitalized) | Current or non-current asset | Amortized over contract period |

### Where Over/Under Billings Appear

Under ASC 606, contractors present contract assets and contract liabilities on the balance sheet. Many contractors continue to use the legacy terminology:

- **Contract assets**: "Costs and estimated earnings in excess of billings on uncompleted contracts" (under-billings)
- **Contract liabilities**: "Billings in excess of costs and estimated earnings on uncompleted contracts" (over-billings)

**Important**: Over-billings and under-billings on different contracts are NOT netted. Each contract's position is determined individually, then all under-billed contracts are aggregated into the asset, and all over-billed contracts are aggregated into the liability.

> **Exam Alert**: Never net over-billings on one contract against under-billings on another. The exam will test this. Each contract stands alone.

---

### Revenue Presentation: Gross vs. Net

**Gross presentation**: Report the full contract price as revenue and the full cost of construction as cost of revenue. This is the standard for general contractors who control the construction process.

**Net presentation**: Report only the fee or margin as revenue. This may apply to construction managers who act as agents rather than principals.

**ASC 606 Principal vs. Agent Indicators**:
- **Principal** (report gross): Controls the good or service before transfer to the customer. Bears inventory risk, has pricing discretion, has primary responsibility for fulfillment.
- **Agent** (report net): Arranges for another party to provide the good or service. Does not take control before transfer.

**Construction Application**: Most contractors are principals and report gross. Construction managers (CM-agency arrangements) may report net.

> **Exam Alert**: Know the principal vs. agent distinction. The exam may ask whether a construction manager should report revenue gross or net.

---

### Contractor-Specific Disclosures Under ASC 606

Required disclosures include:

1. **Disaggregation of revenue**: By type of contract, geography, customer type, or other meaningful categories
2. **Contract balances**: Opening and closing balances of contract assets, contract liabilities, and receivables, with explanations of significant changes
3. **Performance obligations**: Description of when performance obligations are typically satisfied, significant payment terms, and variable consideration
4. **Remaining performance obligations**: Aggregate transaction price allocated to unsatisfied (or partially unsatisfied) performance obligations and when the entity expects to recognize that revenue (practical expedient available for contracts with expected duration of one year or less)
5. **Significant judgments**: Methods used to recognize revenue over time, methods used to estimate variable consideration, and how the constraint is applied

**Private company relief**: Nonpublic entities may omit the remaining performance obligation (backlog) disclosure entirely (606-10-50-16), skip the detailed revenue disaggregation if they still split revenue by timing of transfer and explain the economic factors (50-7), and skip most contract balance detail while still giving opening and closing balances (50-11). Sureties usually ask for backlog in the WIP schedule anyway.

---

### Going Concern Considerations for Contractors

Contractors face unique going concern risks:

- **Bonding capacity loss**: If a surety withdraws or reduces bonding, the contractor may not be able to bid on new work
- **Large project losses**: A single project loss can consume all equity for a small contractor
- **Concentrated revenue**: Dependence on one or two large projects creates risk if those projects encounter problems
- **Cash flow timing**: Under-billings and retention tie up cash; slow collections can create liquidity crises
- **Litigation**: Construction disputes can result in large, uncertain liabilities
- **Seasonality**: Some contractors have significant seasonal cash flow variation

---

### Effect of WIP on Key Financial Ratios

| Ratio | WIP Impact |
|-------|-----------|
| **Current ratio** | Under-billings increase current assets; over-billings increase current liabilities (and, on the other side, cash or receivables) |
| **Working capital** | Changes with margin earned, not with the timing of billing |
| **Gross profit margin** | Driven entirely by the WIP schedule's profit calculations |
| **Revenue growth** | Revenue from WIP can fluctuate significantly based on project timing |
| **Debt-to-equity** | Net income from WIP flows to equity; large losses reduce equity |
| **Backlog** | Remaining contract values (transaction price minus earned revenue) |

---

## 5. Other GAAP Updates Relevant to Construction

### ASC 842: Lease Accounting

**Effective**: 2019 for calendar-year public companies; 2022 for private companies.

**Key Change**: Lessees must now recognize virtually all leases on the balance sheet. Previously, operating leases were off-balance-sheet.

**Two Lease Types for Lessees**:

| Feature | Operating Lease | Finance Lease |
|---------|----------------|---------------|
| Balance sheet | Right-of-use (ROU) asset + lease liability | ROU asset + lease liability |
| Income statement | Single lease expense (straight-line) | Amortization of ROU asset + interest on lease liability (front-loaded) |
| Cash flow statement | Operating activities | Principal: Financing; Interest: Operating |
| Common in construction | Shorter-term equipment rentals, office space | Long-term equipment (cranes, heavy machinery purchased through lease) |

**Classification Test** (finance lease if ANY one is met):
1. Ownership transfers at lease end
2. Purchase option the lessee is reasonably certain to exercise
3. Lease term is for the major part of the asset's remaining economic life (75% or more is a reasonable approach)
4. Present value of lease payments and lessee residual guarantees is substantially all of the asset's fair value (90% or more is a reasonable approach)
5. The asset is so specialized that it has no alternative use to the lessor after the lease term

**Construction Application**:
- Heavy equipment leases (cranes, excavators, concrete pumps) are common
- Short-term leases (12 months or less) have a practical expedient allowing off-balance-sheet treatment
- Sale-leasebacks: A contractor sells owned equipment and leases it back. Under ASC 842, sale-leaseback treatment is only available if the transfer qualifies as a sale under ASC 606 (control transfers to the buyer-lessor) and the leaseback is not itself a finance lease. If not a sale, treat as a financing arrangement.

> **Exam Alert**: Know the five criteria for finance lease classification. Know that ALL leases (except short-term) go on the balance sheet under ASC 842. The exam may present a contractor's equipment lease and ask how it affects the balance sheet.

---

### ASC 326: Current Expected Credit Losses (CECL)

**Effective**: 2020 for larger SEC filers; 2023 for everyone else, including private companies (most contractors).

**Key Change**: Replaced the "incurred loss" model with an "expected loss" model for recognizing credit losses on financial assets measured at amortized cost.

**Impact on Construction**:
- **Accounts receivable**: Contractors must estimate expected credit losses over the life of their receivables at inception, not wait for evidence of impairment
- **Retention receivables**: Particularly affected because retention is collected much later than regular billings. The longer time horizon means higher expected losses.
- **Contract assets** (under-billings): Also subject to CECL impairment assessment
- **Notes receivable**: From JV partners, equipment sales, etc. (Loans and receivables between entities under **common control** are outside CECL.)

**Practical Application**:
- Many contractors use a simplified approach: aging schedule with historical loss rates adjusted for current conditions and reasonable forecasts
- Retention receivables may have a different (higher) expected loss rate than current billings due to the longer collection period
- **New relief for 2026 ([ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf))**: For annual periods beginning after December 15, 2025, any entity may elect to assume that conditions at the balance sheet date will not change over the remaining life of **current** receivables and **current** contract assets from ASC 606 contracts. A nonpublic entity that makes that election may also count cash collected after year-end. Long-term retention does not qualify

> **Exam Alert**: Know that CECL applies to retention receivables and contract assets, not just trade receivables. The exam may ask which financial assets are subject to CECL assessment.

---

### ASC 805: Business Combinations

**Relevance to Construction**: M&A activity is common in construction (acquiring competitors, expanding into new markets or trades).

**Key Concepts**:
- **Acquisition method**: All business combinations (except those between entities under common control) use the acquisition method
- **Fair value**: Identifiable assets acquired and liabilities assumed are recorded at fair value on the acquisition date
- **Construction-specific items at fair value**:
  - Contract backlog (intangible asset)
  - Customer relationships (intangible asset)
  - Favorable/unfavorable contracts (assets or liabilities if the contract terms are above or below market)
  - Equipment (may differ from book value)
  - Retention receivables
- **Goodwill**: Excess of purchase price over fair value of net identifiable assets

**Why This Matters**: When a construction company is acquired, the buyer does not simply adopt the seller's WIP. Under **ASU 2021-08** (effective 2023 for public and 2024 for private calendar-year companies), acquired **contract assets and contract liabilities** (under- and over-billings) are measured using ASC 606, as if the buyer had originated the contracts, not at fair value. The balance is often close to the seller's, adjusted for errors and different estimates. Separately, the buyer records **intangible assets** at fair value for backlog and customer relationships, and assets or liabilities for contracts with off-market terms.

> **Exam Alert**: Know that contract backlog is an identifiable intangible asset in a business combination measured at fair value, while acquired contract assets and liabilities are an exception to the fair value rule and follow ASC 606 (ASU 2021-08). Older study material may still say everything is at fair value.

---

### ASC 810: Consolidation and Variable Interest Entities (VIEs)

**Relevance to Construction**: Joint ventures and special-purpose entities are common in construction. When one party has a controlling financial interest, consolidation is required.

**Variable Interest Entity (VIE)**:
- An entity in which equity investors do not have sufficient equity at risk, or do not have the characteristics of a controlling financial interest
- The **primary beneficiary** of a VIE must consolidate it
- Primary beneficiary: has (1) the power to direct the VIE's most significant activities AND (2) the obligation to absorb losses or right to receive benefits that could be significant to the VIE

**Construction Application**:
- A construction JV where one partner provides all the equity and the other provides management/labor may be a VIE
- A special-purpose entity created to own a project (common in real estate development) may be a VIE
- The contractor who controls the construction process (power) and bears the most risk (absorbs losses) is likely the primary beneficiary

**Private company alternative (ASU 2018-17)**: A private company may elect not to apply the VIE model to entities under common control (e.g., the owner's separate real estate or equipment LLC) when neither the parent nor the entity is public and the company has no controlling interest under the voting model. The election covers all qualifying entities and requires added disclosures.

> **Exam Alert**: VIE questions test whether you can identify the primary beneficiary. Look for who has power over significant activities AND who absorbs losses/receives benefits.

---

## 6. Compilation, Review, and Audit Considerations

### Levels of Assurance

| Service | Assurance Level | CPA Involvement | Report Language |
|---------|----------------|-----------------|-----------------|
| **Compilation** | None | Assists in presenting financial statements | "We did not audit or review..." |
| **Review** | Limited (negative assurance) | Inquiry and analytical procedures | "We are not aware of any material modifications..." |
| **Audit** | Reasonable (positive assurance) | Full examination including testing | "In our opinion, the financial statements present fairly..." |

**Construction Context**:
- **Bonding companies typically require audited financial statements** for contractors seeking significant bond programs. Many accept reviews for smaller programs.
- **Banks** may accept reviewed or compiled statements depending on the loan size and the contractor's relationship.
- **The WIP schedule is normally included as supplementary information** because sureties and banks ask for it. GAAP does not require it. The CPA's report should say what responsibility, if any, the CPA takes for it.

> **Exam Alert**: Know which level of service sureties typically want (audit for larger programs, often a review for smaller ones) and the key differences between compilation, review, and audit.

---

### Why Bonding Companies Require Audited Statements

1. **Reliability**: Audited statements provide the highest level of assurance that the financial statements are materially correct
2. **WIP scrutiny**: Auditors test the WIP schedule -- verifying cost estimates, reviewing change orders, assessing % complete
3. **Internal controls**: The auditor gains an understanding of internal controls, including job costing, and reports significant deficiencies. A private company audit does not give an opinion on controls
4. **Going concern**: Auditors are required to evaluate whether a going concern uncertainty exists
5. **Fraud detection**: While not the primary purpose, audit procedures are designed to detect material misstatement due to fraud

---

### Going Concern Issues Specific to Contractors

Management (ASC 205-40) and the auditor evaluate going concern for one year from the date the statements are issued or, for private companies, available to be issued. Construction-specific indicators:

- **Loss of bonding**: Inability to obtain bonds for new work
- **Large project losses**: Especially if the contractor has thin equity
- **Cash flow deficiency**: Under-billings consuming cash, slow collections on retention
- **Debt covenant violations**: Breaching working capital or net worth covenants
- **Key customer loss**: Especially if one customer represents a significant portion of revenue
- **Litigation**: Large pending claims or lawsuits
- **Regulatory issues**: License suspension or debarment

---

### Common Audit Adjustments in Construction

| Adjustment | Description |
|------------|-------------|
| Cost estimate revisions | Auditor determines that estimated costs to complete are understated (increases costs, reduces profit) |
| Change order treatment | Unapproved change orders included in revenue must be constrained or removed |
| Uninstalled materials | Significant materials that meet the ASC 606-10-55-21 conditions are removed from % complete; materials the customer does not yet control go to inventory |
| Retention classification | Reclassification from current to non-current |
| Loss contract recognition | Identification of loss contracts not recognized by management |
| JV accounting method | Correction of JV accounting method (equity vs. proportionate consolidation) |
| Revenue over-recognition | Revenue recognized on contracts that do not yet meet ASC 606 Step 1 criteria |
| Warranty accrual | Adjusting warranty accruals based on historical claims data |

---

### Analytical Procedures for Construction Entities

Auditors and reviewers use these analytical procedures specific to construction:

1. **Gross profit margin by project**: Compare margins to bid estimates; investigate significant deviations
2. **Fade analysis**: Track changes in estimated total profit from period to period
3. **Under-billing/over-billing trends**: Compare to prior periods and to contract terms
4. **Revenue per employee**: Assess reasonableness of reported revenue
5. **Backlog analysis**: Compare remaining performance obligations to capacity
6. **Days in receivables**: Including retention receivables separately
7. **Cost type analysis**: Compare cost categories (labor, materials, subcontractors) to estimates and prior periods

> **Exam Alert**: The exam may ask which analytical procedures are most relevant for construction entities. Fade analysis and gross profit margin by project are the most construction-specific.

---

## 7. Key Journal Entries

### Revenue Recognition Under Cost-to-Cost Method

**Recording costs incurred**:
```
Dr. Construction in Progress (CIP) / Cost of Revenue    XXX
    Cr. Accounts Payable / Cash / Accrued Liabilities        XXX
```

**Recording billings**:
```
Dr. Accounts Receivable                                  XXX
    Cr. Billings on Construction Contracts                   XXX
```

**Recognizing revenue (at period-end)**:
```
Dr. Cost of Construction Revenue                         XXX
Dr. Construction in Progress (gross profit)              XXX
    Cr. Revenue from Construction Contracts                  XXX
```

*Note: Some entities use a single CIP account that accumulates costs and recognized profit, netted against billings to produce the over/under billing balance. Others use separate accounts. Both approaches produce the same financial statement result.*

---

### Over-Billing and Under-Billing Entries

**Under-billing** (earned revenue exceeds billings): The CIP account balance exceeds the Billings account balance. The net difference is presented as a current asset.

```
CIP balance (costs + recognized profit):    $500,000
Billings balance:                           $400,000
Under-billing (asset):                      $100,000

Balance sheet presentation:
    Costs and estimated earnings in excess of billings: $100,000 (current asset)
```

**Over-billing** (billings exceed earned revenue): The Billings account balance exceeds the CIP account balance. The net difference is presented as a current liability.

```
CIP balance (costs + recognized profit):    $300,000
Billings balance:                           $450,000
Over-billing (liability):                   $150,000

Balance sheet presentation:
    Billings in excess of costs and estimated earnings: $150,000 (current liability)
```

---

### Loss Contract Entry

When a loss is identified on a contract:

**If the project is under-billed**:
```
Dr. Loss on Construction Contracts                       XXX
    Cr. Construction in Progress (CIP)                       XXX
    (Reduces the CIP balance; may flip from under-billing to over-billing)
```

**If the project is already over-billed and the loss provision creates additional liability**:
```
Dr. Loss on Construction Contracts                       XXX
    Cr. Provision for Loss on Uncompleted Contracts          XXX
    (Current liability, often shown with over-billings)
```

**Example Entry** (using the loss contract from Example 3 above):
```
To recognize the $800,000 estimated loss and reverse $400,000 of prior profit:

Dr. Loss on Construction Contracts              1,200,000
    Cr. Construction in Progress                    1,200,000
```

This $1,200,000 charge represents: reversal of $400,000 previously recognized profit + $800,000 total estimated loss.

*This single entry shows the net effect on income and CIP. In practice the contractor records revenue and cost of revenue at 51.72% complete as usual, then books only the remaining $386,207 as a separate provision (an added contract cost and a current liability). Do not book an $800,000 provision on top of the $413,793 loss already in the revenue calculation. Either way the balance sheet shows a net liability of $600,000.*

---

### Retention Entries

**When billing with retention**:
```
Progress billing: $100,000 with 10% retention

Dr. Accounts Receivable                      90,000
Dr. Retention Receivable                     10,000
    Cr. Billings on Construction Contracts       100,000
```

*For the balance sheet, retention that is still conditional on completion or acceptance is reclassified into that contract's net contract asset or liability.*

**When retention is collected at project completion**:
```
Dr. Cash                                     10,000
    Cr. Retention Receivable                     10,000
```

**Subcontractor retention held**:
```
Dr. Subcontractor Cost (CIP)                 50,000
    Cr. Accounts Payable - Subcontractor         45,000
    Cr. Retention Payable                         5,000
```

---

### Change Order Entries

**Approved change order with agreed pricing** (increases contract price by $200,000 and estimated costs by $150,000):
```
No separate journal entry for the change order itself.
The transaction price is updated to include the $200,000.
The estimated total costs are updated to include the $150,000.
The next WIP calculation automatically reflects the new amounts.

The cumulative catch-up effect flows through the normal revenue entry:
Dr. Cost of Construction Revenue             XXX
Dr. Construction in Progress (profit)        XXX
    Cr. Revenue from Construction Contracts      XXX
(Revenue amount reflects the updated transaction price and % complete)
```

**Unapproved change order where costs are incurred but revenue is constrained**:
```
Record the costs as incurred (increases CIP):
Dr. Construction in Progress                 XXX
    Cr. Accounts Payable / Cash                  XXX

Revenue impact depends on constraint assessment:
- If fully constrained: costs increase denominator and numerator of % complete,
  but transaction price stays the same. This REDUCES gross profit.
- If partially constrained: include some portion in transaction price.
```

---

### Joint Venture Entries

**Equity method** (incorporated JV):
```
Initial investment:
Dr. Investment in Joint Venture              XXX
    Cr. Cash                                     XXX

Share of JV income:
Dr. Investment in Joint Venture              XXX
    Cr. Equity in Earnings of Joint Venture      XXX

Distribution received:
Dr. Cash                                     XXX
    Cr. Investment in Joint Venture              XXX
```

**Proportionate consolidation** (unincorporated JV, 50% interest):
```
Record 50% of all JV transactions on the venturer's books:

Dr. Cash (50% of JV cash)                   XXX
Dr. Receivables (50%)                        XXX
Dr. CIP (50%)                               XXX
Dr. Cost of Revenue (50%)                    XXX
    Cr. Payables (50%)                           XXX
    Cr. Billings (50%)                           XXX
    Cr. Revenue (50%)                            XXX
    Cr. Venturer's equity in the JV              XXX
```

---

## Practice Questions

### Question 1: Basic WIP Calculation

A contractor has the following information for Project Alpha:
- Contract price: $8,000,000
- Costs incurred to date: $4,200,000
- Estimated total costs: $7,000,000
- Billings to date: $4,800,000

What is the amount of under-billing or over-billing, and how is it classified?

<details>
<summary>Answer</summary>

**Step 1**: % Complete = $4,200,000 / $7,000,000 = **60%**

**Step 2**: Earned Revenue = 60% x $8,000,000 = **$4,800,000**

**Step 3**: Over/Under Billing = Billings ($4,800,000) - Earned Revenue ($4,800,000) = **$0**

**Answer**: The contract is neither over-billed nor under-billed. Billings exactly equal earned revenue. This is unusual in practice but mathematically possible. No contract asset or liability is reported for this contract.

**Gross Profit to Date**: $4,800,000 - $4,200,000 = $600,000

**Check**: Total expected profit = $8,000,000 - $7,000,000 = $1,000,000. At 60% complete, 60% x $1,000,000 = $600,000.
</details>

---

### Question 2: Loss Contract Recognition

A contractor is 30% complete on a $3,000,000 contract. Total estimated costs are revised from $2,700,000 to $3,400,000. In prior periods, $30,000 of gross profit was recognized. How much loss should be recognized in the current period?

<details>
<summary>Answer</summary>

**Step 1**: Determine total estimated loss
- Contract price: $3,000,000
- Total estimated costs: $3,400,000
- Estimated loss: $3,400,000 - $3,000,000 = **$400,000**

**Step 2**: The FULL loss of $400,000 must be recognized immediately.

**Step 3**: Determine current period charge
- Total cumulative loss to recognize: ($400,000)
- Previously recognized profit: $30,000
- Current period charge: ($400,000) - $30,000 = **($430,000)**

**Answer**: The contractor must recognize a **$430,000 loss** in the current period. This consists of the $30,000 reversal of prior profit plus the $400,000 total estimated loss.

**Key Principle**: On a loss contract, the ENTIRE estimated loss is recognized immediately, regardless of % complete. Plus any previously recognized profit must be reversed.
</details>

---

### Question 3: Contract Modification Treatment

A contractor is building a warehouse under a $5,000,000 contract. The owner requests an addition to the warehouse, increasing the contract price by $800,000 and estimated costs by $600,000. The addition is integrated into the existing building. How should this modification be treated?

<details>
<summary>Answer</summary>

**Answer**: **Cumulative catch-up treatment**.

The modification does NOT add distinct goods or services -- the addition is integrated into the existing warehouse (single performance obligation). Therefore, the modification is accounted for as an adjustment to the existing contract:

1. Transaction price increases to $5,800,000
2. Estimated total costs increase by $600,000
3. The measure of progress (% complete) is recalculated using the updated numbers
4. A cumulative catch-up adjustment is recognized in the current period

This is NOT treated as a separate contract because the addition is not distinct within the context of the contract (it's integrated into the combined output).
</details>

---

### Question 4: Over-Billing vs. Under-Billing Classification

A contractor has the following two active projects:

| | Project A | Project B |
|---|---|---|
| Earned Revenue | $2,000,000 | $1,500,000 |
| Billings to Date | $2,300,000 | $1,200,000 |

How should these be presented on the balance sheet?

<details>
<summary>Answer</summary>

**Project A**: Billings ($2,300,000) > Earned Revenue ($2,000,000)
- Over-billed by $300,000
- Classified as a **current liability** ("Billings in excess of costs and estimated earnings")

**Project B**: Earned Revenue ($1,500,000) > Billings ($1,200,000)
- Under-billed by $300,000
- Classified as a **current asset** ("Costs and estimated earnings in excess of billings")

**Balance Sheet Presentation**:
- Current Assets: Costs in excess of billings: **$300,000** (Project B only)
- Current Liabilities: Billings in excess of costs: **$300,000** (Project A only)

**Critical Point**: These are NOT netted to zero even though they happen to be equal amounts. Each contract is assessed individually, and over-billed contracts and under-billed contracts are aggregated separately.
</details>

---

### Question 5: Uninstalled Materials Impact

A contractor has the following on a $12,000,000 project:
- Costs incurred to date: $5,000,000 (includes $1,500,000 of uninstalled materials)
- Estimated total costs: $9,000,000

What is the % complete with and without the uninstalled materials adjustment?

<details>
<summary>Answer</summary>

**Without adjustment** (materials included):
- % Complete = $5,000,000 / $9,000,000 = **55.6%**
- Earned Revenue = 55.6% x $12,000,000 = **$6,666,667**

**With adjustment** (assuming the four conditions in ASC 606-10-55-21 are met): remove the materials from the numerator, the denominator, AND the transaction price, then recognize revenue equal to their cost.
- Adjusted costs incurred = $5,000,000 - $1,500,000 = $3,500,000
- Adjusted estimated total costs = $9,000,000 - $1,500,000 = $7,500,000
- % Complete = $3,500,000 / $7,500,000 = **46.7%**
- Revenue from progress = 46.67% x ($12,000,000 - $1,500,000) = 46.67% x $10,500,000 = **$4,900,000**
- Revenue from materials (at cost, zero profit) = **$1,500,000**
- Total earned revenue = **$6,400,000**

**Effect on profit to date**: $6,666,667 - $5,000,000 = $1,666,667 without the adjustment, vs. $6,400,000 - $5,000,000 = **$1,400,000** with it.

**Common trap**: Applying 46.7% to the full $12,000,000 price and then adding $1,500,000 (which gives $7,100,000) counts the materials' revenue twice.

**Simplified exam answer**: Without adjustment, % complete = 55.6%. With proper adjustment, % complete = 46.7%. The 8.9-point difference shows why the adjustment matters -- it prevents premature profit recognition.
</details>

---

### Question 6: Variable Consideration -- Unapproved Change Order

A contractor incurs $150,000 of costs on an unapproved change order. The contractor expects the change order to be approved for $200,000 but cannot demonstrate that a significant reversal of revenue is improbable. How much should be included in the transaction price?

<details>
<summary>Answer</summary>

**Answer**: **$0** should be included in the transaction price.

Under ASC 606, variable consideration (including unapproved change orders) is included in the transaction price only to the extent that it is **probable that a significant reversal of cumulative revenue recognized will NOT occur**. Since the contractor cannot demonstrate this, the full amount is constrained.

**Impact**:
- The $150,000 of costs ARE included in costs incurred (numerator) and estimated total costs (denominator) for the % complete calculation
- But the transaction price does NOT increase
- This REDUCES the estimated gross profit on the contract
- When the change order is eventually approved, the transaction price is updated and a cumulative catch-up adjustment is recognized

**If the contractor COULD demonstrate** that at least the cost recovery ($150,000) is probable with no significant reversal risk, then $150,000 could be included in the transaction price (recognizing zero margin on the change order until pricing is resolved).
</details>

---

### Question 7: Joint Venture Accounting

A contractor has a 40% interest in an incorporated joint venture (a corporation). The JV reports $10,000,000 in revenue and $2,000,000 in net income for the year. How does the contractor report this on its financial statements?

<details>
<summary>Answer</summary>

**Answer**: The contractor uses the **equity method** because this is a corporation where the contractor does not have a controlling interest but has significant influence (40%).

**Financial Statement Impact**:

*Balance Sheet*:
- Investment in Joint Venture increases by: 40% x $2,000,000 = **$800,000**

*Income Statement*:
- Equity in Earnings of Joint Venture: **$800,000** (single line item)

**Revenue is NOT grossed up**. The contractor does NOT report $4,000,000 (40% x $10M) in revenue. Only the $800,000 equity pickup appears on the income statement.

**If this were an unincorporated JV** (partnership/undivided interest), proportionate consolidation would apply:
- Revenue: 40% x $10,000,000 = $4,000,000 (included in contractor's revenue)
- All assets, liabilities, and expenses at 40%
- Much higher reported revenue and total assets

**Exam Tip**: The entity structure determines the method. Check control first (control = consolidate). Without control: corporation = equity method; unincorporated construction JV = proportionate consolidation is allowed. An LLC can fall on either side, depending on whether it keeps partnership-style capital accounts for each member.
</details>

---

### Question 8: ASC 842 Lease Classification

A contractor enters a 5-year lease for a crane. The crane has an estimated useful life of 15 years. The present value of lease payments is $400,000 and the crane's fair value is $900,000. There is no transfer of ownership or purchase option. Is this an operating or finance lease?

<details>
<summary>Answer</summary>

**Apply the five criteria for finance lease classification**:

1. Ownership transfers at lease end? **No**
2. Purchase option reasonably certain to exercise? **No**
3. Lease term is a major part of economic life? 5/15 = 33%. A "major part" is generally interpreted as 75% or more. **No**.
4. Present value of payments is substantially all of fair value? $400,000 / $900,000 = 44%. "Substantially all" is generally 90% or more. **No**.
5. Specialized asset with no alternative use to lessor? A crane has general utility. **No**.

**Answer**: This is an **operating lease**.

**Balance Sheet Impact**: The contractor recognizes a right-of-use asset and a lease liability (both on the balance sheet). However, the income statement shows a single straight-line lease expense, and the pattern is different from a finance lease.

**If the lease term were 12 years** (80% of useful life), criterion 3 would be met, and it would be a finance lease.
</details>

---

### Question 9: Multi-Year WIP with Estimate Change

A contractor has the following data for a $15,000,000 contract:

| | Year 1 | Year 2 |
|---|---|---|
| Costs incurred to date | $3,000,000 | $8,400,000 |
| Estimated total costs | $12,000,000 | $13,000,000 |
| Billings to date | $3,500,000 | $9,000,000 |

Calculate earned revenue, gross profit, and over/under billing for each year.

<details>
<summary>Answer</summary>

**Year 1**:
```
% Complete = $3,000,000 / $12,000,000 = 25%
Earned Revenue = 25% x $15,000,000 = $3,750,000
Gross Profit = $3,750,000 - $3,000,000 = $750,000
Under-billing = $3,750,000 - $3,500,000 = $250,000 (asset)

Expected total profit = $15,000,000 - $12,000,000 = $3,000,000
Check: 25% x $3,000,000 = $750,000 ✓
```

**Year 2** (note: estimated total costs increased from $12M to $13M):
```
% Complete = $8,400,000 / $13,000,000 = 64.6%
Earned Revenue to Date = 64.6% x $15,000,000 = $9,692,308
Year 2 Revenue = $9,692,308 - $3,750,000 = $5,942,308

Gross Profit to Date = $9,692,308 - $8,400,000 = $1,292,308
Year 2 Gross Profit = $1,292,308 - $750,000 = $542,308

Under-billing = $9,692,308 - $9,000,000 = $692,308 (asset)
```

**Fade Analysis**:
```
Year 1 estimated total profit: $15,000,000 - $12,000,000 = $3,000,000
Year 2 estimated total profit: $15,000,000 - $13,000,000 = $2,000,000
Fade: $3,000,000 - $2,000,000 = $1,000,000 unfavorable (profit deterioration)
```

**Key Observation**: Even though the project is still profitable ($2M expected profit), the estimate deteriorated by $1M. This is significant fade that sureties and auditors would investigate. The $1M cost increase flowed through the cumulative catch-up method -- Year 2 gross profit is lower than it would have been without the estimate change.
</details>

---

### Question 10: Performance Obligation Identification

A contractor enters into a design-build contract for $20,000,000. The design phase is $3,000,000 and will be completed before construction begins. The customer could take the completed design to another contractor. How many performance obligations exist?

<details>
<summary>Answer</summary>

**Analysis**:

**Is the design capable of being distinct?** Yes -- the customer can benefit from the design on its own (use it with another contractor).

**Is the design distinct within the context of the contract?** Apply the three tests:

1. **Integration**: Does the contractor provide a significant integration service combining design and construction? In a typical design-build, the design is tailored to the construction approach. However, the facts state the customer COULD take the design elsewhere, suggesting limited integration.

2. **Modification/customization**: Does the design significantly modify the construction or vice versa? The design informs the construction, but each could stand alone.

3. **Interdependence**: Are design and construction highly interdependent? The design is completed BEFORE construction begins and could be used independently.

**Answer**: **Two performance obligations** -- design and construction.

The design is distinct because the customer can benefit from it independently (take it to another contractor) and it is separately identifiable within the contract (completed before construction, not highly interdependent).

**Revenue Recognition**:
- Design ($3,000,000): Recognized over time as design services are performed (likely output method based on milestones or input method based on hours)
- Construction ($17,000,000): Recognized over time using cost-to-cost method
- (This assumes the stated prices equal relative standalone selling prices. If not, reallocate the $20,000,000.)

**Contrast**: If the design could NOT be used by another contractor (proprietary to the contractor's methods), the design and construction would likely be a single performance obligation. Many real design-build contracts reach that conclusion because the contractor integrates design and construction into one output, so read the facts closely.
</details>

---

### Question 11: CECL Impact on Retention

A contractor has $2,000,000 in retention receivables that will be collected over the next 1-3 years. Historical loss data shows a 2% loss rate on retention. Current economic conditions suggest a higher risk of owner defaults. The contractor estimates a 3.5% expected loss rate. What allowance for credit losses is needed (assume no existing allowance)?

<details>
<summary>Answer</summary>

**Calculation**:
```
Retention receivable balance: $2,000,000
Expected credit loss rate: 3.5%
CECL provision: $2,000,000 x 3.5% = $70,000
```

**Journal Entry**:
```
Dr. Credit Loss Expense (Bad Debt Expense)       70,000
    Cr. Allowance for Credit Losses                  70,000
```

**Key Points**:
- Under CECL, the provision is based on **expected losses over the life of the receivable**, not just incurred losses
- The 3.5% rate incorporates historical experience (2%) PLUS adjustment for current conditions and reasonable forecasts
- Retention has a longer collection period than regular receivables, so the expected loss rate is typically higher
- The ASU 2025-05 expedient (no forecast of future conditions) covers only **current** receivables and contract assets, so it does not apply to the portion of this retention that is long-term
- The allowance is reported as a contra-asset, reducing the net retention receivable to $1,930,000

**Answer**: The CECL provision is **$70,000**, reported as an allowance for credit losses against the retention receivable.
</details>

---

### Question 12: Gross vs. Net Revenue Reporting

A construction management firm has a CM-agency contract. The firm earns a 5% fee on a $20,000,000 project. The CM firm does NOT take title to materials, does NOT bear risk of loss on the work, and does NOT have pricing authority over subcontractors. How should revenue be reported?

<details>
<summary>Answer</summary>

**Analysis**: Apply the ASC 606 principal vs. agent indicators:

| Indicator | Assessment |
|-----------|-----------|
| Control before transfer | No -- CM does not control goods/services before they're transferred to the owner |
| Inventory risk | No -- CM does not take title to materials |
| Pricing discretion | No -- CM does not set prices for subcontractors |
| Primary responsibility | No -- CM arranges for others to perform; owner contracts directly with subs |

**Answer**: The CM firm is acting as an **agent** and should report revenue **net**.

**Revenue reported**: 5% x $20,000,000 = **$1,000,000** (the fee only)

**NOT**: $20,000,000 in revenue with $19,000,000 in costs.

**If the CM firm were acting as a principal** (CM-at-risk arrangement where the CM bears performance risk, has pricing authority, and controls the work), it would report $20,000,000 in revenue.

**Why it matters**: Net reporting shows a much smaller company (by revenue) than gross reporting. This affects bonding capacity, financial ratios, and comparability with peers.
</details>

---

### Question 13: Combining Contracts

A developer hires a contractor to build Phase 1 of a shopping center for $8,000,000 and Phase 2 for $6,000,000. The contracts are signed on the same day, and the pricing for Phase 2 was contingent on the contractor winning Phase 1. Should the contracts be combined?

<details>
<summary>Answer</summary>

**Analysis**: Apply the three criteria for combining contracts:

1. **Negotiated as a package with a single commercial objective?** Possible -- both phases of the same shopping center, signed same day.

2. **Amount of consideration in one contract depends on the price or performance of the other?** **YES** -- the problem states Phase 2 pricing was contingent on winning Phase 1. This criterion is MET.

3. **Goods/services are a single performance obligation?** Possible if the phases are integrated.

**Answer**: **Yes, combine the contracts.** Criterion 2 is clearly met (Phase 2 pricing depended on Phase 1). Only ONE criterion needs to be met to require combination.

**Implications**:
- Total transaction price: $14,000,000
- Next, identify performance obligations in the combined contract. If the two phases are one obligation, use combined costs, a single % complete, and one WIP line. If the phases are distinct, allocate the $14,000,000 by relative standalone selling price and measure each separately
- This prevents profit manipulation between the two phases (e.g., loading profit into Phase 1 and underpricing Phase 2)
</details>

---

### Question 14: Fade Calculation and Significance

A contractor shows the following for Project Delta:

| | Year 1 Estimate | Year 2 Estimate |
|---|---|---|
| Contract price | $10,000,000 | $10,500,000 (approved change order) |
| Estimated total costs | $8,500,000 | $9,200,000 |

Calculate the fade and explain its significance.

<details>
<summary>Answer</summary>

**Fade Calculation**:
```
Year 1 estimated total profit: $10,000,000 - $8,500,000 = $1,500,000
Year 2 estimated total profit: $10,500,000 - $9,200,000 = $1,300,000

Fade = $1,500,000 - $1,300,000 = $200,000 unfavorable (profit deterioration)
Fade % = $200,000 / $1,500,000 = 13.3%
```

**Significance**:
- Even though the contract price increased by $500,000 (change order), costs increased by $700,000 -- the cost increase exceeded the revenue increase
- The 13.3% deterioration in expected profit signals potential estimating issues or project management problems
- A surety would flag this and want an explanation: Were the original estimates too aggressive? Did unforeseen conditions arise? Is the cost increase trend continuing?
- If this pattern repeats across multiple projects, it suggests systematic under-estimating of costs at the bid stage

**Answer**: Fade of **$200,000 unfavorable** (13.3% deterioration in expected profit). This is a meaningful fade that warrants investigation by auditors and sureties.
</details>

---

### Question 15: Comprehensive Multi-Step Problem

A contractor has the following data at December 31, Year 2:

| Item | Amount |
|------|--------|
| Contract price | $20,000,000 |
| Approved change order (agreed pricing) | $2,000,000 |
| Unapproved change order (fully constrained) | $500,000 |
| Costs incurred to date | $13,200,000 |
| Estimated costs to complete | $6,800,000 |
| Billings to date | $14,000,000 |
| Year 1 recognized revenue | $6,600,000 |
| Year 1 recognized gross profit | $600,000 |

Calculate: (a) Transaction price, (b) % Complete, (c) Earned revenue to date, (d) Year 2 revenue, (e) Gross profit to date, (f) Year 2 gross profit, (g) Over/under billing, (h) Is this a loss contract?

<details>
<summary>Answer</summary>

**(a) Transaction Price**:
```
Original contract:           $20,000,000
Approved change order:       + $2,000,000
Unapproved (constrained):   + $0 (fully constrained)
Transaction price:           $22,000,000
```

**(b) % Complete**:
```
Total estimated costs = Costs to date + Estimated costs to complete
                      = $13,200,000 + $6,800,000 = $20,000,000

% Complete = $13,200,000 / $20,000,000 = 66%
```

**(c) Earned Revenue to Date**:
```
Earned Revenue = 66% x $22,000,000 = $14,520,000
```

**(d) Year 2 Revenue**:
```
Year 2 Revenue = $14,520,000 - $6,600,000 = $7,920,000
```

**(e) Gross Profit to Date**:
```
Gross Profit = $14,520,000 - $13,200,000 = $1,320,000

Check: Total expected profit = $22,000,000 - $20,000,000 = $2,000,000
       66% x $2,000,000 = $1,320,000 ✓
```

**(f) Year 2 Gross Profit**:
```
Year 2 Gross Profit = $1,320,000 - $600,000 = $720,000
```

**(g) Over/Under Billing**:
```
Billings to date:       $14,000,000
Earned revenue to date: $14,520,000
Under-billed:           $520,000 (current asset)
```

**(h) Loss Contract?**:
```
Transaction price:       $22,000,000
Total estimated costs:   $20,000,000
Expected profit:         $2,000,000

No -- this is NOT a loss contract. The project is profitable.
```

**Additional Observations**:
- The unapproved change order of $500,000 is fully constrained and excluded from the transaction price. If approved, a cumulative catch-up adjustment would increase revenue in the period of approval.
- The under-billing of $520,000 means the contractor has earned more than billed -- this strains cash flow.
- Fade analysis: The margin recognized in Year 1 was $600,000 / $6,600,000 = 9.09%, and the margin to date is $1,320,000 / $14,520,000 = 9.09%, so there is no **margin** fade. Dollar fade can't be computed without Year 1's estimates of price and total cost. Also, the unapproved change order costs (if any are in the $13.2M) would represent an economic loss that is not yet reflected in revenue.
</details>

---

## Quick Reference: Domain 2 Study Checklist

Use this checklist to track your mastery of each topic:

- [ ] I can list the 5 steps of ASC 606 from memory
- [ ] I can calculate % complete, earned revenue, and gross profit using cost-to-cost
- [ ] I can determine over-billings vs. under-billings and know the balance sheet classification
- [ ] I can recognize and calculate a loss contract (full loss immediately)
- [ ] I understand variable consideration and the constraint concept
- [ ] I know the three contract modification treatments and when each applies
- [ ] I can explain why uninstalled materials distort % complete
- [ ] I understand combining vs. segmenting contracts
- [ ] I know how WIP affects bonding capacity
- [ ] I can identify WIP manipulation red flags
- [ ] I understand the equity method vs. proportionate consolidation for JVs
- [ ] I know the five criteria for finance lease classification (ASC 842)
- [ ] I understand CECL's impact on retention receivables
- [ ] I know the difference between compilation, review, and audit
- [ ] I can prepare basic journal entries for revenue recognition, retention, and loss contracts
- [ ] I can calculate fade and explain its significance
- [ ] I understand principal vs. agent (gross vs. net) revenue reporting
- [ ] I know assurance-type vs. service-type warranty treatment
- [ ] I understand going concern indicators specific to contractors

---

## Key Formulas at a Glance

```
% Complete = Costs Incurred to Date / Total Estimated Costs at Completion

Earned Revenue = % Complete x Transaction Price

Gross Profit to Date = Earned Revenue to Date - Costs Incurred to Date

Current Period Revenue = Earned Revenue to Date - Prior Periods Revenue

Over/Under Billing = Billings to Date - Earned Revenue to Date
    Positive = Over-billed (liability)
    Negative = Under-billed (asset)

Estimated Total Profit = Transaction Price - Total Estimated Costs

Loss Contract Loss = Total Estimated Costs - Transaction Price
    (Recognize FULL amount immediately)
Loss Provision (liability) = Total Loss x (1 - % Complete)

Fade = Prior Period Estimated Profit - Current Period Estimated Profit
    Positive = Unfavorable (profit deteriorated)
    Negative = Favorable (profit improved)
```

---

*Last Updated: December 2026. Reflects ASC 606, ASC 842, ASC 326 (CECL), and current GAAP guidance.*
