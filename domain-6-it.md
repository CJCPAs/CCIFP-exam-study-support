# Domain 6: Information Technology (~8% of Exam)

> **Technology is reshaping construction finance.** At 8% of the exam, this is the smallest domain — but it's also where the industry is changing fastest. The exam tests whether you understand the technology ecosystem that supports construction financial management, not whether you can configure software.

Think of this domain as answering one big question: **How does data flow from the field to the financial statements, and what technology makes that possible?**

---

## Table of Contents

1. [Construction ERP Systems](#1-construction-erp-systems)
2. [Estimating Software](#2-estimating-software)
3. [Project Management Platforms](#3-project-management-platforms)
4. [BIM (Building Information Modeling)](#4-bim-building-information-modeling)
5. [Document Management](#5-document-management)
6. [Data Analytics & Reporting](#6-data-analytics--reporting)
7. [Technology Security & Access Controls](#7-technology-security--access-controls)
8. [System Integration](#8-system-integration)
9. [Emerging Technology](#9-emerging-technology)
10. [Practice Questions](#practice-questions)

---

## 1. Construction ERP Systems

The **Enterprise Resource Planning (ERP)** system is the financial backbone of a construction company. Unlike generic ERP platforms (SAP, Oracle, NetSuite), construction-specific ERPs are built around **job costing** — tracking every dollar of cost and revenue at the project level.

### Why This Matters

A general-purpose accounting system tracks revenue and expenses by account. A construction ERP tracks them by **project, cost code, cost type, and phase** — because that's how contractors think, bid, and manage work. Choosing and implementing the right ERP is one of the most consequential decisions a construction CFO makes.

### Major Construction ERP Systems

| System | Developer | Best Fit | Key Strengths |
|--------|-----------|----------|---------------|
| **Sage 300 CRE** (formerly Timberline) | Sage | Mid-size GCs and specialty contractors ($20M-$500M) | Industry standard for decades; deep job costing; extensive third-party integrations; large user community |
| **Sage Intacct Construction** | Sage | Mid-size contractors moving to cloud | Cloud-native; modern UI; strong financial reporting; newer entrant to construction |
| **Viewpoint Vista** | Trimble | Mid-to-large GCs ($50M-$2B+) | Comprehensive suite (HR, equipment, service); strong project management integration; SQL-based |
| **Viewpoint Spectrum** | Trimble | Small-to-mid contractors ($5M-$200M) | Cloud-hosted; easier implementation; good for growing companies |
| **Procore Financial Management** | Procore | Companies already on Procore PM | Seamless PM-to-finance data flow; cloud-native; newer financial module |
| **CMiC** | CMiC | Large ENR-ranked contractors ($500M+) | Enterprise-grade; fully integrated (PM, finance, HR); handles massive project volumes |
| **Foundation Software** | Foundation | Small-to-mid specialty contractors ($2M-$100M) | Affordable; easy to learn; solid job costing; good for trade contractors |
| **COINS** | COINS (Construction Industry Solutions) | International and large domestic contractors | Multi-currency; multi-company; strong in UK/international markets |
| **ComputerEase** | Viewpoint (acquired) | Small contractors ($1M-$50M) | Entry-level construction accounting; affordable; simple |
| **Jonas Construction** | Jonas Software | Small-to-mid contractors | Cloud-based; service management focus; good for contractors with service divisions |

### Core ERP Modules for Construction

| Module | Function |
|--------|----------|
| **Job Costing** | Track costs by project/phase/cost code; compare actual to budget |
| **Accounts Payable** | Vendor invoices, subcontractor payments, lien waiver tracking |
| **Accounts Receivable** | Progress billings, retainage tracking, AIA billing (G702/G703) |
| **General Ledger** | Chart of accounts, financial statements, consolidation |
| **Payroll** | Union/prevailing wage, certified payroll, multi-state, fringe benefits |
| **Equipment Management** | Equipment costs, utilization tracking, allocation to jobs |
| **WIP Reporting** | Generate WIP schedules from job cost data |
| **Purchase Orders** | Committed cost tracking, approval workflows |
| **Subcontract Management** | Subcontract tracking, change orders, compliance, payments |

> **Exam Alert**: The exam won't ask you to navigate specific software menus, but it will ask about the *purpose* of construction ERP modules and how they support financial reporting. Know that **job costing is the foundational module** — everything else builds on it. Also understand that WIP schedules are typically generated from the ERP's job cost data combined with project manager estimates.

### ERP Selection Considerations

When evaluating ERP systems for a construction company, financial professionals should assess:

- **Company size and complexity** — Revenue, number of projects, number of entities, union vs. open shop
- **Deployment model** — On-premise vs. cloud vs. hybrid
- **Integration needs** — Does it connect to existing estimating, PM, and payroll systems?
- **Reporting capabilities** — WIP schedules, financial statements, KPI dashboards
- **Scalability** — Will it support growth over the next 5-10 years?
- **Total cost of ownership** — License/subscription, implementation, training, ongoing support
- **Industry-specific features** — AIA billing, certified payroll, equipment costing, retention tracking

---

## 2. Estimating Software

Estimating is where a construction project's financial story begins. The estimate becomes the budget, and the budget becomes the benchmark against which all financial performance is measured.

### Major Estimating Platforms

| System | Developer | Best Fit | Key Features |
|--------|-----------|----------|-------------|
| **HCSS HeavyBid** | HCSS | Heavy civil, highway, utility contractors | Activity-based estimating; crew-based production rates; strong for heavy/civil work |
| **Sage Estimating** (formerly Timberline Estimating) | Sage | GCs and specialty contractors using Sage 300 CRE | Tight integration with Sage 300 CRE; assembly-based estimating; large cost databases |
| **PlanSwift** | ConstructConnect | Trade contractors, small GCs | Digital takeoff + estimating; visual/intuitive; affordable |
| **B2W Estimate** | B2W Software (Trimble) | Heavy civil contractors | Production-based estimating; strong equipment costing; integrates with B2W Track |
| **WinEst** (now ProEst) | ProEst | GCs and CMs; conceptual through detailed estimates | Cloud-based; parametric + detailed estimating; good for CM/GC firms |
| **On-Screen Takeoff (OST)** | ConstructConnect | Takeoff-focused users | Digital plan measurement; works with multiple estimating tools |
| **Bluebeam Revu** | Bluebeam (Nemetschek) | Digital takeoff and markup | PDF-based markup and measurement; not a full estimating system but widely used for takeoff |

### How Estimating Integrates with Finance

The estimate-to-budget-to-actual cycle:

```
Estimate (bid) → Contract Award → Job Budget (in ERP) → Actual Costs → Variance Analysis
```

**Key financial connection points:**

1. **Estimate becomes the original budget** — The winning estimate is loaded into the ERP as the job budget, broken down by cost codes
2. **Cost codes must align** — The estimating cost code structure must match the ERP's job cost code structure, or mapping is required
3. **Change orders update the budget** — Approved change orders adjust the contract value and budget in the ERP
4. **WIP depends on budget accuracy** — The cost-to-complete estimate (critical for WIP) starts with the original budget and is updated by project managers

> **Exam Alert**: Understand that the **accuracy of the WIP schedule depends on the accuracy of the original estimate and subsequent cost-to-complete updates**. If the estimate was wrong, every financial metric downstream is affected — revenue recognition, profit reporting, and bonding capacity.

---

## 3. Project Management Platforms

Project management (PM) platforms handle the operational side of construction: scheduling, document control, RFIs, submittals, daily logs, and field collaboration. For financial professionals, the key question is: **what data flows from PM into accounting?**

### Major PM Platforms

| Platform | Developer | Key Strengths | Financial Relevance |
|----------|-----------|--------------|---------------------|
| **Procore** | Procore Technologies | Market leader; comprehensive PM suite; massive user base | Change order tracking, budget views, commitment tracking, invoice management |
| **Autodesk Build** (formerly PlanGrid + BIM 360) | Autodesk | Strong for document management, field collaboration, BIM integration | RFI and change order tracking; quality management data |
| **Bluebeam Revu** | Bluebeam (Nemetschek) | PDF markup, digital takeoff, collaboration | Document review workflows; not a full PM platform but ubiquitous in the industry |
| **Prolog** | Trimble | Large project/program management | Cost tracking, contract administration, reporting |
| **e-Builder** | Trimble | Owner's rep and program management | Capital program management, budget tracking, typically used by owners |
| **Buildertrend** | Buildertrend | Residential and light commercial | All-in-one for small builders; scheduling, selections, financials |
| **CMiC** | CMiC | Enterprise PM + Finance in one system | Fully integrated — PM and finance share the same database |

### Data Flow: PM to Finance

| PM Data | Financial Use |
|---------|--------------|
| **Change orders** | Updates contract value and budget in ERP |
| **Daily logs** | Validates labor hours for payroll and job cost |
| **RFIs** | May signal potential change orders (cost impact) |
| **Submittals** | Material procurement timing affects cash flow |
| **Schedule** | Drives billing projections and cash flow forecasts |
| **Punch list** | Affects retainage release timing |
| **Subcontractor compliance** | Insurance/lien waiver status affects payment processing |

**Why This Matters**: Financial professionals who ignore the PM system are working with incomplete data. The PM system often contains the earliest signals of cost overruns, schedule delays, and change order opportunities — all of which directly affect the WIP schedule.

---

## 4. BIM (Building Information Modeling)

BIM is a 3D model-based process that gives architecture, engineering, and construction (AEC) professionals the tools to plan, design, construct, and manage buildings and infrastructure. For the CCIFP exam, you need to understand BIM's **financial implications**, not how to create a model.

### What BIM Is

**BIM is not just a 3D model.** It's an intelligent, data-rich digital representation of a facility that includes:

- Geometry (physical dimensions)
- Spatial relationships (how elements relate to each other)
- Material properties (type, cost, manufacturer)
- Quantities (automatically calculated from the model)
- Schedule information (when elements are installed)
- Cost data (when integrated with estimating)

### BIM Dimensions

| Dimension | What It Adds | Financial Impact |
|-----------|-------------|-----------------|
| **3D** | Geometry and visualization | Better communication, reduced errors |
| **4D** | Schedule (time) | Construction sequencing, phasing analysis, schedule optimization |
| **5D** | Cost | Automated quantity takeoff, real-time cost estimating, budget tracking |
| **6D** | Sustainability/facilities management | Life-cycle cost analysis, energy modeling |

### Financial Implications of BIM

| Benefit | How It Saves Money |
|---------|-------------------|
| **Clash detection** | Identifies conflicts between systems (structural vs. mechanical) before construction — avoids costly field rework |
| **Quantity takeoff** | Automated, accurate material quantities directly from the model — reduces estimating errors |
| **Reduced change orders** | Better coordination means fewer surprises in the field |
| **Prefabrication** | Model precision enables off-site fabrication — faster, cheaper, safer |
| **Better communication** | Visual models reduce misunderstandings between trades |
| **As-built documentation** | The model becomes the facility management tool — value extends beyond construction |

### Level of Development (LOD)

LOD defines how much detail and reliability the model contains at each project phase:

| LOD | Phase | Description | Financial Use |
|-----|-------|-------------|--------------|
| **LOD 100** | Concept | Massing, approximate geometry | Conceptual estimating |
| **LOD 200** | Schematic design | Generic systems with approximate quantities | Schematic estimate |
| **LOD 300** | Design development | Specific systems, accurate quantities | Detailed estimate |
| **LOD 350** | Construction documentation | Coordination between trades | Procurement, subcontractor buyout |
| **LOD 400** | Fabrication | Fabrication-ready detail | Fabrication cost tracking |
| **LOD 500** | As-built | Verified field conditions | Facility management, warranty |

### IPD and BIM

**Integrated Project Delivery (IPD)** is a collaborative delivery method that pairs naturally with BIM. In IPD:

- Owner, architect, and contractor share risk and reward
- BIM is the shared data platform
- Financial implications: shared savings/overruns require robust cost tracking and transparent reporting

> **Exam Alert**: Know the BIM dimensions (3D through 5D at minimum) and that **5D BIM = cost integration**. Understand that BIM's primary financial benefit is **reducing change orders and rework through better pre-construction coordination**. The exam won't ask you to use BIM software.

---

## 5. Document Management

Construction generates enormous volumes of documents — and the ability to organize, store, retrieve, and produce them has direct financial and legal implications.

### Construction-Specific Document Types

| Category | Documents |
|----------|-----------|
| **Contract documents** | Contracts, subcontracts, purchase orders, change orders, addenda |
| **Financial documents** | Pay applications, invoices, lien waivers, certified payroll, tax forms |
| **Design documents** | Plans, specifications, shop drawings, submittals, RFIs |
| **Field documents** | Daily logs, inspection reports, safety records, photos, test results |
| **Correspondence** | Meeting minutes, letters, emails, notices |
| **Regulatory documents** | Permits, licenses, environmental reports, OSHA records |

### Retention Requirements

| Document Type | Typical Retention Period | Why |
|--------------|------------------------|-----|
| **Tax records** | 7 years (IRS statute of limitations, longer for some situations) | Tax audits, amended returns |
| **Contracts** | Life of project + statute of limitations (often 6-10 years post-completion) | Warranty claims, latent defect litigation |
| **Payroll/certified payroll** | 3-7 years (varies by jurisdiction and project type) | DOL audits, prevailing wage compliance |
| **Safety records (OSHA logs)** | 5 years | OSHA audits |
| **Insurance/claims** | Indefinite (for occurrence-based policies) | Long-tail claims (asbestos, environmental) |
| **Corporate records** | Permanent | Entity governance |

### Electronic vs. Paper

Most construction document management has moved to electronic systems, but key considerations remain:

- **Legal admissibility** — Electronic records are generally admissible, but authentication and chain of custody matter
- **Backup and disaster recovery** — Cloud storage with geographic redundancy is best practice
- **Search and retrieval** — Electronic systems enable full-text search, a massive advantage in litigation
- **Version control** — Critical for design documents — which version of the plans was the contractor working from?
- **Digital signatures** — Increasingly accepted for contracts, pay applications, lien waivers

### Litigation Holds

When litigation is reasonably anticipated, the company must **preserve all potentially relevant documents** — electronic and paper. This includes:

- Suspending routine document destruction
- Notifying custodians (employees who have relevant documents)
- Preserving email, text messages, photos, project management data
- Preserving metadata (dates, authors, modifications)

**Why This Matters**: Failure to preserve documents (spoliation) can result in adverse inference instructions, sanctions, and case-dispositive penalties. Construction companies involved in disputes must implement litigation holds immediately.

> **Exam Alert**: Know the concept of litigation holds and that document retention policies must be suspended when litigation is anticipated. Also understand that electronic document management systems are superior to paper for construction because of search capability, version control, and remote access from job sites.

---

## 6. Data Analytics & Reporting

Data analytics transforms raw job cost data into actionable intelligence. This is an increasingly important topic as construction companies adopt business intelligence (BI) tools.

### Business Intelligence Tools

| Tool | Type | Construction Application |
|------|------|------------------------|
| **Microsoft Power BI** | BI platform | Dashboards, KPI tracking, WIP visualization |
| **Tableau** | BI platform | Data visualization, trend analysis |
| **Excel** | Spreadsheet | Still the most-used analytics tool in construction (for better or worse) |
| **ERP-embedded reporting** | Built-in | Job cost reports, WIP schedules, financial statements |
| **Procore Analytics** | PM-specific | Project performance metrics, safety dashboards |

### Construction KPI Dashboards

A well-designed dashboard gives management real-time visibility into financial performance:

| KPI Category | Key Metrics |
|-------------|------------|
| **Project performance** | Earned vs. burned, profit fade/gain, cost variance by code |
| **Cash flow** | Days sales outstanding (DSO), over/under billing position, cash balance trend |
| **Backlog** | Total backlog, backlog by project type, burn rate, months of backlog |
| **Workforce** | Revenue per employee, labor utilization, overtime percentage |
| **Safety** | EMR trend, TRIR, near-miss frequency |
| **Overhead** | Overhead rate, G&A as percentage of revenue |

### Predictive Analytics in Construction

Emerging applications:

- **Profit fade prediction** — Identifying projects at risk of cost overruns based on early-stage patterns
- **Cash flow forecasting** — Using historical collection patterns to predict future cash receipts
- **Labor productivity modeling** — Predicting labor needs based on project characteristics
- **Weather impact analysis** — Modeling weather-related schedule and cost impacts
- **Bid success prediction** — Analyzing historical win rates by project type, size, and owner

### Real-Time Job Cost Reporting

The gold standard is **real-time job cost visibility** — where field-entered data (timecards, material receipts, equipment usage) flows into the ERP and updates job cost reports without manual intervention.

**Benefits:**
- Project managers see cost status immediately, not weeks later
- Overbilling/underbilling positions are current
- WIP estimates are based on current data
- Cash flow projections are more accurate

**Barriers:**
- Field adoption (getting superintendents to enter data)
- System integration (connecting field apps to ERP)
- Data quality (garbage in, garbage out)
- Cost of implementation

---

## 7. Technology Security & Access Controls

Security controls in construction technology protect financial data, prevent fraud, and satisfy surety and audit requirements.

### User Authentication

| Control | Description | Construction Application |
|---------|-------------|------------------------|
| **Multi-factor authentication (MFA)** | Two or more verification methods | Required for ERP access, especially remote/VPN |
| **Single sign-on (SSO)** | One credential for multiple systems | Simplifies access when using multiple construction apps |
| **Password policies** | Complexity, rotation, lockout | Standard; especially important for shared field computers |
| **Biometric** | Fingerprint, facial recognition | Increasingly used for time and attendance |

### Role-Based Access Control (RBAC)

RBAC assigns permissions based on the user's role, not their individual identity. This is critical for maintaining segregation of duties in software:

| Role | Typical Access |
|------|---------------|
| **Project Manager** | View/edit job costs for assigned projects; enter cost-to-complete estimates; view (not edit) AP/AR |
| **AP Clerk** | Enter invoices; cannot approve payments or modify vendor master |
| **Controller** | Full financial access; approve vendor setup; approve journal entries |
| **Estimator** | Access to estimating system; read-only job cost history; no financial system write access |
| **Field Superintendent** | Enter daily logs and timecards; view project budget; no financial access |
| **Executive** | Dashboard/reporting access; approval authority; may have full read access |

> **Exam Alert**: The exam tests whether you understand that **RBAC enforces segregation of duties in software** — the same principle as manual controls, implemented digitally. A common exam question will present a scenario where a user has conflicting access (e.g., AP entry + check printing) and ask you to identify the control weakness.

### Audit Trails

Construction ERP systems should maintain audit trails that record:

- **Who** made a change
- **What** was changed (before and after values)
- **When** the change was made
- **Which transaction** was affected

**Critical audit trail areas for construction:**
- Job cost adjustments
- Vendor master file changes
- Cost-to-complete estimate changes
- Purchase order modifications
- Change order entries
- Payroll rate changes

### Segregation of Duties in Software

Software controls should enforce the same separation that manual controls achieve:

| Transaction | Entry | Approval | Processing |
|------------|-------|----------|------------|
| AP invoice | AP clerk enters | PM approves | Controller releases payment |
| Purchase order | PM creates | Threshold-based approval | Purchasing issues |
| Payroll | Payroll clerk processes | Controller reviews | Owner/CFO approves |
| Journal entry | Staff accountant enters | Controller approves | System posts |
| New vendor | Requester submits | Controller approves | AP clerk activates |

---

## 8. System Integration

One of the biggest challenges in construction technology is getting systems to talk to each other. The exam tests whether you understand why integration matters and the common integration patterns.

### The Construction Technology Data Flow

```
Estimating ──→ ERP (Job Budget)
                   ↑
PM Platform ──→ Change Orders, Daily Logs
                   ↑
Field Apps ───→ Timecards, Material Receipts
                   ↓
              Job Cost Reports ──→ WIP Schedule ──→ Financial Statements
                   ↓
              AP/AR ──→ Cash Management
                   ↓
              Payroll ──→ Certified Payroll, Tax Filings
```

### Integration Methods

| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| **Manual entry** | Re-keying data between systems | Simple, no technical setup | Slow, error-prone, labor-intensive |
| **File import/export** | CSV or flat file transfers | Simple, batch processing | Not real-time, requires mapping |
| **API integration** | Real-time data exchange between systems | Automated, current data, scalable | Requires development, maintenance |
| **Middleware/iPaaS** | Integration platform connecting multiple systems | Centralized integration management | Cost, complexity |
| **Unified platform** | Single system for all functions | No integration needed | Vendor lock-in, may not be best-of-breed |

### Common Integration Points

| Integration | Data Exchanged | Why It Matters |
|------------|----------------|---------------|
| **Estimating → ERP** | Bid detail becomes job budget | Budget accuracy drives WIP accuracy |
| **PM → ERP** | Change orders, commitments | Contract value and budget must stay current |
| **Time tracking → Payroll → ERP** | Labor hours and costs | Largest cost category must be accurate |
| **AP → ERP** | Vendor invoices, subcontractor payments | Cost coding accuracy affects job cost reports |
| **ERP → BI tools** | Financial data | Reporting and analytics |
| **ERP → Surety/bank** | Financial statements, WIP | External reporting requirements |

### Single Source of Truth

The goal of integration is a **single source of truth** — one authoritative version of each data element. Problems arise when:

- The same data exists in multiple systems with different values
- No system is designated as the "master" for each data type
- Manual reconciliation is needed to identify discrepancies
- Reports from different systems show different numbers for the same metric

**Best practice**: Designate the ERP as the financial system of record. All financial data flows *into* the ERP, and all financial reports come *out of* the ERP. PM systems, estimating systems, and field apps are data sources — not reporting sources for financial information.

> **Exam Alert**: Integration is tested conceptually. Expect questions like: "When a change order is approved in the PM system, what must happen in the ERP?" Answer: The contract value and job budget must be updated to reflect the change order amount, or the WIP schedule will be inaccurate.

---

## 9. Emerging Technology

The construction industry is experiencing rapid technology adoption. The exam tests your awareness of these technologies and their *financial implications* — not technical details.

### 9.1 Drones

**Construction applications:**
- Aerial site surveys and progress photos
- Volumetric measurement (stockpile quantities)
- Roof and facade inspections (safety improvement)
- Marketing and proposal support

**Financial implications:**
- Reduced surveying costs (faster, cheaper than ground surveys)
- Improved progress documentation (supports billing and claims)
- Safety improvements (reduced falls from heights) lower insurance costs
- Accurate quantity measurements reduce over/under-ordering

### 9.2 IoT Sensors

**Construction applications:**
- Concrete curing temperature monitoring
- Structural health monitoring
- Environmental monitoring (dust, noise, vibration)
- Equipment telematics (location, utilization, maintenance)
- Material tracking (RFID tags)

**Financial implications:**
- Equipment utilization data improves cost allocation
- Predictive maintenance reduces equipment downtime and repair costs
- Real-time quality data reduces rework
- Automated data collection reduces manual reporting labor

### 9.3 AI/ML in Construction

**Current applications:**
- **Schedule optimization** — AI-generated schedules that account for resource constraints and historical performance
- **Risk scoring** — Predicting which projects are likely to experience cost overruns
- **Safety prediction** — Identifying high-risk conditions from photos and site data
- **Document classification** — Automatically categorizing and routing submittals, RFIs, and invoices
- **Estimating assistance** — Using historical cost data to generate preliminary estimates

**Financial implications:**
- More accurate estimates and forecasts
- Earlier identification of project risks
- Reduced administrative labor
- Better decision support for project selection

### 9.4 Wearables

**Construction applications:**
- Smart hard hats (impact detection, location tracking)
- Biometric monitoring (fatigue, heat stress)
- Exoskeletons (reduced physical strain)
- AR glasses (heads-up display for plans and instructions)

**Financial implications:**
- Improved safety metrics (lower EMR, fewer lost-time incidents)
- Productivity improvements
- Better workforce health data
- Higher upfront equipment costs, potentially lower long-term injury costs

### 9.5 Autonomous Equipment

**Current state:**
- Semi-autonomous grading and excavation equipment
- Autonomous haul trucks (mining, moving into construction)
- Robotic bricklaying and concrete placement
- 3D printing of building components

**Financial implications:**
- Addresses labor shortages
- Consistent production rates (no fatigue)
- High capital investment
- Changing labor cost structure
- Insurance and liability questions remain

**Why This Matters**: The exam is increasingly testing awareness of emerging technology. You don't need deep technical knowledge, but you should be able to articulate the business case — what does the technology cost, what problem does it solve, and what's the financial return?

---

## Key Takeaways for Domain 6

| Topic | Remember This |
|-------|--------------|
| **ERP** | Job costing is the foundational module; construction ERPs are built around projects, not departments |
| **Estimating** | The estimate becomes the budget; budget accuracy drives WIP accuracy |
| **PM** | Financial professionals need PM data (change orders, daily logs) for accurate reporting |
| **BIM** | 5D = cost; primary financial benefit is reduced change orders and rework |
| **Documents** | Know retention requirements; litigation holds suspend document destruction |
| **Analytics** | Real-time job cost reporting is the goal; dashboards drive management decisions |
| **Security** | RBAC enforces segregation of duties in software; audit trails are essential |
| **Integration** | ERP is the financial system of record; single source of truth is the goal |
| **Emerging tech** | Know the financial implications (cost savings, safety improvements, productivity) |

---

## Practice Questions

### Question 1

A construction company is selecting a new ERP system. Which module is MOST critical to evaluate first?

A) General ledger
B) Accounts payable
C) Job costing
D) Payroll

<details>
<summary>Answer</summary>

**C) Job costing**

Job costing is the foundational module of any construction ERP. Unlike general-purpose accounting systems that organize data by account, construction ERPs organize data by project, phase, and cost code. Every other financial function — AP coding, revenue recognition, WIP schedules, equipment allocation — depends on the job costing structure. If the job costing module doesn't fit the company's needs, no other feature matters.
</details>

### Question 2

A project manager reports that the BIM model has identified 47 clashes between the mechanical and structural systems before construction begins. What is the PRIMARY financial benefit of catching these clashes in pre-construction?

A) Reduced insurance premiums
B) Improved schedule accuracy
C) Avoided field rework and change orders
D) Better marketing materials

<details>
<summary>Answer</summary>

**C) Avoided field rework and change orders**

Clash detection is the most financially significant benefit of BIM. Each clash caught in pre-construction (when it costs virtually nothing to fix in the model) prevents a potential field conflict that would require rework, change orders, schedule delays, and associated costs. Industry studies estimate that rework accounts for 5-10% of total project cost — much of it caused by coordination failures that BIM clash detection can prevent.
</details>

### Question 3

An AP clerk in a construction company has the ability to enter vendor invoices, set up new vendors in the master file, AND print checks. Which IT control is MOST directly violated?

A) Audit trail requirements
B) Password complexity policies
C) Role-based access control (segregation of duties)
D) Data backup procedures

<details>
<summary>Answer</summary>

**C) Role-based access control (segregation of duties)**

This user has conflicting access that violates segregation of duties: they can create a fictitious vendor, enter a fraudulent invoice for that vendor, and print a check to that vendor — all without another person's involvement. Proper RBAC would separate vendor setup (controller approval), invoice entry (AP clerk), and check printing (controller or owner) into different roles requiring different users.
</details>

### Question 4

A change order is approved in the project management platform but not updated in the ERP system. What is the MOST significant financial reporting impact?

A) The accounts payable subledger will be inaccurate
B) The WIP schedule will understate the contract value, potentially misstating revenue and profit
C) The general ledger will have an unreconciled difference
D) The payroll system will process incorrect rates

<details>
<summary>Answer</summary>

**B) The WIP schedule will understate the contract value, potentially misstating revenue and profit**

When a change order increases the contract value but isn't updated in the ERP, the WIP schedule uses the old (lower) contract value. Under percentage-of-completion/ASC 606, this can understate earned revenue and distort the profit calculation. The WIP schedule is the primary financial reporting tool for construction companies, and it relies on accurate contract values from the ERP. This is a system integration failure — the PM and ERP are out of sync.
</details>

### Question 5

Which dimension of BIM integrates cost data with the 3D model?

A) 3D BIM
B) 4D BIM
C) 5D BIM
D) 6D BIM

<details>
<summary>Answer</summary>

**C) 5D BIM**

The BIM dimensions build on each other: 3D is the geometric model, 4D adds schedule/time, **5D adds cost**. 5D BIM enables automated quantity takeoff and cost estimating directly from the model, real-time budget tracking as the design changes, and what-if cost analysis. 6D typically refers to sustainability/facilities management.
</details>

### Question 6

A contractor receives a litigation hold notice related to a dispute on a completed project. Which action is MOST critical?

A) Immediately hire an IT consultant to image all computers
B) Suspend routine document destruction policies and notify all custodians of potentially relevant documents
C) Produce all project documents to the opposing party
D) Transfer all project files to the attorney's office

<details>
<summary>Answer</summary>

**B) Suspend routine document destruction policies and notify all custodians of potentially relevant documents**

A litigation hold requires the company to preserve all potentially relevant documents — electronic and paper. The first step is to suspend any routine destruction (shredding, email purging, automated deletion) and notify everyone who may have relevant documents (project managers, superintendents, accounting staff) to preserve them. Imaging computers (A) may come later as part of forensic preservation. Producing documents (C) comes during discovery, not immediately. Transferring files (D) is not the first priority — preservation in place is.
</details>

### Question 7

Which integration point is MOST critical for ensuring accurate WIP schedules?

A) Payroll system to general ledger
B) Estimating system to ERP job budget, plus PM system change orders to ERP
C) Equipment management to general ledger
D) BI tools to ERP

<details>
<summary>Answer</summary>

**B) Estimating system to ERP job budget, plus PM system change orders to ERP**

WIP schedule accuracy depends on two things: accurate job budgets (original estimate) and accurate contract values (original contract plus change orders). The estimating system provides the budget foundation, and the PM system provides change order data. If either integration fails — the budget doesn't match the estimate, or change orders aren't reflected — the WIP schedule will be wrong. This makes the estimating-to-ERP and PM-to-ERP integrations the most critical for WIP accuracy.
</details>

### Question 8

A construction company wants to implement real-time job cost reporting. What is the BIGGEST barrier to adoption?

A) Cost of BI software
B) Lack of available cloud storage
C) Field adoption — getting superintendents and foremen to enter data in real time
D) Regulatory restrictions on electronic data

<details>
<summary>Answer</summary>

**C) Field adoption — getting superintendents and foremen to enter data in real time**

Technology is rarely the barrier — people are. Real-time job cost reporting requires field personnel to enter timecards, material receipts, and production data promptly and accurately using mobile devices or field computers. Many experienced field supervisors resist this change, lack comfort with technology, or view data entry as administrative burden that takes them away from managing work. Without field buy-in and adoption, the data doesn't flow and the "real-time" system has the same delays as the old paper-based process.
</details>

---

*This study guide covers the major topics in Domain 6. While this is the smallest domain by exam weight (8%), don't neglect it — the questions tend to be straightforward if you understand the concepts, making it an easy place to pick up points.*
