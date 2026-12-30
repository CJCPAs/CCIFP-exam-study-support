# WIP Mastery: A Core CCIFP Topic

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

**If you have time to master only one topic for the CCIFP exam, make it WIP.**

The Work-in-Progress (WIP) schedule is the most important management schedule in construction accounting. It sits inside the two heaviest exam areas, Accounting and Reporting (23%) and Income Recognition (21%), and it also touches risk management, budgeting, and tax ([exam content](https://ccifp.cfma.org/examcontent)). The CCIFP program does not publish question counts by topic, so the "Exam Alert" notes here are study judgments, not official statements.

---

## Table of Contents

1. [What is a WIP Schedule?](#1-what-is-a-wip-schedule)
2. [WIP Schedule Components](#2-wip-schedule-components)
3. [Step-by-Step WIP Calculation](#3-step-by-step-wip-calculation)
4. [Worked Example 1: Standard Profitable Contract](#4-worked-example-1-standard-profitable-contract)
5. [Worked Example 2: Over-Billed Contract](#5-worked-example-2-over-billed-contract)
6. [Worked Example 3: Under-Billed Contract](#6-worked-example-3-under-billed-contract)
7. [Worked Example 4: Loss Contract](#7-worked-example-4-loss-contract)
8. [Worked Example 5: Multi-Period WIP](#8-worked-example-5-multi-period-wip-year-1-year-2-year-3)
9. [Fade Analysis](#9-fade-analysis)
10. [Impact on Financial Statements](#10-impact-on-financial-statements)
11. [Impact on Bonding](#11-impact-on-bonding)
12. [WIP Manipulation Red Flags](#12-wip-manipulation-red-flags)
13. [WIP Schedule Template](#13-wip-schedule-template)
14. [Practice Problems](#14-practice-problems)

---

## 1. What is a WIP Schedule?

### Definition

A **Work-in-Progress (WIP) schedule** is a financial report that tracks the status of every open construction contract. It compares **earned revenue** (based on percentage of completion) to **actual billings** to determine whether each job is over-billed or under-billed, and calculates the gross profit recognized to date on each contract.

### Why It Is the Most Important Schedule in Construction

The WIP schedule is the **heartbeat of a construction company**. Without it, there is no reliable way to know:

- How much revenue has truly been earned
- Whether the company is profitable or losing money
- Whether billings are ahead of or behind the work performed
- Whether any contracts are heading toward a loss

> **EXAM ALERT:** Prepare for WIP from every angle -- calculation, interpretation, financial statement impact, bonding implications, and red flag detection.

### Who Uses the WIP Schedule

| Stakeholder | What They Look For |
|---|---|
| **Bankers / Lenders** | Cash flow risk, under-billings (cash tied up in work), overall profitability |
| **Sureties / Bonding Companies** | Profit fade, over-billings, loss contracts, ability to complete backlog |
| **Owners / Clients** | Project status, billing accuracy, change order impact |
| **Management / Executives** | Job profitability, estimating accuracy, resource allocation |
| **CPAs / Auditors** | Revenue recognition accuracy, loss contract identification, estimate reasonableness |
| **Project Managers** | Cost performance, budget adherence, estimate-to-complete accuracy |

### How Often It Should Be Prepared

**Monthly at minimum.** Many well-run contractors prepare WIP schedules:

- **Monthly** -- Standard best practice
- **At every pay application** -- Ties WIP to billing cycles
- **Quarterly** -- Minimum for financial reporting purposes
- **At year-end** -- Required for audited financial statements

> **EXAM ALERT:** If a question asks about the recommended frequency for WIP preparation, the answer is **monthly**. Annual or quarterly preparation is considered insufficient for effective project management.

### The WIP as the "Heartbeat" of a Construction Company

Think of the WIP schedule the way a doctor thinks of a patient's vital signs. It tells you:

- **Pulse** (cash flow): Are billings keeping pace with costs?
- **Blood pressure** (profitability): Are margins holding or eroding?
- **Temperature** (risk): Are any jobs running a fever (cost overruns)?
- **Respiration** (capacity): Can the company take on more work?

A contractor who does not maintain an accurate, current WIP schedule is flying blind.

---

## 2. WIP Schedule Components

Every WIP schedule contains these core components. **Know every one of them cold.**

### Contract Price

**Original contract amount + approved change orders = Total contract price**

- Include **approved** change orders
- On a basic WIP problem, leave pending or unapproved change orders and claims out until approved
- Under ASC 606 the fuller rule is: if the change is enforceable but the price is not settled, or a claim has a legal basis, include the amount only to the extent it is **probable** that a significant reversal of revenue will not occur (variable consideration and the constraint)

> **EXAM ALERT:** A common exam trap involves including unapproved change orders in the contract price. Unless the question states the change order is approved, or gives you facts that satisfy the ASC 606 constraint, do not include it.

### Total Estimated Cost

The **total projected cost** to complete the entire contract from start to finish.

- Includes all costs incurred to date PLUS estimated costs to complete
- Must be updated regularly (monthly) based on current conditions
- This is the most subjective and most important number on the WIP

**Total Estimated Cost = Costs Incurred to Date + Estimated Costs to Complete**

### Costs Incurred to Date

All costs **actually spent** on the project through the reporting date:

- Labor (direct and allocated)
- Materials (installed). Uninstalled materials need care: if the contractor still controls them they are inventory, and large third-party items that meet ASC 606-10-55-21(b) are excluded from the % complete calculation and earn revenue equal to cost
- Subcontractor costs
- Equipment costs
- Other direct costs (permits, engineering, etc.)

### Estimated Costs to Complete

The **remaining cost** needed to finish the project from the reporting date forward.

**Estimated Costs to Complete = Total Estimated Cost - Costs Incurred to Date**

> **EXAM ALERT:** This is where manipulation happens. Understating costs to complete artificially inflates profit. Auditors focus heavily on this number.

### Percent Complete (Cost-to-Cost Method)

The **percentage of completion** is calculated using the cost-to-cost method:

```
Percent Complete = Costs Incurred to Date / Total Estimated Cost
```

> **EXAM ALERT:** Cost-to-cost is the method to know best. Other methods exist (units of delivery, labor hours, engineering estimates).

### Earned Revenue

The revenue the company has **earned** based on work performed:

```
Earned Revenue = Percent Complete x Contract Price
```

This is **NOT** the same as billings. Earned revenue is based on work performed; billings are based on invoices sent.

### Total Billings to Date

The total amount **invoiced** to the owner/client through the reporting date. Billings are a cash flow event, not a revenue event.

### Over-Billings (Billings in Excess of Costs and Estimated Earnings)

When **billings exceed earned revenue**:

```
Over-Billings = Total Billings - Earned Revenue  (when billings > earned revenue)
```

- Reported on the **balance sheet as a CURRENT LIABILITY**
- Represents amounts billed for work **not yet performed**
- The contractor owes performance, not cash

> **EXAM ALERT:** Over-billings are a **LIABILITY**. Balance sheet classification is a classic question. ASC 606 calls this a **contract liability**.

### Under-Billings (Costs and Estimated Earnings in Excess of Billings)

When **earned revenue exceeds billings**:

```
Under-Billings = Earned Revenue - Total Billings  (when earned revenue > billings)
```

- Reported on the **balance sheet as a CURRENT ASSET**
- Represents work performed but **not yet billed**
- The contractor is owed money for work already done

> **EXAM ALERT:** Under-billings are an **ASSET** (a **contract asset** in ASC 606 terms). Excessive under-billings are a red flag for cash flow problems.

### Gross Profit Recognized to Date

```
Gross Profit to Date = Earned Revenue to Date - Costs Incurred to Date
```

### Gross Profit Remaining

```
Gross Profit Remaining = Total Estimated Gross Profit - Gross Profit Recognized to Date
```

Where:

```
Total Estimated Gross Profit = Contract Price - Total Estimated Cost
```

---

## 3. Step-by-Step WIP Calculation

Follow these steps in order for every WIP calculation. **Memorize this sequence.**

### Step 1: Determine the Contract Price

```
Contract Price = Original Contract + Approved Change Orders
```

### Step 2: Determine Total Estimated Cost

```
Total Estimated Cost = Costs to Date + Estimated Costs to Complete
```

### Step 3: Calculate Percent Complete

```
% Complete = Costs to Date / Total Estimated Cost
```

### Step 4: Calculate Earned Revenue

```
Earned Revenue = % Complete x Contract Price
```

### Step 5: Calculate Gross Profit to Date

```
Gross Profit to Date = Earned Revenue - Costs to Date
```

### Step 6: Determine Over/Under Billing

```
If Billings > Earned Revenue --> Over-Billed (LIABILITY)
If Earned Revenue > Billings --> Under-Billed (ASSET)
```

### Step 7: Calculate the Over/Under Billing Amount

```
Over/Under Billing = |Earned Revenue - Total Billings|
```

### Quick Reference Formula Card

| Item | Formula |
|---|---|
| % Complete | Costs to Date / Total Estimated Cost |
| Earned Revenue | % Complete x Contract Price |
| Total Est. Gross Profit | Contract Price - Total Estimated Cost |
| Gross Profit to Date | Earned Revenue - Costs to Date |
| Over-Billing | Billings - Earned Revenue (when positive = LIABILITY) |
| Under-Billing | Earned Revenue - Billings (when positive = ASSET) |

---

## 4. Worked Example 1: Standard Profitable Contract

### Scenario: Highway Resurfacing Project

| Given Information | Amount |
|---|---|
| Contract Price | $10,000,000 |
| Total Estimated Cost | $8,500,000 |
| Costs Incurred to Date | $4,250,000 |
| Billings to Date | $4,800,000 |

### Step-by-Step Calculation

**Step 1: Contract Price** = $10,000,000 (given, no change orders)

**Step 2: Total Estimated Cost** = $8,500,000 (given)

- Estimated Costs to Complete = $8,500,000 - $4,250,000 = **$4,250,000**

**Step 3: Percent Complete**

```
% Complete = $4,250,000 / $8,500,000 = 50.00%
```

**Step 4: Earned Revenue**

```
Earned Revenue = 50.00% x $10,000,000 = $5,000,000
```

**Step 5: Gross Profit to Date**

```
Gross Profit to Date = $5,000,000 - $4,250,000 = $750,000
```

**Step 6: Over/Under Billing**

```
Earned Revenue ($5,000,000) > Billings ($4,800,000) --> UNDER-BILLED
```

**Step 7: Under-Billing Amount**

```
Under-Billing = $5,000,000 - $4,800,000 = $200,000 (ASSET)
```

### Summary

| Line Item | Amount |
|---|---|
| Contract Price | $10,000,000 |
| Total Estimated Cost | $8,500,000 |
| Total Estimated Gross Profit | $1,500,000 |
| Costs to Date | $4,250,000 |
| % Complete | 50.00% |
| Earned Revenue | $5,000,000 |
| Gross Profit to Date | $750,000 |
| Billings to Date | $4,800,000 |
| **Under-Billing (ASSET)** | **$200,000** |

### Journal Entries

**To recognize revenue and costs:**

| Account | Debit | Credit |
|---|---|---|
| Construction in Progress (CIP) | $4,250,000 | |
| Cash / Accounts Payable | | $4,250,000 |
| Accounts Receivable | $4,800,000 | |
| Billings on Construction in Progress | | $4,800,000 |
| Cost of Construction | $4,250,000 | |
| Construction in Progress (CIP) -- gross profit | $750,000 | |
| Revenue from Long-Term Contracts | | $5,000,000 |

After these entries CIP is $4,250,000 + $750,000 = $5,000,000, and Billings on CIP is $4,800,000. The two are netted on the balance sheet.

**Note:** In practice, CIP accumulates costs during the period, and the revenue/cost recognition entries are made as adjusting entries.

### Balance Sheet Impact

| Classification | Account | Amount |
|---|---|---|
| **Current Asset** | Costs and Estimated Earnings in Excess of Billings (Under-Billings) | $200,000 |

The CIP account shows: $5,000,000 (earned) - $4,800,000 (billed) = $200,000 net asset.

---

## 5. Worked Example 2: Over-Billed Contract

### Scenario: Commercial Office Buildout

| Given Information | Amount |
|---|---|
| Contract Price | $5,000,000 |
| Total Estimated Cost | $4,200,000 |
| Costs Incurred to Date | $1,260,000 |
| Billings to Date | $2,000,000 |

### Step-by-Step Calculation

**Step 1: Contract Price** = $5,000,000

**Step 2: Total Estimated Cost** = $4,200,000

- Estimated Costs to Complete = $4,200,000 - $1,260,000 = **$2,940,000**

**Step 3: Percent Complete**

```
% Complete = $1,260,000 / $4,200,000 = 30.00%
```

**Step 4: Earned Revenue**

```
Earned Revenue = 30.00% x $5,000,000 = $1,500,000
```

**Step 5: Gross Profit to Date**

```
Gross Profit to Date = $1,500,000 - $1,260,000 = $240,000
```

**Step 6: Over/Under Billing**

```
Billings ($2,000,000) > Earned Revenue ($1,500,000) --> OVER-BILLED
```

**Step 7: Over-Billing Amount**

```
Over-Billing = $2,000,000 - $1,500,000 = $500,000 (LIABILITY)
```

### Summary

| Line Item | Amount |
|---|---|
| Contract Price | $5,000,000 |
| Total Estimated Cost | $4,200,000 |
| Total Estimated Gross Profit | $800,000 |
| Costs to Date | $1,260,000 |
| % Complete | 30.00% |
| Earned Revenue | $1,500,000 |
| Gross Profit to Date | $240,000 |
| Billings to Date | $2,000,000 |
| **Over-Billing (LIABILITY)** | **$500,000** |

### Is Over-Billing Good or Bad?

**It depends on context.** Over-billing is a nuanced topic:

**Arguments that over-billing is GOOD:**

- The contractor has received **cash in advance** of performing work
- Positive cash flow -- the owner is financing the contractor's operations
- The contractor can use that cash to fund other projects or earn interest
- Many successful contractors deliberately structure billings to be ahead of costs
- Known as **"using OPM" (Other People's Money)**

**Arguments that over-billing is BAD (or at least a red flag):**

- Excessive over-billing may indicate **front-loading** (billing manipulation)
- If the contractor cannot complete the work, they owe performance or must return funds
- Sureties view large over-billings with suspicion -- it may indicate cash flow desperation
- Over-billings create a **liability** on the balance sheet, which lowers a healthy current ratio. Working capital does not change when the billing is recorded (the receivable or cash rises by the same amount), but it falls short later if the cash has been spent elsewhere
- Owners and their auditors may scrutinize and challenge over-billings

> **EXAM ALERT:** The "correct" exam answer is that **moderate over-billing is generally favorable** for cash flow, but **excessive over-billing is a red flag**. Context matters. The exam may ask you to evaluate whether a pattern of over-billing is appropriate.

### Financial Statement Impact

| Classification | Account | Amount |
|---|---|---|
| **Current Liability** | Billings in Excess of Costs and Estimated Earnings (Over-Billings) | $500,000 |

This $500,000 appears as a current liability. The matching debit is in receivables or cash, so billing ahead does not by itself reduce working capital; it lowers the current ratio (when above 1.0) and commits the contractor to future work that is already paid for.

---

## 6. Worked Example 3: Under-Billed Contract

### Scenario: Public School Renovation

| Given Information | Amount |
|---|---|
| Contract Price | $3,000,000 |
| Total Estimated Cost | $2,600,000 |
| Costs Incurred to Date | $1,950,000 |
| Billings to Date | $1,800,000 |

### Step-by-Step Calculation

**Step 1: Contract Price** = $3,000,000

**Step 2: Total Estimated Cost** = $2,600,000

- Estimated Costs to Complete = $2,600,000 - $1,950,000 = **$650,000**

**Step 3: Percent Complete**

```
% Complete = $1,950,000 / $2,600,000 = 75.00%
```

**Step 4: Earned Revenue**

```
Earned Revenue = 75.00% x $3,000,000 = $2,250,000
```

**Step 5: Gross Profit to Date**

```
Gross Profit to Date = $2,250,000 - $1,950,000 = $300,000
```

**Step 6: Over/Under Billing**

```
Earned Revenue ($2,250,000) > Billings ($1,800,000) --> UNDER-BILLED
```

**Step 7: Under-Billing Amount**

```
Under-Billing = $2,250,000 - $1,800,000 = $450,000 (ASSET)
```

### Summary

| Line Item | Amount |
|---|---|
| Contract Price | $3,000,000 |
| Total Estimated Cost | $2,600,000 |
| Total Estimated Gross Profit | $400,000 |
| Costs to Date | $1,950,000 |
| % Complete | 75.00% |
| Earned Revenue | $2,250,000 |
| Gross Profit to Date | $300,000 |
| Billings to Date | $1,800,000 |
| **Under-Billing (ASSET)** | **$450,000** |

### Why Under-Billing Is Risky

Under-billings mean the contractor has **performed work but not yet billed for it**. This creates several risks:

1. **Cash flow strain**: The contractor has spent $1,950,000 but only billed $1,800,000 -- they are financing $150,000 of the owner's project out of pocket (just on a cash basis), and on an earned basis, $450,000 of earned revenue is not yet billed.

2. **Collection risk**: If the owner disputes the work or becomes insolvent, the contractor may never collect for work already performed.

3. **Working capital consumption**: Under-billings tie up cash that could be used elsewhere.

4. **Retainage compounds the problem**: If 10% retainage applies, the contractor has even less cash available.

5. **Banking concern**: Lenders view large under-billings as a sign of poor billing practices or disputes with owners.

### Cash Flow Impact

| Cash Flow Item | Amount |
|---|---|
| Cash spent on costs | ($1,950,000) |
| Cash received from billings (assuming full collection) | $1,800,000 |
| **Net cash outflow on this project** | **($150,000)** |

The contractor is funding $150,000 of this project from other sources. Add retainage and slow-paying owners, and the cash drain gets worse.

> **EXAM ALERT:** Under-billings are an asset, but they represent **cash the contractor has NOT received**. Large under-billings are a warning sign for both bankers and sureties.

---

## 7. Worked Example 4: Loss Contract

### Scenario: Restaurant Buildout Gone Wrong

| Given Information | Amount |
|---|---|
| Contract Price | $2,000,000 |
| Total Estimated Cost | $2,300,000 |
| Costs Incurred to Date | $800,000 |
| Billings to Date | $700,000 |

### The Critical Rule for Loss Contracts

> **EXAM ALERT -- THIS IS CRITICAL:** Under **GAAP (ASC 605-35-25-45 to 46)**, when a contract is estimated to result in a loss, the **ENTIRE estimated loss must be recognized IMMEDIATELY** -- not ratably over the life of the contract. This is true regardless of the percentage of completion. (For **income tax**, there is no loss provision. Under tax PCM the loss comes through as costs are incurred; under CCM it is generally deferred until completion. Either way there is a book-tax difference.)

### Step-by-Step Calculation

**Step 1: Contract Price** = $2,000,000

**Step 2: Total Estimated Cost** = $2,300,000

- Estimated Costs to Complete = $2,300,000 - $800,000 = **$1,500,000**

**Step 3: Identify the Loss**

```
Total Estimated Gross Profit = $2,000,000 - $2,300,000 = ($300,000) LOSS
```

**This is a LOSS CONTRACT. Special rules apply.**

**Step 4: Percent Complete**

```
% Complete = $800,000 / $2,300,000 = 34.78%
```

**Step 5: Earned Revenue**

```
Earned Revenue = 34.78% x $2,000,000 = $695,652
```

**Step 6: Gross Profit (Loss) to Date -- Before Loss Provision**

```
Gross Profit to Date = $695,652 - $800,000 = ($104,348) loss recognized through normal POC
```

**Step 7: Calculate the Provision for Loss**

The total estimated loss is $300,000. Normal percentage-of-completion accounting has already recognized $104,348 of that loss. The remaining loss must be recognized immediately as a **provision for loss**:

```
Total Estimated Loss:                    ($300,000)
Loss Already Recognized through POC:     ($104,348)
Additional Provision for Loss:           ($195,652)
```

**Step 8: Total Loss Recognized This Period**

```
Total Loss Recognized = $104,348 (POC) + $195,652 (provision) = $300,000
```

The **entire $300,000 estimated loss** is recognized in the current period.

**Step 9: Over/Under Billing**

```
Earned Revenue ($695,652) < Billings ($700,000) --> OVER-BILLED (barely)
Over-Billing = $700,000 - $695,652 = $4,348 (LIABILITY)
```

### Summary

| Line Item | Amount |
|---|---|
| Contract Price | $2,000,000 |
| Total Estimated Cost | $2,300,000 |
| Total Estimated Loss | ($300,000) |
| Costs to Date | $800,000 |
| % Complete | 34.78% |
| Earned Revenue | $695,652 |
| Loss from POC | ($104,348) |
| Additional Provision for Loss | ($195,652) |
| **Total Loss Recognized** | **($300,000)** |
| Billings to Date | $700,000 |
| Over-Billing (LIABILITY) | $4,348 |

### Journal Entries for Loss Recognition

**Normal POC recognition:**

| Account | Debit | Credit |
|---|---|---|
| Cost of Construction | $800,000 | |
| Revenue from Long-Term Contracts | | $695,652 |
| Construction in Progress (CIP) | | $104,348 |

The $104,348 loss appears in the income statement as cost in excess of revenue. No separate "loss" debit is needed; adding one would leave the entry out of balance.

**Provision for estimated loss on uncompleted contract:**

| Account | Debit | Credit |
|---|---|---|
| Cost of Construction (Provision for Loss) | $195,652 | |
| Estimated Loss on Uncompleted Contracts (liability) | | $195,652 |

The provision is reported as additional contract cost, not as a reduction of revenue. Total effect on income: $104,348 + $195,652 = $300,000.

> **EXAM ALERT:** The provision for loss creates a **LIABILITY** on the balance sheet. It is separate from the over/under billing calculation. Do not confuse the two.

### Why Immediate Loss Recognition Matters

This is a **conservatism principle** application:

- **Gains** are recognized over time as earned (percentage-of-completion)
- **Losses** are recognized immediately when identified (full amount)
- This asymmetry is intentional -- it prevents companies from hiding known losses
- Failure to recognize a loss is a GAAP departure, and a **misstatement** the auditor will evaluate for materiality

---

## 8. Worked Example 5: Multi-Period WIP (Year 1, Year 2, Year 3)

### Scenario: Municipal Water Treatment Plant

| Contract Information | Amount |
|---|---|
| Original Contract Price | $15,000,000 |
| Estimated Duration | 3 years |

This example shows how WIP flows across multiple accounting periods, including a cost estimate revision.

---

### Year 1: 30% Complete

| Year 1 Data | Amount |
|---|---|
| Total Estimated Cost (original) | $12,000,000 |
| Costs Incurred in Year 1 | $3,600,000 |
| Billings in Year 1 | $4,000,000 |

**Calculations:**

```
% Complete = $3,600,000 / $12,000,000 = 30.00%
Earned Revenue = 30.00% x $15,000,000 = $4,500,000
Gross Profit to Date = $4,500,000 - $3,600,000 = $900,000
Over/Under Billing = $4,500,000 - $4,000,000 = $500,000 Under-Billed (ASSET)
```

| Year 1 Summary | Amount |
|---|---|
| Revenue Recognized (Year 1) | $4,500,000 |
| Cost of Revenue (Year 1) | $3,600,000 |
| Gross Profit (Year 1) | $900,000 |
| Cumulative Billings | $4,000,000 |
| Under-Billing | $500,000 |

---

### Year 2: 70% Complete (with Cost Revision)

At the start of Year 2, the project manager revises the total estimated cost **upward** due to unforeseen site conditions:

| Year 2 Data | Amount |
|---|---|
| **Revised** Total Estimated Cost | $13,000,000 (was $12,000,000) |
| Costs Incurred in Year 2 | $5,500,000 |
| Cumulative Costs to Date | $9,100,000 ($3,600,000 + $5,500,000) |
| Billings in Year 2 | $5,800,000 |
| Cumulative Billings | $9,800,000 ($4,000,000 + $5,800,000) |

**Calculations:**

```
% Complete = $9,100,000 / $13,000,000 = 70.00%
Cumulative Earned Revenue = 70.00% x $15,000,000 = $10,500,000
Cumulative Gross Profit = $10,500,000 - $9,100,000 = $1,400,000
```

**Year 2 Period Amounts (Cumulative - Prior Periods):**

```
Year 2 Revenue = $10,500,000 - $4,500,000 = $6,000,000
Year 2 Cost of Revenue = $9,100,000 - $3,600,000 = $5,500,000
Year 2 Gross Profit = $1,400,000 - $900,000 = $500,000
```

**Over/Under Billing:**

```
Cumulative Earned Revenue ($10,500,000) > Cumulative Billings ($9,800,000)
Under-Billing = $10,500,000 - $9,800,000 = $700,000 (ASSET)
```

| Year 2 Summary | Cumulative | Year 2 Only |
|---|---|---|
| Revenue | $10,500,000 | $6,000,000 |
| Cost of Revenue | $9,100,000 | $5,500,000 |
| Gross Profit | $1,400,000 | $500,000 |
| Billings | $9,800,000 | $5,800,000 |
| Under-Billing | $700,000 | -- |

> **EXAM ALERT:** Notice that gross profit **dropped** from $900,000 in Year 1 to $500,000 in Year 2 even though more work was done. This is because the cost estimate was revised upward. The revised total estimated gross profit is now $2,000,000 ($15M - $13M) instead of the original $3,000,000 ($15M - $12M). The cumulative catch-up method adjusts current period recognition. **This is profit fade in action.**

---

### Year 3: 100% Complete (Final True-Up)

| Year 3 Data | Amount |
|---|---|
| Actual Total Cost at Completion | $13,200,000 |
| Costs Incurred in Year 3 | $4,100,000 |
| Cumulative Costs | $13,200,000 |
| Billings in Year 3 | $5,200,000 |
| Cumulative Billings | $15,000,000 |

**Calculations:**

```
% Complete = $13,200,000 / $13,200,000 = 100.00%
Cumulative Earned Revenue = 100% x $15,000,000 = $15,000,000
Cumulative Gross Profit = $15,000,000 - $13,200,000 = $1,800,000
```

**Year 3 Period Amounts:**

```
Year 3 Revenue = $15,000,000 - $10,500,000 = $4,500,000
Year 3 Cost of Revenue = $13,200,000 - $9,100,000 = $4,100,000
Year 3 Gross Profit = $1,800,000 - $1,400,000 = $400,000
```

**Over/Under Billing:**

```
Cumulative Earned Revenue ($15,000,000) = Cumulative Billings ($15,000,000)
Over/Under Billing = $0 (contract complete, fully billed)
```

| Year 3 Summary | Cumulative | Year 3 Only |
|---|---|---|
| Revenue | $15,000,000 | $4,500,000 |
| Cost of Revenue | $13,200,000 | $4,100,000 |
| Gross Profit | $1,800,000 | $400,000 |
| Billings | $15,000,000 | $5,200,000 |
| Over/Under Billing | $0 | -- |

### Three-Year Summary Table

| Item | Year 1 | Year 2 | Year 3 | Total |
|---|---|---|---|---|
| Revenue | $4,500,000 | $6,000,000 | $4,500,000 | $15,000,000 |
| Cost of Revenue | $3,600,000 | $5,500,000 | $4,100,000 | $13,200,000 |
| Gross Profit | $900,000 | $500,000 | $400,000 | $1,800,000 |
| GP Margin | 20.0% | 8.3% | 8.9% | 12.0% |

**Key observations:**
- Original estimated GP was $3,000,000 (20.0% margin)
- Actual GP was $1,800,000 (12.0% margin)
- Total **profit fade was $1,200,000**: $1,000,000 from the Year 2 cost revision and $200,000 from the final Year 3 costs
- Year 2 and Year 3 bore the impact of the original underestimate

---

## 9. Fade Analysis

### What Is Fade?

**Fade** is the difference between the **originally estimated gross profit** on a contract and the **current estimated (or actual) gross profit**. It measures how well the company's estimating department predicted job profitability.

```
Fade = Original Estimated Gross Profit - Current Estimated Gross Profit
```

- **Positive fade** (profit eroding): Current estimate is LOWER than original --> the job is doing WORSE than expected
- **Negative fade** (profit improving): Current estimate is HIGHER than original --> the job is doing BETTER than expected

> **Note on terminology:** The industry is not perfectly consistent. Some practitioners define "positive fade" as good (profit improving) and "negative fade" as bad. On the CCIFP exam, focus on the concept: **Is profit growing or shrinking relative to the original estimate?** The exam will make the direction clear in context.

### How to Calculate Fade

| Metric | Formula |
|---|---|
| Original Estimated Gross Profit | Original Contract Price - Original Estimated Cost |
| Current Estimated Gross Profit | Current Contract Price - Current Estimated Cost |
| Fade Amount | Original Est. GP - Current Est. GP |
| Fade Percentage | Fade Amount / Original Estimated Gross Profit |

### Worked Example of Fade Analysis

Using the Water Treatment Plant from Example 5:

| Metric | Original Estimate | Year 2 Revised | At Completion |
|---|---|---|---|
| Contract Price | $15,000,000 | $15,000,000 | $15,000,000 |
| Total Estimated Cost | $12,000,000 | $13,000,000 | $13,200,000 |
| Estimated Gross Profit | $3,000,000 | $2,000,000 | $1,800,000 |
| Est. GP Margin | 20.0% | 13.3% | 12.0% |
| **Fade Amount** | -- | **$1,000,000** | **$1,200,000** |
| **Fade Percentage** | -- | **33.3%** | **40.0%** |

The job faded $1,200,000 -- meaning 40% of the originally estimated profit evaporated.

### Why Fade Matters

| Stakeholder | Why Fade Matters to Them |
|---|---|
| **Management** | Indicates estimating accuracy; drives corrective action on current and future bids |
| **Sureties** | Consistent profit fade erodes confidence in the contractor's ability to estimate and execute; may reduce bonding capacity |
| **Bankers** | Fade reduces profitability and may indicate future cash flow problems |
| **Auditors** | Patterns of fade (especially reversals at year-end) may indicate manipulation |

### Red Flags in Fade Patterns

Watch for these warning signs:

1. **Consistent fade across all jobs** -- The estimating department is systematically too optimistic. Bids are too low.

2. **Large fade on jobs near completion** -- Costs to complete were understated for months. Either incompetence or deliberate manipulation.

3. **Fade only appearing at year-end** -- Management may be delaying bad news or manipulating quarterly/interim financials.

4. **Fade reversals** -- A job shows fade one period, then "recovers" the next. This may indicate smoothing or manipulation rather than genuine cost recovery.

5. **New jobs showing fade immediately** -- The bid was too low from the start, or unexpected conditions were encountered.

6. **Fade concentrated in one project manager's jobs** -- A specific PM may be poor at estimating or managing costs.

> **EXAM ALERT:** The exam may present a fade analysis and ask you to identify the red flag or recommend corrective action. Know the common patterns.

---

## 10. Impact on Financial Statements

### Balance Sheet

**Current Assets:**

| Account | Description |
|---|---|
| Costs and Estimated Earnings in Excess of Billings (Under-Billings) -- "contract assets" | Work performed but not yet billed, plus billed retainage that is still conditional (see below), net by contract. SUM of all contracts in an asset position. |
| Retainage Receivable | Amounts billed but held back by owners, **only if nothing but the passage of time remains** before payment is due |

**Retainage under ASC 606:** Retainage that still depends on completing the work or on acceptance is conditional, so it belongs in the net contract asset or liability for that contract, even though it has been billed. See the [FASB staff paper (April 2025)](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf). The problems in this guide ignore retainage to keep the arithmetic clear.

**Current Liabilities:**

| Account | Description |
|---|---|
| Billings in Excess of Costs and Estimated Earnings (Over-Billings) -- "contract liabilities" | Amounts billed but not yet earned. SUM of all over-billed contracts. |
| Provision for Loss on Uncompleted Contracts | Remaining loss on contracts expected to lose money |

> **EXAM ALERT -- CRITICAL NETTING RULE:** Over-billings and under-billings are **netted by contract**, not across contracts. Each contract is either over-billed OR under-billed. Then all over-billed contracts are summed into one liability, and all under-billed contracts are summed into one asset. You do **NOT** net the total over-billings against total under-billings into a single number.

**Example of proper netting:**

| Contract | Over-Billing | Under-Billing |
|---|---|---|
| Job A | -- | $200,000 |
| Job B | $500,000 | -- |
| Job C | -- | $450,000 |
| Job D | $100,000 | -- |
| **Balance Sheet Totals** | **$600,000 (Liability)** | **$650,000 (Asset)** |

You would NOT report a single net under-billing of $50,000. Both the $600,000 liability and $650,000 asset appear separately on the balance sheet.

### Income Statement

Under percentage-of-completion:

| Line Item | Source |
|---|---|
| **Contract Revenue** | Earned revenue (% complete x contract price) |
| **Cost of Contract Revenue** | Actual costs incurred during the period |
| **Gross Profit** | Revenue minus cost of revenue |
| **Provision for Loss on Contracts** | Additional loss recognized on loss contracts (often shown separately) |

### Key Ratios Affected by WIP

| Ratio | Formula | How WIP Affects It |
|---|---|---|
| **Current Ratio** | Current Assets / Current Liabilities | Under-billings add to assets; over-billings add to liabilities. Billing in advance adds equally to both sides, which pulls a ratio above 1.0 down |
| **Working Capital** | Current Assets - Current Liabilities | Changes when **profit** is recognized (or a loss provision is booked), not when a bill is sent |
| **Gross Profit Margin** | Gross Profit / Revenue | Directly determined by WIP calculations |
| **Debt-to-Equity** | Total Liabilities / Equity | Over-billings add to liabilities; profit recognition builds equity |
| **Revenue Growth** | YoY Revenue Change | Revenue is driven by % complete, not billings |
| **Backlog** | Remaining contract value | Contract price minus earned revenue to date |

### How WIP Affects Bonding Capacity

Sureties use rules of thumb to determine how much bonding a contractor can handle:

| Rule of Thumb | Formula |
|---|---|
| **Single Job Limit** | About 10x **adjusted** working capital (range 10-15x) |
| **Aggregate Bonding** | 10-20x adjusted working capital, also tested at about 10x net worth; the **lesser** governs |
| **Working Capital Calculation** | Current Assets - Current Liabilities, then reduced for items the surety discounts: old receivables, related-party notes, inventory, prepaids, and unsupported under-billings |

These are rules of thumb, not standards; each surety sets its own ([UHY](https://uhy-us.com/insights/news/2026/august/a-contractor-s-guide-to-increasing-bonding-capacity), [Procore](https://www.procore.com/library/bonding-capacity)).

**Example:**

```
Adjusted Working Capital = $2,500,000
Single Job Limit (10x) = $25,000,000
Aggregate Limit (15x) = $37,500,000
```

The surety then decides that $500,000 of under-billings is unsupported (no approved change order), so adjusted working capital drops to $2,000,000:

```
Revised Single Job Limit (10x) = $20,000,000 (lost $5.0M capacity)
Revised Aggregate Limit (15x) = $30,000,000 (lost $7.5M capacity)
```

> **EXAM ALERT:** Understand that WIP has a **multiplied effect** on bonding capacity through the working capital multiplier. A profit write-down or a disallowed under-billing hits capacity at 10 to 20 times its amount. Billing ahead with the cash still in the bank does not.

---

## 11. Impact on Bonding

### How Sureties Read WIP Schedules

Sureties analyze WIP schedules with a fine-tooth comb. Here is what they examine:

**1. Profit Fade Analysis**

- Compare original estimated profit to current estimated profit on every open job
- Track fade trends over multiple reporting periods
- Consistent fade = estimating department is unreliable

**2. Over-Billing / Under-Billing Patterns**

- Moderate over-billing is acceptable (positive cash flow)
- Excessive over-billing suggests front-loading or desperation for cash
- Large under-billings indicate poor billing practices or disputes
- The **ratio of billings to earned revenue** is closely watched

**3. Loss Contracts**

- Any contract with estimated cost exceeding contract price
- Have losses been properly recognized?
- Are there contracts approaching breakeven that might flip to losses?

**4. Cost-to-Complete Estimates**

- Are remaining cost estimates reasonable given work remaining?
- Do estimates show consistent optimism (always assuming costs will decrease)?
- Are there "hockey stick" cost-to-complete patterns (large remaining costs on nearly complete jobs)?

**5. Concentration Risk**

- One large contract dominating the backlog
- Heavy reliance on a single owner or market sector
- Geographic concentration

### Red Flags Sureties Look For

| Red Flag | What It Means |
|---|---|
| All jobs over-billed | Cash flow desperation; may be front-loading |
| All jobs under-billed | Poor billing practices; cash flow risk |
| Large fade on multiple jobs | Estimating is unreliable; past profits may reverse |
| No loss contracts ever | Contractor may not be writing down troubled jobs |
| Jobs at 90%+ with large remaining costs | Costs to complete may be understated |
| Sudden improvement in estimates near year-end | Potential manipulation to hit financial targets |
| Old jobs not closing out | Disputed claims, punch list issues, or avoided write-downs |

### Optimizing WIP for Maximum Bonding Capacity

Legitimate strategies to present the strongest WIP:

1. **Bill promptly** -- Reduce under-billings by billing as soon as work is performed
2. **Update estimates rigorously** -- Current, realistic estimates show competent management
3. **Close out completed jobs** -- Remove old jobs from WIP; recognize final profit/loss
4. **Document change orders** -- Get written approval to include in contract price
5. **Show retainage clearly** -- Disclose the amount and expected collection timing, and follow the receivable vs. contract asset split in Section 10
6. **Present clean schedules** -- Well-organized, detailed WIP builds surety confidence

### Under-Billings vs. Over-Billings: The Surety Perspective

| Billing Status | Surety View |
|---|---|
| **Moderate over-billing** | Positive -- contractor manages cash well |
| **Excessive over-billing** | Negative -- possible front-loading or cash problems |
| **Moderate under-billing** | Acceptable -- normal on cost-plus or early-stage contracts |
| **Excessive under-billing** | Negative -- cash flow risk, possible collection issues |
| **Mixed portfolio** | Preferred -- mix of over and under billings is normal and healthy |

---

## 12. WIP Manipulation Red Flags

### Front-Loading

**What it is:** Deliberately billing significantly more than earned in early project stages.

**How it works:** The contractor front-loads the schedule of values, assigning high values to early activities (mobilization, site work) and low values to later activities (finishes, closeout).

**Why it is done:** Generates early cash flow, finances other projects with owner's money.

**How to detect:**
- Compare billings to % complete -- billings far exceed earned revenue in early stages
- Review schedule of values for reasonableness
- Compare early-stage billing percentages across similar projects

### Cost Shifting Between Jobs

**What it is:** Charging costs from a troubled job to a healthy job to hide losses.

**How it works:** Labor, equipment, or material charges for Job A (losing money) are coded to Job B (profitable), making Job A look better and Job B look slightly less profitable.

**Why it is done:** Avoids recognizing losses, maintains appearance of estimating accuracy.

**How to detect:**
- Unusual cost spikes on profitable jobs
- Cost reallocation journal entries without clear documentation
- Project managers questioning charges on their jobs
- Jobs that never seem to lose money despite obvious difficulties

### Understating Costs to Complete

**What it is:** Projecting unrealistically low remaining costs to avoid recognizing a loss or profit fade.

**How it works:** The project manager or estimator reports a cost-to-complete figure that is lower than reality, either through optimism bias or deliberate manipulation.

**Why it is done:** Delays bad news, maintains bonding capacity, avoids management scrutiny.

**How to detect:**
- Cost to complete keeps decreasing while physical progress stalls
- Actual monthly costs exceed the remaining cost estimate
- Jobs at 80-90% complete with suspiciously large remaining estimated profit
- Compare historical estimating accuracy (fade analysis)

### Not Writing Down Loss Contracts

**What it is:** Failing to recognize the full estimated loss on a contract that will result in a loss at completion.

**How it works:** Management reports a small profit or breakeven rather than recognizing the loss, deferring the write-down to a future period.

**Why it is done:** Avoids negative impact on current period financials, bonding, and banking relationships.

**How to detect:**
- Contracts with margins significantly below the company's historical average
- Jobs with increasing costs but no revision to total estimated cost
- Compare estimates from project managers to management-approved WIP numbers
- Look for jobs stuck near breakeven for extended periods

### Ignoring Approved Change Orders

**What it is:** Not including approved change orders in the contract price (or including unapproved change orders).

**How it works:** Selectively including or excluding change orders to manipulate earned revenue up or down.

**How to detect:**
- Compare change order log to WIP contract prices
- Verify change order approval documentation
- Look for discrepancies between contract price on WIP and contract price on billing documents

### Inconsistent Cost Allocation Methods

**What it is:** Changing how overhead, equipment, or indirect costs are allocated to contracts to shift profit between jobs.

**How it works:** Changing the allocation base or method between periods to move costs from troubled jobs to healthy jobs.

**How to detect:**
- Compare overhead rates period over period
- Review allocation methodology documentation
- Look for changes in indirect cost percentages across jobs

### Auditor Procedures to Detect WIP Manipulation

| Procedure | What It Detects |
|---|---|
| Compare estimates to actuals on completed jobs | Systematic estimating bias |
| Review cost-to-complete with project managers (independently of CFO/controller) | Management override of PM estimates |
| Analyze fade trends over multiple periods | Patterns of late loss recognition |
| Test cost allocations between jobs | Cost shifting |
| Confirm billings with owners | Front-loading or billing disputes |
| Examine journal entries coded to CIP | Unusual or unsupported cost adjustments |
| Compare WIP schedule to general ledger | Reconciliation differences |
| Review change order documentation | Unapproved items in contract price |

> **EXAM ALERT:** The exam may describe a scenario and ask you to identify the manipulation technique or recommend the audit procedure. Know both the manipulation methods and the detection procedures.

---

## 13. WIP Schedule Template

### Complete WIP Schedule Format

The following template shows all standard columns in a production WIP schedule:

| Col | Column Name | Source |
|---|---|---|
| A | Job Number | Job master file |
| B | Job Name / Description | Job master file |
| C | Original Contract Price | Signed contract |
| D | Approved Change Orders | Change order log |
| E | **Revised Contract Price** (C + D) | Calculated |
| F | Original Estimated Cost | Bid estimate |
| G | **Total Estimated Cost (Current)** | Updated estimate |
| H | **Estimated Gross Profit** (E - G) | Calculated |
| I | **Est. GP Margin %** (H / E) | Calculated |
| J | **Costs Incurred to Date** | Job cost ledger |
| K | **Est. Costs to Complete** (G - J) | Calculated / PM input |
| L | **% Complete** (J / G) | Calculated |
| M | **Earned Revenue** (L x E) | Calculated |
| N | **Gross Profit to Date** (M - J) | Calculated |
| O | **Total Billings to Date** | Billing records |
| P | **Over-Billings** (O - M, if positive) | Calculated (LIABILITY) |
| Q | **Under-Billings** (M - O, if positive) | Calculated (ASSET) |

### Sample WIP Schedule (Markdown Table)

| Job # | Job Name | Contract Price | Total Est. Cost | Est. GP | Costs to Date | Est. to Complete | % Complete | Earned Revenue | GP to Date | Billings | Over-Billing | Under-Billing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2024-01 | Highway Resurface | $10,000,000 | $8,500,000 | $1,500,000 | $4,250,000 | $4,250,000 | 50.0% | $5,000,000 | $750,000 | $4,800,000 | -- | $200,000 |
| 2024-02 | Office Buildout | $5,000,000 | $4,200,000 | $800,000 | $1,260,000 | $2,940,000 | 30.0% | $1,500,000 | $240,000 | $2,000,000 | $500,000 | -- |
| 2024-03 | School Renovation | $3,000,000 | $2,600,000 | $400,000 | $1,950,000 | $650,000 | 75.0% | $2,250,000 | $300,000 | $1,800,000 | -- | $450,000 |
| 2024-04 | Restaurant Buildout | $2,000,000 | $2,300,000 | ($300,000) | $800,000 | $1,500,000 | 34.8% | $695,652 | ($104,348) | $700,000 | $4,348 | -- |
| | **TOTALS** | **$20,000,000** | **$17,600,000** | **$2,400,000** | **$8,260,000** | **$9,340,000** | | **$9,445,652** | **$1,185,652** | **$9,300,000** | **$504,348** | **$650,000** |

**Balance Sheet Presentation:**
- **Current Asset:** Costs and Estimated Earnings in Excess of Billings = **$650,000**
- **Current Liability:** Billings in Excess of Costs and Estimated Earnings = **$504,348**
- **Note:** Job 2024-04 also requires a **provision for loss of $195,652** as a separate liability

---

## 14. Practice Problems

### Problem 1: Basic Percent Complete (Easy)

**Given:**
- Contract Price: $6,000,000
- Total Estimated Cost: $5,000,000
- Costs to Date: $2,000,000

**Calculate:** Percent complete, earned revenue, and gross profit to date.

<details>
<summary><strong>Solution</strong></summary>

```
% Complete = $2,000,000 / $5,000,000 = 40.00%
Earned Revenue = 40% x $6,000,000 = $2,400,000
Gross Profit to Date = $2,400,000 - $2,000,000 = $400,000
```

**Check:** Total estimated GP = $6M - $5M = $1,000,000. At 40% complete, GP should be 40% x $1M = $400,000. Confirmed.
</details>

---

### Problem 2: Over or Under Billing? (Easy)

**Given:**
- Contract Price: $8,000,000
- Total Estimated Cost: $6,400,000
- Costs to Date: $3,200,000
- Billings to Date: $3,600,000

**Calculate:** Percent complete, earned revenue, and determine if over-billed or under-billed. State the amount and balance sheet classification.

<details>
<summary><strong>Solution</strong></summary>

```
% Complete = $3,200,000 / $6,400,000 = 50.00%
Earned Revenue = 50% x $8,000,000 = $4,000,000
Earned Revenue ($4,000,000) > Billings ($3,600,000) = UNDER-BILLED
Under-Billing = $4,000,000 - $3,600,000 = $400,000
```

**Balance Sheet:** $400,000 reported as a **current asset** (Costs and Estimated Earnings in Excess of Billings).
</details>

---

### Problem 3: Loss Contract Recognition (Medium)

**Given:**
- Contract Price: $4,000,000
- Total Estimated Cost: $4,500,000
- Costs to Date: $1,800,000
- Billings to Date: $1,600,000

**Calculate:** Percent complete, earned revenue, loss through POC, provision for additional loss, and total loss recognized.

<details>
<summary><strong>Solution</strong></summary>

```
% Complete = $1,800,000 / $4,500,000 = 40.00%
Earned Revenue = 40% x $4,000,000 = $1,600,000
Total Estimated Loss = $4,000,000 - $4,500,000 = ($500,000)

Loss through POC = $1,600,000 - $1,800,000 = ($200,000)
Provision for Additional Loss = $500,000 - $200,000 = ($300,000)
Total Loss Recognized = ($500,000) -- the ENTIRE estimated loss

Over/Under: Earned Revenue ($1,600,000) = Billings ($1,600,000) --> Neither over nor under billed
```

**Key point:** The full $500,000 loss is recognized immediately. The $300,000 provision appears as a liability on the balance sheet.
</details>

---

### Problem 4: Change Order Impact (Medium)

**Given:**
- Original Contract Price: $7,000,000
- Approved Change Order #1: $400,000
- Pending (Unapproved) Change Order #2: $250,000
- Total Estimated Cost: $6,200,000
- Costs to Date: $3,100,000
- Billings to Date: $3,800,000

**Calculate:** Contract price, percent complete, earned revenue, gross profit, and over/under billing. Explain the treatment of the pending change order.

<details>
<summary><strong>Solution</strong></summary>

```
Contract Price = $7,000,000 + $400,000 = $7,400,000
(Pending CO #2 of $250,000 is EXCLUDED -- not yet approved)

% Complete = $3,100,000 / $6,200,000 = 50.00%
Earned Revenue = 50% x $7,400,000 = $3,700,000
Gross Profit to Date = $3,700,000 - $3,100,000 = $600,000

Billings ($3,800,000) > Earned Revenue ($3,700,000) --> OVER-BILLED
Over-Billing = $3,800,000 - $3,700,000 = $100,000 (LIABILITY)
```

**Change Order Treatment:** The $250,000 pending change order is excluded from the contract price because it has not been approved and the problem gives no facts showing the ASC 606 constraint is met. If work on the pending change has already started, its costs belong in both costs to date and total estimated cost while the revenue does not, which lowers gross profit and can leave the job looking under-billed for unapproved work. Once approved, the contract price increases and earned revenue is recalculated with a cumulative catch-up.
</details>

---

### Problem 5: Multi-Period Revenue Recognition (Medium-Hard)

**Given -- Year 1:**
- Contract Price: $12,000,000
- Total Estimated Cost: $9,600,000
- Costs Incurred Year 1: $2,880,000
- Billings Year 1: $3,200,000

**Given -- Year 2:**
- Revised Total Estimated Cost: $10,200,000
- Costs Incurred Year 2: $4,080,000
- Billings Year 2: $4,500,000

**Calculate:** For each year: percent complete, cumulative earned revenue, current year revenue, current year gross profit, and over/under billing.

<details>
<summary><strong>Solution</strong></summary>

**Year 1:**

```
% Complete = $2,880,000 / $9,600,000 = 30.00%
Earned Revenue (cumulative) = 30% x $12,000,000 = $3,600,000
Year 1 Revenue = $3,600,000
Year 1 Cost of Revenue = $2,880,000
Year 1 Gross Profit = $3,600,000 - $2,880,000 = $720,000

Earned Rev ($3,600,000) > Billings ($3,200,000) --> Under-Billed
Under-Billing = $3,600,000 - $3,200,000 = $400,000 (ASSET)
```

**Year 2:**

```
Cumulative Costs = $2,880,000 + $4,080,000 = $6,960,000
% Complete = $6,960,000 / $10,200,000 = 68.24%
Cumulative Earned Revenue = 68.24% x $12,000,000 = $8,188,235
Year 2 Revenue = $8,188,235 - $3,600,000 = $4,588,235
Year 2 Cost of Revenue = $4,080,000
Year 2 Gross Profit = $4,588,235 - $4,080,000 = $508,235

Cumulative Billings = $3,200,000 + $4,500,000 = $7,700,000
Earned Rev ($8,188,235) > Billings ($7,700,000) --> Under-Billed
Under-Billing = $8,188,235 - $7,700,000 = $488,235 (ASSET)
```

**Note the fade:** Original estimated GP = $2,400,000 (20% margin). Revised estimated GP = $1,800,000 (15% margin). Fade of $600,000.
</details>

---

### Problem 6: Fade Analysis Calculation (Medium)

**Given (Job completed):**
- Original Contract Price: $5,500,000
- Original Estimated Cost: $4,400,000
- Final Actual Cost: $4,950,000
- No change orders

**Calculate:** Original estimated GP, actual GP, fade amount, and fade percentage. Assess estimating accuracy.

<details>
<summary><strong>Solution</strong></summary>

```
Original Estimated GP = $5,500,000 - $4,400,000 = $1,100,000
Original GP Margin = $1,100,000 / $5,500,000 = 20.0%

Actual GP = $5,500,000 - $4,950,000 = $550,000
Actual GP Margin = $550,000 / $5,500,000 = 10.0%

Fade Amount = $1,100,000 - $550,000 = $550,000
Fade Percentage = $550,000 / $1,100,000 = 50.0%
```

**Assessment:** The job lost 50% of its estimated profit -- half the expected margin evaporated. This is a significant fade that would concern sureties and management. Actual cost exceeded the estimate by $550,000 (12.5% of the original $4,400,000 estimate). If this pattern repeats across multiple jobs, bonding capacity and credibility with sureties will suffer.
</details>

---

### Problem 7: WIP Impact on Financial Ratios (Medium-Hard)

**Given balance sheet before WIP adjustments:**
- Current Assets (excluding WIP): $3,000,000
- Current Liabilities (excluding WIP): $2,000,000

**WIP Schedule Results:**
- Total under-billings across all contracts: $800,000
- Total over-billings across all contracts: $350,000

**Calculate:** Current ratio and working capital both before and after WIP adjustments.

<details>
<summary><strong>Solution</strong></summary>

**Before WIP:**

```
Current Ratio = $3,000,000 / $2,000,000 = 1.50
Working Capital = $3,000,000 - $2,000,000 = $1,000,000
```

**After WIP:**

```
Current Assets = $3,000,000 + $800,000 (under-billings) = $3,800,000
Current Liabilities = $2,000,000 + $350,000 (over-billings) = $2,350,000

Current Ratio = $3,800,000 / $2,350,000 = 1.62
Working Capital = $3,800,000 - $2,350,000 = $1,450,000
```

**Impact:**
- Current ratio improved from 1.50 to 1.62
- Working capital increased from $1,000,000 to $1,450,000
- Rule-of-thumb single job capacity (10x working capital) moved from $10.0M to $14.5M

**Caution:** The $800,000 in under-billings represents cash NOT received, so the better ratios may mask a cash flow problem. A surety that gives no credit for unsupported under-billings would compute adjusted working capital of $3,000,000 - $2,350,000 = $650,000, or about $6.5M of single job capacity.
</details>

---

### Problem 8: Complex Loss Contract with Prior Profit (Hard)

**A contract was profitable in Year 1 but becomes a loss contract in Year 2.**

**Year 1 Data:**
- Contract Price: $3,000,000
- Total Estimated Cost (Year 1 estimate): $2,400,000
- Costs Incurred Year 1: $720,000
- Billings Year 1: $800,000

**Year 2 Data:**
- Total Estimated Cost (Revised): $3,200,000
- Costs Incurred Year 2: $1,280,000
- Billings Year 2: $900,000

**Calculate:** Year 1 revenue/profit, Year 2 revenue/loss (including loss provision), and cumulative over/under billing at end of Year 2.

<details>
<summary><strong>Solution</strong></summary>

**Year 1 (Profitable):**

```
% Complete = $720,000 / $2,400,000 = 30.00%
Earned Revenue = 30% x $3,000,000 = $900,000
GP Year 1 = $900,000 - $720,000 = $180,000
Under-Billing = $900,000 - $800,000 = $100,000 (ASSET)
```

**Year 2 (Loss Contract):**

```
Cumulative Costs = $720,000 + $1,280,000 = $2,000,000
% Complete = $2,000,000 / $3,200,000 = 62.50%
Cumulative Earned Revenue = 62.50% x $3,000,000 = $1,875,000

Year 2 Revenue = $1,875,000 - $900,000 = $975,000
Year 2 Cost of Revenue = $1,280,000
Year 2 Gross Loss (from POC) = $975,000 - $1,280,000 = ($305,000)

Total Estimated Loss = $3,000,000 - $3,200,000 = ($200,000)
Cumulative loss through POC = $1,875,000 - $2,000,000 = ($125,000)
Additional Provision = $200,000 - $125,000 = ($75,000)

Total Year 2 Loss = ($305,000) + ($75,000) = ($380,000)
```

The Year 2 loss is larger than the $200,000 contract loss because it also reverses the $180,000 of profit booked in Year 1.

**Verification:**

```
Year 1 Profit:            $180,000
Year 2 Total Loss:      ($380,000)
Net to Date:             ($200,000) = Total Estimated Loss. Correct.
```

**Over/Under Billing at End of Year 2:**

```
Cumulative Billings = $800,000 + $900,000 = $1,700,000
Cumulative Earned Revenue = $1,875,000
Under-Billing = $1,875,000 - $1,700,000 = $175,000 (ASSET)
```

**Plus a Provision for Loss liability of $75,000.**
</details>

---

### Problem 9: Multiple Contracts -- Balance Sheet Presentation (Hard)

**A contractor has four open contracts:**

| Contract | Earned Revenue | Billings |
|---|---|---|
| Job Alpha | $2,400,000 | $2,100,000 |
| Job Beta | $1,800,000 | $2,200,000 |
| Job Gamma | $3,500,000 | $3,500,000 |
| Job Delta | $950,000 | $800,000 |

**Additionally, Job Beta has a total estimated loss of $150,000, of which $60,000 has been recognized through normal POC.**

**Determine:** The balance sheet presentation of all WIP-related accounts.

<details>
<summary><strong>Solution</strong></summary>

**Step 1: Classify each contract:**

| Contract | Earned Revenue | Billings | Status | Amount |
|---|---|---|---|---|
| Job Alpha | $2,400,000 | $2,100,000 | Under-Billed | $300,000 |
| Job Beta | $1,800,000 | $2,200,000 | Over-Billed | $400,000 |
| Job Gamma | $3,500,000 | $3,500,000 | Even | $0 |
| Job Delta | $950,000 | $800,000 | Under-Billed | $150,000 |

**Step 2: Aggregate by classification (do NOT net across classifications):** Under-billings $300,000 + $150,000 = $450,000. Over-billings $400,000.

**Step 3: Loss provision for Job Beta:**

```
Total Estimated Loss: $150,000
Recognized through POC: $60,000
Additional Provision: $150,000 - $60,000 = $90,000
```

**Balance Sheet Presentation:**

| Classification | Account | Amount |
|---|---|---|
| **Current Assets** | Costs and Estimated Earnings in Excess of Billings | **$450,000** ($300,000 + $150,000) |
| **Current Liabilities** | Billings in Excess of Costs and Estimated Earnings | **$400,000** |
| **Current Liabilities** | Provision for Loss on Uncompleted Contracts | **$90,000** |

**Net of these three balances:** $450,000 - $400,000 - $90,000 = **($40,000)**.
</details>

---

### Problem 10: Comprehensive WIP -- Exam-Level (Very Hard)

**Acme Construction has the following contract data at December 31:**

| Item | Job 101 | Job 102 | Job 103 |
|---|---|---|---|
| Original Contract Price | $8,000,000 | $4,500,000 | $6,000,000 |
| Approved Change Orders | $500,000 | ($200,000) | $0 |
| Original Estimated Cost | $6,500,000 | $3,800,000 | $5,100,000 |
| Current Estimated Cost | $7,000,000 | $4,600,000 | $4,800,000 |
| Costs to Date | $5,250,000 | $2,300,000 | $2,880,000 |
| Billings to Date | $5,600,000 | $2,100,000 | $3,400,000 |

**Required:**
1. Calculate the complete WIP schedule for all three jobs
2. Determine balance sheet presentation
3. Identify which job(s) require a provision for loss
4. Calculate the fade on each job
5. Calculate Acme's overall gross profit margin on these contracts

<details>
<summary><strong>Solution</strong></summary>

**Job 101:**

```
Contract Price = $8,000,000 + $500,000 = $8,500,000
Total Estimated Cost = $7,000,000
Est. GP = $8,500,000 - $7,000,000 = $1,500,000 (17.6% margin)
% Complete = $5,250,000 / $7,000,000 = 75.00%
Earned Revenue = 75% x $8,500,000 = $6,375,000
GP to Date = $6,375,000 - $5,250,000 = $1,125,000
Billings = $5,600,000
Earned Rev > Billings --> Under-Billed $775,000 (ASSET)
```

**Job 102 (LOSS CONTRACT):**

```
Contract Price = $4,500,000 + ($200,000) = $4,300,000
Total Estimated Cost = $4,600,000
Est. Loss = $4,300,000 - $4,600,000 = ($300,000) -- LOSS!
% Complete = $2,300,000 / $4,600,000 = 50.00%
Earned Revenue = 50% x $4,300,000 = $2,150,000
Loss through POC = $2,150,000 - $2,300,000 = ($150,000)
Provision for Additional Loss = $300,000 - $150,000 = $150,000

Billings = $2,100,000
Earned Rev ($2,150,000) > Billings ($2,100,000) --> Under-Billed $50,000 (ASSET)
```

**Job 103:**

```
Contract Price = $6,000,000
Total Estimated Cost = $4,800,000
Est. GP = $6,000,000 - $4,800,000 = $1,200,000 (20.0% margin)
% Complete = $2,880,000 / $4,800,000 = 60.00%
Earned Revenue = 60% x $6,000,000 = $3,600,000
GP to Date = $3,600,000 - $2,880,000 = $720,000
Billings = $3,400,000
Earned Rev > Billings --> Under-Billed $200,000 (ASSET)
```

**Complete WIP Schedule:**

| Item | Job 101 | Job 102 | Job 103 | Total |
|---|---|---|---|---|
| Contract Price | $8,500,000 | $4,300,000 | $6,000,000 | $18,800,000 |
| Total Est. Cost | $7,000,000 | $4,600,000 | $4,800,000 | $16,400,000 |
| Est. GP (Loss) | $1,500,000 | ($300,000) | $1,200,000 | $2,400,000 |
| Costs to Date | $5,250,000 | $2,300,000 | $2,880,000 | $10,430,000 |
| % Complete | 75.0% | 50.0% | 60.0% | -- |
| Earned Revenue | $6,375,000 | $2,150,000 | $3,600,000 | $12,125,000 |
| GP to Date | $1,125,000 | ($150,000) | $720,000 | $1,695,000 |
| Billings | $5,600,000 | $2,100,000 | $3,400,000 | $11,100,000 |
| Over-Billing | -- | -- | -- | $0 |
| Under-Billing | $775,000 | $50,000 | $200,000 | $1,025,000 |

**Balance Sheet Presentation:**

| Classification | Account | Amount |
|---|---|---|
| Current Asset | Costs and Estimated Earnings in Excess of Billings | $1,025,000 |
| Current Liability | Provision for Loss on Uncompleted Contracts (Job 102) | $150,000 |

**Provision for Loss:** Only Job 102 requires a provision. Total estimated loss is $300,000. Loss recognized through POC = $150,000. Additional provision = $150,000.

**Fade Analysis:**

| Item | Job 101 | Job 102 | Job 103 |
|---|---|---|---|
| Original Est. GP | $8.0M - $6.5M = $1.5M | $4.5M - $3.8M = $700K | $6.0M - $5.1M = $900K |
| Current Est. GP | $8.5M - $7.0M = $1.5M | $4.3M - $4.6M = ($300K) | $6.0M - $4.8M = $1.2M |
| Fade | $0 | $1,000,000 | ($300,000) gain |
| Fade % | 0.0% | 142.9% | -33.3% (improved) |

**Job 101:** No fade in dollars. The $500,000 change order raised the price and the estimated cost by the same amount, so it added revenue but no profit. The margin slipped from 18.8% ($1.5M / $8.0M) to 17.6% ($1.5M / $8.5M). Compare original GP with the **original** contract price; mixing the revised price with the original cost would invent a $500,000 fade.

**Job 102:** Fade = $700K - ($300K) = $1,000,000. The deductive change order cut $200,000 of price while estimated cost rose $800,000. This job needs immediate attention.

**Job 103:** Fade = $900K - $1.2M = ($300K). This job is outperforming its estimate (profit gain).

**Overall Gross Profit Margin:**

```
Total Earned Revenue = $12,125,000
Total Costs to Date = $10,430,000
Gross Profit (before provision) = $1,695,000
Less: Provision for Loss = ($150,000)
Adjusted Gross Profit = $1,545,000
Overall GP Margin = $1,545,000 / $12,125,000 = 12.7%

Total Estimated GP on all contracts = $2,400,000
Total Contract Value = $18,800,000
Estimated Overall GP Margin at Completion = 12.8%
```
</details>

---

## Final Exam Preparation Checklist

Before sitting for the CCIFP exam, make sure you can:

- [ ] Calculate percent complete using the cost-to-cost method without hesitation
- [ ] Determine earned revenue from percent complete and contract price
- [ ] Classify over-billings as a LIABILITY and under-billings as an ASSET
- [ ] Recognize the ENTIRE estimated loss on a loss contract immediately
- [ ] Calculate the provision for loss (total loss minus loss already recognized through POC)
- [ ] Walk through a multi-period WIP with cumulative catch-up calculations
- [ ] Explain fade and calculate fade amount and percentage
- [ ] Present WIP results on the balance sheet with proper netting (by contract, not across)
- [ ] Identify WIP manipulation red flags
- [ ] Explain how WIP affects bonding capacity through working capital multipliers
- [ ] Distinguish between billings (cash flow) and earned revenue (accounting)
- [ ] Handle change orders (approved COs in contract price; unapproved amounts only when the ASC 606 constraint is met)

> **Remember:** WIP connects most of the exam's heaviest topics. Work every problem in this guide until you can do it without looking at the solution.

---

*This guide covers WIP under the percentage-of-completion approach (now ASC 606 "over time" recognition with a cost-to-cost input method), the usual method for construction contracts.*

*Last Updated: December 2026*
