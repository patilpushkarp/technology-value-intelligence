# Enterprise Synthetic Data Generation & Scenario Injection

**Purpose:** Generates deterministic synthetic enterprise architecture topologies, relational master data, general ledger cost records, and operational telemetry across 12 monthly periods (FY2024). Injects 25 controlled business scenarios (Basic A–H, Intermediate I–Q, Advanced R–Y) to benchmark and stress-test TVI analytics.  
**Series Index:** Notebook 01 of 12  
**Notebook Reference:** [`01_generate_enterprise_data.ipynb`](01_generate_enterprise_data.ipynb)

---

## 1. Executive Business Purpose
In enterprise IT Financial Management (ITFM) and Technology Business Management (TBM), analytical models are often starved of representative data. Real-world corporate financial ledgers, Configuration Management Databases (CMDBs), and vendor contracts contain proprietary data, trade secrets, and compliance-restricted identifiers.

This module deterministically generates a complete, referentially intact enterprise landscape embedding **25 controlled business scenarios** (Basic, Intermediate, and Advanced) at **realistic enterprise data volume** (4,952 GL cost records, 2,400 multi-channel telemetry streams, 2,400 cloud billing line items).

### Core Methodology
- **Fixed Deterministic Seeding:** Mathematical pseudorandom generation with `seed = 42` for exact reproducibility across runs.
- **Level 4 Parametric Statistical Distributions:** Bounded Beta (proportions), Weibull (failure curves), Log-Normal (telemetry spikes & spend), Gamma (compute/storage), Poisson (ticket volume), and Dirichlet (cost pool splits).
- **Level 6 Multivariate Copula Correlation Modeling:** Gaussian Copula with Cholesky factorized correlation matrix preserving rank correlations between telemetry streams and costs.
- **Relational Schema Synthesis:** Master entities (Business Units, Capabilities, Services, Applications, Technologies, Vendors, Projects) and relational join matrices.
- **Automated Referential Integrity Auditing:** Comprehensive 4-tier validation asserting referential integrity, positive amounts, and zero orphan records.

---

## 2. Key Scenarios & Focus Areas
- **Basic Tier (Scenarios A–H):**
  - *Scenario A (Scale Anchor - APP001):* High TCO (> ₹15 Cr), 8,500+ users, 6.5M txns, ultra-low unit cost ₹0.023/txn.
  - *Scenario B (Underutilized Legacy - APP021):* Cost ₹8.4 Cr/yr, < 150 active users, unit cost > ₹58,000/user.
  - *Scenario C (Capability Duplication - CAP003):* Order-to-Cash duplicated across APP005 and APP012.
  - *Scenario D (Single Point of Failure - APP010):* Central Auth Hub with 8 mission-critical dependents.
  - *Scenario E (High TVR Realization - PRJ003):* Real-Time Payment Modernization, under budget, 108% benefit realization.
  - *Scenario F (Transformation Benefit Gap - PRJ014):* CRM Consolidation, over budget, 23.3% benefit realization.
  - *Scenario G (Elastic Scale - APP014):* +171% August spend increase backed by +180% transaction surge.
  - *Scenario H (Unbacked Cost Anomaly - APP022):* +₹38L August spend spike with flat transaction and user metrics.
- **Intermediate Tier (Scenarios I–Q):** Vendor Concentration, SaaS Shelfware, Stranded Costs, Tech Debt Drag, ABC Cross-Subsidization, Contract Renewal Shock, Deprecated Tech EoL, Multi-Cloud Arbitrage, SLA Rebate Clawback.
- **Advanced Tier (Scenarios R–Y):** Transitive Cascading Outage (₹4.2 Cr/hr), GreenOps Carbon Inefficiency, Serverless Concurrency Throttling, Contractual Exit Penalty Domino, Econometric DiD J-Curve Lag, Zero-Trust Zone Violation, Pareto MCDA Rationalization Frontier, Strategic Capital Rebalancing.

---

## 3. Data Dependencies & Artifacts

### Primary Inputs
- [`ontology.yaml`](../../ontology.yaml)
- [`config.yaml`](../../config.yaml)
- [`config/scenarios.yaml`](../../config/scenarios.yaml)

### Primary Outputs
- `data/generated/*.csv` (17 core CSV entity tables, 12 months ledger, 12 months consumption)
- Generated entities:
  1. `business_units.csv`
  2. `business_capabilities.csv`
  3. `it_services.csv`
  4. `applications.csv`
  5. `technologies.csv`
  6. `vendors.csv`
  7. `projects.csv`
  8. `cost_records.csv`
  9. `consumption_records.csv`
  10. `cloud_billing.csv`
  11. `project_benefits.csv`
  12. `business_kpis.csv`
  13. `app_technologies.csv`
  14. `app_capabilities.csv`
  15. `app_services.csv`
  16. `app_dependencies.csv`
  17. `benefit_kpis.csv`

---

## 4. File Structure

```text
notebooks/data_generation/
├── README.md                           # Documentation, business purpose, and roadmap (this file)
└── 01_generate_enterprise_data.ipynb   # Procedural synthetic data generation notebook
```

---

## 5. Iteration & Improvement Roadmap
- [x] Parameterize scenario injection rules via YAML configuration files (`config/scenarios.yaml`).
- [x] Add synthetic cloud billing dataset generation (AWS CUR / Azure Cost Management schemas).
- [x] Incorporate multi-level organizational hierarchies and cost-center sub-allocations.
- [x] Implement automated synthetic data drift and trend progression generators.
- [ ] Incorporate multi-currency exchange rate volatility and hedging simulations.
- [ ] Add real-time event-driven Kafka CDC log generator for sub-second telemetry streams.
