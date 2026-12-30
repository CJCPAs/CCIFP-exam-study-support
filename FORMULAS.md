# CCIFP Formulas Cheat Sheet

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

> **The calculations most worth knowing for the CCIFP exam.** Print this out, memorize it, and keep it next to you during study sessions.
>
> "Domain" numbers here refer to this repo's 7 study modules (domain-1 to domain-7), not the exam's 8 official content areas. For the official areas and weights, see the [Study Plan](STUDY-PLAN.md) or the [CCIFP exam content page](https://ccifp.cfma.org/examcontent). Tax figures are for 2026 unless noted.

---

## 1. Revenue Recognition & WIP (Domain 2)

### Percentage Complete (Cost-to-Cost / Input Method)

```
% Complete = Costs Incurred to Date / Total Estimated Costs
```

**Example:** Costs incurred = $3,000,000; Total estimated cost = $6,000,000
→ % Complete = $3,000,000 / $6,000,000 = **50%**

### Earned Revenue (Revenue Recognized to Date)

```
Earned Revenue = % Complete × Contract Price (Transaction Price)
```

**Example:** 50% complete × $8,000,000 contract = **$4,000,000** earned revenue

### Revenue Recognized This Period

```
Current Period Revenue = Cumulative Earned Revenue − Revenue Recognized in Prior Periods
```

**Example:** Cumulative earned = $4,000,000; Prior periods = $2,400,000
→ Current period = **$1,600,000**

### Gross Profit Recognized to Date

```
Gross Profit to Date = Earned Revenue to Date − Costs Incurred to Date
```

**Example:** $4,000,000 earned − $3,000,000 costs = **$1,000,000** GP

### Gross Profit This Period

```
GP This Period = Cumulative GP to Date − GP Recognized in Prior Periods
```

### Estimated Total Gross Profit

```
Estimated Total GP = Contract Price − Total Estimated Costs
```

**Example:** $8,000,000 − $6,000,000 = **$2,000,000** estimated total GP

### Estimated Gross Profit Margin

```
GP Margin = Estimated Total GP / Contract Price
```

**Example:** $2,000,000 / $8,000,000 = **25%**

### Over-Billing (Liability)

```
Over-Billing = Billings to Date − Earned Revenue to Date
```

When billings EXCEED earned revenue → **Liability** (Billings in Excess of Costs and Estimated Earnings)

### Under-Billing (Asset)

```
Under-Billing = Earned Revenue to Date − Billings to Date
```

When earned revenue EXCEEDS billings → **Asset** (Costs and Estimated Earnings in Excess of Billings)

### Loss Contract — Provision for Loss

```
Total Estimated Loss = Total Estimated Costs − Contract Price
Provision for Loss = Total Estimated Loss − Loss Already Recognized
```

**Critical Rule:** Recognize the ENTIRE estimated loss when it is identified, not just the portion earned to date (ASC 605-35-25-45 to 46). The *provision* is only the part not already recognized through percentage of completion.

**Example:** Contract price = $2,000,000; Total estimated cost = $2,300,000; 10% complete
→ Total estimated loss = **$300,000** (all of it hits income now)
→ Loss already recognized through % complete = 10% × $300,000 = $30,000
→ Provision (liability) = $300,000 − $30,000 = **$270,000**

---

## 2. Cost Accounting (Domain 3)

### Earned Value Management (EVM)

| Term | Abbreviation | Formula |
|------|-------------|---------|
| Planned Value | PV (BCWS) | Budgeted cost of work scheduled |
| Earned Value | EV (BCWP) | Budgeted cost of work performed |
| Actual Cost | AC (ACWP) | Actual cost of work performed |
| Cost Variance | CV | **EV − AC** (negative = over budget) |
| Schedule Variance | SV | **EV − PV** (negative = behind schedule) |
| Cost Performance Index | CPI | **EV / AC** (< 1.0 = over budget) |
| Schedule Performance Index | SPI | **EV / PV** (< 1.0 = behind schedule) |
| Estimate at Completion | EAC | **BAC / CPI** (assumes current trend continues) |
| Estimate to Complete | ETC | **EAC − AC** |
| Variance at Completion | VAC | **BAC − EAC** |
| To-Complete Performance Index | TCPI | **(BAC − EV) / (BAC − AC)** |

**Memory Aid:** CV and SV start with **E**arned Value. CPI and SPI have EV on **top**.

**Example:**
- BAC (Budget at Completion) = $1,000,000
- PV = $400,000 (planned to be 40% done)
- EV = $350,000 (actually 35% done)
- AC = $420,000 (actually spent)

→ CV = $350,000 − $420,000 = **−$70,000** (over budget by $70K)
→ SV = $350,000 − $400,000 = **−$50,000** (behind schedule)
→ CPI = $350,000 / $420,000 = **0.833** (getting $0.83 of work for every $1 spent)
→ SPI = $350,000 / $400,000 = **0.875** (87.5% of planned progress)
→ EAC = $1,000,000 / (350,000 / 420,000) = **$1,200,000** (projected final cost; dividing by the rounded 0.833 gives $1,200,480)

### Overhead Rate

```
Overhead Rate = Total Overhead Costs / Allocation Base (e.g., Direct Labor Costs)
```

**Example:** Overhead = $500,000; Direct labor = $2,000,000
→ Overhead rate = $500,000 / $2,000,000 = **25%**

### Markup and Margin

```
Markup % = Profit / Cost
Margin % = Profit / Revenue (Selling Price)
```

**Don't confuse them!**
- Cost = $100, Sell = $125 → Markup = 25%, Margin = 20%

### Break-Even Revenue

```
Break-Even Revenue = Fixed Costs / (1 − Variable Cost %)
```

Or: Break-Even Revenue = Fixed Costs / Contribution Margin % (equals gross margin % only if all job costs are variable)

### Equipment Ownership Cost (Hourly)

```
Hourly Ownership Cost = (Purchase Price − Salvage Value) / Useful Life in Hours
                        + (Insurance + Taxes + Storage + Cost of Capital) / Annual Hours
```

### Equipment Operating Cost (Hourly)

```
Hourly Operating Cost = Fuel + Maintenance + Repairs + Tires/Ground-Engaging Parts
                        (all on per-hour basis)
```

### Internal Rental Rate

```
Internal Rental Rate = Ownership Cost/Hour + Operating Cost/Hour + Target Profit
```

### Productivity Rate

```
Productivity = Units of Work / Labor Hours
Unit Cost = Total Cost / Units of Work
```

---

## 3. Taxation (Domain 4)

### PCM Revenue for Tax

```
Tax Revenue = % Complete × Contract Price
% Complete = Allocable Contract Costs Incurred / Total Allocable Contract Costs
```

Note: Tax "allocable" costs may differ from GAAP costs (UNICAP adjustments)

### Look-Back Interest (Section 460)

```
Step 1: For each prior year, recalculate revenue using ACTUAL total price and costs
        Actual % Complete (Year X) = Cumulative Costs through Year X / Actual Total Costs
        Actual Revenue (Year X) = Actual % Complete × Actual Contract Price

Step 2: Calculate hypothetical tax for each year using actual revenue
Step 3: Compare with the tax originally reported using estimated revenue
Step 4: Interest = (Hypothetical Tax − Reported Tax) × [(1 + daily rate)^days − 1]
         Daily rate = IRS OVERPAYMENT rate / 365 (published quarterly)
         Days = from that year's return due date to the completion year's return due date
         Quick estimate: difference × annual rate × years. Do each year separately, then net
        Positive = you owe the IRS;  Negative = the IRS owes you
        (same rate in both directions; Form 8697)
```

### Section 199A QBI Deduction

```
Taxable income at or below the threshold ($201,750 single / $403,500 MFJ for 2026):
  QBI Deduction = 20% × Qualified Business Income

Taxable income above the full phase-in ($276,750 single / $553,500 MFJ for 2026):
  QBI Deduction = LESSER of:
    (a) 20% × Qualified Business Income, OR
    (b) GREATER of:
        (i) 50% × W-2 Wages, OR
        (ii) 25% × W-2 Wages + 2.5% × UBIA of Qualified Property
  (between the two amounts, limit (b) is phased in)

Always subject to: 20% × (Taxable Income before QBI deduction − Net Capital Gain)
```

The deduction is permanent at 20% (P.L. 119-21, 2025). Thresholds: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf).

### Section 163(j) Interest Limitation

```
Deductible Business Interest = Business Interest Income + 30% × ATI + Floor Plan Financing
ATI = Taxable Income + Business Interest Expense − Business Interest Income
      + Depreciation, Amortization, Depletion + NOL deduction + QBI deduction
```

The depreciation add-back applies again for tax years beginning after 2024. It did not apply for 2022-2024 ([IRS Q&As](https://www.irs.gov/newsroom/questions-and-answers-about-the-limitation-on-the-deduction-for-business-interest-expense)).

Small business exception: average gross receipts for the 3 prior years ≤ $32M (2026) / $33M (2027)

### Bonus Depreciation Phase-Down

**Property acquired after January 19, 2025: 100%, permanent** ([Notice 2026-11](https://www.irs.gov/pub/irs-drop/n-26-11.pdf)). The acquisition (binding contract) date controls, not the placed-in-service date.

The old phase-down applies only to property acquired **before January 20, 2025**:

| Placed in service | Bonus % |
|------|---------|
| 2022 and prior | 100% |
| 2023 | 80% |
| 2024 | 60% |
| 2025 | 40% |
| 2026 | 20% |
| 2027+ | 0% |

### Gross Receipts Test (3-Year Average)

```
Average = (Gross Receipts of the 3 tax years BEFORE the current year) / 3
If Average ≤ the amount for the current year → gross receipts test is passed

Year:    2023   2024   2025   2026   2027
Amount:  $29M   $30M   $31M   $32M   $33M
```

Combine related entities. For the Section 460 small contractor exemption the contract must **also** be expected to finish within 2 years. Sources: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026), [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027).

---

## 4. Financial Ratios (Domains 2, 5, 7)

### Liquidity Ratios

```
Current Ratio = Current Assets / Current Liabilities
   Target: > 1.0 (bonding companies prefer > 1.3)

Quick Ratio = (Cash + Receivables) / Current Liabilities
   Excludes inventory and prepaid items

Working Capital = Current Assets − Current Liabilities
```

### Leverage Ratios

```
Debt-to-Equity = Total Liabilities / Total Equity
   Lower is better for bonding

Debt-to-Assets = Total Liabilities / Total Assets
```

### Profitability Ratios

```
Gross Profit Margin = Gross Profit / Revenue

Net Profit Margin = Net Income / Revenue

Return on Equity (ROE) = Net Income / Average Equity

Return on Assets (ROA) = Net Income / Average Total Assets
```

### Construction-Specific Ratios

```
Backlog = Total Value of Uncompleted Contracts
Backlog-to-Revenue Ratio = Backlog / Annual Revenue
   Indicates future workload; 1.0–2.0 is often quoted, but it varies widely by trade

Revenue per Employee = Total Revenue / Number of Employees

Overhead Rate = G&A Expenses / Revenue
   Often quoted: 5%–12% depending on contractor type (illustrative; use CFMA's current benchmarker)

Under-Billing Ratio = Under-Billings / Total Equity
   High ratio = cash flow risk

Over-Billing Ratio = Over-Billings / Total Revenue
   Very high ratio = potential front-loading/manipulation
```

---

## 5. Bonding Capacity (Domain 5)

### Aggregate Bonding Capacity (Rule of Thumb)

```
Aggregate Program = LESSER of:
   10–20 × Adjusted Working Capital, and
   about 10 × Net Worth (Equity)

Single Job Limit ≈ 10 × Adjusted Working Capital (range 10–15×)
   Older rule of thumb: 30%–50% of the aggregate program
```

These are rules of thumb, not standards; each surety sets its own ([UHY](https://uhy-us.com/insights/news/2026/august/a-contractor-s-guide-to-increasing-bonding-capacity), [Procore](https://www.procore.com/library/bonding-capacity)). "Adjusted" means the surety has removed items such as old receivables, related-party notes, inventory, prepaids, and unsupported underbillings.

**Example:** Equity = $5,000,000; Adjusted working capital = $3,000,000
→ Net worth test: 10 × $5,000,000 = $50,000,000
→ Working capital test at 15×: 15 × $3,000,000 = $45,000,000
→ Aggregate program ≈ **$45,000,000** (the lesser)
→ Single job limit ≈ 10 × $3,000,000 = **$30,000,000**

### Working Capital Impact on Bonding

```
Bonding companies prefer:
  Working Capital ≥ 5%–10% of Backlog
  Current Ratio ≥ 1.3
  Debt-to-Equity ≤ 3.0
```

---

## 6. Insurance (Domain 1, 5)

### Experience Modification Rate (EMR)

```
EMR ≈ Actual Losses / Expected Losses   (simplified)
  EMR < 1.0 = Better than average → lower premiums
  EMR > 1.0 = Worse than average → higher premiums
  EMR = 1.0 = Industry average
```

The rating bureau's real formula weights small (primary) losses more heavily than large ones and usually uses 3 policy years, excluding the most recent. EMR multiplies the manual workers' compensation premium: an EMR of 0.85 cuts it by 15%.

---

## 7. Management & Valuation (Domain 7)

### Business Valuation — Income Approach

```
Value = Normalized Earnings × Multiple (Capitalization of Earnings)
Value = Discounted Cash Flow (project future cash flows, discount to present)
```

### Business Valuation — Asset Approach

```
Value = Fair Market Value of Assets − Liabilities
  (adjusted book value method)
```

### Return on Investment

```
ROI = (Gain from Investment − Cost of Investment) / Cost of Investment
```

### Compound Annual Growth Rate

```
CAGR = (Ending Value / Beginning Value)^(1/n) − 1
   where n = number of years
```

---

## 8. ASC 606 Specific Calculations (Domain 2)

### Variable Consideration — Expected Value Method

```
Expected Value = Σ (Probability × Amount) for each possible outcome
```

**Example:** Incentive fee: 60% chance of $500K, 40% chance of $0
→ Expected value = (0.60 × $500,000) + (0.40 × $0) = **$300,000**

Include only to the extent it is **probable** that a significant reversal of cumulative revenue will not occur (the constraint, ASC 606-10-32-11). "Highly probable" is the IFRS 15 wording.

### Variable Consideration — Most Likely Amount Method

```
Most Likely Amount = The single most probable outcome
```

Use when there are only two likely outcomes (all-or-nothing). Example: a $200,000 bonus for finishing by June 30 -- either earned or not. Per-day liquidated damages have a range of outcomes, so expected value often fits better. Pick the method that better predicts the amount and use it consistently for the contract.

### Contract Modification — Cumulative Catch-Up

Use when the remaining work is **not distinct** from the work already done (typical for construction change orders).

```
Step 1: New Transaction Price = Old Price + Modification Amount
Step 2: New Total Estimated Cost = Old Estimate + Modification Costs
Step 3: New % Complete = Costs to Date / New Total Estimated Cost
Step 4: New Cumulative Revenue = New % Complete × New Transaction Price
Step 5: Current Period Revenue = New Cumulative Revenue − Prior Cumulative Revenue
```

### Costs to Fulfill a Contract (ASC 340-40)

Capitalize if ALL three criteria met:
1. Costs relate directly to a contract or a specific anticipated contract
2. Costs generate or enhance resources used to satisfy future POs
3. Costs are expected to be recovered

---

## 9. Depreciation Methods (Domain 4)

### MACRS Recovery Periods (Construction Assets)

| Asset Type | GDS (Regular MACRS) | ADS (Alternative) |
|-----------|--------------------|--------------------|
| Vehicles (cars, light trucks) | 5 years | 5 years |
| Heavy equipment (excavators, cranes) | 5 years | 6 years |
| Office furniture & fixtures | 7 years | 10 years |
| Land improvements (site work) | 15 years | 20 years |
| Qualified improvement property (QIP) | 15 years | 20 years |
| Nonresidential buildings | 39 years | 40 years |
| Residential rental property | 27.5 years | 30 years |

### MACRS Double Declining Balance (200% DB)

```
Depreciable Basis = Cost − Section 179 − Bonus Depreciation
Year 1 = (2 / Recovery Period) × Basis × 1/2   (half-year convention)
Later years = (2 / Recovery Period) × Remaining Basis
Switch to straight-line when it produces a larger deduction

5-year property, IRS table: 20.00%, 32.00%, 19.20%, 11.52%, 11.52%, 5.76%
```

The 200% method covers 3-, 5-, 7-, and 10-year property. 15- and 20-year property uses 150% DB, and buildings use straight-line. A mid-quarter convention replaces half-year if more than 40% of the year's additions are placed in service in the last quarter.

```
Example: $100,000 of 5-year equipment, no Section 179 or bonus
  Year 1 = 2/5 × $100,000 × 1/2 = $20,000;  Year 2 = 2/5 × $80,000 = $32,000
```

### Section 179 + Bonus Depreciation Ordering

```
Step 1: Apply Section 179 (2026 limit $2,560,000; phase-out starts at $4,090,000)
Step 2: Apply Bonus Depreciation to remaining cost (100% if acquired after 1/19/2025)
Step 3: Apply regular MACRS to any amount not covered by 179 or bonus
```

States differ on both: many disallow bonus, and some cap Section 179 well below the federal limit. Section 179 cannot create a loss; bonus can.

### Units of Production Depreciation (Equipment)

```
Per-Unit Cost = (Cost − Salvage Value) / Total Estimated Units (hours, miles, CY)
Annual Depreciation = Per-Unit Cost × Actual Units Used
```

---

## 10. Additional Tax Formulas (Domain 4)

### UNICAP Simplified Production Method (Section 263A)

```
Absorption Ratio = Additional Section 263A Costs Incurred ÷ Section 471 Costs Incurred
Additional Costs to Capitalize = Absorption Ratio × Section 471 Costs in Ending Inventory
```

This is for inventory and property produced for sale. Long-term contracts on PCM allocate indirect costs under Section 460(c) instead.

Small contractors (average gross receipts ≤ $32M for 2026) are EXEMPT from UNICAP.

### Excess Business Loss Limitation (Section 461(l))

```
Excess Business Loss = Business Losses − (Business Income + Threshold Amount)
Threshold (2026): $256,000 single / $512,000 MFJ   (2025: $313,000 / $626,000)
Excess becomes an NOL carryforward, not currently deductible
```

### Self-Employment Tax

```
Base = 92.35% × Net SE Income
SE Tax = 12.4% × Base, up to the Social Security wage base ($184,500 for 2026; $192,300 for 2027),
             less any wages already subject to Social Security tax
       + 2.9% × all of Base (Medicare)
       + 0.9% × Base above $200K single / $250K MFJ (Additional Medicare; wages count toward it)
```

### Installment Sale — Gross Profit Percentage

```
Gross Profit % = (Selling Price − Adjusted Basis − Selling Expenses − Depreciation Recapture) / Contract Price
   Contract Price = Selling Price − debt the buyer assumes (up to basis)
Taxable Gain Each Year = Principal Received × Gross Profit %
```

Used when selling a construction company via installment sale. Depreciation recapture is taxed in the **year of sale** even if no cash is received, so take it out of the gross profit above or it is taxed twice. Example: $100,000 price, $20,000 basis, $80,000 recapture → $80,000 taxed in year 1 and a 0% gross profit percentage. Inventory and receivables do not qualify. Interest is taxed separately.

---

## 11. Construction-Specific Ratios (Domain 7)

### Cash Conversion Cycle

```
Cash Conversion Cycle = Days of WIP + Days of Receivables − Days of Payables
  Where:
    Days of WIP = (Under-Billings / Annual Revenue) × 365
    Days of Receivables = (AR / Annual Revenue) × 365
    Days of Payables = (AP / Annual Revenue) × 365
```

Shorter cycle = better cash flow management.

### Book-to-Burn Ratio

```
Book-to-Burn = New Contracts Booked / Revenue Recognized (in same period)
  > 1.0 = Backlog growing
  < 1.0 = Backlog shrinking
```

### Borrowing Base Calculation

```
Borrowing Base = (% × Eligible Receivables) − Over-Billings (if the lender requires it)
Available to Borrow = Borrowing Base − Outstanding Draws
  Typical %: 75-80% of receivables under 90 days
  Eligible excludes: retention, related party receivables, foreign receivables
```

---

## Quick Reference Card

| What You Need | Formula |
|---------------|---------|
| % Complete | Costs to Date / Total Estimated Costs |
| Earned Revenue | % Complete × Contract Price |
| Over-Billing | Billings − Earned Revenue (when positive) |
| Under-Billing | Earned Revenue − Billings (when positive) |
| Loss Provision | (Total Estimated Costs − Contract Price) − Loss Already Recognized |
| CPI | EV / AC |
| SPI | EV / PV |
| EAC | BAC / CPI |
| Overhead Rate | Overhead / Allocation Base |
| Markup | Profit / Cost |
| Margin | Profit / Revenue |
| Current Ratio | Current Assets / Current Liabilities |
| Working Capital | Current Assets − Current Liabilities |
| Bonding Capacity | Lesser of 10–20× Adjusted Working Capital and ~10× Net Worth |
| QBI Deduction | 20% × QBI (subject to W-2/UBIA limit) |
| EMR | Actual Losses / Expected Losses (simplified) |
| Variable Consideration (EV) | Σ (Probability × Amount) |
| Cumulative Catch-Up | New % × New Price − Prior Revenue |
| MACRS Year 1 (200% DB, half-year) | (2 / Life) × Basis × 1/2 |
| Borrowing Base | (% × Eligible AR) − Over-Billings |
| Cash Conversion Cycle | Days WIP + Days AR − Days AP |
| Book-to-Burn | New Contracts / Revenue Recognized |
| SE Tax | 92.35% × Net SE Income × 15.3% (12.4% part stops at the wage base) |
| Installment GP % | (Sell Price − Basis) / Contract Price |
| Excess Business Loss | Bus. Loss − (Bus. Income + Threshold) |

---

*Focus first on WIP, revenue recognition, and EVM. Accounting and Reporting plus Income Recognition make up 44% of the exam; Taxes are 6%.*

*Last Updated: December 2026*
