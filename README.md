# Technology Value Intelligence (TVI)

**TBM / ITFM / Technology Value Realization Local-First Prototype**

A portfolio-grade, local-first analytical engine and Knowledge Graph architecture. It demonstrates how a Knowledge Graph transforms Technology Business Management (TBM) and IT Financial Management (ITFM) from static, retroactive cost accounting into proactive, relationship-aware **Technology Value Realization (TVR)**.

---

## 1. Executive Summary

Enterprise technology management today suffers from disconnected data silos:
- **Finance (GL):** Tracks *what was bought* (e.g. servers, software licenses, contractors), but cannot identify *which business capability it enables*.
- **Enterprise Architecture (EA):** Tracks applications, services, and capabilities, but lacks granular monthly cost attribution and unit economics.
- **Infrastructure & FinOps:** Tracks compute hours, storage volumes, and API calls, but cannot quantify the business impact or revenue contribution of those workloads.
- **PMO & Transformation:** Tracks capital investments, but rarely audits whether expected post-delivery benefits actually materialize.

**Technology Value Intelligence (TVI)** bridges these domains:

```text
Technology Cost (Financial GL)
          ↓
     Application
          ↓
      IT Service
          ↓
  Business Capability
          ↓
  Business Consumption
          ↓
 Business / Operational KPI
          ↓
   Technology Value
```

---

## 2. Why Knowledge Graphs for TBM / ITFM?

Relational databases (SQL / DuckDB) excel at columnar aggregations, financial rollups, and time-series variance analysis. However, answering multi-hop enterprise dependency questions using relational tables requires complex, brittle joins across 6–8 tables.

A **Knowledge Graph** models applications, services, capabilities, technologies, vendors, and business units as first-class nodes connected by semantic directed edges:

```mermaid
graph TD
    BU["Business Unit (Retail Banking)"] -->|OWNS| CAP["Business Capability (Order-to-Cash)"]
    CAP -->|ENABLED_BY| SRV["IT Service (ERP Systems)"]
    SRV -->|DELIVERED_BY| APP["Application (OrderFlow Enterprise)"]
    APP -->|RUNS_ON| TECH["Technology (AWS EKS)"]
    TECH -->|SUPPLIED_BY| VEN["Vendor (TechNova)"]
    APP -->|DEPENDS_ON| APP2["Application (Central Auth Hub)"]
    PRJ["Project (P2P Automation)"] -->|FUNDS_MODERNIZATION| APP
    PRJ -->|PRODUCES| BEN["Benefit (Cost Reduction)"]
    BEN -->|MEASURED_BY| KPI["KPI (Cost per Transaction)"]
```

### Key Questions Answered by the Graph:
1. **What does a business capability actually cost?** (Attributing direct app TCO and proportional shared infrastructure without double-counting).
2. **Which applications have overlapping capabilities?** (Pinpointing duplicate systems supporting the same business capability).
3. **What is the true decommissioning blast radius?** (Tracing direct and transitive upstream and downstream dependencies before retiring an application).
4. **Who consumes technology supplied by Vendor X?** (Multi-hop path traversal from vendor invoices to end-user business units).
5. **Are investment benefits being realized?** (Connecting project capex to post-implementation KPI movements).

---

## 3. Architecture & Separation of Concerns

TVI enforces a strict three-layer architectural separation:

```text
┌─────────────────────────────────────────────────────────────┐
│                       AI & INTERFACE                        │
│   • Dual-Mode Knowledge Graph Analyst (src/tvi/llm.py)      │
│   • Deterministic Rules Mode (Default, Zero Hallucination)  │
│   • Optional Local Ollama LLM Mode                          │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                      ANALYTICS LAYER                        │
│   • Application TCO & Unit Economics (cost_analytics.py)    │
│   • Proportional Capability Attribution (cost_analytics.py) │
│   • Multi-Criteria Rationalization MCDA (rationalization.py)│
│   • Transitive Blast Radius Engine (dependency.py)          │
│   • Benefit Realization & Gap Engine (value_realization.py) │
│   • Cost Driver Variance Decomposition (variance.py)        │
└──────────────┬───────────────────────────────┬──────────────┘
               │                               │
               ▼                               ▼
┌──────────────────────────────┐┌─────────────────────────────┐
│       ANALYTICAL TRUTH       ││  RELATIONSHIP INTELLIGENCE  │
│          (DuckDB)            ││         (NetworkX)          │
│  • High-performance OLAP     ││  • Typed property graph     │
│  • Materialized views        ││  • Multi-hop traversals     │
│  • Exact financial sums      ││  • Focused subgraphs        │
└──────────────────────────────┘└─────────────────────────────┘
```

### Statistical Synthetic Data Generation Architecture (Levels 1–7)
TVI includes a multi-tiered synthetic enterprise generator (`src/tvi/data_generation.py`) combining:
- **Level 1 (Static Master Lookups):** Canonical entity definitions across business units, capabilities, services, technologies, and vendors.
- **Level 2 (Seeded Deterministic PRNG):** Strict seed pinning (`random_seed: 42`) for execution-invariant dataframes across platforms.
- **Level 3 (Rule-Based Scenarios):** Explicit business archetypes and pathologies (Scenarios A through H).
- **Level 4 (Parametric Distributions - `distributions.py`):** Heavy-tailed Log-Normal application spend, Beta investment realization, Gamma compute/storage usage, Dirichlet cost-pool allocations, and Truncated Normal shared infrastructure.
- **Level 5 (Time-Series Dynamics & Drift):** Compound monthly growth trends (+1.5%/mo), Q4 festive/fiscal spikes, and Gaussian noise.
- **Level 6 (Gaussian Copulas - `copulas.py`):** Sklar's theorem-based joint dependency modeling with Greiner's Spearman-to-Pearson conversion and PSD eigenvalue projection for multi-metric operational telemetry correlations.
- **Level 7 (Graph Topology & Ontology):** Referential integrity mapped across 16 typed semantic relationships defined in `ontology.yaml`.

---

## 4. The 12-Notebook Progressive Curriculum

All 12 notebooks follow an 8-part consulting research framework (Business Problem, Core Concept, Data Model, Implementation, Results, Interpretation, Limitations, Next Steps):

| # | Notebook | Focus & Core Methodology |
| :-: | :--- | :--- |
| **01** | [`01_generate_enterprise_data.ipynb`](notebooks/data_generation/01_generate_enterprise_data.ipynb) | Deterministic synthetic enterprise generation embedding all 25 business scenarios across 3 tiers (Basic A–H, Intermediate I–Q, Advanced R–Y) at real-world enterprise scale (4,952 GL cost records, 2,400 multi-channel telemetry streams, 2,400 cloud billing line items), Level 4 parametric statistical distributions (Log-Normal, Gamma, Beta, Dirichlet, Truncated Normal), Level 6 Gaussian copula correlation modeling, and referential validation. |
| **02** | [`02_tbm_itfm_data_model.ipynb`](notebooks/02_tbm_itfm_data_model.ipynb) | Ingesting master data and financial ledgers into an in-process DuckDB columnar warehouse; Parquet export pipelines, zero-copy Arrow queries, streaming ingestion, and migrations. |
| **03** | [`03_build_knowledge_graph.ipynb`](notebooks/03_build_knowledge_graph.ipynb) | NetworkX property graph construction; typed node and edge distribution validation; Neo4j Cypher DDL export, spectral graph embeddings, temporal dynamics, and Cytoscape.js. |
| **04** | [`04_application_cost_intelligence.ipynb`](notebooks/04_application_cost_intelligence.ipynb) | Fully-burdened application TCO, 2-stage Activity-Based Costing (ABC), price escalation sensitivity, FinOps unit economics benchmarks, and TCO forecasts. |
| **05** | [`05_capability_cost_intelligence.ipynb`](notebooks/05_capability_cost_intelligence.ipynb) | Capability-based costing, dynamic allocation rules, nested 3-tier taxonomy (L1-L3), cloud migration what-if simulator, and mathematical reconciliation audits. |
| **06** | [`06_consumption_intelligence.ipynb`](notebooks/06_consumption_intelligence.ipynb) | Multidimensional telemetry profiling, 2x2 quadrants, STL time-series decomposition, serverless auto-scaling metrics, GreenOps CO2e, and automated rightsizing. |
| **07** | [`07_application_rationalization.ipynb`](notebooks/07_application_rationalization.ipynb) | Multi-Criteria Decision Analysis (MCDA); Rationalization Review Index (RRI); MCDA sensitivity analysis, migration complexity vs savings Pareto frontier, phased decommissioning roadmaps, and contractual exit penalty modeling. |
| **08** | [`08_dependency_and_impact_analysis.ipynb`](notebooks/08_dependency_and_impact_analysis.ipynb) | Direct vs transitive reverse graph traversal; Single Point of Failure (SPOF) bottleneck identification; Monte Carlo cascading outage simulations, automated CI/CD release deployment gating, and Zero-Trust network containment audits. |
| **09** | [`09_investment_benefit_realization.ipynb`](notebooks/09_investment_benefit_realization.ipynb) | Capital investment budget variance; expected vs realized benefit gap analysis; discounted cash flow valuation (NPV, IRR, Payback), econometric Difference-in-Differences (DiD), and capability maturity progression. |
| **10** | [`10_cost_driver_and_variance_analysis.ipynb`](notebooks/10_cost_driver_and_variance_analysis.ipynb) | Month-over-Month (MoM) spend shift decomposition; rolling Z-score & IsolationForest cost anomaly detection, contractual SLA breach penalty calculations, forward budget variance forecasting with 90% confidence bands, and automated FinOps ticket generation. |
| **11** | [`11_local_llm_knowledge_graph_analyst.ipynb`](notebooks/11_local_llm_knowledge_graph_analyst.ipynb) | Guarded natural language interface; conversational session memory with anaphora pronoun resolution; expanded analytical intents (blast radius gating, SLA penalties, decommissioning roadmap, capability maturity); zero arbitrary code execution; and automated executive briefing slide generation. |
| **12** | [`12_end_to_end_technology_value_intelligence.ipynb`](notebooks/12_end_to_end_technology_value_intelligence.ipynb) | Complete end-to-end value chain traversal; synthesis of the formal 9-section Board-level Executive Report for the CIO & CFO; self-contained executive HTML briefing export, structured 5-slide JSON presentation deck, Slack/Teams webhook payloads, external industry quartile benchmarks, and strategic portfolio rebalancing simulation. |

---

## 5. Executive & Technical Publication Series (`blog/`)

The repository includes two specialized publication tracks located in the [`blog/`](blog/README.md) portal:

### 💼 Executive Business Series (`blog/business/`)
For non-technical, business-oriented leaders (CFOs, CIOs, Business Unit Presidents, Corporate Controllers, and Board Directors), [`blog/business/`](blog/business/README.md) houses a **24-article executive publication series** optimized for organic search discovery, Google Search Generative Experience, and boardroom strategy:

| Notebook | Focus & Core Theme | Executive Article 1 (Strategy & Foundations) | Executive Article 2 (Operational Deep-Dives) |
| :---: | :--- | :--- | :--- |
| **01** | Enterprise Data & Scenarios | [**01a:** Digital Twins for IT Leadership](blog/business/01a_digital_twins_for_it_leadership.md) | [**01b:** 25 Enterprise Spend Scenarios & Pathologies](blog/business/01b_the_eight_pathologies_of_enterprise_tech_spend.md) |
| **02** | TBM / ITFM Data Warehouse | [**02a:** TBM Taxonomy Explained](blog/business/02a_from_gl_invoices_to_business_capabilities.md) | [**02b:** Speed-of-Thought Auditing](blog/business/02b_zero_reconciliation_financial_truth.md) |
| **03** | Knowledge Graph Construction | [**03a:** Graphs vs Spreadsheets](blog/business/03a_why_spreadsheets_fail_and_graphs_win.md) | [**03b:** Vendor Lineage to Revenue](blog/business/03b_the_enterprise_nervous_system_lineage.md) |
| **04** | Application TCO & Unit Economics | [**04a:** Fully-Burdened App TCO](blog/business/04a_demystifying_fully_burdened_application_tco.md) | [**04b:** Workhorses vs Zombies](blog/business/04b_unit_economics_workhorses_vs_zombie_systems.md) |
| **05** | Capability Costing & Duplication | [**05a:** What Does Capability Cost?](blog/business/05a_what_does_a_business_capability_actually_cost.md) | [**05b:** Unmasking Redundancy Trap](blog/business/05b_unmasking_the_redundancy_trap_duplicate_apps.md) |
| **06** | Consumption & Utilization | [**06a:** 2x2 Utilization Matrix](blog/business/06a_the_2x2_utilization_quadrant_matrix.md) | [**06b:** Elasticity & GreenOps](blog/business/06b_elasticity_and_sustainable_greenops.md) |
| **07** | Application Rationalization | [**07a:** Objective Pruning (MCDA/TIME)](blog/business/07a_objective_portfolio_pruning_mcda_and_time.md) | [**07b:** Decommissioning Playbook](blog/business/07b_the_pragmatic_decommissioning_playbook.md) |
| **08** | Blast Radius & Dependency Impact | [**08a:** The Domino Effect (Blast Radius)](blog/business/08a_the_domino_effect_transitive_blast_radius.md) | [**08b:** Taming Single Points of Failure](blog/business/08b_single_points_of_failure_and_resilience.md) |
| **09** | Investment Value Realization | [**09a:** Beyond On-Time & Budget (TVR)](blog/business/09a_beyond_on_time_and_on_budget_tvr.md) | [**09b:** Payments vs CRM Transformation](blog/business/09b_a_tale_of_two_transformations_payments_vs_crm.md) |
| **10** | Variance & Cost Drivers | [**10a:** Why Did Our IT Bill Spike?](blog/business/10a_why_did_our_it_bill_spike_variance_decomposition.md) | [**10b:** Algorithmic FinOps Governance](blog/business/10b_algorithmic_governance_anomalies_and_sla_credits.md) |
| **11** | Grounded Local AI Analyst | [**11a:** Grounded AI with Graphs](blog/business/11a_chatting_with_the_enterprise_grounded_ai.md) | [**11b:** Zero-Hallucination On-Premise AI](blog/business/11b_zero_hallucination_on_premise_intelligence.md) |
| **12** | Unified Value Chain & Boardroom | [**12a:** Unified Technology Value Chain](blog/business/12a_the_unified_technology_value_chain.md) | [**12b:** CIO & CFO Board Playbook](blog/business/12b_the_cio_cfo_executive_board_playbook.md) |

#### 🎯 Role-Tailored Executive Reading Tracks:
- **💼 CFO & Controller Track**: `01b` $\to$ `02a` $\to$ `02b` $\to$ `04a` $\to$ `04b` $\to$ `05a` $\to$ `07b` $\to$ `09a` $\to$ `10a` $\to$ `12b` *(Financial mass balance, TCO, unit economics, PVM variance, board governance)*
- **💻 CIO & CTO Track**: `01a` $\to$ `01b` $\to$ `03a` $\to$ `03b` $\to$ `07a` $\to$ `08a` $\to$ `08b` $\to$ `11a` $\to$ `11b` $\to$ `12a` $\to$ `12b` *(Digital twins, graphs, TIME pruning, blast radius, grounded AI)*
- **📈 Business Unit President Track**: `01a` $\to$ `04b` $\to$ `05a` $\to$ `05b` $\to$ `06a` $\to$ `07a` $\to$ `09a` $\to$ `09b` $\to$ `12a` *(Capability costing, software redundancy, 2x2 quadrants, transformation TVR)*
- **⚡ FinOps Director Track**: `01b` $\to$ `04a` $\to$ `04b` $\to$ `06a` $\to$ `06b` $\to$ `07b` $\to$ `10a` $\to$ `10b` $\to$ `11a` *(Spend pathologies, unit economics, GreenOps, PVM decomposition, SLA clawbacks)*

*For full summaries, chapter breakdowns, and persona guides, consult the [`blog/business/README.md`](blog/business/README.md) index.*

### 🛠️ Developer & Engineering Deep Dives (`blog/technical/`)
For software engineers, data architects, and quantitative analysts, [`blog/technical/`](blog/technical/README.md) houses an exhaustive **42-part technical implementation curriculum (3 to 5 deep guides per notebook)**. Each guide is written from first principles for engineers new to Technology Business Management (TBM), explaining the domain problem, mathematical derivations (Sklar's theorem copulas, Brandes centrality, PVM variance algebra, DiD econometrics, SIMD vectorized execution, TOPSIS MCDA), line-by-line code breakdowns, architectural alternatives considered, local 16 GB laptop resource constraints, and production scaling roadmaps.

| Notebook | Technical Guide Series (3 to 5 Guides per Notebook) | Core Concepts & Mathematical Topics |
| :--- | :--- | :--- |
| **01** | [`01a`](blog/technical/01a_tbm_foundations_and_synthetic_enterprise_modeling.md), [`01b`](blog/technical/01b_statistical_distributions_and_heavy_tailed_telemetry.md), [`01c`](blog/technical/01c_copulas_and_multivariate_correlation_modeling.md), [`01d`](blog/technical/01d_scenario_injection_and_referential_integrity_pipeline.md) | TBM paradox, Beta/Weibull/Log-Normal distributions, Sklar's theorem copulas, 25 scenarios |
| **02** | [`02a`](blog/technical/02a_tbm_taxonomy_and_relational_accounting_foundations.md), [`02b`](blog/technical/02b_duckdb_columnar_engine_and_vectorized_execution.md), [`02c`](blog/technical/02c_zero_reconciliation_financial_proof_and_parquet_storage.md) | ATUM 4-tier taxonomy, DuckDB columnar SIMD execution, zero-reconciliation mass balance proof |
| **03** | [`03a`](blog/technical/03a_graph_theory_foundations_for_enterprise_architecture.md), [`03b`](blog/technical/03b_networkx_in_memory_engine_and_ontology_mapping.md), [`03c`](blog/technical/03c_topological_metrics_centrality_and_multi_hop_traversal.md) | Relational join limits, property graphs, NetworkX memory engine, Brandes betweenness, PageRank |
| **04** | [`04a`](blog/technical/04a_activity_based_costing_and_the_five_layer_cost_stack.md), [`04b`](blog/technical/04b_unit_economics_and_marginal_cost_modeling.md), [`04c`](blog/technical/04c_lorenz_curves_pareto_concentration_and_volume_elasticity.md) | Activity-Based Costing, 5-layer cost stack, unit economics, Gini concentration & Lorenz curves |
| **05** | [`05a`](blog/technical/05a_business_capability_modeling_and_enterprise_lineage.md), [`05b`](blog/technical/05b_proportional_attribution_and_double_counting_prevention.md), [`05c`](blog/technical/05c_capability_redundancy_quantification_and_sankey_value_flows.md) | Capability hierarchies, bipartite proportional attribution, double-counting audit, Sankey flows |
| **06** | [`06a`](blog/technical/06a_telemetry_profiling_and_workload_metrics.md), [`06b`](blog/technical/06b_quadrant_segmentation_and_multivariate_clustering.md), [`06c`](blog/technical/06c_elasticity_analysis_greenops_and_rightsizing_math.md) | Telemetry normalization, 2x2 Cost vs Utilization matrix, FinOps elasticity coefficient, GreenOps |
| **07** | [`07a`](blog/technical/07a_portfolio_rationalization_and_the_gartner_time_framework.md), [`07b`](blog/technical/07b_multi_criteria_decision_analysis_topsis_and_scoring.md), [`07c`](blog/technical/07c_pareto_frontiers_and_multi_objective_tradeoff_optimization.md), [`07d`](blog/technical/07d_decommissioning_runbooks_contract_penalties_and_exit_models.md) | Gartner TIME matrix, MCDA/TOPSIS scoring, Pareto non-dominated sorting, avoidable cost amortization |
| **08** | [`08a`](blog/technical/08a_dag_topological_sort_and_cycle_detection.md), [`08b`](blog/technical/08b_transitive_closure_and_blast_radius_computation.md), [`08c`](blog/technical/08c_single_points_of_failure_and_cascade_failure_simulation.md) | Cycle detection (Tarjan), Kahn's sort, transitive reachability blast radius, Monte Carlo cascade |
| **09** | [`09a`](blog/technical/09a_beyond_project_accounting_the_tvr_philosophy.md), [`09b`](blog/technical/09b_benefit_realization_waterfalls_and_gap_quantification.md), [`09c`](blog/technical/09c_difference_in_differences_econometrics_for_it_impact.md), [`09d`](blog/technical/09d_kpi_linkage_graph_and_stage_gate_governance.md) | TVR vs PMO, Value Realization Ratio (VRR), Difference-in-Differences econometrics, Stage-Gate rules |
| **10** | [`10a`](blog/technical/10a_price_volume_mix_variance_decomposition.md), [`10b`](blog/technical/10b_multi_level_hierarchical_variance_rollups.md), [`10c`](blog/technical/10c_statistical_anomaly_detection_z_scores_and_isolation_forests.md), [`10d`](blog/technical/10d_automated_sla_penalties_and_finops_remediation_workflows.md) | Price-Volume-Mix (PVM) algebra, hierarchical rollups, Modified Z-score (MAD), Isolation Forest |
| **11** | [`11a`](blog/technical/11a_the_dual_mode_ai_architecture_deterministic_vs_probabilistic.md), [`11b`](blog/technical/11b_graph_rag_and_parameterized_query_grounding.md), [`11c`](blog/technical/11c_local_ollama_integration_and_context_engineering.md), [`11d`](blog/technical/11d_security_prompt_injection_defense_and_hallucination_benchmarks.md) | Dual-Mode AI architecture, Graph RAG parameterized query routing, local Ollama API, AST defenses |
| **12** | [`12a`](blog/technical/12a_the_unified_technology_value_chain_architecture.md), [`12b`](blog/technical/12b_multi_tier_value_flow_algorithms_and_sankey_generation.md), [`12c`](blog/technical/12c_the_cio_cfo_executive_decision_matrix.md), [`12d`](blog/technical/12d_automated_board_level_reporting_and_future_roadmap.md) | End-to-end lineage dossier, multi-tier mass balance Sankey, CIO/CFO decision matrix, automated report |

*For role-tailored technical developer tracks (FinOps Engineer, Graph Architect, AI/Graph RAG Developer, Quantitative Strategist), consult the [`blog/technical/README.md`](blog/technical/README.md) index.*

### 📱 Social Media & LinkedIn Distribution Campaign (`blog/linkedin/`)
To maximize global industry reach and executive awareness, [`blog/linkedin/`](blog/linkedin/README.md) houses an exhaustive **66-post LinkedIn campaign hub** mapped 1:1 to every business article and technical guide. Each post includes formatted copy-paste ready copy, 2 alternative A/B tested hook variations (contrarian vs data-driven), a 5-slide PDF carousel brief for design teams, and a raw text quick-copy block. The campaign is structured into:
- **Executive Leadership Posts ([`blog/linkedin/business/`](blog/linkedin/business/))**: 24 posts targeted at CFOs, CIOs, and BU Presidents released Tuesdays and Thursdays.
- **Developer & Architect Posts ([`blog/linkedin/technical/`](blog/linkedin/technical/))**: 42 deep engineering posts released Mondays, Wednesdays, and Fridays covering algorithmic systems thinking, DuckDB vectorization, copulas, graph traversals, and Graph RAG (structured with zero code snippets, zero code lines, and zero file names).
- **Master Campaign Playbook ([`blog/linkedin/README.md`](blog/linkedin/README.md))**: Complete 14-week content calendar, persona segmentation matrix, and LinkedIn algorithm engagement strategies.

---

## 6. Real-World Enterprise Dataset Scale & 25 Scenarios Matrix

### 📊 Real-World Dataset Scale Summary

To model enterprise complexities faithfully, dataset volumes mirror multi-line transactional IT ledgers, multi-channel consumption telemetry, and multi-hop graph structures:

| Dataset / Table | Category | Real-World Volume | Description & Significance |
| :--- | :--- | :--- | :--- |
| `cost_records.csv` | Financial Ledger | **4,952 rows** | Granular monthly GL entries across 6 direct categories, shared infrastructure pools, capitalized project lines, and SLA support credits. |
| `consumption_records.csv` | Operational Telemetry | **2,400 rows** | Multi-channel operational telemetry streams (Web, Mobile, API, Batch) tracking monthly transactions, users, and compute across all apps. |
| `cloud_billing_records` | FinOps Invoicing | **2,400 rows** | Multi-cloud line-item infrastructure bills (AWS CUR & Azure Cost Management) linking resource IDs to applications. |
| `applications.csv` | Architecture Master | **50 rows** | Core banking, payments, treasury, fraud analytics, CRM, ERP, and departmental workloads. |
| `technologies.csv` | Technology Stack | **35 rows** | Runtimes, relational & NoSQL databases, message brokers, container platforms, and cloud infrastructure. |
| `business_capabilities.csv` | Functional Hierarchy | **25 rows** | 3-tier business capability taxonomy (L1 Domains to L3 Specific Capabilities). |
| `it_services.csv` | IT Service Catalog | **18 rows** | Standardized technology service offerings cataloged and delivered by IT. |
| `projects.csv` | Discretionary Portfolio | **40 rows** | Capital transformation programs, cloud migrations, AI pilots, and digital modernization initiatives. |
| `vendors.csv` | Strategic Sourcing | **10 rows** | Strategic third-party technology and infrastructure vendors with multi-year contract values. |
| `rel_app_technology.csv` | Stack Mappings | **316 rows** | Dense semantic bindings connecting software systems to runtime and database components. |
| `rel_app_capability.csv` | Capability Realization | **127 rows** | Multi-parent capability allocations supporting proportional cost attribution. |
| `rel_app_dependency.csv` | Graph Topology | **122 rows** | Directional app-to-app communication links strictly bounded in-degree with central bottleneck hub `APP010` (10 inbound callers). |
| `rel_project_capability.csv` | Transformation Alignment| **120 rows** | Strategic linkages tracing investment capex to targeted capability modernizations. |
| `rel_app_project.csv` | Capital Attribution | **80 rows** | System-level modernization funding links enabling Difference-in-Differences causal impact auditing. |
| `benefits.csv` / `rel_benefit_kpi.csv` | Value Realization | **160 / 160 rows** | Quantitative financial and operational benefit trajectories linked to enterprise KPIs. |

---

### 🏛️ The 25-Scenario Strategic Matrix (Basic to Advanced)

The enterprise landscape deterministically embeds **25 distinct analytical scenarios** organized into 3 progressive tiers:

#### Tier 1: Basic Scenarios (A through H)
- **Scenario A (Scale Anchor - `APP001` CoreBanking Alpha):** High annual TCO (> ₹15 Cr), serving 8,600+ monthly active users and 80M+ transactions, producing an ultra-low unit cost of ₹1.87/txn (< ₹2.5/txn), demonstrating massive operational economies of scale.
- **Scenario B (Underutilized Legacy - `APP021` Legacy Web Portal):** Expensive run-rate (> ₹8.4 Cr/year) with < 160 monthly active users and high unit cost (> ₹55,000/user), qualifying as a primary target for immediate decommissioning or consolidation.
- **Scenario C (Capability Duplication - `CAP003` Order-to-Cash):** Redundant dual system support by `APP005` (OrderFlow Enterprise) and `APP012` (QuickOrder Legacy), creating immediate consolidation and license rationalization opportunities.
- **Scenario D (Single Point of Failure Hub - `APP010` Central Auth Hub):** Core enterprise authentication bottleneck with 10 mission-critical downstream applications directly dependent on it, representing maximum reverse-dependency blast radius.
- **Scenario E (High TVR Investment Realization - `PRJ003` Payment Modernization):** Delivered under budget (₹11.5 Cr actual vs ₹12.0 Cr budget) with 108% benefit realization (₹20.7 Cr realized vs ₹19.2 Cr expected), driving positive unit economic improvement.
- **Scenario F (Transformation Benefit Gap - `PRJ014` Legacy CRM Consolidation):** Incurred budget overrun (₹29.0 Cr actual vs ₹25.0 Cr budget) with severe benefit shortfall (< 25% realized, > ₹23 Cr unrealized benefit gap).
- **Scenario G (Elastic Scale Surge - `APP014` Cloud Payment Hub):** Spend surge (+171% in August) proportionally matching a +180% surge in transaction volume, validating healthy, elastic infrastructure scaling.
- **Scenario H (Unbacked Cost Anomaly - `APP022` Batch Billing Engine):** Spend surged +₹38L/month (+78%) in August while transaction volumes remained completely flat (< 2% variance), indicating infrastructure waste or rate anomalies requiring FinOps investigation.

#### Tier 2: Intermediate Scenarios (I through Q)
- **Scenario I (Vendor Concentration Risk - `VEN001` TechNova):** Strategic vendor powers 4 critical applications and 5 key architectural stack technologies, creating structural supply chain and pricing exposure.
- **Scenario J (SaaS Shelfware & License Inefficiency - `APP008` Sales CRM Enterprise):** 10,000 purchased enterprise licenses with only ~3,400 active monthly users (< 45% license utilization), exposing unharvested SaaS license reclaim potential.
- **Scenario K (Stranded Fixed Overhead Post-Retirement - `APP018` / `CC208`):** Retired core payment system decommissioned in Month 4 continues incurring 8+ monthly residual hosting and maintenance charges in cost center CC208.
- **Scenario L (Technical Debt Labor Drag - `APP019` Legacy FX Clearing):** Disproportionate people-to-total spend ratio (> 65% internal/contractor labor) driven by brittle custom codebase and manual operational patching.
- **Scenario M (Shared Platform Subsidization - `SRV005` Cloud PaaS in `BU006`):** Central cloud platform infrastructure spend (> ₹2.3 Cr) cross-subsidized without transparent consumption-based chargeback to consuming commercial banking business units.
- **Scenario N (Contract Renewal Price Shock - `APP002` Core Treasury):** Month 7 spend surge of +28% triggered by scheduled multi-year vendor contract indexation and license rate renewal escalation.
- **Scenario O (Deprecated Technology Exposure - `APP012` Legacy Trade Finance):** Application bound to obsolete, end-of-life stack components (`TECH019`, `TECH020`) carrying active cybersecurity and compliance risks.
- **Scenario P (Multi-Cloud Unit Cost Arbitrage - `APP003` AWS vs `APP023` Azure):** Comparable payments processing workloads deployed on AWS and Azure exhibit unit cost divergence, enabling cloud FinOps arbitrage.
- **Scenario Q (SLA Breach Penalty Clawback - `APP036` / `VEN008` Apex Systems):** Vendor infrastructure availability degradation triggers automated contractual SLA penalty deductions credited back in Months 4–6.

#### Tier 3: Advanced Scenarios (R through Y)
- **Scenario R (Transitive Outage Cascade - `APP029` Shared Messaging Broker):** Multi-hop dependency failure simulation reveals failure of message broker ripples through payment gateways to retail banking frontends.
- **Scenario S (GreenOps Carbon Inefficiency - `APP013` Fraud Analytics Cluster):** High compute-hour intensity running on non-renewable cloud availability zones during off-peak hours, targeted for carbon-aware workload scheduling.
- **Scenario T (Serverless Throttling & Cold Starts - `APP039` Open Banking API Gateway):** Month 9 latency surge and concurrency limit saturation during partner API traffic spike, diagnosing serverless provisioning boundaries.
- **Scenario U (Contractual Lock-in & Exit Penalty - `APP012` Legacy Trade Finance):** Decommissioning recommendation bounded by remaining 24-month contract lock-in and ₹1.8 Cr early contract termination penalty fee.
- **Scenario V (Econometric TVR J-Curve - `PRJ001` Core Digital Modernization):** Multi-phase capital project exhibiting initial negative cash flow and delayed benefit realization (Months 1–4) followed by nonlinear exponential benefit realization in Months 8–12.
- **Scenario W (Zero-Trust Attack Path Traversal - `APP025` to `APP004`):** Graph reachability query exposes an unhardened perimeter pathway traversing intermediate middleware into the enterprise core customer database.
- **Scenario X (MCDA Portfolio Rationalization Frontier):** Multi-criteria Pareto frontier simultaneously optimizing business value, technical health, risk, and cost to categorize the entire 50-app portfolio into Retain, Tolerate, Migrate, and Eliminate.
- **Scenario Y (Strategic Portfolio Rebalancing Simulation):** Algorithmic capital allocation engine modeling shifting ₹5 Cr from Run-the-Business (RTB) legacy maintenance into Change-the-Business (CTB) generative AI and digital growth programs.

---

## 7. Installation & Quickstart

### Prerequisites
- Python 3.11, 3.12, or 3.13
- [uv](https://docs.astral.sh/uv/) (recommended) or standard `python -m venv`

### Step 1: Create Virtual Environment with Python 3.13
```bash
uv venv .venv --python python3.13
source .venv/bin/activate
```

### Step 2: Install Dependencies & Package
```bash
uv pip install -r requirements.txt -e .
```

### Step 3: Register Jupyter Kernel
```bash
python -m ipykernel install --sys-prefix --name technology-value-intelligence
```

---

## 8. Running Verification & Tests

### Automated Validation Suite
Execute the four-tier verification check:
```bash
python -m tvi.validation
```
**Expected Output:**
```text
Data validation: PASS
Database validation: PASS
Graph validation: PASS
Analytics validation: PASS
```

### Unit Test Suite
Execute the pytest suite:
```bash
pytest tests/ -v
```
All 83 core unit tests validate data generation, empirical proofs for all 25 basic, intermediate, and advanced enterprise scenarios (`tests/test_scenarios.py`), Level 4 parametric distribution sampling (Log-Normal, Gamma, Beta, Dirichlet, Truncated Normal in `src/tvi/distributions.py`), Level 6 Gaussian copula correlation modeling (Sklar's theorem, Spearman-to-Pearson conversion, PSD projection in `src/tvi/copulas.py`), database aggregations, graph queries, TCO unit economics, rationalization scoring, TVR benefit metrics, and v2 capabilities across Phases 1, 2, 3, and 4.

### Executing All Notebooks
To rerun and re-record outputs for all 12 notebooks in-process:
```bash
python scripts/execute_all_notebooks.py
```

### Rebuilding Publication Assets (Blogs & LinkedIn Campaign)
To regenerate and verify the 42 technical guides, 24 business articles, and 66 LinkedIn posts from source builders:
```bash
# Rebuild all 42 technical engineering guides
python scripts/build_all_technical_blogs.py

# Rebuild all 66 LinkedIn campaign posts (24 Business, 42 Technical)
python scripts/generate_linkedin_campaign.py
```

---

## 9. Optional Local LLM Integration (Ollama)

By default, TVI operates in **deterministic rules mode** (`MODE = "rules"`), which requires zero external services or internet connectivity.

If you have [Ollama](https://ollama.com/) running locally:
1. Start Ollama:
   ```bash
   ollama run llama3
   ```
2. Enable in `config.yaml`:
   ```yaml
   llm:
     enabled: true
     provider: "ollama"
     model: "llama3"
     base_url: "http://localhost:11434"
   ```
If Ollama is not active, the system automatically and safely falls back to deterministic rule-based explanations.

---

## 10. Hardware & Memory Footprint

- **Target System:** Tested on standard 16 GB RAM machines.
- **Storage:** Embedded DuckDB database file is < 10 MB.
- **RAM Usage:** In-memory NetworkX graph and analytical DataFrames consume < 250 MB total RAM.
- **Zero Cloud Footprint:** Runs 100% locally with zero cloud dependencies or paid APIs.

---

## 11. Analytical Guardrails & Limitations

1. **Analytical Scenarios vs Guaranteed Savings:** We explicitly state that an application's current spend represents an *avoidable cost scenario* rather than a guaranteed cash saving (accounting for contractual termination penalties and retained fixed infrastructure).
2. **Association vs Causality:** Project outcomes are documented as *associated with* KPI movements, preventing false claims of direct single-factor causation.
3. **Synthetic Enterprise Model:** All corporate entities, vendors, and application names are synthetic and designed for educational and analytical benchmarking.
