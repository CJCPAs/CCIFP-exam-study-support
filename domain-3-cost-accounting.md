# Domain 3: Cost Accounting & Budgeting

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

> **The bridge between estimating and financial reporting.** Domain 3 tests your ability to track costs at the job level, allocate overhead fairly, evaluate equipment decisions, and use variance analysis to predict project outcomes. If Domain 2 is about *reporting* construction financials, Domain 3 is about *generating* the data that makes those reports meaningful.

**Exam weight**: This guide supports mainly the official **Budgeting and Planning** domain (**14%**, about 28 of 200 questions). Job costing and estimates at completion also feed **Accounting and Reporting (23%)** and **Income Recognition (21%)** ([exam content](https://ccifp.cfma.org/examcontent)). "Domain 3" is this repo's module number, not an official domain number.

**Key relationships**: Domain 3 feeds directly into Domain 2 (WIP schedules rely on accurate job costs) and Domain 5 (internal controls over cost reporting). Expect cross-domain questions.

---

## Table of Contents

1. [Job Costing Systems](#1-job-costing-systems)
2. [Cost Allocation Methods](#2-cost-allocation-methods)
3. [Equipment Costing](#3-equipment-costing)
4. [Estimating Fundamentals](#4-estimating-fundamentals)
5. [Budget Variance Analysis](#5-budget-variance-analysis)
6. [Earned Value Management (EVM)](#6-earned-value-management-evm)
7. [Overhead Allocation](#7-overhead-allocation)
8. [Change Order Management](#8-change-order-management)
9. [Practice Questions](#9-practice-questions)

---

## 1. Job Costing Systems

### Plain English Explanation

Construction accounting is **job costing**, not process costing. Every dollar of cost is traced to a specific project (job), and within that project, to a specific cost code that tells you *what* the money was spent on. Think of it as a three-dimensional tracking system: **which job**, **which phase of work**, and **which type of cost**.

A typical job cost structure looks like this:

```
Job Number: 2024-015 (Riverside Office Building)
├── Phase 03: Concrete
│   ├── Cost Type 1: Labor          $42,000
│   ├── Cost Type 2: Materials      $68,500
│   ├── Cost Type 3: Subcontractor  $0
│   ├── Cost Type 4: Equipment      $12,300
│   └── Cost Type 5: Other          $1,200
├── Phase 04: Masonry
│   ├── Cost Type 1: Labor          $18,000
│   └── ...
└── Phase 26: Electrical
    ├── Cost Type 3: Subcontractor  $245,000
    └── ...
```

### Cost Code Systems and Chart of Accounts

Construction companies use **cost code systems** to organize costs consistently across all projects. The most widely used standard is the **CSI MasterFormat** (Construction Specifications Institute), which divides work into numbered divisions:

| Division | Description | Example Cost Codes |
|----------|-------------|-------------------|
| 03 | Concrete | 03-100 Formwork, 03-200 Rebar, 03-300 Cast-in-Place |
| 04 | Masonry | 04-200 Unit Masonry |
| 05 | Metals | 05-100 Structural Steel |
| 09 | Finishes | 09-200 Plaster, 09-600 Flooring |
| 22 | Plumbing | 22-100 Piping, 22-400 Fixtures |
| 23 | HVAC | 23-300 Ductwork, 23-700 Air handling units |
| 26 | Electrical | 26-050 Wiring, 26-240 Switchgear |

*Since 2004 MasterFormat has used about 50 divisions and six-digit section numbers. Many contractors still use shortened codes like these, or the older 16-division numbering (15 = Mechanical, 16 = Electrical), so recognize both.*

The **chart of accounts** for a construction company bridges the job cost system to the general ledger. A typical construction GL has:

- **Revenue accounts** by contract type (fixed-price, T&M, cost-plus)
- **Direct cost accounts** by cost type (labor, materials, subs, equipment, other)
- **Indirect cost accounts** (field overhead, home office overhead)
- **Equipment accounts** (owned equipment pool, rental expense)

### Direct Costs vs. Indirect Costs

**Direct costs** are traceable to a specific job:

| Cost Type | Description | Examples |
|-----------|-------------|----------|
| **Labor** | Workers on the job site | Carpenters, laborers, operators (wages + burden) |
| **Materials** | Physical items incorporated into the project | Concrete, rebar, lumber, pipe, wire |
| **Subcontractor** | Work performed by subs under contract | Electrical sub, plumbing sub, roofing sub |
| **Equipment** | Equipment used on the specific job | Crane rental, excavator charges, concrete pump |
| **Other Direct** | Miscellaneous job-specific costs | Permits, testing, temporary utilities, bonds |

**Indirect costs** support the work but are not tied to a specific work item. Field overhead can usually be traced to a job; home office overhead cannot:

| Category | Examples |
|----------|----------|
| **Field (job) overhead** | Superintendent, job trailer, temporary fencing, site cleanup. When dedicated to one job, charge it directly to that job; allocate it only when shared among jobs |
| **Home office overhead** | Rent, accounting staff, executive salaries, insurance, IT |

### Committed Costs vs. Actual Costs vs. Projected Final Costs

This is a critical distinction for job cost reporting:

| Term | Definition | Example |
|------|------------|---------|
| **Committed costs** | Obligations via POs and subcontracts, not yet billed/paid | Signed sub contract for $500K; $200K billed so far. Total commitment = $500K; remaining (unbilled) commitment = $300K |
| **Actual costs** | Costs incurred and recorded in the accounting system | Invoices posted, payroll charged, materials received |
| **Projected final cost** | Estimate of total cost at job completion | Actual to date + remaining committed + estimate to complete uncommitted work |

**Projected final cost** is the number that drives the WIP schedule (Domain 2). It equals:

```
Projected Final Cost = Costs to Date + Committed (Unbilled) + Estimate to Complete (Uncommitted)
```

### Real-Time Job Cost Reporting

Modern construction accounting systems provide real-time (or near-real-time) job cost reports showing:

- **Cost to date** by cost code vs. budget
- **Committed costs** (open POs and subcontracts)
- **Projected cost at completion** vs. original estimate
- **Percent complete** (cost method)
- **Productivity rates** (units installed per hour)

> **Why This Matters**: A project manager who reviews job costs monthly instead of weekly can miss a $50,000 overrun in concrete labor that, caught early, could have been corrected by reassigning crew. Job cost reports are the early warning system of construction finance.

> **Exam Alert**: The exam tests whether you understand the *flow* of cost data: estimate to budget to actual to projected final cost. Know the difference between committed and actual costs -- a common trap is treating committed costs as if they are already recorded expenses. They are not on the income statement until the work is performed (even if the sub has not billed yet, in which case accrue the cost), but they ARE used in projections.

---

## 2. Cost Allocation Methods

### Plain English Explanation

Some costs clearly belong to one job (the rebar delivered to Job 2024-015). Other costs benefit multiple jobs or the company as a whole (the superintendent who oversees three jobs, the home office rent). **Cost allocation** is the process of distributing those shared costs to the jobs that benefit from them.

### Direct vs. Indirect Cost Identification

The first step is classification:

- **Direct costs**: Identifiable to a specific job. Charge them directly. No allocation needed.
- **Indirect costs**: Benefit multiple jobs or the company as a whole. Must be allocated using a reasonable base.

### Allocation Bases

The allocation base is the measure used to distribute indirect costs. Common bases include:

| Allocation Base | Formula | Best Used When |
|----------------|---------|----------------|
| **Labor hours** | Job labor hours / Total labor hours | Jobs are labor-intensive and labor drives overhead |
| **Labor dollars** | Job labor $ / Total labor $ | Similar to hours but accounts for wage rate differences |
| **Direct costs** | Job direct costs / Total direct costs | Overhead relates to overall job activity |
| **Revenue** | Job revenue / Total revenue | Overhead relates to contract value (less common) |
| **Square footage** | Job sq ft / Total sq ft | Facility-related costs for similar project types |

### Example: Home Office Overhead Allocation

A contractor has $1,200,000 in annual home office overhead and three active jobs:

| Job | Direct Costs | Labor Hours | Revenue |
|-----|-------------|-------------|---------|
| A | $3,000,000 | 40,000 | $3,600,000 |
| B | $5,000,000 | 50,000 | $6,000,000 |
| C | $2,000,000 | 10,000 | $2,400,000 |
| **Total** | **$10,000,000** | **100,000** | **$12,000,000** |

**Allocation using direct costs as base**:

- Job A: $1,200,000 x ($3M / $10M) = **$360,000**
- Job B: $1,200,000 x ($5M / $10M) = **$600,000**
- Job C: $1,200,000 x ($2M / $10M) = **$240,000**

**Allocation using labor hours as base**:

- Job A: $1,200,000 x (40,000 / 100,000) = **$480,000**
- Job B: $1,200,000 x (50,000 / 100,000) = **$600,000**
- Job C: $1,200,000 x (10,000 / 100,000) = **$120,000**

Notice how Job C receives $240,000 under direct costs but only $120,000 under labor hours. If Job C is a materials-heavy, low-labor project, the labor hours method may be more appropriate because Job C does not drive much home office overhead through supervision and payroll processing.

### Advantages and Disadvantages

| Method | Advantage | Disadvantage |
|--------|-----------|--------------|
| Labor hours | Intuitive; reflects supervision effort | Ignores capital-intensive jobs |
| Labor dollars | Accounts for wage differentials | Can distort if one job has premium pay |
| Direct costs | Simple; comprehensive | Large material POs can skew allocation |
| Revenue | Aligns with contract value | Revenue timing may not match cost incurrence |

### Consistency in Application

**Home office overhead is not a GAAP contract cost.** Allocating G&A to jobs is a management tool for pricing and bid analysis. For financial statements, general and administrative costs are expensed as incurred unless the contract explicitly lets the contractor charge them to the customer (ASC 340-40-25-8), so keep them out of the cost-to-cost calculation in the WIP schedule. G&A that the contract makes chargeable can be included, but only if it depicts progress on the work (ASC 606-10-55-21).

> **Exam Alert**: GAAP and sound management both require **consistency** in cost allocation methods. You cannot switch allocation bases period to period to make jobs look more profitable. Once a method is selected, it should be applied consistently unless there is a valid business reason to change, and any change should be disclosed. The exam may present a scenario where switching methods artificially improves a job's margin -- the correct answer is that this is improper.

> **Why This Matters**: Overhead allocation directly impacts job profitability, which drives bonuses, bid strategy, and management decisions. A contractor who allocates overhead poorly may think Job A is profitable when it is actually losing money, and underbid future similar work.

---

## 3. Equipment Costing

### Plain English Explanation

Construction equipment represents one of the largest capital investments a contractor makes. Equipment costing answers two questions: (1) What does it *really* cost to own and operate a piece of equipment? and (2) How should those costs be charged to jobs?

### Ownership Costs (Fixed Costs)

These costs are incurred whether the equipment is working or sitting idle:

| Cost Component | Description | Typical Calculation |
|----------------|-------------|-------------------|
| **Depreciation** | Loss in value over useful life | (Purchase Price - Salvage Value) / Useful Life |
| **Interest / Opportunity Cost** | Cost of capital tied up in the asset | Average Investment x Cost of Capital Rate |
| **Insurance** | Physical damage, liability | Annual premium |
| **Taxes** | Property/personal property tax | Assessed value x tax rate |
| **Storage** | Yard space when not deployed | Cost per square foot of yard |

**Average Investment** (for interest calculation):

```
Average Investment = (Purchase Price x (n+1)) / (2n)

Where n = useful life in years
```

For a $500,000 excavator with 5-year life:

```
Average Investment = ($500,000 x 6) / (2 x 5) = $300,000
Interest Cost at 8% = $300,000 x 0.08 = $24,000/year
```

*This version of the formula ignores salvage value. The fuller version is [P(n+1) + S(n-1)] / 2n. With a $100,000 salvage value: ($500,000 x 6 + $100,000 x 4) / 10 = $340,000, or $27,200 of interest at 8%. Use the version the question gives you; the example below uses the simplified one.*

### Operating Costs (Variable Costs)

These costs are incurred only when the equipment is running:

| Cost Component | Description | Typical Basis |
|----------------|-------------|--------------|
| **Fuel** | Diesel, gasoline | Gallons/hour x price/gallon |
| **Maintenance & Repairs** | Scheduled and unscheduled | % of depreciation or historical cost/hour |
| **Tires** | Replacement cost amortized | Cost / expected hours |
| **Ground-engaging parts** | Bucket teeth, cutting edges | Cost / expected hours |
| **Operator** | Sometimes included in equipment rate | Hourly wage + burden |

### Calculating an Internal Rental Rate

The **internal rental rate** is the hourly (or monthly) charge a company applies to jobs for using company-owned equipment. The goal is to recover all ownership and operating costs.

**Example**: Calculate the internal hourly rate for a $500,000 excavator.

| Component | Annual Cost | Calculation |
|-----------|------------|-------------|
| Depreciation | $80,000 | ($500,000 - $100,000 salvage) / 5 years |
| Interest | $24,000 | $300,000 avg investment x 8% |
| Insurance | $6,000 | Annual premium |
| Taxes | $4,000 | Property tax |
| Storage | $2,000 | Yard allocation |
| **Total Ownership** | **$116,000** | |
| Fuel | $36,000 | 6 gal/hr x $3.00/gal x 2,000 hrs |
| Maintenance & Repairs | $40,000 | Historical average |
| Ground-engaging parts | $8,000 | Historical average |
| **Total Operating** | **$84,000** | |
| **Total Annual Cost** | **$200,000** | |
| **Available Hours** | **2,000** | (standard annual operating hours) |
| **Internal Rate** | **$100/hour** | $200,000 / 2,000 hours |

> **Why This Matters**: If the external rental market rate for a comparable excavator is $125/hour, the company saves $25/hour by owning. If the market rate is $90/hour, the company is overpaying itself -- it would be cheaper to sell the excavator and rent. This analysis drives own-vs-rent decisions.

### Own vs. Rent vs. Lease Decision Analysis

| Factor | Own | Rent | Lease |
|--------|-----|------|-------|
| **Utilization** | High (>60-70%) | Low or sporadic | Moderate, predictable |
| **Capital** | Large upfront investment | No capital outlay | Moderate (deposits) |
| **Maintenance** | Company responsible | Rental company responsible | Varies by lease type |
| **Tax benefit** | Depreciation + Sec. 179 | Deductible expense | Depends on lease classification |
| **Flexibility** | Low (stuck with asset) | High (return anytime) | Moderate (lease term) |
| **Risk of obsolescence** | High | None | Moderate |

**Decision rule**: If annual utilization exceeds ~60-70% of available hours, ownership is usually cheaper. Below that threshold, renting is typically more economical.

### Equipment Utilization Tracking

```
Utilization Rate = Actual Hours Used / Available Hours

Example: Excavator used 1,400 hours out of 2,000 available
Utilization Rate = 1,400 / 2,000 = 70%
```

### FHWA Equipment Cost Guidelines

The **Federal Highway Administration (FHWA)** publishes equipment cost guidelines used primarily on government contracts. Key points:

- Provides standardized hourly rates by equipment type
- Separates ownership and operating cost components
- Used as a benchmark for force account work and change order pricing
- Many state DOTs adopt FHWA rates or publish their own schedules

### Idle Equipment Costs

Equipment that sits idle still incurs ownership costs (depreciation, interest, insurance, taxes, storage). These costs are **not chargeable to any job** and become unabsorbed overhead -- a direct hit to company profitability.

```
Idle Cost = Ownership Cost per Hour x Idle Hours
Example: $58/hr ownership x 600 idle hours = $34,800 unrecovered cost
```

> **Exam Alert**: The exam loves equipment costing calculations. Know how to calculate an internal rental rate from ownership and operating components. Also know that idle equipment costs are real -- they do not disappear just because the machine is not working. A question may ask what happens to profitability when utilization drops: the answer is that the per-hour cost goes UP because fixed ownership costs are spread over fewer hours.

> **Common Mistake**: Forgetting to include opportunity cost of capital (interest on investment) when calculating ownership costs. The exam considers this a real cost even though it is not a cash outflow.

---

## 4. Estimating Fundamentals

### Plain English Explanation

Estimating is the process of predicting what a project will cost *before* it is built. The estimate becomes the budget, and the budget becomes the benchmark against which actual performance is measured. Everything in Domain 3 flows from the estimate.

### Types of Estimates

#### Unit Price Estimating

The most detailed and common method for bid work:

```
Cost = Quantity x Unit Price

Example: 500 cubic yards of concrete x $185/CY = $92,500
```

Each line item is broken into labor, material, equipment, and subcontractor components.

#### Lump Sum Estimating

A single fixed price for a defined scope of work. The contractor assumes all risk of cost overruns.

- Used for competitive bid projects
- Requires detailed quantity takeoff
- Profit/loss depends entirely on estimate accuracy

#### Cost-Plus Estimating

The owner pays actual costs plus a fee:

| Variation | Description | Risk Allocation |
|-----------|-------------|----------------|
| **Cost + Fixed Fee** | Owner pays all costs + agreed fixed fee | Owner bears cost risk |
| **Cost + Percentage** | Owner pays all costs + % markup on costs | Owner bears cost risk; contractor incentive to increase costs. **Prohibited on federal contracts** ([FAR Subpart 16.1](https://www.ecfr.gov/current/title-48/chapter-1/subchapter-C/part-16/subpart-16.1)) |
| **Guaranteed Maximum Price (GMP)** | Cost-plus with a ceiling; contractor absorbs overruns above GMP | Shared risk; savings often shared |

#### Time & Materials (T&M)

Used for undefined scope work:

```
T&M Price = (Labor Hours x Billing Rate) + (Materials x Markup) + Equipment Charges

Example:
  Carpenter: 40 hrs x $85/hr (loaded rate)     = $3,400
  Materials: $2,000 x 1.15 (15% markup)        = $2,300
  Equipment: Skid steer, 3 days x $350/day     = $1,050
  Total T&M billing:                            = $6,750
```

#### Conceptual / Parametric Estimating

Used in early project phases when detailed design is not available:

```
Parametric Cost = Parameter x Unit Cost

Examples:
  Office building: 50,000 SF x $225/SF = $11,250,000
  Hospital: 80,000 SF x $450/SF = $36,000,000
  Parking garage: 200 spaces x $35,000/space = $7,000,000
```

Accuracy range: +/- 15-30% (less precise than detailed estimates).

### Quantity Takeoff Process

**Quantity takeoff** is the process of measuring quantities of work from drawings and specifications:

1. **Review drawings and specs** -- understand the full scope
2. **Organize by cost code** -- follow the CSI divisions or company code structure
3. **Measure quantities** -- linear feet, square feet, cubic yards, each, pounds, etc.
4. **Apply waste factors** -- materials always have waste (typically 3-10% depending on item)
5. **Verify** -- cross-check critical quantities; errors multiply through the entire estimate

### Bid Markup Components

A construction bid builds from direct costs up:

```
Direct Costs (labor + materials + subs + equipment + other)
+ Job Overhead (field overhead -- superintendent, trailer, temp facilities)
+ General & Administrative Overhead (home office allocation)
+ Contingency (risk reserve for unknowns)
+ Escalation (price increases over project duration)
+ Profit
= BID PRICE
```

**Example bid buildup**:

| Component | Amount | Notes |
|-----------|--------|-------|
| Direct costs | $8,000,000 | Labor, materials, subs, equipment |
| Job overhead | $640,000 | 8% of direct costs |
| G&A overhead | $480,000 | 6% of direct costs |
| Subtotal cost | $9,120,000 | |
| Contingency | $182,400 | 2% of subtotal |
| Escalation | $136,800 | 1.5% for 18-month project |
| Subtotal | $9,439,200 | |
| Profit | $471,960 | 5% markup on cost (= 4.8% margin on the bid price) |
| **Bid Price** | **$9,911,160** | |

### Bid Strategy and Risk Pricing

- **Competitive market**: Lower markup, tighter contingency
- **Specialty/sole-source work**: Higher markup opportunity
- **High-risk projects** (difficult site, aggressive schedule, unfamiliar scope): Higher contingency
- **Repeat client**: May accept lower margin for relationship value
- **Bonding capacity**: Large projects consume bonding capacity; must price accordingly

> **Why This Matters**: The estimate is the DNA of every job cost report, WIP schedule, and profitability analysis. A bad estimate does not become good just because the accounting is accurate. "Garbage in, garbage out" applies directly to construction finance.

> **Exam Alert**: Know the differences between contract types (lump sum, cost-plus, GMP, T&M) and who bears the risk in each. The exam frequently asks about risk allocation. Also know that a GMP is *not* the same as a lump sum -- under GMP, the contractor opens its books to the owner and savings are typically shared.

> **Common Mistake**: Confusing markup and margin. A 10% markup on $100 cost = $110 price (profit = $10). But the *margin* is $10/$110 = 9.1%. The exam may test this distinction.

---

## 5. Budget Variance Analysis

### Plain English Explanation

Once a job is under construction, the estimate becomes the **budget**, and the job cost system tracks **actual costs** against that budget. Variance analysis compares the two and asks: *Are we on track, and if not, why?*

### Budget Terminology

| Term | Definition |
|------|------------|
| **Original budget** | The approved estimate that became the job budget at contract signing |
| **Revised budget** | Original budget adjusted for approved change orders, scope changes, and budget transfers |
| **Actual cost** | Costs incurred and recorded to date |
| **Cost to complete** | Estimated cost to finish the remaining work |
| **Estimate at completion (EAC)** | Actual cost to date + cost to complete |

### Cost Variance by Cost Code

**Example**: Concrete phase analysis for Job 2024-015

| Cost Code | Budget | Actual to Date | % Complete | Projected Final | Variance |
|-----------|--------|----------------|------------|-----------------|----------|
| 03-100 Formwork Labor | $80,000 | $52,000 | 60% | $86,667 | ($6,667) |
| 03-100 Formwork Material | $35,000 | $22,000 | 65% | $33,846 | $1,154 |
| 03-200 Rebar Labor | $45,000 | $30,000 | 70% | $42,857 | $2,143 |
| 03-200 Rebar Material | $120,000 | $85,000 | 72% | $118,056 | $1,944 |
| 03-300 Concrete Labor | $60,000 | $48,000 | 65% | $73,846 | ($13,846) |
| 03-300 Concrete Material | $95,000 | $58,000 | 62% | $93,548 | $1,452 |

In this example, formwork and concrete labor are **over budget** (negative variance). The PM needs to investigate: Is the crew too large? Is productivity low? Are there rework issues?

### Productivity Analysis

Productivity measures output per unit of input:

```
Productivity Rate = Units Installed / Labor Hours

Example:
  Budget: 500 CY concrete / 1,000 labor hours = 0.50 CY/hour
  Actual: 325 CY concrete / 750 labor hours = 0.43 CY/hour

  Productivity variance: 0.43 - 0.50 = (0.07) CY/hour UNFAVORABLE
```

Cost per unit is the inverse view:

```
Cost per Unit = Total Cost / Units Installed

Example:
  Budget: $185/CY
  Actual to date: $198/CY
  Variance: ($13)/CY UNFAVORABLE
```

### Cost-to-Complete Estimates

Three common methods:

1. **Percentage method**: Cost to complete = (Actual cost to date / physical % complete) - Actual cost to date
   - Simple but assumes future performance matches past performance
2. **Unit cost method**: Remaining units x revised unit cost
   - More accurate when productivity has changed
3. **Bottom-up re-estimate**: Re-estimate all remaining work from scratch
   - Most accurate; most time-consuming; used when jobs are in trouble

### Estimate at Completion (EAC) Forecasting

```
EAC = Actual Cost to Date + Estimate to Complete

Three common formulas:
1. EAC = AC + (Budget - EV)              -- assumes future work at budgeted rates
2. EAC = AC + (Budget - EV) / CPI        -- assumes future work at current efficiency
3. EAC = AC + Bottom-Up Re-estimate      -- independent re-estimate of remaining work
```

### Monthly Cost Reporting Cycle

A typical monthly cycle:

1. **Week 1**: Cut off period, post final invoices and payroll
2. **Week 2**: PMs review job cost reports, update cost-to-complete estimates
3. **Week 3**: Accounting prepares WIP schedule using updated projections
4. **Week 4**: Management review, financial statement preparation

> **Why This Matters**: Variance analysis is how contractors catch problems before they become catastrophes. A 5% labor overrun caught at 20% completion can be corrected. The same overrun caught at 90% completion is just an expensive lesson. Monthly cost reporting is the rhythm of construction financial management.

> **Exam Alert**: The exam will give you a job cost scenario and ask you to identify whether a variance is favorable or unfavorable, calculate projected final cost, or determine what action a PM should take. Always remember: negative cost variance (actual > budget) is UNFAVORABLE.

> **Common Mistake**: Assuming that percent of budget spent equals percent complete. If you have spent 50% of the concrete budget, that does not mean concrete is 50% complete. Physical completion and cost completion can diverge significantly, especially when productivity is poor.

---

## 6. Earned Value Management (EVM)

### Plain English Explanation

EVM answers three questions simultaneously: **How much work did we plan to do?** (Planned Value), **How much work did we actually complete?** (Earned Value), and **How much did we spend?** (Actual Cost). By comparing these three numbers, you can tell if a project is over budget, behind schedule, or both.

### The Three Foundational Metrics

| Metric | Old Acronym | Definition | How to Calculate |
|--------|-------------|------------|-----------------|
| **Planned Value (PV)** | BCWS | Budgeted cost of work *scheduled* | Budget x Planned % Complete |
| **Earned Value (EV)** | BCWP | Budgeted cost of work *performed* | Budget x Actual % Complete |
| **Actual Cost (AC)** | ACWP | Actual cost of work *performed* | Sum of actual costs to date |

### Performance Indices

| Metric | Formula | Interpretation |
|--------|---------|---------------|
| **Cost Performance Index (CPI)** | EV / AC | >1.0 = under budget; <1.0 = over budget |
| **Schedule Performance Index (SPI)** | EV / PV | >1.0 = ahead of schedule; <1.0 = behind schedule |

### Variance Measures

| Metric | Formula | Interpretation |
|--------|---------|---------------|
| **Cost Variance (CV)** | EV - AC | Positive = under budget; Negative = over budget |
| **Schedule Variance (SV)** | EV - PV | Positive = ahead of schedule; Negative = behind schedule |

### Estimate at Completion (EAC) Formulas

| Formula | When to Use |
|---------|-------------|
| EAC = BAC / CPI | Future work will continue at current cost efficiency |
| EAC = AC + (BAC - EV) | Future work will be performed at budgeted rates (anomaly corrected) |
| EAC = AC + (BAC - EV) / CPI | Future work continues at current cost efficiency (most common) |
| EAC = AC + (BAC - EV) / (CPI x SPI) | Both cost and schedule performance affect remaining work |

Where **BAC** = Budget at Completion (total original budget)

### Variance at Completion (VAC)

```
VAC = BAC - EAC

Positive VAC = project expected to finish under budget
Negative VAC = project expected to finish over budget
```

### Comprehensive EVM Example

**Project**: Highway bridge rehabilitation
**Budget at Completion (BAC)**: $2,000,000
**Planned duration**: 10 months
**Status at Month 6**:

| Data Point | Value |
|------------|-------|
| Planned % complete (per schedule) | 60% |
| Actual % complete (physical) | 50% |
| Actual cost to date | $1,100,000 |

**Step 1: Calculate PV, EV, AC**

```
PV = BAC x Planned % Complete = $2,000,000 x 0.60 = $1,200,000
EV = BAC x Actual % Complete  = $2,000,000 x 0.50 = $1,000,000
AC = Actual costs to date     = $1,100,000
```

**Step 2: Calculate variances**

```
CV = EV - AC = $1,000,000 - $1,100,000 = ($100,000)  -- OVER BUDGET
SV = EV - PV = $1,000,000 - $1,200,000 = ($200,000)  -- BEHIND SCHEDULE
```

**Step 3: Calculate performance indices**

```
CPI = EV / AC = $1,000,000 / $1,100,000 = 0.91  -- spending $1.10 for every $1.00 of value
SPI = EV / PV = $1,000,000 / $1,200,000 = 0.83  -- only completing 83% of planned work
```

**Step 4: Forecast completion**

```
EAC = BAC / CPI = $2,000,000 / 0.9091 = $2,200,000   (use the unrounded CPI)

VAC = BAC - EAC = $2,000,000 - $2,200,000 = ($200,000)  -- expected $200,000 OVER BUDGET
```

**Interpretation**: This project is in trouble. For every dollar of budgeted work, the contractor is spending $1.10. It has also completed only 83% of the work planned to date. If current trends continue, the project will cost $2.2 million instead of $2.0 million -- a $200K overrun.

### When to Use EVM in Construction

EVM is most common on:

- **Government contracts** (often required by federal agencies)
- **Large infrastructure projects** (highways, bridges, transit)
- **Design-build projects** with integrated cost/schedule tracking
- **Program management** (multiple projects under one program)

For smaller commercial/residential contractors, simplified job cost variance analysis (Section 5) serves a similar purpose without EVM's formal structure.

> **Why This Matters**: EVM is the gold standard for integrated cost/schedule performance measurement. While many small contractors do not use formal EVM, the concepts (are we getting $1 of value for $1 of spending?) apply to every construction project.

> **Exam Alert**: EVM is one of the most calculation-heavy topics on the exam. Memorize the formulas for CPI, SPI, CV, SV, and EAC. The exam will give you a scenario and ask you to calculate one or more of these. The most common mistakes are mixing up PV and EV, and forgetting whether positive variance is good or bad. Memory aid: **EV is always the first term** in variance formulas (CV = EV - AC, SV = EV - PV). Positive = good.

> **Common Mistake**: Confusing SPI with an actual schedule metric. SPI measures the dollar value of work completed vs. planned, not calendar days. A project can have SPI = 1.0 (on schedule by value) but still be behind on critical path activities. SPI is a cost-weighted schedule proxy, not a true schedule tool.

---

## 7. Overhead Allocation

### Plain English Explanation

Overhead is the cost of running the business that cannot be directly charged to a single job. There are two layers: **job overhead** (costs at the project site that support the job but are not direct construction costs) and **general & administrative (G&A) overhead** (home office costs that support all operations).

### Types of Overhead

| Type | Examples | Typical Range |
|------|----------|--------------|
| **Job (field) overhead** | Superintendent, project engineer, job trailer, temporary utilities, dumpsters, security, cleanup | 5-15% of direct costs |
| **General & Administrative (G&A)** | Executive salaries, office rent, accounting, HR, legal, IT, company insurance, marketing | 3-10% of revenue |

### Overhead Rate Calculation

```
Overhead Rate = Total Overhead Costs / Allocation Base

Example:
  G&A overhead: $1,500,000
  Total direct costs (all jobs): $15,000,000
  Overhead rate: $1,500,000 / $15,000,000 = 10%

  Apply to Job X:
  Job X direct costs: $3,000,000
  Job X allocated overhead: $3,000,000 x 10% = $300,000
```

### Impact on Job Profitability

**Example**: Two jobs with identical revenue but different overhead absorption:

| | Job A | Job B |
|--|-------|-------|
| Revenue | $5,000,000 | $5,000,000 |
| Direct costs | $3,800,000 | $4,200,000 |
| Gross margin | $1,200,000 (24%) | $800,000 (16%) |
| Allocated G&A (10% of direct) | $380,000 | $420,000 |
| **Net job profit** | **$820,000 (16.4%)** | **$380,000 (7.6%)** |

Job B has lower gross margin *and* absorbs more overhead because it has higher direct costs. This is why overhead allocation method matters -- it can swing a job from profitable to marginal.

### Break-Even Analysis Incorporating Overhead

```
Break-Even Revenue = Total Fixed Costs / Contribution Margin %
  Total fixed costs = G&A + fixed job overhead
  Contribution margin % = (Revenue - Variable Costs) / Revenue

Example:
  Annual G&A overhead: $1,500,000
  Fixed job overhead: $500,000
  Variable costs: 75% of revenue, so contribution margin = 25%
  Break-even revenue: $2,000,000 / 0.25 = $8,000,000

  Check: $8,000,000 - $6,000,000 variable - $2,000,000 fixed = $0
  Each revenue dollar above $8.0M adds about $0.25 of profit,
  as long as fixed costs do not rise.

  Do not divide by gross margin after fixed job overhead. That
  percentage changes with revenue, so the answer comes out wrong.
```

### Under/Over-Absorbed Overhead

At the beginning of the year, a company estimates its overhead rate based on budgeted overhead and budgeted volume. At year-end, actual overhead and actual volume will differ:

| Scenario | Definition | Impact |
|----------|------------|--------|
| **Under-absorbed** | Actual overhead > Allocated overhead | Unrecovered costs; reduces profit |
| **Over-absorbed** | Actual overhead < Allocated overhead | Jobs were overcharged; increases reported profit |

**Example**:

```
Budgeted overhead: $1,200,000
Budgeted direct costs: $12,000,000
Predetermined rate: 10%

Actual overhead: $1,300,000
Actual direct costs: $11,000,000
Applied overhead: $11,000,000 x 10% = $1,100,000

Under-absorbed overhead: $1,300,000 - $1,100,000 = $200,000
```

This $200,000 must be recognized as an additional expense -- it was not recovered through job charges.

> **Why This Matters**: Field and home office overhead together are a large share of a contractor's costs. A company that does not understand its true overhead rate will consistently misprice work. Underbidding by 2-3% on overhead can turn every job into a loss leader.

> **Exam Alert**: Know how to calculate an overhead rate, apply it to a job, and determine whether overhead is under- or over-absorbed. The exam also tests whether you understand that overhead allocation affects job profitability *reporting* -- a job that looks profitable under one allocation method may look unprofitable under another. The actual total company profit does not change; only the distribution across jobs changes.

> **Common Mistake**: Treating overhead rates as fixed when volume changes. If a company budgets a 10% overhead rate based on $12M of volume but only does $8M, the actual overhead rate is much higher. This is the under-absorption trap.

---

## 8. Change Order Management

### Plain English Explanation

Change orders modify the original contract -- adding scope, deleting scope, or changing conditions. They are one of the most contentious areas in construction and one of the most important for financial management because they directly affect job revenue, cost projections, and profitability.

### Types of Change Orders

| Type | Description | Example |
|------|-------------|---------|
| **Owner-initiated** | Owner requests additional or different work | Owner adds a conference room not in original plans |
| **Contractor-initiated** | Contractor identifies a conflict, error, or improvement | RFI reveals conflicting dimensions; resolution requires extra work |
| **Concealed/differing conditions** | Subsurface or hidden conditions differ from what was represented | Rock encountered where borings showed soil |

### Pricing Methods for Change Orders

| Method | When Used | Example |
|--------|-----------|---------|
| **Lump sum** | Scope is well-defined | "Add the conference room for $45,000" |
| **Unit price** | Quantities uncertain but unit costs agreed | "Additional excavation at $18/CY" |
| **T&M (time & materials)** | Scope undefined; work needed immediately | Emergency shoring at actual cost + markup |
| **Cost-plus percentage** | Complex scope, open-ended duration (not allowed on federal contracts) | Cost + 15% markup |

### Documentation Requirements

Proper change order documentation includes:

1. **Written description** of changed work (scope narrative)
2. **Justification** (contract clause, drawing reference, field condition)
3. **Cost breakdown** (labor, material, equipment, sub, overhead, profit)
4. **Schedule impact** (time extension request if applicable)
5. **Supporting documents** (photos, daily logs, RFIs, sketches)
6. **Signatures** (authorized representatives of both parties)

### Disputed Change Orders: Accounting Treatment

This is a critical exam topic that bridges Domains 2 and 3:

| Status | Revenue Recognition | Cost Treatment |
|--------|-------------------|----------------|
| **Approved and signed** | Include in contract value | Include in job cost budget |
| **Pending (probable approval)** | May include revenue only if the right to it is enforceable, and only to the extent it is probable that a significant reversal will not occur (ASC 606 variable consideration) | Include anticipated costs in projections |
| **Disputed / Claims** | Generally do NOT include revenue until resolved (constrained variable consideration under ASC 606) | Include costs incurred to date; estimate remaining costs |

Under **ASC 606**, a contractor may include estimated variable consideration (including change orders) in the transaction price only to the extent it is *probable* that a significant revenue reversal will *not* occur. This is the **constraint on variable consideration**.

### Impact on Job Cost Projections

Every approved change order should update:

1. **Revised contract value** (revenue side)
2. **Revised budget** (cost side -- add the estimated cost of the changed work)
3. **Projected final cost** (recalculate EAC)
4. **Percent complete** (recalculate using revised budget and revenue)
5. **WIP schedule** (cascading impact on over/under billing)

**Example**:

```
Original contract:     $10,000,000
Original budget:       $8,500,000
Original margin:       $1,500,000 (15%)

Approved change order: $350,000 (revenue)
Change order cost:     $280,000 (budget addition)

Revised contract:      $10,350,000
Revised budget:        $8,780,000
Revised margin:        $1,570,000 (15.2%)
```

> **Why This Matters**: Change orders can make or break a job's profitability. A $20 million highway project might have $3-5 million in change orders. How those changes are priced, documented, and accounted for directly impacts the WIP schedule, financial statements, and ultimately bonding capacity.

> **Exam Alert**: The exam tests change order accounting treatment extensively. Key rule: approved change orders are included in revenue and budget. Disputed/unapproved change orders require judgment under ASC 606's variable consideration guidance. The safe exam answer is to NOT recognize revenue for disputed amounts unless there is an enforceable right to them and it is probable that a significant revenue reversal will not occur. Always include the costs, though -- you cannot ignore costs just because you have not been paid.

> **Common Mistake**: Failing to update the job budget when a change order is approved. If you add $350K to revenue but do not add the $280K cost to the budget, the job will show an artificially inflated margin, and the percent complete calculation will be distorted.

---

## 9. Practice Questions

### Question 1: Job Cost Structure

A contractor has the following costs on Job 2024-022:

- Direct labor: $180,000
- Materials: $320,000
- Subcontractor: $450,000
- Equipment rental: $75,000
- Superintendent salary (dedicated to this job): $95,000
- Company president salary allocation: $40,000

What are the total **direct costs** for this job?

**A)** $1,025,000
**B)** $1,160,000
**C)** $1,120,000
**D)** $1,065,000

---

### Question 2: Overhead Allocation

A contractor has annual G&A overhead of $900,000 and allocates it based on direct costs. Total direct costs for all jobs are $9,000,000. Job Alpha has $2,700,000 in direct costs. How much G&A overhead is allocated to Job Alpha?

**A)** $270,000
**B)** $300,000
**C)** $90,000
**D)** $250,000

---

### Question 3: Equipment Internal Rate

Calculate the hourly internal rate for a piece of equipment with the following annual costs:

- Depreciation: $60,000
- Interest on investment: $18,000
- Insurance and taxes: $7,000
- Fuel: $24,000
- Maintenance: $31,000
- Available hours: 2,000/year

**A)** $70.00
**B)** $42.50
**C)** $55.00
**D)** $85.00

---

### Question 4: EVM - Cost Performance Index

A project has a Budget at Completion of $5,000,000. At the end of Month 4, the following data is available:

- Planned % complete: 40%
- Actual % complete: 35%
- Actual costs to date: $1,900,000

What is the Cost Performance Index (CPI)?

**A)** 0.87
**B)** 0.92
**C)** 1.05
**D)** 0.95

---

### Question 5: EVM - Estimate at Completion

Using the data from Question 4, what is the Estimate at Completion (EAC) assuming current cost performance continues?

**A)** $5,428,571
**B)** $5,750,000
**C)** $5,150,000
**D)** $6,250,000

---

### Question 6: Variance Analysis

A cost code has the following data:

- Original budget: $200,000
- Revised budget (after change order): $230,000
- Actual cost to date: $175,000
- Physical % complete: 80%

What is the projected final cost, and is the cost code over or under budget?

**A)** $218,750 -- under budget
**B)** $218,750 -- over budget
**C)** $230,000 -- on budget
**D)** $200,000 -- under budget

---

### Question 7: Equipment Decision

An excavator has an internal ownership cost of $58/hour and operating cost of $42/hour. Available annual hours are 2,000. The machine was used 1,200 hours this year. What is the total idle equipment cost?

**A)** $33,600
**B)** $46,400
**C)** $80,000
**D)** $50,400

---

### Question 8: Change Order Treatment

A contractor has performed $125,000 of extra work on a project. The owner has verbally acknowledged the work was necessary but has not signed the change order. Under ASC 606, how should the contractor treat this in financial statements?

**A)** Recognize full revenue of $125,000 since the owner verbally agreed
**B)** Include the costs incurred but constrain recognition of revenue unless it is probable that a significant reversal will not occur
**C)** Ignore both the costs and revenue until the change order is signed
**D)** Recognize the revenue but not the costs

---

### Question 9: EVM - Schedule Performance

A project has PV of $800,000 and EV of $720,000. What is the Schedule Variance and Schedule Performance Index?

**A)** SV = $80,000; SPI = 1.11
**B)** SV = ($80,000); SPI = 0.90
**C)** SV = ($80,000); SPI = 1.11
**D)** SV = $80,000; SPI = 0.90

---

### Question 10: Overhead Absorption

A company budgeted $800,000 in overhead based on $8,000,000 in expected direct costs. Actual results: overhead was $850,000 and direct costs were $7,000,000. What is the under/over-absorbed overhead?

**A)** $50,000 under-absorbed
**B)** $150,000 under-absorbed
**C)** $100,000 over-absorbed
**D)** $50,000 over-absorbed

---

## Answer Explanations

### Answer 1: C) $1,120,000

Direct costs are those traceable to the specific job:
- Direct labor: $180,000
- Materials: $320,000
- Subcontractor: $450,000
- Equipment rental: $75,000
- Superintendent (dedicated to this job): $95,000

**Total direct costs: $1,120,000**

The superintendent salary is a direct cost because the superintendent is dedicated to this one job. The company president salary allocation ($40,000) is **indirect (G&A) overhead** -- the president serves the entire company, not one job. This is a classic exam trap: job-dedicated supervision is a direct cost; home office executive allocation is indirect.

---

### Answer 2: A) $270,000

```
Overhead rate = $900,000 / $9,000,000 = 10%
Job Alpha allocation = $2,700,000 x 10% = $270,000
```

The allocation is straightforward: calculate the rate, then apply it to the job's allocation base (direct costs).

---

### Answer 3: A) $70.00

```
Total annual costs:
  Ownership: $60,000 + $18,000 + $7,000 = $85,000
  Operating: $24,000 + $31,000 = $55,000
  Total: $140,000

Hourly rate: $140,000 / 2,000 hours = $70.00/hour
```

Add ALL ownership and operating costs, then divide by available hours. A common mistake is forgetting to include interest on investment or splitting ownership from operating when calculating the total rate.

---

### Answer 4: B) 0.92

```
EV = BAC x Actual % Complete = $5,000,000 x 0.35 = $1,750,000
AC = $1,900,000

CPI = EV / AC = $1,750,000 / $1,900,000 = 0.92
```

A CPI of 0.92 means the contractor is getting only $0.92 of value for every $1.00 spent. The project is over budget. Note that **Planned Value is not used in CPI** -- PV is used for SPI. This is a common exam trap.

---

### Answer 5: A) $5,428,571

```
CPI = $1,750,000 / $1,900,000 = 0.921053  (keep it unrounded)
EAC = BAC / CPI = $5,000,000 / 0.921053 = $5,428,571
```

Using the rounded 0.92 gives $5,434,783, which is not an answer choice. Don't round until the last step.

This means the project is forecast to cost $5,428,571 instead of the budgeted $5,000,000 -- an overrun of $428,571. This formula (BAC/CPI) assumes that current cost inefficiency will continue for the remaining work.

---

### Answer 6: A) $218,750 -- under budget

```
Projected final cost = Actual to Date / % Complete = $175,000 / 0.80 = $218,750

Compare to revised budget: $230,000
Variance: $230,000 - $218,750 = $11,250 FAVORABLE (under budget)
```

The projected final cost of $218,750 is less than the revised budget of $230,000, so the cost code is tracking **under budget**. Always compare the projection to the *revised* budget (which includes change order adjustments), not the original budget.

---

### Answer 7: B) $46,400

```
Idle hours = Available hours - Used hours = 2,000 - 1,200 = 800 hours

Idle cost = Ownership cost per hour x Idle hours
Idle cost = $58/hour x 800 hours = $46,400
```

Only **ownership costs** apply to idle time. Operating costs (fuel, maintenance) are not incurred when the machine is idle. This is a critical distinction -- the $42/hour operating cost is irrelevant for idle time calculation.

---

### Answer 8: B) Include the costs incurred but constrain recognition of revenue unless it is probable that a significant reversal will not occur

Under ASC 606, unapproved change orders are treated as **variable consideration**. The contractor:

1. **Must recognize the costs** -- the work was performed and costs were incurred regardless of payment status
2. **May include revenue** only to the extent it is probable that a significant revenue reversal will not occur (the "constraint")
3. A verbal acknowledgment may support probable approval, but without documentation and a signed change order, the contractor should be cautious

Option A is too aggressive as stated: agreement that work was necessary is not agreement on price. If the verbal approval creates an enforceable right to payment, the contractor may include the portion that passes the constraint. Option C ignores real costs that were incurred. Option D is backwards.

---

### Answer 9: B) SV = ($80,000); SPI = 0.90

```
SV = EV - PV = $720,000 - $800,000 = ($80,000)  -- BEHIND SCHEDULE
SPI = EV / PV = $720,000 / $800,000 = 0.90
```

The project has completed only 90% of the work value that was planned. Negative SV and SPI below 1.0 both indicate the project is behind schedule. Remember: **EV is always the first term** in both variance formulas.

---

### Answer 10: B) $150,000 under-absorbed

```
Predetermined rate = $800,000 / $8,000,000 = 10%
Applied overhead = Actual direct costs x Rate = $7,000,000 x 10% = $700,000
Actual overhead = $850,000

Under-absorbed = $850,000 - $700,000 = $150,000
```

Two things went wrong: (1) actual overhead was $50,000 higher than budgeted, and (2) actual volume was $1,000,000 lower than expected, so less overhead was absorbed through job charges. The combined effect is $150,000 of unrecovered overhead, which reduces company profit.

This question illustrates the **under-absorption trap**: even if overhead spending is close to budget, a shortfall in volume means the predetermined rate does not recover enough overhead dollars.

---

## Quick Reference: Key Formulas for Domain 3

| Formula | Expression |
|---------|-----------|
| Internal Equipment Rate | (Total Ownership + Total Operating Costs) / Available Hours |
| Idle Equipment Cost | Ownership Cost/Hour x Idle Hours |
| Overhead Rate | Total Overhead / Allocation Base |
| Under/Over-Absorbed Overhead | Actual Overhead - Applied Overhead |
| CPI | EV / AC |
| SPI | EV / PV |
| CV | EV - AC |
| SV | EV - PV |
| EAC (current trends) | BAC / CPI |
| EAC (anomaly corrected) | AC + (BAC - EV) |
| VAC | BAC - EAC |
| Projected Final Cost | Actual to Date / % Complete |
| Productivity Rate | Units Installed / Labor Hours |
| Markup vs. Margin | Markup = Profit / Cost; Margin = Profit / Price |
| Break-Even Revenue | Total Fixed Costs / Contribution Margin % |

---

*Last Updated: December 2026. Study this domain in conjunction with [Domain 2: Accounting & Financial Reporting](domain-2-accounting.md) -- job cost data drives the WIP schedule, which supports the two largest exam domains.*
