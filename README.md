# Banking Industry Knowledge Graph — US, UK, EU & India

A comprehensive, **GraphRAG-ready** knowledge graph ontology and multi-jurisdiction data model for the banking industry covering the **United States**, **United Kingdom**, **European Union**, and **India**. Built with OWL 2, RDF (Turtle/JSON-LD), YAML, and GraphML — backed by ~1,050 sample data rows and ~28,000 relationship mappings across 23 entity types and 28 relationship types.

---

## Table of Contents

1. [Project Analysis](#project-analysis)
2. [Architecture](#architecture)
3. [Technology Stack](#technology-stack)
4. [Key Features of the Knowledge Graph](#key-features-of-the-knowledge-graph)
5. [Real-World Challenges Solved](#real-world-challenges-solved)
6. [Setup & Integration](#setup--integration)
7. [Data Coverage](#data-coverage)
8. [Repository Structure](#repository-structure)
9. [Community Detection](#community-detection)
10. [License & Contributing](#license--contributing)

---

## Project Analysis

### What Is This?

This repository is an **open-source, formal ontology** and **sample dataset** that models the global banking industry as a **knowledge graph**. It defines:

- **23 entity types** (nodes): from FinancialInstitution and Customer to DigitalAsset, ESG_Metric, ModelRisk, and OpenBankingAPI.
- **28 relationship types** (edges): ownership, compliance, registration, transactions, reporting, API exposure, and more.
- **4 regulatory jurisdictions**: US (Fed, OCC, FDIC, SEC, CFPB, FinCEN), UK (PRA, FCA, PSR), EU (ECB, EBA, ESMA), India (RBI, SEBI, IRDAI, PFRDA).
- **GraphRAG-native design**: community detection, temporal/geo fields, and embedding-ready text attributes for LLM-enhanced retrieval.
- **Multiple serializations**: OWL 2, Turtle RDF, JSON-LD, YAML, GraphML, CSV (entities + edges), and SPARQL/Cypher query examples.

### Why a Knowledge Graph for Banking?

Banking is inherently **relational**: loans connect to collateral, transactions to accounts, accounts to customers, customers to jurisdictions, institutions to regulations, risks to compliance alerts. A knowledge graph makes these connections explicit and queryable — enabling questions like *"Which EU regulations apply to cross-border SEPA transactions involving stablecoins?"* that would require multiple JOINs and business logic in a relational database.

### Target Audience

- **Risk & Compliance teams** needing multi-jurisdiction regulatory mapping
- **Data engineers** building GraphRAG pipelines for financial Q&A
- **Ontologists** extending banking domain models
- **Fintech researchers** analyzing open banking, digital assets, or ESG reporting
- **AI/ML engineers** working on graph-enhanced LLM retrieval

---

## Architecture

The model is organized in five layered components:

```
┌─────────────────────────────────────────────────────────┐
│                    Layer 5: Query Examples              │
│    SPARQL (13 queries), Cypher, GraphRAG (8 patterns)   │
├─────────────────────────────────────────────────────────┤
│                    Layer 4: Documentation                 │
│    Getting Started · Ontology Overview · Entity Defs    │
│    GraphRAG Integration Guide                            │
├─────────────────────────────────────────────────────────┤
│                    Layer 3: Sample Data                  │
│    23 Entity CSVs (~1,050 rows)                         │
│    19 Edge CSVs (~28,000 mappings)                      │
├─────────────────────────────────────────────────────────┤
│                    Layer 2: Model Specification          │
│    banking_model.yaml (608 lines — full attribute defs) │
│    banking_model.graphml (visualization schema)         │
├─────────────────────────────────────────────────────────┤
│                    Layer 1: Ontology                     │
│    banking_ontology.owl  (OWL 2 — 320 lines)            │
│    banking_ontology.ttl  (Turtle — 304 lines)            │
│    banking_ontology.jsonld (JSON-LD — 589 lines)        │
└─────────────────────────────────────────────────────────┘
```

### Entity Class Hierarchy

```
schema:Organization          schema:Person
 ├── FinancialInstitution     ├── Customer
 └── Vendor                   ├── Party
                              └── Employee
schema:BankAccount ──→ Account
schema:PaymentCard  ──→ Card
schema:LoanOrCredit ──→ LoanAgreement
schema:Product      ──→ Product
schema:FinancialEvent ──→ Transaction
schema:LocalBusiness  ──→ Branch

Standalone: Risk ──→ ModelRisk
            Regulation | Jurisdiction | ESG_Metric
            OpenBankingAPI | DigitalAsset | Collateral
            Application | ComplianceAlert | Fee
            Communication | ExchangeRate
```

### Relationship Graph (Core)

```
Customer ──[owns]──→ Account
Branch ←──[operates]── FinancialInstitution ──[hasAccount]──→ Account
FinancialInstitution ──[registeredIn]──→ Jurisdiction
FinancialInstitution ──[compliesWith]──→ Regulation
Regulation ──[appliesTo]──→ FinancialInstitution
Regulation ──[governs]──→ Transaction
Regulation ──[triggers]──→ ComplianceAlert
Transaction ──[originatesFrom]──→ Account
Transaction ──[generated]──→ ComplianceAlert
Transaction ──[involvesParty]──→ Party
Risk ──[classifiedAs]──→ Transaction
Risk ──[subjectTo]──→ Regulation
FinancialInstitution ──[reports]──→ ESG_Metric
FinancialInstitution ──[exposesAPI]──→ OpenBankingAPI
FinancialInstitution ──[tradesDigitalAsset]──→ DigitalAsset
FinancialInstitution ──[engages]──→ Vendor
FinancialInstitution ──[providesRate]──→ ExchangeRate
Card ──[issuedBy]──→ FinancialInstitution
Card ──[linkedTo]──→ Account
LoanAgreement ──[securedBy]──→ Collateral
Application ──[appliedBy]──→ Customer
Fee ──[charges]──→ Account
Communication ──[sentTo]──→ Customer
```

---

## Technology Stack

| Technology | Purpose |
|---|---|
| **OWL 2** | Formal ontology definition — class hierarchy, object/inverse properties, restrictions |
| **RDF/Turtle** | Human-readable RDF serialization, ideal for version control |
| **JSON-LD** | JSON-based linked data — best for web APIs and JavaScript toolchains |
| **YAML** | Human-readable model spec with all 23 entities, attributes, types, enums, examples |
| **GraphML** | XML-based graph visualization — import into yEd, Gephi, Cytoscape |
| **CSV** | Sample data — 23 entity tables + 19 edge tables in `data/` |
| **SPARQL** | W3C-standard query language for RDF triplestores |
| **Cypher** | Neo4j graph query language |
| **GraphRAG** | Microsoft's Graph RAG pattern — community detection + LLM retrieval |
| **schema.org** | Base class inheritance for web interoperability |

---

## Key Features of the Knowledge Graph

### 1. Multi-Jurisdiction by Design
Every entity carries a `jurisdiction` field (US, UK, EU, IN), enabling queries that slice across regulatory regimes. The same ontology models Dodd-Frank, PSD2, UK Consumer Duty, and India's DPDP Act 2023 within a single graph.

### 2. 28 Explicit Relationship Types
Relationships are labeled, directional, and typed — not generic edges. `compliesWith` has an inverse `appliesTo`; `owns`, `hasAccount`, `operates`, `issuedBy`, `securedBy`, `generated`, and `tradesDigitalAsset` each carry domain-specific semantics.

### 3. GraphRAG-Native Design
- **Community detection** via Leiden algorithm — natural clusters by jurisdiction, risk type, ESG category, and payment scheme
- **Temporal fields** — `effectiveDate`, `maturityDate`, `onboardingDate`, `timestamp` for time-ordered queries
- **Geo fields** — `jurisdiction`, `country` for location-based analysis
- **Embedding-ready** — `name`, `description`, `category`, `metricName` fields ready for vector embeddings

### 4. 23 Specialized Entity Types
| Domain | Entities |
|---|---|
| Core Banking | FinancialInstitution, Customer, Account, Branch, Card, Party, Employee |
| Payments | Transaction, ExchangeRate |
| Lending | LoanAgreement, Collateral, Application, Fee |
| Regulatory | Regulation, Jurisdiction, ComplianceAlert, Communication |
| Risk | Risk, ModelRisk |
| ESG | ESG_Metric |
| Open Banking | OpenBankingAPI |
| Digital Assets | DigitalAsset |
| Procurement | Vendor |

### 5. Regulatory Depth (28 Regulations)
Covers the full regulatory landscape:
- **US**: Dodd-Frank, Basel III, GLBA, Reg Z (TILA), Reg E (EFTA), UDAAP, MSRB, FinCEN BSA
- **UK**: PRA Rulebook, FCA Handbook, UK Consumer Duty, UK GDPR
- **EU**: PSD2, MiFID II, GDPR, CRR/CRD IV, MiCA, CSRD, SFDR, EBA Guidelines, CSDR
- **India**: RBI Banking Regulation Act, PMLA 2002, DPDP Act 2023, FEMA, IBC 2016, CRILC, CICRA, Digital Lending Guidelines, IRDAI Guidelines, SEBI AIF Regulations, PFRDA Guidelines

### 6. ESG & Climate Reporting
19 ESG metrics across all 4 jurisdictions with:
- Reporting standards: CSRD (ESRS), TCFD, SASB, GRI, BRSR
- Assurance levels: limited, reasonable, none
- Third-party verification flags
- Scope 1/2/3 emission tracking
- Green asset ratios and financed emissions

### 7. Real-Time Payments Coverage
35 transactions across 8 payment schemes: SWIFT, ACH, SEPA, Faster Payments, FedNow, RTP, BACS, UPI — each with `isRealTime`, `isCrossBorder`, `feeAmount`, `reconciliationStatus`, and `settlementDate`.

### 8. India Stack & UPI Ecosystem
First knowledge graph to comprehensively model India's digital public infrastructure:
- UPI (Unified Payments Interface) — 5 sample transactions
- India Stack: Account Aggregator (FIP/FIU), UPI PSP, OCEN, Aadhaar eKYC
- CBDC: e-Rupee (e₹-R) tracked with `isCbdc: true`
- RuPay cards (debit and credit variants)
- PMJDY financial inclusion metrics
- DPDP Act 2023 data protection compliance
- CRILC large credit exposure reporting
- IFSC codes, PAN, Aadhaar identifiers

### 9. End-to-End Lending Lifecycle
From application through collateral, origination, servicing, and impairment:
- LoanAgreement: amortization types (fixed, floating, sustainability-linked), covenants, NPL flags, risk ratings
- Collateral: valuation methods (appraisal, automated, IER), lien positions, revaluation frequency
- Application: credit scores, automated decision flags, approval amounts

### 10. Compliance Alert Lifecycle
15 compliance alerts with: risk scores (0-100), false positive flags, escalation tracking, and direct links to specific regulations and transactions — enabling AML operations analysis.

---

## Real-World Challenges Solved

### 🏛️ Regulatory Fragmentation (Challenges 1, 10, 24)
**Problem**: A bank operating across 4 jurisdictions must comply with 28+ distinct regulatory frameworks with conflicting requirements (Dodd-Frank vs. PSD2 vs. GDPR vs. DPDP Act). Compliance teams manually track which rules apply where.

**Solution**: The graph maps every regulation to its jurisdiction, governing institutions, affected transactions, and triggered compliance alerts. A single SPARQL/Cypher query answers: *"Which regulations apply to this cross-border payment?"*

### 🌍 ESG & Climate Risk Reporting (Challenge 2)
**Problem**: CSRD (EU), SEC climate rules (US), and BRSR (India) impose different reporting standards with varying assurance requirements. Banks must aggregate Scope 1/2/3 emissions, green asset ratios, and financed emissions.

**Solution**: The ESG_Metric entity tracks reporting standard, assurance level, scope, and third-party verification. Institutions `reports` metrics, enabling cross-jurisdiction ESG dashboards.

### 🔌 Open Banking & API Economy (Challenge 3)
**Problem**: PSD2 (EU), CMA (UK), FDX (US), and India Stack/AA impose different API standards, auth protocols, and throttling limits.

**Solution**: OpenBankingAPI captures standard, auth protocol (OAuth2 mTLS), throttling, and rate limits per jurisdiction. `exposesAPI` edges link institutions to their APIs.

### ⚡ Real-Time Payments Fragmentation (Challenges 4, 21)
**Problem**: FedNow/RTP (US), Faster Payments (UK), SEPA Instant (EU), and UPI (India) — each with different rules, limits, and participation.

**Solution**: Transaction entity captures `paymentScheme`, `isRealTime`, `isCrossBorder`, enabling unified payment rail analysis.

### 🤖 AI/ML Model Risk Governance (Challenge 5)
**Problem**: Regulators scrutinize AI in credit scoring, fraud detection, AML. Banks need to track model validation, bias testing, explainability.

**Solution**: ModelRisk subclass tracks `modelType` (LLM, neural network, ensemble), `validationStatus`, `biasTested`, `explainabilityScore`.

### 💰 Digital Assets & Crypto Regulation (Challenge 6)
**Problem**: MiCA (EU) creates the first comprehensive crypto framework. US, UK, and India are developing approaches. Banks need to track crypto, stablecoins, and CBDCs.

**Solution**: DigitalAsset tracks `blockchain`, `isCbdc`, `marketCap`, `volatility`, `consensusMechanism`. Includes e-Rupee, Digital Euro, Britcoin, US Digital Dollar.

### 🔄 Cross-Border Payment Complexity (Challenge 7)
**Problem**: SWIFT, ACH, SEPA, and FX have different schemes, cutoffs, compliance requirements.

**Solution**: Transaction with `isCrossBorder`, `purposeCode`, `exchangeRate`, and relationship to `ExchangeRate` entities.

### 📊 Basel III/IV Capital Adequacy (Challenges 8, 20)
**Problem**: Credit, market, operational, and liquidity risk aggregation for capital calculations.

**Solution**: FinancialInstitution captures CET1, total capital, leverage ratios, LCR, NSFR. Risk entity captures PD, LGD, EAD, risk weights.

### 👥 Consumer Duty & Fair Treatment (Challenges 9, 17)
**Problem**: UK Consumer Duty, US UDAAP require segment-level customer treatment analysis.

**Solution**: Customer entity with `segment`, `riskProfile`, KYC/AML status. Communication entity tracks regulatory required disclosures.

### 🏦 Lending Lifecycle & Credit Risk (Challenge 11)
**Problem**: Loans require covenant monitoring, risk rating, collateral tracking, impairment assessment.

**Solution**: End-to-end LoanAgreement → Collateral → Application → Fee lifecycle with credit risk attributes.

### 💳 Card Portfolio & Tokenization (Challenge 12)
**Problem**: Migration to digital wallets (Apple Pay, Google Pay) requires tokenization tracking.

**Solution**: Card entity with `isTokenized`, `isVirtual`, `digitalWallet`, `rewardsProgram`.

### 🏭 Vendor & Third-Party Risk (Challenge 13)
**Problem**: FFIEC, EBA, PRA require systematic third-party risk management.

**Solution**: Vendor entity with `criticality`, `cyberRiskRating`, `subProcessors`, `bcpTested`, `soxRelevant`.

### 💵 Fee Transparency & Fair Value (Challenge 14)
**Problem**: CFPB (US) and Consumer Duty (UK) require fee disclosure and fair value assessment.

**Solution**: Fee entity with `feeType`, `waiverConditions`, `isRegulatoryRequired`, `refundable`, `taxDeductible`.

### 🚨 AML Compliance Alerts (Challenge 15)
**Problem**: Transaction monitoring generates alerts requiring investigation within regulatory timeframes.

**Solution**: ComplianceAlert with `riskScore`, `isFalsePositive`, `escalationStatus`, linked to transaction and regulation.

### 💱 FX Risk & Cross-Currency Exposure (Challenge 16)
**Problem**: Cross-border lending and trading create FX exposure requiring VaR and hedging.

**Solution**: ExchangeRate with `bid`/`ask`/`mid`, forward points (1m, 3m, 6m, 1y) from ECB, BOE, bank sources.

### 🛡️ Operational Resilience (Challenge 17)
**Problem**: FCA, Fed, EBA require business service mapping and resilience testing.

**Solution**: Branch hours, vendor BCP testing, employee data enable single-point-of-failure analysis.

### 📬 Communication Compliance (Challenge 18)
**Problem**: Regulatory disclosures must be sent, tracked, archived for exams.

**Solution**: Communication entity with `channel`, `deliveryStatus`, `isRegulatoryRequired`, `consentRef`.

### 🔍 Transaction Reconciliation & STP (Challenge 19)
**Problem**: Exception management and straight-through processing rate analysis.

**Solution**: Transaction with `reconciliationStatus`, `settlementDate`, `valueDate`, `endToEndRef`, `clearingSystemRef`.

### 📱 UPI & India Stack (Challenges 21, 22)
**Problem**: India's 10B+ monthly UPI transactions and Account Aggregator framework are the world's largest open banking ecosystem.

**Solution**: Comprehensive India modeling — UPI, IMPS, NEFT, RTGS, Account Aggregator (FIP/FIU APIs), OCEN, Aadhaar eKYC.

### 👨‍👩‍👧‍👦 Financial Inclusion — PMJDY (Challenge 23)
**Problem**: 500M+ Indians brought into formal banking via PMJDY. Need to track inclusion outcomes and DBT.

**Solution**: Zero-balance accounts, BSBD accounts, segment-based inclusion metrics.

### 🔐 DPDP Act 2023 (Challenge 24)
**Problem**: India's new data protection law imposes consent management, data localization, breach notification.

**Solution**: Jurisdiction references DPDP Act. Communication tracks consent references and regulatory flags.

### 🛜 Digital Rupee CBDC (Challenge 25)
**Problem**: RBI's e₹-R CBDC pilot is one of the world's largest — tracking wholesale and retail.

**Solution**: DigitalAsset with `isCbdc`, jurisdiction-specific attributes, volatility metrics.

### 📋 CRILC & Credit Monitoring (Challenge 26)
**Problem**: RBI requires reporting of exposures ≥₹5 crore with SMA classification for early NPA detection.

**Solution**: CRILC regulation (REG-IN-011) with compliance edges to all 8 Indian institutions and a dedicated risk entry.

---

## Setup & Integration

### Prerequisites

- **Python 3.8+** — for CSV processing, RDF parsing, and GraphRAG
- **Git** — for cloning
- Optional: **Neo4j** (local or cloud), **RDF triplestore** (Apache Jena, Stardog), or **Amazon Neptune**

### Quick Start

```bash
# Clone and navigate
$ git clone <repo-url>
$ cd "Banking Industry Model for US UK EU"

# Explore the structure
$ ls -la
```

### Integration Paths

Choose your integration path based on your stack:

#### A. Python / Pandas (Data Analysis)

```python
import pandas as pd

# Load all entity CSVs
customers = pd.read_csv('data/customers.csv')
accounts = pd.read_csv('data/accounts.csv')
transactions = pd.read_csv('data/transactions.csv')
regulations = pd.read_csv('data/regulations.csv')

# Load edge relationships
owns = pd.read_csv('data/edges_owns.csv')
complies_with = pd.read_csv('data/edges_complies_with.csv')

# Query: all US customers with high-risk profiles
high_risk_us = customers[
    (customers['jurisdiction'] == 'US') &
    (customers['riskProfile'] == 'high')
]
```

#### B. NetworkX (Graph Analysis)

```python
import networkx as nx
import pandas as pd

G = nx.DiGraph()

# Load entities as nodes
institutions = pd.read_csv('data/financial_institutions.csv')
for _, row in institutions.iterrows():
    G.add_node(row['institutionId'],
               type='FinancialInstitution',
               name=row['name'],
               jurisdiction=row['jurisdiction'])

# Load edges
for _, row in pd.read_csv('data/edges_complies_with.csv').iterrows():
    G.add_edge(row['source_id'], row['target_id'],
               relationship='compliesWith')

# Analyze
print(f"Nodes: {G.number_of_nodes()}, Edges: {G.number_of_edges()}")
```

#### C. Microsoft GraphRAG (LLM-Enhanced Retrieval)

```bash
pip install graphrag
```

Create `settings.yaml`:

```yaml
encoding_model: claude-3-haiku-20240307
root_dir: ./banking_graphrag
node_types:
  - name: FinancialInstitution
    key_field: institutionId
    label_field: name
    attributes:
      - name: jurisdiction
        type: string
      - name: totalAssets
        type: float
  - name: Customer
    key_field: customerId
    label_field: name
    attributes:
      - name: jurisdiction
        type: string
      - name: segment
        type: string
edge_types:
  - name: compliesWith
    source: FinancialInstitution
    target: Regulation
  - name: owns
    source: Customer
    target: Account
```

```bash
graphrag index --config settings.yaml
```

```python
from graphrag import GraphRAG
rag = GraphRAG("./banking_graphrag")
result = rag.search("Which EU banks report under CSRD and what are their green asset ratios?")
```

#### D. Neo4j (Graph Database)

Load entities:

```cypher
LOAD CSV WITH HEADERS FROM 'file:///data/financial_institutions.csv' AS row
CREATE (fi:FinancialInstitution {
  institutionId: row.institutionId,
  name: row.name,
  type: row.institutionType,
  jurisdiction: row.jurisdiction,
  totalAssets: toFloat(row.totalAssets)
});
```

Load relationships:

```cypher
MATCH (fi:FinancialInstitution), (reg:Regulation)
WHERE fi.jurisdiction = reg.jurisdiction
CREATE (fi)-[:COMPLIES_WITH]->(reg);
```

Query:

```cypher
// Cross-jurisdiction ESG + compliance analysis
MATCH (fi:FinancialInstitution)-[:REPORTS]->(esg:ESG_Metric)
MATCH (fi)-[:COMPLIES_WITH]->(reg:Regulation)
WHERE reg.category = 'esg'
RETURN fi.name, fi.jurisdiction,
       count(DISTINCT esg) as esgMetrics,
       count(DISTINCT reg) as esgRegulations
ORDER BY esgMetrics DESC;
```

#### E. RDF Triplestore (SPARQL)

```bash
# Load the ontology
$ arq --data ontology/banking_ontology.ttl --query examples/sample_queries.sparql
```

Example SPARQL query:

```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>
SELECT ?bankName ?regulationName
WHERE {
  ?bank a bank:FinancialInstitution ;
        bank:name ?bankName ;
        bank:compliesWith ?regulation .
  ?regulation a bank:Regulation ;
              bank:name ?regulationName ;
              bank:category "climate" .
}
```

#### F. Amazon Neptune (Gremlin)

```groovy
g.V().hasLabel('FinancialInstitution')
  .has('totalAssets', gt(1000.0))
  .out('registeredIn')
  .has('code', 'US')
  .in('appliesTo')
  .values('name')
```

#### G. ArangoDB (AQL)

```javascript
db._query(`
  FOR fi IN FinancialInstitution
    FILTER fi.jurisdiction == @jurisdiction
    FOR reg IN 1..1 OUTBOUND fi compliesWith
      FOR risk IN 1..1 INBOUND reg subjectTo
        RETURN { bank: fi.name, regulation: reg.name, risk: risk.description }
`, { jurisdiction: 'EU' });
```

### Full End-to-End Pipeline Example

```python
"""Complete pipeline: CSV → Graph → GraphRAG → Query"""
import pandas as pd
import networkx as nx
from graphrag import GraphRAG

# 1. Load data
institutions = pd.read_csv('data/financial_institutions.csv')
customers = pd.read_csv('data/customers.csv')
accounts = pd.read_csv('data/accounts.csv')
transactions = pd.read_csv('data/transactions.csv')
regulations = pd.read_csv('data/regulations.csv')
esg = pd.read_csv('data/esg_metrics.csv')
risks = pd.read_csv('data/risks.csv')
edges_owns = pd.read_csv('data/edges_owns.csv')
edges_complies = pd.read_csv('data/edges_complies_with.csv')
edges_reports = pd.read_csv('data/edges_reports.csv')

# 2. Build graph
G = nx.DiGraph()
for label, df in [('FinancialInstitution', institutions), ('Customer', customers),
                   ('Account', accounts), ('Transaction', transactions),
                   ('Regulation', regulations), ('ESG_Metric', esg),
                   ('Risk', risks)]:
    for _, row in df.iterrows():
        attrs = {k: v for k, v in row.items() if pd.notna(v)}
        G.add_node(row.iloc[0], **{'type': label, **attrs})

for src, tgt, rel in [(r['source_id'], r['target_id'], 'owns')
                       for _, r in edges_owns.iterrows()]:
    G.add_edge(src, tgt, relationship=rel)
for src, tgt, rel in [(r['source_id'], r['target_id'], 'compliesWith')
                       for _, r in edges_complies.iterrows()]:
    G.add_edge(src, tgt, relationship=rel)
for src, tgt, rel in [(r['source_id'], r['target_id'], 'reports')
                       for _, r in edges_reports.iterrows()]:
    G.add_edge(src, tgt, relationship=rel)

print(f"Graph built: {G.number_of_nodes()} nodes, {G.number_of_edges()} edges")
```

---

## Data Coverage

| Entity | US | UK | EU | IN | Total |
|---|---|---|---|---|---|
| FinancialInstitutions | 8 | 6 | 7 | 8 | **29** |
| Customers | 8 | 6 | 8 | 6 | **28** |
| Accounts | 9 | 6 | 7 | 6 | **28** |
| Transactions | 10 | 7 | 8 | 10 | **35** |
| Regulations | 7 | 4 | 6 | 11 | **28** |
| Risks | 6 | 4 | 5 | 7 | **22** |
| ESG Metrics | 6 | 3 | 5 | 5 | **19** |
| Open Banking APIs | 3 | 3 | 4 | 6 | **16** |
| Branches | 10 | 6 | 8 | 8 | **32** |
| Cards | 8 | 5 | 6 | 7 | **26** |
| Loan Agreements | 6 | 4 | 6 | 4 | **20** |
| Collateral | 6 | 4 | 6 | 4 | **20** |
| Applications | 8 | 5 | 6 | 7 | **26** |
| Fees | 10 | 6 | 7 | 9 | **32** |
| Communications | 6 | 4 | 5 | 6 | **21** |
| Vendors | 5 | 3 | 4 | 6 | **18** |
| Exchange Rates | 2 | 2 | 6 | 5 | **15** |
| Digital Assets | 5 | 1 | 2 | 1 | **9** |
| Parties | 5 | 4 | 5 | 7 | **21** |
| Jurisdictions | 1 | 1 | 1 | 1 | **4** |
| Model Risks | 4 | 2 | 3 | 3 | **12** |
| **Entity Rows** | **128** | **82** | **109** | **126** | **~445** |
| **Edge Mappings** | | | | | **~28,000** |

---

## Repository Structure

```
Banking Industry Model for US UK EU/
├── README.md                           # This file
├── docs/
│   ├── index.md                        # Documentation index
│   ├── getting-started.md              # Step-by-step guide
│   ├── ontology-overview.md            # Entity & relationship overview
│   ├── entity-definitions.md           # Complete attribute reference
│   └── graph-rag-integration.md        # GraphRAG, Neo4j, Neptune guides
├── ontology/
│   ├── banking_ontology.jsonld         # JSON-LD (589 lines)
│   ├── banking_ontology.ttl            # Turtle RDF (304 lines)
│   └── banking_ontology.owl            # OWL 2 (320 lines)
├── models/
│   ├── banking_model.yaml              # Full YAML spec (608 lines)
│   └── banking_model.graphml           # GraphML visualization (201 lines)
├── data/
│   ├── financial_institutions.csv      # 29 institutions
│   ├── customers.csv                   # 28 customers
│   ├── accounts.csv                    # 28 accounts
│   ├── products.csv                    # 23 products
│   ├── transactions.csv                # 35 transactions
│   ├── regulations.csv                 # 29 regulations
│   ├── risks.csv                       # 23 risks
│   ├── esg_metrics.csv                 # 20 ESG metrics
│   ├── open_banking_apis.csv           # 17 APIs
│   ├── parties.csv                     # 22 parties
│   ├── jurisdictions.csv               # 4 jurisdictions
│   ├── digital_assets.csv              # 12 digital assets
│   ├── model_risks.csv                 # 13 AI/ML models
│   ├── branches.csv                    # 33 branches
│   ├── cards.csv                       # 27 cards
│   ├── loan_agreements.csv             # 21 loans
│   ├── collateral.csv                  # 21 collateral items
│   ├── applications.csv                # 27 applications
│   ├── compliance_alerts.csv           # 15 alerts
│   ├── fees.csv                        # 33 fees
│   ├── communications.csv              # 22 communications
│   ├── vendors.csv                     # 19 vendors
│   ├── exchange_rates.csv              # 20 FX rates
│   └── edges_*.csv                     # 19 edge/relationship tables
└── examples/
    ├── graphrag_queries.md             # 8 GraphRAG query patterns
    └── sample_queries.sparql           # 13 SPARQL query examples
```

---

## Community Detection

The graph naturally forms communities for GraphRAG analysis:

| Community | Members | Description |
|---|---|---|
| **US Banking System** | US institutions, customers, US regulations, FedNow | US financial ecosystem |
| **UK Banking System** | UK institutions, UK customers, FCA/PRA regulation, Faster Payments | UK financial ecosystem |
| **EU Banking System** | EU institutions, EU customers, ECB/EBA regulations, SEPA | EU financial ecosystem |
| **India Banking System** | Indian institutions, Indian customers, RBI regulations, UPI | Indian financial ecosystem |
| **Climate Risk** | ESG metrics, climate risks, green products, CSRD regulation | Cross-jurisdiction climate |
| **Digital Assets & Crypto** | Crypto, stablecoins, CBDCs, MiCA regulation | Digital finance ecosystem |
| **Model Risk / AI Governance** | ModelRisk entities, bias testing, explainability | AI governance cluster |
| **Open Banking / API Economy** | OpenBankingAPIs, PSD2/CMA/FDX/AA regulations | API economy domain |
| **Lending & Credit Risk** | LoanAgreements, Collateral, CreditRisk, Applications | Credit lifecycle |
| **AML & Compliance** | ComplianceAlerts, high-risk transactions, sanctions regs | Financial crime |

---

## Sample GraphRAG Queries

```python
# Global: What are the key ESG reporting requirements for EU banks under CSRD?
rag.search("Compare ESG reporting standards (CSRD, TCFD, SASB, GRI, BRSR) across US, UK, EU, and India jurisdictions")

# Local: What climate risks affect JPMorgan Chase's mortgage portfolio?
rag.search("Find climate risks linked to JPMorgan Chase's loan agreements in the US")

# Community: How do Basel III capital requirements differ across jurisdictions?
rag.search("Compare CET1 ratios, LCR, and NSFR for banks in US vs UK vs EU vs India")

# Cross-entity: Which banks have AI/ML models in production? Have they been bias-tested?
rag.search("List all ModelRisk entities with their validation status and bias testing results by jurisdiction")

# Temporal: How has the regulatory landscape for digital assets evolved since 2020?
rag.search("Find all DigitalAsset-related regulations introduced since 2020 across all jurisdictions")
```

See [examples/graphrag_queries.md](examples/graphrag_queries.md) and [examples/sample_queries.sparql](examples/sample_queries.sparql) for the full set.

---

## License

MIT — free to use, modify, and distribute.

## Contributing

Contributions welcome! Areas for extension:

- Additional jurisdictions (Japan, Australia, Brazil, Singapore, Canada)
- More sample data volume (larger transaction sets, more customers)
- Additional entity types (derivatives, insurance policies, trade finance)
- Integration with real GraphRAG pipelines
- Neo4j APOC/GDS procedures for graph analytics
- Additional SPARQL/Cypher/Gremlin query examples

Please open an issue or pull request.
