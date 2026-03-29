# CCIFP Formulas Cheat Sheet

> **Every calculation that could appear on the CCIFP exam.** Print this out, memorize it, and keep it next to you during study sessions.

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

**Critical Rule:** Recognize the ENTIRE estimated loss immediately when identified, not just the portion earned to date.

**Example:** Contract price = $2,000,000; Total estimated cost = $2,300,000
→ Total estimated loss = **$300,000** (recognize immediately, even if only 10% complete)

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
→ SPI = $350,000 / $400,000 = **0.875** (75% of planned progress)
→ EAC = $1,000,000 / 0.833 = **$1,200,480** (projected final cost)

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

Or: Break-Even Revenue = Fixed Costs / Gross Margin %

### Equipment Ownership Cost (Hourly)

```
Hourly Ownership Cost = (Purchase Price − Salvage Value) / Useful Life in Hours
                        + (Insurance + Taxes + Storage) / Annual Hours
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
Step 1: For each prior year, recalculate revenue using ACTUAL total costs
        Actual % Complete (Year X) = Cumulative Costs through Year X / Actual Total Costs
        Actual Revenue (Year X) = Actual % Complete × Contract Price

Step 2: Calculate hypothetical tax using actual revenue
Step 3: Calculate actual tax paid using estimated revenue
Step 4: Interest = (Hypothetical Tax − Actual Tax) × IRS Underpayment Rate × Years
```

### Section 199A QBI Deduction

```
QBI Deduction = LESSER of:
  (a) 20% × Qualified Business Income, OR
  (b) GREATER of:
      (i) 50% × W-2 Wages, OR
      (ii) 25% × W-2 Wages + 2.5% × UBIA of Qualified Property

Subject to: overall limitation of 20% × Taxable Income (before QBI deduction)
```

### Section 163(j) Interest Limitation

```
Deductible Business Interest = Business Interest Income + 30% × ATI + Floor Plan Financing
ATI = Taxable Income + Interest Expense + Depreciation (pre-2022) + NOL + QBI deduction
```

Small business exception: Average gross receipts ≤ $29M (2024)

### Bonus Depreciation Phase-Down

| Year | Bonus % |
|------|---------|
| 2022 and prior | 100% |
| 2023 | 80% |
| 2024 | 60% |
| 2025 | 40% |
| 2026 | 20% |
| 2027+ | 0% |

### Gross Receipts Test (3-Year Average)

```
Average = (Year 1 GR + Year 2 GR + Year 3 GR) / 3
If Average ≤ $29M (2024) → Small Contractor Exemption applies
```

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
   Indicates future workload; typical range 1.0–2.0

Revenue per Employee = Total Revenue / Number of Employees

Overhead Rate = G&A Expenses / Revenue
   CFMA benchmark: 5%–12% depending on contractor type

Under-Billing Ratio = Under-Billings / Total Equity
   High ratio = cash flow risk

Over-Billing Ratio = Over-Billings / Total Revenue
   Very high ratio = potential front-loading/manipulation
```

---

## 5. Bonding Capacity (Domain 5)

### Aggregate Bonding Capacity (Rule of Thumb)

```
Aggregate Program = 10 × Net Worth (Equity)
   Some sureties use 15× for strong contractors, 5× for weaker ones

Single Job Limit = Typically 30%–50% of Aggregate Program
```

**Example:** Equity = $5,000,000
→ Aggregate program ≈ **$50,000,000**
→ Single job limit ≈ **$15,000,000–$25,000,000**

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
EMR = Actual Losses / Expected Losses
  EMR < 1.0 = Better than average → lower premiums
  EMR > 1.0 = Worse than average → higher premiums
  EMR = 1.0 = Industry average
```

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

## Quick Reference Card

| What You Need | Formula |
|---------------|---------|
| % Complete | Costs to Date / Total Estimated Costs |
| Earned Revenue | % Complete × Contract Price |
| Over-Billing | Billings − Earned Revenue (when positive) |
| Under-Billing | Earned Revenue − Billings (when positive) |
| Loss Provision | Total Estimated Costs − Contract Price |
| CPI | EV / AC |
| SPI | EV / PV |
| EAC | BAC / CPI |
| Overhead Rate | Overhead / Allocation Base |
| Markup | Profit / Cost |
| Margin | Profit / Revenue |
| Current Ratio | Current Assets / Current Liabilities |
| Working Capital | Current Assets − Current Liabilities |
| Bonding Capacity | ~10× Net Worth |
| QBI Deduction | 20% × QBI (subject to W-2/UBIA limit) |
| EMR | Actual Losses / Expected Losses |

---

*Memorize these formulas. The exam WILL test them. Focus on WIP calculations, EVM, and tax formulas — these have the most numerical questions.*
