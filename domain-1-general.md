# Domain 1: General Construction Industry Knowledge

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](README.md#important-disclaimer).*

This domain tests your understanding of the construction industry itself -- how it works, who the players are, and the financial ecosystem that holds it all together. As a CCIFP candidate, you need to think like a construction CFO: someone who understands not just the numbers, but the business context behind them.

**Where this fits on the exam:** "General industry knowledge" is this repo's study module, not an official exam domain. The CCIFP exam has 200 questions in 8 domains ([exam content](https://ccifp.cfma.org/examcontent)). The bonding, insurance, and prequalification sections here support mainly **Risk Management (13%, about 26 questions)**; the delivery-method, bond-law, and joint-venture sections also support **Legal (9%, about 18 questions)**. The rest is background for every domain.

*Last Updated: December 2026*

---

## 1. Types of Construction

The construction industry is not monolithic. Different sectors carry different risk profiles, contract structures, financing models, and regulatory requirements. A CFO must understand these differences because they directly affect revenue recognition, cash flow patterns, bonding requirements, and financial reporting.

### Residential Construction

**Single-Family:** Individual homes built on individual lots. Can be custom (architect-designed, one-off) or tract/production (spec homes built in subdivisions by volume builders like Lennar or D.R. Horton).

**Multi-Family:** Apartments, condominiums, townhomes. These projects are larger, often financed through construction loans or institutional investors, and involve longer timelines than single-family.

**Key financial characteristics:**
- Highly sensitive to interest rates and consumer confidence
- Tract builders carry significant inventory risk (spec homes)
- Custom builders typically have less working capital risk (progress billing)
- Warranty obligations are significant (structural warranties of 5-10 years)
- Revenue recognition differs: custom homes built on the customer's land are usually recognized over time under ASC 606; spec homes are recognized at a point in time (closing). The completed-contract method survives only for tax

### Commercial Construction

**Office buildings, retail centers, hotels, hospitals, schools, warehouses.** This is the broadest category and includes everything from a strip mall renovation to a billion-dollar hospital campus.

**Key financial characteristics:**
- Contracts are typically negotiated or competitively bid
- Owners are often sophisticated (REITs, healthcare systems, institutional investors)
- Payment terms vary widely; retainage is standard (typically 5-10%)
- Healthcare and hospitality projects have complex phasing and specialized compliance
- Change orders are common due to design evolution during construction

### Industrial Construction

**Manufacturing plants, power plants, refineries, petrochemical facilities, water/wastewater treatment plants.** These are highly specialized, technically complex projects.

**Key financial characteristics:**
- Very high contract values (often $100M+)
- Specialized labor and equipment requirements drive up costs
- Safety and regulatory compliance costs are significant (OSHA, EPA)
- Often involve process piping, instrumentation, and controls -- specialty work
- Longer project durations create greater exposure to cost escalation
- Performance guarantees and liquidated damages are common

### Heavy/Highway Construction

**Roads, bridges, tunnels, dams, airports, railroads, utilities.** Almost exclusively public-sector work funded by government agencies.

**Key financial characteristics:**
- Work is typically awarded through sealed competitive bidding (low bid wins)
- Funded by taxpayer dollars -- strict compliance and documentation requirements
- Davis-Bacon prevailing wages apply to federal contracts over $2,000 and, through related acts, to federal-aid highway work; many states add their own prevailing wage laws
- Payment terms are usually reliable (government funding), but slow
- Bonding is almost always required (Miller Act for contracts awarded by federal agencies over $150K; state "Little Miller Acts" for state and local contracts, including most federal-aid highway work)
- Seasonal work in cold climates creates uneven revenue and cash flow

### Specialty Trades

**Electrical, mechanical (HVAC), plumbing, steel erection, concrete, roofing, fire protection, elevator installation.** These are the subcontractors who perform the actual physical work.

**Key financial characteristics:**
- Typically work under subcontract agreements (not directly with the owner)
- Payment depends on the GC being paid first (pay-when-paid or pay-if-paid clauses)
- Lower bonding requirements than GCs, but owners may require sub-bonds
- Skilled labor shortage is most acute in trades
- Union vs. open-shop dynamics affect labor costs significantly

### Why This Matters

A construction CFO must understand these distinctions because they affect everything: how revenue is recognized, how risk is managed, what insurance is needed, how bonding capacity is calculated, and how cash flow is forecasted.

> **Exam Alert:** The exam loves to test whether you understand the *financial implications* of different construction types. Know the risk profiles: which sectors are most cyclical (residential), which have the highest contract values (industrial), which are most affected by prevailing wage (heavy/highway), and which face the most payment risk (specialty trades working under subcontract).

---

## 2. Project Delivery Methods

Project delivery methods define the contractual relationships between the owner, designer, and builder. This is foundational knowledge -- the delivery method determines who bears risk, when the contractor gets involved, and how the financial structure works.

### Design-Bid-Build (DBB) -- Traditional

**How it works:** The owner hires an architect/engineer to create a complete design. Once the design is 100% complete, the project is put out to bid. Contractors submit sealed bids, and the owner typically selects the lowest responsible bidder. The designer and builder have no contractual relationship with each other.

**Three separate phases:** Design --> Bid --> Build (sequential)

**Pros:**
- Clear scope before pricing -- competitive, apples-to-apples bids
- Well-established legal precedent
- Owner maintains maximum control over design
- Most transparent for public projects

**Cons:**
- Longest overall timeline (sequential, no overlap)
- Adversarial relationships common (designer vs. builder)
- Change orders frequent because builder had no input during design
- Owner bears risk of design errors (Spearin Doctrine -- implied warranty of plans)

**When used:** Public projects (often legally required), projects where design is critical and must be locked before pricing.

### Design-Build (DB)

**How it works:** The owner contracts with a single entity (the design-builder) who is responsible for both design and construction. This can be a single firm or a joint venture between a designer and a contractor.

**Single point of responsibility** -- the owner has one contract, one entity to hold accountable.

**Pros:**
- Faster delivery (design and construction overlap)
- Single point of responsibility reduces finger-pointing
- Contractor input during design reduces constructability issues
- Fewer change orders (the design-builder owns the design)
- Cost certainty earlier in the process

**Cons:**
- Owner gives up some design control
- Harder to compare proposals (different designs at different prices)
- Quality depends on design-builder's integrity (no independent design oversight)
- Can be difficult for public agencies due to procurement rules

**When used:** Projects where speed matters, private sector, infrastructure (increasingly common for highway projects), owner values single-point accountability.

### Construction Manager at Risk (CM at Risk / CMAR)

**How it works:** The owner hires a Construction Manager during the design phase to provide pre-construction services (estimating, value engineering, scheduling). The CM then takes on the risk of construction, typically under a **Guaranteed Maximum Price (GMP)**. The CM self-performs some work and subcontracts the rest.

**Key concept: GMP** -- the CM guarantees the project will not exceed a maximum price. If costs come in under the GMP, savings are often shared between the owner and CM. If costs exceed the GMP, the CM absorbs the overrun.

**Pros:**
- Contractor expertise during design (constructability, cost control)
- GMP provides cost certainty to the owner
- Collaborative relationship (CM is at the table early)
- Faster than DBB (overlapping design and pre-construction)

**Cons:**
- GMP may include contingency padding (CM protects itself)
- Open-book accounting required -- owner can audit costs
- CM's fee is known, reducing competitive tension
- Requires trust between owner and CM

**When used:** Complex projects (hospitals, universities), owners who want contractor input early, projects where phased construction is needed.

### Integrated Project Delivery (IPD)

**How it works:** Owner, designer, and builder (and sometimes key trade partners) enter into a **single multi-party agreement**. All parties share risk and reward. Profits are pooled and distributed based on project outcomes. Key decisions are made collectively.

**Core principles:**
- Shared risk and reward (pain/gain sharing)
- Early involvement of all key parties
- Collaborative decision-making
- BIM (Building Information Modeling) is typically central
- Lean construction principles often applied

**Pros:**
- Maximum collaboration -- aligned incentives reduce disputes
- Innovation encouraged (all parties benefit from savings)
- Reduced waste and rework
- Disputes are rare (shared risk discourages litigation)

**Cons:**
- Requires high trust and cultural change
- Complex contractual structure
- Not suitable for simple projects
- Limited legal precedent compared to traditional methods
- Insurance and bonding products are still evolving for IPD

**When used:** Complex, high-value projects with sophisticated owners who value collaboration (healthcare systems, tech campuses).

### Public-Private Partnerships (P3)

**How it works:** A private entity finances, builds, and often operates a public infrastructure project. The private partner recovers its investment through user fees (tolls), availability payments from the government, or a combination. Common structures include:

- **DBFOM:** Design-Build-Finance-Operate-Maintain (the full package)
- **DBFM:** Design-Build-Finance-Maintain (government operates)
- **Concession:** Private entity operates for a set term, then transfers to government

**Pros:**
- Shifts construction and financing risk to the private sector
- Brings private-sector efficiency to public projects
- Enables projects that government cannot fund alone
- Life-cycle cost optimization (the builder also maintains)

**Cons:**
- Higher financing costs (private debt vs. municipal bonds)
- Complex procurement (can take years to close)
- Political risk -- public opposition to "privatization"
- Long-term contracts (30-50 years) create uncertainty

**When used:** Toll roads, bridges, airports, water systems, transit projects. Common internationally; growing in the U.S.

### Comparison Table

| Feature | DBB | Design-Build | CM at Risk | IPD | P3 |
|---|---|---|---|---|---|
| **Design responsibility** | Owner (architect) | Design-builder | Owner (architect) | Shared | Private partner |
| **Construction responsibility** | GC | Design-builder | CM | Shared | Private partner |
| **Number of contracts** | Multiple | One | Two+ | One (multi-party) | One (concession) |
| **Owner design control** | High | Low-Medium | High | Shared | Low |
| **Speed** | Slowest | Fast | Moderate-Fast | Fast | Slow (procurement) |
| **Price certainty** | Low (until bid) | Medium-High | High (GMP) | Variable | High |
| **Risk to contractor** | Moderate | High | High (GMP) | Shared | Very High |
| **Change order frequency** | High | Low | Moderate | Low | Low |
| **Best for** | Public, simple | Speed, private | Complex, institutional | High-trust, complex | Infrastructure |

> **Exam Alert:** The exam frequently tests GMP concepts under CM at Risk. Know that a GMP includes the CM's fee, general conditions, contingency, and all subcontract costs. Know what happens when the project comes in under or over the GMP. Also expect questions distinguishing DBB from Design-Build -- especially regarding who bears design risk (owner in DBB, design-builder in DB).

---

## 3. Contractor Types and Organizational Structures

### Contractor Types

**General Contractor (GC):** Contracts directly with the owner and is responsible for the entire construction project. The GC may self-perform some work but primarily manages and coordinates subcontractors. The GC is the "prime" contractor.

**Subcontractor:** Contracts with the GC (not the owner) to perform a specific trade or scope of work. Subcontractors carry significant payment risk because their payment often depends on the GC being paid by the owner.

**Prime Contractor:** The entity with the direct contract with the owner. Usually the GC, but in some cases (especially federal work) multiple prime contracts are awarded for different scopes.

**Trade Contractor:** A subcontractor defined by trade (electrician, plumber, ironworker). Often used interchangeably with "subcontractor," but technically refers to trade-specific work.

**Specialty Contractor:** A contractor with specialized expertise (demolition, environmental remediation, deep foundations, curtain wall). These firms often work on a national basis due to their niche expertise.

**Construction Manager (CM):**
- **CM as Agent (CM-Agency):** Acts as the owner's representative. Does not hold trade contracts or bear construction risk. Paid a fee for management services. More like a consultant.
- **CM at Risk (CMAR):** Holds the trade contracts, bears construction risk, and provides a GMP. Functions like a GC with pre-construction services.

**Owner-Builder:** The property owner acts as its own general contractor. Common with large institutional owners (universities, government agencies) who have in-house construction management capabilities.

### Joint Ventures (JVs)

**Why they form:**
- To combine bonding capacity for large projects
- To share risk on mega-projects
- To combine complementary expertise (e.g., a tunneling specialist + a highway builder)
- To meet diversity or local participation requirements
- To qualify for projects beyond a single firm's experience

**Structure:** JVs can be incorporated or unincorporated. Most construction JVs are unincorporated (contractual arrangements, not separate legal entities).

**Accounting implications:**
- Investors in an **unincorporated** construction JV may report their proportionate share of revenue, costs, and profit (ASC 810-10-45-14); interests in **corporate** JVs use the equity method (see [Domain 2](domain-2-accounting.md))
- The JV itself may maintain separate books
- If one partner has a controlling financial interest, that partner consolidates the JV
- Bonding companies require each partner to report JV work-in-progress (WIP) on their individual financial statements
- JV partners are typically jointly and severally liable -- each partner is liable for the full JV obligation

> **Exam Alert:** Know the difference between CM as Agent and CM at Risk. The key distinction: CM at Risk holds the trade contracts and bears construction risk (GMP); CM as Agent does not. Also know that JV partners are typically jointly and severally liable and that JV WIP must be reported on individual partner financials.

### Organizational Structures

| Structure | Liability | Taxation | Typical Use |
|---|---|---|---|
| **Sole Proprietorship** | Unlimited personal | Pass-through (Schedule C) | Very small contractors |
| **General Partnership** | Unlimited for all partners | Pass-through (K-1) | Small firms, JVs |
| **Limited Partnership (LP)** | GP unlimited; LPs limited | Pass-through (K-1) | Real estate, some JVs |
| **LLC** | Limited for all members | Flexible (pass-through or corporate) | Very common for contractors |
| **S-Corporation** | Limited | Pass-through (K-1), but restrictions (100 shareholders, one class of stock) | Mid-size contractors |
| **C-Corporation** | Limited | Double taxation (corporate + dividend) | Large contractors, publicly traded |

**Key exam points:**
- **S-Corps** cannot have more than 100 shareholders and can only have one class of stock
- **C-Corps** face double taxation but have no ownership restrictions
- **LLCs** offer the most flexibility -- pass-through taxation with limited liability
- **Sole proprietorships** expose the owner to unlimited personal liability for all business debts, including construction defect claims
- Entity choice affects bonding -- sureties evaluate the entity structure when assessing risk

---

## 4. Construction Industry Economics

### Cyclical Nature

Construction is one of the most cyclical industries in the economy. Understanding what drives the cycles is critical for financial planning.

**Key economic drivers:**

| Driver | Impact |
|---|---|
| **Interest rates** | Higher rates = less borrowing = less private construction (especially residential and commercial). The single biggest driver of construction volume. |
| **Government spending** | Infrastructure bills (e.g., the IIJA/Bipartisan Infrastructure Law, whose surface-transportation authorization originally ran through September 30, 2026 and has since been [extended short-term, to March 19, 2027](https://www.equipmentworld.com/roadbuilding/article/16581486/trump-extends-federal-transportation-funding-in-2027)) drive heavy/highway work. Government spending is counter-cyclical -- often increases when private spending decreases. |
| **Housing starts** | Leading indicator for residential construction. Closely tied to mortgage rates, demographics, and household formation. |
| **GDP growth** | General economic health drives commercial and industrial demand. |
| **Consumer confidence** | Drives retail and hospitality construction. |
| **Corporate profits** | Drive office and industrial expansion. |

### Construction Spending Indicators

- **Census Bureau Construction Put in Place:** Monthly report measuring the value of construction work done. The primary government data source.
- **Architecture Billings Index (ABI):** Leading indicator (9-12 months ahead) published by AIA. When architects are busy billing, construction will follow.
- **Dodge Momentum Index:** Tracks projects entering the planning phase. Another leading indicator.
- **Housing Starts and Building Permits:** Leading indicators for residential construction.
- **ENR Construction Cost Index:** Tracks material and labor cost trends.

### Labor Market Dynamics

**Skilled labor shortage:** The construction industry has faced a persistent shortage of skilled workers since the 2008-2009 recession. Many experienced workers retired or left the industry and were not replaced.

**Implications for CFOs:**
- Rising labor costs (wage inflation outpacing general inflation)
- Overtime and productivity impacts on project profitability
- Pressure to invest in training and apprenticeship programs
- Increased use of prefabrication and modular construction to reduce on-site labor
- Immigration policy directly affects labor supply

**Prevailing wage:** On public projects, the Davis-Bacon Act (federal contracts over $2,000) and state "little Davis-Bacon" laws require contractors to pay workers at least the prevailing wage rate for the area. This rate is set by the Department of Labor and often reflects union scale, making public projects more expensive.

### Material Cost Volatility

Construction materials (steel, lumber, concrete, copper, PVC) are commodity-priced and subject to significant volatility. Recent examples include the lumber price spike of 2020-2021 and ongoing steel tariff impacts.

**CFO concerns:**
- Escalation clauses in contracts (who bears the risk of price increases?)
- Material procurement strategies (pre-purchasing, locking in prices)
- Supply chain disruptions (lead times for electrical equipment, HVAC units)
- Tariffs and trade policy impacts

### Seasonal Factors

- Cold-weather regions see significant construction slowdowns in winter
- Revenue and cash flow are concentrated in spring/summer/fall
- Overhead costs continue through winter even when production drops
- Equipment utilization drops, but lease payments continue
- Seasonal patterns must be factored into cash flow forecasting

> **Exam Alert:** Know the leading indicators: ABI leads construction activity by 9-12 months. Understand that government construction spending tends to be counter-cyclical -- when the private sector contracts, government stimulus often increases infrastructure investment. Know that interest rates are the single biggest driver of private construction volume.

---

## 5. Surety Bonding

**Give this topic the most study time in this guide.** Surety bonding is the lifeblood of construction finance, and it sits squarely in the Risk Management and Legal domains.

### What Surety Bonding Is (and Is Not)

**Surety bonding is NOT insurance.** This is the single most important distinction. Insurance involves two parties (insurer and insured) and expects losses. Surety bonding involves three parties and expects **zero losses** -- the surety underwrites the contractor's ability to perform, not the probability of failure.

**The three parties:**

| Party | Role |
|---|---|
| **Principal** | The contractor -- the party that must perform the obligation |
| **Obligee** | The project owner -- the party protected by the bond |
| **Surety** | The bonding company -- guarantees the principal's performance |

**If the contractor defaults,** the surety must step in. But the surety has the right to seek **indemnification** from the contractor (and often from the contractor's owners personally). This is fundamentally different from insurance, where the insurer absorbs the loss.

### Types of Bonds

#### Bid Bond
- **Purpose:** Guarantees that if the contractor is awarded the project, they will enter into the contract at the bid price and provide the required performance and payment bonds
- **Penalty:** Typically **5-10% of the bid amount** (federal projects: at least 20% of the bid price, capped at $3 million, under [FAR 28.101-2](https://www.acquisition.gov/far/28.101-2))
- **Forfeiture conditions:** Contractor refuses to enter into the contract after being awarded, or cannot provide the required performance/payment bonds
- **Key point:** The bid bond is essentially a "promise to bond" -- it ensures the contractor can get the performance and payment bonds if awarded

#### Performance Bond
- **Purpose:** Guarantees the contractor will complete the project according to the contract terms
- **Amount:** Typically **100% of the contract value**
- **Protects:** The owner (obligee)
- **If the contractor defaults,** the surety has four options:
  1. Finance the original contractor to complete the work
  2. Hire a new contractor to complete the work (tender)
  3. Take over and complete the work itself
  4. Pay the bond penalty (up to the bond amount) and walk away
- **Key point:** The surety is not automatically liable for the full bond amount -- only for actual damages up to the penal sum

#### Payment Bond
- **Purpose:** Guarantees that the contractor will pay its subcontractors, suppliers, and laborers
- **Amount:** Typically **100% of the contract value**
- **Protects:** Subcontractors and suppliers (NOT the owner)
- **Miller Act:** Federal law requiring performance and payment bonds on construction contracts awarded by federal agencies **over $150,000** ([FAR 28.102-1](https://www.acquisition.gov/far/28.102-1); the statute itself, 40 U.S.C. 3131, says $100,000). It covers contracts with the federal government, not state or local contracts that merely receive federal money
- **"Little Miller Acts":** State equivalents requiring bonds on state and local public projects (thresholds vary by state)
- **Who can claim, and when (Miller Act):** Coverage reaches first-tier subs and suppliers and those who contract directly with a first-tier sub. A claimant with no direct contract with the prime must give the prime written notice within **90 days** of its last work or delivery, and suit must be filed within **one year** of that date ([40 U.S.C. 3133](https://www.law.cornell.edu/uscode/text/40/3133)). State acts set their own deadlines. The [Legal Guide](LEGAL-GUIDE.md#miller-act-payment-bond-claims) has a worked date example.
- **Why payment bonds exist:** On public projects, subcontractors cannot file a mechanic's lien against government property. The payment bond substitutes for lien rights.

#### Maintenance/Warranty Bond
- **Purpose:** Guarantees the contractor will correct defective work discovered after project completion
- **Duration:** Typically 1-2 years after substantial completion
- **Less common** than performance and payment bonds

### How Bonding Capacity Is Determined

Bonding capacity is the maximum amount of work a contractor can have under contract (bonded) at any given time. The surety evaluates:

**Financial factors (most important):**

| Factor | What the Surety Looks At |
|---|---|
| **Working capital** | Current assets minus current liabilities, usually **adjusted**: sureties discount or exclude old receivables, related-party balances, prepaids, and unsupported underbillings. The single most important financial metric for bonding. |
| **Net worth / Equity** | Total assets minus total liabilities. Indicates long-term financial strength. |
| **Profitability** | Consistent profits demonstrate management capability. |
| **Cash flow** | Ability to fund operations without excessive borrowing. |
| **Bank line of credit** | Available liquidity to handle cash flow timing gaps. |
| **Work-in-progress (WIP)** | The WIP schedule shows every active project, its status, and profitability. The surety reviews this in detail. |

**Non-financial factors:**
- Management experience and depth (key person risk)
- Track record of completing projects on time and on budget
- Type of work and geographic reach
- Quality of estimating and project management systems
- Safety record
- Reputation in the industry

**Rules of thumb for bonding capacity:**

| Metric | Multiplier |
|---|---|
| **Single job limit** | Typically 10x working capital (varies) |
| **Aggregate limit (working capital test)** | Typically 10-20x adjusted working capital |
| **Aggregate limit (net worth test)** | Often about 10x tangible net worth; some quoted ranges run higher |

*These are rough guidelines, not standards ([example discussion](https://www.procore.com/library/bonding-capacity)). Sureties run both aggregate tests, and the **lower** result usually governs. Actual multipliers depend on the surety's confidence in the contractor.*

**Example:** A contractor with $5M in working capital might have a single job limit of $50M and an aggregate program of $75-100M. But if their WIP shows several troubled projects, the surety might reduce capacity significantly.

### Personal Indemnity Agreements (PIA)

Sureties almost always require the contractor's owners (and sometimes spouses) to sign a **General Agreement of Indemnity (GAI)**, also called a personal indemnity agreement. This means:

- The owners are personally liable if the surety has to pay a claim
- The surety can go after the owners' personal assets (home, savings, investments)
- This is why construction company owners have enormous personal financial exposure
- PIAs are a key reason contractors resist taking on too much bonded work

### The Surety Relationship

The surety relationship is a long-term partnership, not a transactional product. Key aspects:

- Contractors typically work with a single surety (not multiple)
- The surety agent (broker) represents the contractor to the surety company
- Annual underwriting reviews include CPA-prepared financial statements (audited for larger programs, often reviewed for smaller ones), WIP schedules, and management interviews
- Sureties can (and do) withdraw support if the contractor's financial condition deteriorates
- Losing bonding capacity can be an existential threat to a construction company

> **Exam Alert:** This is the highest-priority topic in Domain 1. Know the three-party relationship and that surety is NOT insurance. Know the Miller Act threshold ($150K for contracts with federal agencies). Know that working capital is the most important bonding factor. Know the difference between bid, performance, and payment bonds -- especially who each protects. Know that personal indemnity agreements put owners' personal assets at risk.

---

## 6. Insurance

### Commercial General Liability (CGL)

CGL is the foundational insurance policy for construction companies. It covers third-party bodily injury and property damage claims.

**Two policy forms:**

| Feature | Occurrence Form | Claims-Made Form |
|---|---|---|
| **Coverage trigger** | Injury/damage occurs during policy period | Claim is made during policy period |
| **Tail coverage** | Built in (covers claims filed years later) | Requires purchasing "tail" coverage when policy ends |
| **Cost** | More expensive | Less expensive initially |
| **Common in construction?** | Yes -- standard for most contractors | Less common; used for professional liability |

**Key CGL exclusions (important for exam):**
- **Your work exclusion:** Damage to the contractor's own completed work is NOT covered (unless caused by a subcontractor)
- **Pollution exclusion:** Environmental contamination is excluded (requires separate environmental policy)
- **Professional services exclusion:** Design errors are excluded (requires professional liability / E&O)
- **Expected or intended injury:** Intentional acts are never covered
- **Contractual liability:** Limited coverage for liabilities assumed under contract

### Builder's Risk Insurance

**What it covers:** Physical damage to the project under construction (the building itself, materials on-site, materials in transit). Covers perils like fire, wind, theft, vandalism, and sometimes flood and earthquake.

**Who buys it:**
- Can be purchased by the owner or the contractor (contract specifies)
- On larger projects, the owner typically purchases it
- Covers the project from groundbreaking to substantial completion

**Key points:**
- Typically written as an "all-risk" (now called "special form") policy
- Covers materials stored off-site and in transit (with limits)
- Expires at substantial completion or when the owner occupies the building
- Soft costs coverage (extended overhead, additional interest) may be added

### Wrap-Up Insurance Programs

**OCIP (Owner-Controlled Insurance Program):**
- The **owner** purchases a single insurance program covering all contractors on the project
- Contractors remove their insurance costs from their bids
- Advantages: volume discounts, uniform coverage, fewer coverage gaps
- Disadvantages: administrative burden on the owner, contractors may add risk contingency to bids

**CCIP (Contractor-Controlled Insurance Program):**
- The **general contractor** purchases the wrap-up program
- Similar concept but GC controls the program
- GC can generate revenue from favorable loss experience

**When used:** Large projects (typically $50M+) where the savings from bulk insurance purchasing justify the administrative cost.

### Workers' Compensation

**Mandatory in nearly every state** (Texas, where most private employers may opt out, is the main exception). Provides coverage for employees injured on the job (medical expenses, lost wages, disability benefits, death benefits).

**Experience Modification Rate (EMR / E-Mod):**
- A multiplier applied to the base workers' comp premium based on the contractor's safety record
- **EMR of 1.0** = average safety record for the industry class
- **EMR below 1.0** = better than average (lower premium)
- **EMR above 1.0** = worse than average (higher premium)
- EMR is a **critical prequalification factor** -- many owners will not hire contractors with an EMR above 1.0 or 0.90
- EMR is calculated based on the prior three years of loss experience (excluding the most recent year)

### Professional Liability (Errors & Omissions / E&O)

- Covers claims arising from professional services (design errors, engineering mistakes)
- Critical for **design-build** contractors who take on design responsibility
- Also important for construction managers providing professional opinions
- Almost always written on a **claims-made** basis (not occurrence)
- Not covered under CGL

### Umbrella / Excess Liability

- Provides additional limits above the underlying CGL, auto, and workers' comp policies
- Kicks in when underlying policy limits are exhausted
- Critical for large contractors -- a single catastrophic accident can exceed primary limits
- Umbrella may also "drop down" to cover claims excluded by underlying policies (with a self-insured retention)

### Subcontractor Default Insurance (SDI)

**SDI vs. Surety Bonds:**

| Feature | SDI | Subcontractor Bond |
|---|---|---|
| **Type** | Insurance (two-party) | Surety (three-party) |
| **Who purchases** | GC | Subcontractor |
| **Deductible** | GC pays a deductible | No deductible for GC |
| **Control** | GC manages the default directly | Surety controls the remedy |
| **Speed** | Faster -- GC acts immediately | Slower -- must work through surety |
| **Cost** | GC pays the premium | Sub's cost (passed through in bid) |
| **When used** | Large GCs with strong sub management | Standard for most projects |

### Key Insurance Terms

- **Additional Insured:** A party added to another's insurance policy for coverage on a specific project. GCs typically require subs to add the GC as additional insured.
- **Waiver of Subrogation:** An agreement that the insurer will not seek reimbursement from a specified party after paying a claim. Common in construction contracts to prevent insurers from suing project partners.
- **Certificate of Insurance (COI):** Document proving that insurance coverage exists. Does NOT confer coverage -- only evidence of it.
- **Indemnification / Hold Harmless:** Contractual obligation for one party to protect another from liability. Often backed by insurance requirements.

> **Exam Alert:** Know the difference between occurrence and claims-made policies. Know that CGL excludes the contractor's own completed work (the "your work" exclusion). Know what EMR is and how it is calculated. Understand the difference between SDI and surety bonds. Know what "additional insured" and "waiver of subrogation" mean.

---

## 7. Prequalification Process

### Why Owners Prequalify Contractors

Prequalification is the process by which owners evaluate whether a contractor is capable of performing a project **before** inviting them to bid or negotiate. The goal is to reduce risk by ensuring only qualified contractors compete for the work.

**Reasons for prequalification:**
- Verify financial strength (can the contractor fund the work?)
- Confirm relevant experience (has the contractor done this type of work before?)
- Assess safety record (will the contractor put workers at risk?)
- Confirm bonding capacity (can the contractor bond the project?)
- Evaluate management depth (key personnel, succession planning)

### Typical Prequalification Factors

| Factor | What Is Evaluated |
|---|---|
| **Financial strength** | Audited financial statements, working capital, equity, profitability trends, bank references, credit history |
| **Experience** | Similar project types, sizes, and complexity completed in the past 5-10 years |
| **Safety record** | EMR, OSHA recordable rates (TRIR/DART), safety program documentation |
| **Bonding capacity** | Current bonding capacity, single/aggregate limits, surety letter |
| **References** | Owner, architect, and subcontractor references from recent projects |
| **Litigation history** | Pending lawsuits, arbitrations, claims history |
| **Management** | Key personnel resumes, organizational chart, succession plan |
| **Equipment** | Owned vs. leased equipment, condition, availability |

### Financial Statements and Levels of Assurance

The type of financial statement required is critically important in prequalification and bonding:

| Level | Assurance | CPA Involvement | Cost | When Required |
|---|---|---|---|---|
| **Audited** | Reasonable (highest) | Full audit with opinion | $$$ | Larger bond programs, many large public projects and prequalifications |
| **Reviewed** | Limited | Inquiry and analytical procedures, no opinion | $$ | Smaller bond programs, some lenders and private owners |
| **Compiled** | None | CPA assembles data, no verification | $ | Very small projects, internal use |

**Key distinctions:**
- **Audited statements** include a CPA opinion on whether the financials are presented fairly in accordance with GAAP. Sureties generally require this for larger programs, and many public owners require it for prequalification.
- **Reviewed statements** include limited assurance -- the CPA is "not aware of any material modifications needed." Much less thorough than an audit.
- **Compiled statements** provide no assurance. The CPA simply organizes the data the contractor provides. No verification is performed.

### AIA Prequalification Forms

The American Institute of Architects publishes a widely used prequalification form, AIA Document A305 (Contractor's Qualification Statement). It requests:
- Company information and ownership structure
- Financial statements and banking references
- Bonding capacity and surety information
- Project experience and references
- Safety record and EMR
- Litigation and claims history

### Financial Ratios That Affect Prequalification

| Ratio | Formula | What It Indicates | Target |
|---|---|---|---|
| **Current Ratio** | Current Assets / Current Liabilities | Short-term liquidity | > 1.3 |
| **Working Capital** | Current Assets - Current Liabilities | Operational funding capacity | Positive, growing |
| **Debt-to-Equity** | Total Liabilities / Equity | Leverage/financial risk | < 3.0 |
| **Revenue-to-Equity** | Annual Revenue / Equity | Whether the company is growing too fast for its capital base | < 10-15 |
| **Backlog-to-Equity** | Total Backlog / Equity | Similar to above, but forward-looking | Varies |
| **Profit Margin** | Net Income / Revenue | Profitability | > 2-3% (thin margins are normal in construction) |

> **Exam Alert:** Know the three levels of financial statement assurance (audited, reviewed, compiled) and when each is required. Know that audited statements carry the most weight and are commonly required for larger bond programs and prequalifications, while many sureties accept reviewed statements for smaller programs. Understand the key financial ratios and what they indicate. The exam may present a scenario and ask which level of assurance is appropriate.

---

## 8. Industry Associations

A construction CFO interacts with many industry associations. The exam expects you to know the major ones and their relevance.

| Association | Full Name | Focus | Why a CFO Cares |
|---|---|---|---|
| **CFMA** | Construction Financial Management Association | Financial management in construction | **Runs the CCIFP credential** (the former credentialing institute, ICCIFP, [combined with CFMA in 2021](https://cfma.org/articles/cfma-and-iccifp-announce-merger)). Peer networking, education, benchmarking, annual conference. The single most important association for construction CFOs. |
| **AGC** | Associated General Contractors of America | General contractors | Contract documents, advocacy, safety programs, economic data. AGC publishes widely-used contract forms. |
| **ABC** | Associated Builders and Contractors | Open-shop (non-union) contractors | Merit-shop advocacy, training, safety programs (STEP Safety Program). Opposes project labor agreements. |
| **DBIA** | Design-Build Institute of America | Design-build delivery | Best practices, certification, advocacy for design-build procurement. |
| **AIA** | American Institute of Architects | Architects and design professionals | **Publishes the most widely-used construction contract documents** (AIA Documents: A101, A201, etc.). Critical for CFOs to understand these standard forms. |
| **ASCE** | American Society of Civil Engineers | Civil engineers | Infrastructure report card, technical standards. Publishes the famous "Infrastructure Report Card" grading U.S. infrastructure. |
| **OSHA** | Occupational Safety and Health Administration | Workplace safety (federal agency, not an association) | Regulatory compliance, citations and penalties, recordkeeping requirements. OSHA's "Focus Four" hazards in construction: falls, struck-by, caught-in/between, electrocution. |
| **SMACNA** | Sheet Metal and Air Conditioning Contractors' National Association | Sheet metal and HVAC contractors | Technical standards, labor relations. |
| **NECA** | National Electrical Contractors Association | Electrical contractors | Technical standards, labor relations, safety. |
| **NASBP** | National Association of Surety Bond Producers | Surety bond agents/brokers | Surety industry advocacy, education for bond producers. |
| **SFAA** | The Surety & Fidelity Association of America | Surety companies | Industry data, advocacy, education. |
| **ConsensusDocs** | ConsensusDocs | Coalition producing contract documents | Alternative to AIA documents; developed collaboratively by 40+ associations (including AGC, ABC, CFMA). Often considered more balanced than AIA documents. |
| **ENR** | Engineering News-Record | Construction industry media | Top 400 Contractors list, cost indices, industry news. Not an association but an essential industry publication. |

> **Exam Alert:** Know that CFMA is the credentialing body for the CCIFP. Know that AIA publishes the most widely-used contract documents (but ConsensusDocs is an alternative). Know that OSHA is a federal regulatory agency, not an industry association. Know the difference between AGC (union-neutral) and ABC (open-shop/merit-shop).

---

## Practice Questions

### Question 1

A general contractor is evaluating whether to pursue a $75 million highway bridge project to be awarded directly by a federal agency. The contractor's working capital is $6 million and its current aggregate bonding capacity is $80 million with $50 million currently committed. Which of the following is the MOST significant concern?

A) The project likely exceeds both the single-job limit its working capital supports and its remaining aggregate capacity
B) The contractor cannot bid because federal projects require design-build delivery
C) The Miller Act does not apply to highway projects
D) Payment bonds are not required on federal bridge projects

**Answer: A**

**Explanation:** The single-job bond would need to be $75M (100% of contract value for performance and payment bonds). Using the 10x working capital rule of thumb, the contractor's single-job limit would be approximately $60M ($6M x 10). At $75M, this project likely exceeds the contractor's single-job bonding limit. It also exceeds the remaining aggregate capacity: $80M - $50M committed = $30M. Option B is wrong -- federal projects commonly use design-bid-build. Options C and D are wrong -- the Miller Act requires performance and payment bonds on construction contracts awarded by federal agencies over $150K, bridges included. (If a **state** DOT awarded the contract using federal-aid funds, the state's own bonding law would apply instead, and it would normally also require bonds.)

---

### Question 2

An owner is selecting a project delivery method for a complex hospital expansion. The owner wants contractor input during design, cost certainty before construction begins, and the ability to maintain control over the architect selection. Which delivery method best meets these requirements?

A) Design-Bid-Build
B) Design-Build
C) Construction Manager at Risk
D) Integrated Project Delivery

**Answer: C**

**Explanation:** CM at Risk provides all three requirements: (1) the CM is engaged during design for pre-construction services (contractor input), (2) the GMP provides cost certainty, and (3) the owner retains a separate contract with the architect (design control). DBB provides design control but no contractor input during design. Design-Build provides contractor input but the owner gives up design control (single entity does both). IPD involves shared control, not owner-maintained control over the architect.

---

### Question 3

A construction company's surety has required the owners to sign a General Agreement of Indemnity. If the surety pays a $2 million claim on a performance bond, who ultimately bears the financial loss?

A) The project owner (obligee)
B) The surety company absorbs the loss like an insurance claim
C) The contractor and its owners who signed the indemnity agreement
D) The loss is shared equally among the three parties

**Answer: C**

**Explanation:** This tests the fundamental distinction between surety and insurance. Unlike insurance, where the insurer absorbs losses, surety bonding includes indemnification rights. The surety will pay the claim to the obligee, then seek full reimbursement from the principal (contractor) and the individual indemnitors (owners who signed the GAI). The owners' personal assets are at risk. This is why surety is NOT insurance -- the surety expects to recover its losses.

---

### Question 4

Which of the following insurance policies would cover a design-build contractor for errors in the structural engineering of a project?

A) Commercial General Liability (CGL)
B) Builder's Risk
C) Professional Liability (Errors & Omissions)
D) Umbrella/Excess Liability

**Answer: C**

**Explanation:** CGL specifically excludes professional services (design errors). Builder's Risk covers physical damage to the project under construction, not design defects. Umbrella/Excess provides additional limits above underlying policies but does not cover excluded perils. Professional Liability (E&O) is specifically designed to cover claims arising from professional services, including design errors. This is particularly important for design-build contractors who assume design responsibility.

---

### Question 5

A subcontractor completes $500,000 of electrical work on a public school project but has not been paid by the general contractor. The subcontractor cannot file a mechanic's lien because the project is on public property. What is the subcontractor's primary remedy?

A) File a claim against the GC's performance bond
B) File a claim against the GC's payment bond
C) File a direct claim against the school district
D) File a claim against the GC's builder's risk policy

**Answer: B**

**Explanation:** Payment bonds exist specifically to protect subcontractors and suppliers on public projects where mechanic's lien rights are not available. The performance bond protects the owner, not the subs. The sub typically has no direct contractual relationship with the owner (school district). Builder's risk covers physical damage, not payment disputes. This is exactly why payment bonds were created -- to substitute for lien rights on public property.

---

### Question 6

A contractor has an Experience Modification Rate (EMR) of 1.25. What does this indicate, and what is the likely impact on the contractor's business?

A) The contractor's safety record is 25% better than industry average, reducing workers' comp premiums
B) The contractor's safety record is 25% worse than industry average, increasing workers' comp premiums and potentially disqualifying it from certain projects
C) The contractor's bonding capacity has been increased by 25%
D) The contractor's overhead rate is 25% above the industry benchmark

**Answer: B**

**Explanation:** An EMR of 1.0 represents the industry average. An EMR of 1.25 means the contractor's loss experience is worse than expected for its class, and its workers' comp premium is multiplied by 1.25, a 25% surcharge. More importantly, many owners set maximum EMR thresholds for prequalification (often 1.0 or lower). A 1.25 EMR would disqualify this contractor from many projects. Option A is backward -- a better safety record would be below 1.0 (e.g., 0.75). EMR has no direct connection to bonding capacity or overhead rates.

---

### Question 7

In an Integrated Project Delivery (IPD) arrangement, who bears the risk if the project exceeds its target cost?

A) The general contractor exclusively
B) The architect exclusively
C) The risk is shared among the IPD team members according to the multi-party agreement
D) The owner bears all cost overruns since the owner controls the design

**Answer: C**

**Explanation:** The defining characteristic of IPD is shared risk and reward. All key parties (owner, designer, builder, and often key trade partners) share in both cost savings and cost overruns according to the terms of the multi-party agreement. This aligns incentives and encourages collaboration. No single party bears exclusive risk. The shared risk/reward structure is what distinguishes IPD from all other delivery methods.

---

### Question 8

A contractor submits the low bid on a public project but then discovers that it misjudged labor productivity (an error of judgment, not a clerical mistake), which would result in a $400,000 loss. The contractor has submitted a bid bond equal to 5% of its $3 million bid ($150,000). What is the contractor's best financial outcome?

A) Withdraw the bid and forfeit the $150,000 bid bond
B) Enter into the contract and absorb the $400,000 loss
C) Withdraw the bid with no penalty because estimating errors are excused
D) Request that the owner increase the contract price by $400,000

**Answer: A**

**Explanation:** This is a classic risk-analysis question. If the contractor enters the contract, it faces a $400,000 loss. If it withdraws, its exposure is limited to the $150,000 bid bond (often the owner actually recovers the difference to the next bidder, up to that amount) -- at least a $250,000 better outcome. Option C is wrong -- errors of **judgment** are generally NOT grounds for bid withdrawal without penalty. Many states and federal agencies do allow relief for a prompt, well-documented **clerical or mathematical** mistake, so a real contractor should call counsel and its surety at once. Option D is unrealistic on a competitive public bid. Note: forfeiting a bid bond damages the contractor's reputation with the surety and may affect future bonding, but financially, $150,000 < $400,000.

---

### Question 9

Which of the following statements about a Construction Manager as Agent is TRUE?

A) The CM holds the trade contracts and provides a Guaranteed Maximum Price
B) The CM acts as the owner's representative and does not bear construction risk
C) The CM is responsible for completing the project if a subcontractor defaults
D) The CM must provide performance and payment bonds to the owner

**Answer: B**

**Explanation:** This tests the critical distinction between CM as Agent and CM at Risk. CM as Agent is essentially a consultant -- it advises the owner but does not hold trade contracts, does not provide a GMP, and does not bear construction risk. All of the other options (holding contracts, GMP, default responsibility, providing bonds) describe CM at Risk, not CM as Agent. The agent model means the owner retains the risk and the direct contracts.

---

### Question 10

A contractor's audited financial statements show current assets of $12 million and current liabilities of $8 million. The contractor wants to bid on a single project valued at $50 million. Based on standard bonding guidelines, is this project within the contractor's likely single-job bonding limit?

A) Yes, because the contractor's working capital of $4 million supports a single-job limit of approximately $40 million, and the surety will likely stretch to $50 million for a good client
B) No, because the contractor's working capital of $4 million supports a single-job limit of approximately $40 million, and $50 million exceeds this capacity
C) Yes, because bonding capacity is based on total assets ($12 million), not working capital
D) No, because contractors with less than $10 million in current assets cannot obtain bonds over $25 million

**Answer: B**

**Explanation:** Working capital = Current Assets - Current Liabilities = $12M - $8M = $4M. Using the standard rule of thumb of 10x working capital for single-job capacity, the contractor's limit would be approximately $40M. A $50M project exceeds this capacity. While Option A correctly calculates working capital, assuming the surety will "stretch" is not a reliable basis for bidding decisions -- the exam expects you to apply the standard guidelines. Option C is wrong because bonding capacity is based on working capital (not total assets). Option D states an arbitrary rule that does not exist. The correct answer demonstrates understanding of both the working capital calculation and the 10x multiplier rule of thumb.

---

## Key Takeaways for Domain 1

1. **Surety is NOT insurance.** Three parties, expects zero losses, contractor indemnifies the surety.
2. **Working capital is king** for bonding capacity. Know how to calculate it and apply the multiplier.
3. **Miller Act** requires performance and payment bonds on construction contracts with federal agencies over $150,000; state Little Miller Acts cover state and local contracts.
4. **Project delivery methods** differ primarily in who bears design risk, when the contractor gets involved, and how price is determined.
5. **CM at Risk vs. CM as Agent** -- the exam loves this distinction. At Risk = holds contracts, bears risk, provides GMP. Agent = advisor only.
6. **EMR** affects both insurance cost and prequalification eligibility.
7. **Audited financials** are commonly required for larger bond programs and prequalifications; reviewed statements often suffice for smaller ones. Know audited vs. reviewed vs. compiled.
8. **Construction is cyclical.** Interest rates drive private construction; government spending is counter-cyclical.
9. **CGL excludes** the contractor's own work, professional services, and pollution.
10. **Payment bonds** protect subs and suppliers on public projects where mechanic's liens are unavailable.
