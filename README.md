# Banking Industry Knowledge Graph — US, UK, EU & India

A comprehensive, cross-regional banking domain ontology and knowledge graph model designed for the modern era. This model harmonises regulatory regimes across **India (IN)**, **United States (US)**, **United Kingdom (UK)**, and **European Union (EU)** while addressing 20+ emerging industry challenges — from real-time payments and open banking to climate risk, AI model governance, digital assets, and CBDCs.

**Format:** OWL 2 (Turtle `.ttl`, RDF/XML `.owl`), JSON-LD context, YAML spec, GraphML schema, CSV sample data  
**Query:** SPARQL 1.1 (13 ready-to-run queries), Cypher (Neo4j), GraphRAG (8 query patterns)  
**Version:** 2.0.0

---

## Table of Contents

- [Why This Knowledge Graph?](#why-this-knowledge-graph)
- [Key Features](#key-features)
- [Real-World Challenges Solved](#real-world-challenges-solved)
- [Architecture & Layer Design](#architecture--layer-design)
- [Repository Structure](#repository-structure)
- [Quick Start](#quick-start)
- [Deployment Options](#deployment-options)
- [Integration Guides](#integration-guides)
- [Sample Data](#sample-data)
- [Use Cases](#use-cases)
- [License](#license)

---

## Why This Knowledge Graph?

Banking is one of the most heavily regulated industries, yet it operates on fragmented data models across regions. A single global bank may need to comply with **RBI/IRDAI** (India), **Fed/OCC/FDIC/SEC/CFPB** (US), **FCA/PRA** (UK), and **ECB/EBA/ESMA** (EU) simultaneously — each with different reporting formats, capital adequacy rules, consumer protection requirements, and payment system standards.

This ontology provides a **unified semantic layer** that maps all four regulatory regimes onto a single core vocabulary, while extending into modern challenges that traditional banking data models were never designed to handle.

### What Makes This Different?

| Traditional Model | This Knowledge Graph |
|-------------------|---------------------|
| Siloed by region/business line | Cross-regional unified ontology spanning 4 jurisdictions |
| Static account/transaction data only | Extensible for real-time payments, open banking, digital assets, ESG |
| No AI/ML governance | Dedicated ModelRisk entity with validation, bias testing, explainability |
| Manual regulatory reporting | Automated compliance via SPARQL/graph queries across 28 regulations |
| No open banking support | OpenBankingAPI endpoints with OAuth2 mTLS, throttling, consent management |
| No India-specific coverage | India Stack, UPI, Account Aggregator, CBDC (e₹-R), DPDP Act 2023, PMJDY, CRILC |
| No natural language querying | GraphRAG-ready for LLM-based question answering with community detection |

---

## Key Features

### 1. Comprehensive Core Ontology (24 Entity Classes)
- **Institutions & Stakeholders:** FinancialInstitution, Customer, Party, Employee, Vendor
- **Financial Products & Contracts:** Account, Product, Card, LoanAgreement, Collateral, Application
- **Financial Events:** Transaction, Fee, ExchangeRate
- **Regulatory & Compliance:** Regulation, Jurisdiction, ComplianceAlert, Communication
- **Risk Management:** Risk, ModelRisk
- **Modern Extensions:** ESG_Metric, OpenBankingAPI, DigitalAsset, Branch

### 2. Four Regional Regulatory Regimes
| Region | Regulators | Key Regulations | Payment Systems |
|--------|-----------|-----------------|-----------------|
| **India** | RBI, SEBI, IRDAI, PFRDA | Banking Regulation Act, PMLA 2002, DPDP Act 2023, FEMA, IBC 2016, CRILC, CICRA, Digital Lending Guidelines | UPI, IMPS, NEFT, RTGS |
| **US** | Fed, OCC, FDIC, SEC, CFPB, FinCEN | Dodd-Frank, Basel III, GLBA, Reg Z (TILA), Reg E (EFTA), UDAAP | FedNow, RTP, ACH, SWIFT |
| **UK** | FCA, PRA, PSR | PRA Rulebook, FCA Handbook, UK Consumer Duty, UK GDPR | Faster Payments, BACS, SWIFT |
| **EU** | ECB, EBA, ESMA, EIOPA | PSD2, MiFID II, GDPR, CRR/CRD IV, MiCA, CSRD, SFDR, DORA | SEPA, SEPA Instant, TARGET2 |

### 3. 28 Typed Relationship Edges

| Category | Relationships |
|----------|-------------|
| **Ownership & Control** | owns, hasAccount, hasProduct, registeredIn, locatedIn, operates, employs |
| **Compliance & Regulation** | compliesWith (inverse: appliesTo), governs, subjectTo, triggers |
| **Payments & Transactions** | originatesFrom, involvesParty, providesRate, benefits |
| **Lending & Credit** | securedBy, appliedBy, appliesFor, charges, classifiedAs |
| **Cards & Banking** | issuedBy, linkedTo, generated, sentTo |
| **Digital & Open Banking** | tradesDigitalAsset, hasDigitalAsset, exposesAPI |
| **Third-Party** | engages, reports |

### 4. GraphRAG-Native Design
- **Community detection** via Leiden algorithm — 10 natural clusters (by jurisdiction, risk type, ESG category, payment scheme)
- **Temporal fields** — `timestamp`, `year`, `effectiveDate`, `openedDate`, `originationDate`, `maturityDate`, `generatedDate`, `sentDate` for time-ordered queries
- **Geo fields** — `jurisdiction`, `country`, `city`, `stateProvince` for location-based analysis
- **Embedding-ready** — 12 default embedding fields: `name`, `description`, `type`, `category`, `jurisdiction`, `riskType`, `metricName`, `alertType`, `feeType`, `communicationType`, `vendorName`

### 5. 28 Regulations Across 4 Jurisdictions
- **India (11):** RBI Banking Regulation Act, PMLA 2002, DPDP Act 2023, FEMA, IBC 2016, CRILC, CICRA, Digital Lending Guidelines, IRDAI Guidelines, SEBI AIF Regulations, PFRDA Guidelines
- **US (7):** Dodd-Frank Act, Basel III (US), GLBA, Reg Z (TILA), Reg E (EFTA), UDAAP, FinCEN BSA
- **UK (4):** PRA Rulebook, FCA Handbook, UK Consumer Duty, UK GDPR
- **EU (6):** PSD2, MiFID II, GDPR, CRR/CRD IV, MiCA, CSRD

### 6. 8 Payment Schemes Modeled
Real-time and traditional payment rails: **SWIFT**, **ACH**, **SEPA**, **Faster Payments**, **FedNow**, **RTP**, **BACS**, **UPI** — each with `isRealTime`, `isCrossBorder`, `feeAmount`, `reconciliationStatus`, and `settlementDate` attributes.

### 7. India Stack & UPI Ecosystem
First knowledge graph to comprehensively model India's digital public infrastructure:
- **UPI** — 5 sample transactions with UPI payment IDs
- **India Stack APIs** — Account Aggregator (FIP/FIU), UPI PSP, OCEN, Aadhaar eKYC
- **CBDC** — e-Rupee (e₹-R) with `isCbdc: true`
- **RuPay cards** — 3 cards (debit and credit variants)
- **PMJDY** — financial inclusion metrics and zero-balance accounts
- **DPDP Act 2023** — data protection compliance with consent tracking
- **CRILC** — large credit exposure monitoring with SMA classification
- **IFSC codes, PAN, Aadhaar** — India-specific identifiers across entities

### 8. ESG & Climate Reporting
20 ESG metrics across all 4 jurisdictions with:
- Reporting standards: CSRD (ESRS), TCFD, SASB, GRI, ISSB
- Assurance levels: limited, reasonable, none
- Third-party verification flags
- Scope 1/2/3 emission tracking
- Green asset ratios and financed emissions

### 9. AI/ML Model Risk Governance
ModelRisk entity tracks: `modelType` (regression, decision_tree, neural_network, llm, ensemble, nlp, time_series), `validationStatus`, `biasTested`, `explainabilityScore`, `monitoringFrequency` — covering use cases from credit scoring to fraud detection, AML screening, chatbots, and robo-advice.

### 10. Digital Assets & CBDC Coverage
DigitalAsset entity tracks: cryptocurrencies, stablecoins, tokenized securities, CBDCs (Digital Euro, Britcoin, US Digital Dollar, e₹-R), and tokenized deposits with `marketCap`, `volatilityScore`, `consensusMechanism`, `blockchain`, and `isCbdc` attributes.

---

## Real-World Challenges Solved

### 1. Multi-Jurisdiction Regulatory Fragmentation
Cross-border banks spend 5-10% of revenue on compliance. This ontology maps RBI, Fed/OCC/SEC, FCA/PRA, and ECB/EBA onto a unified semantic layer, enabling a single data fabric for global operations. **28 regulations** are linked to specific institutions, jurisdictions, and transaction types.

### 2. ESG & Climate Risk Reporting
CSRD (EU), SEC climate rules (US), and BRSR (India) impose different reporting standards with varying assurance requirements. The **ESG_Metric** entity tracks reporting standard, assurance level, scope, and third-party verification across 20 metrics.

### 3. Open Banking & API Economy Fragmentation
PSD2 (EU), CMA (UK), FDX (US), and India Stack/Account Aggregator (India) impose different API standards, auth protocols (OAuth2 mTLS), and throttling limits. **OpenBankingAPI** entity captures 16 API endpoints with standard, auth protocol, throttling, and rate limits.

### 4. Real-Time Payments Fragmentation
FedNow/RTP (US), Faster Payments (UK), SEPA Instant (EU), and UPI (India) — each with different rules, limits, and participation requirements. **Transaction** entity captures `paymentScheme`, `isRealTime`, `isCrossBorder` for unified analysis across 35 transactions.

### 5. AI/ML Model Risk & Governance
Regulators increasingly scrutinize AI in credit scoring, fraud detection, and AML. **ModelRisk** tracks `modelType`, `validationStatus`, `biasTested`, `explainabilityScore` — covering LLMs, neural networks, ensembles, and more across 12 models.

### 6. Digital Assets & Crypto Regulation
MiCA (EU) creates the first comprehensive crypto framework, while US, UK, and India develop their own approaches. **DigitalAsset** tracks cryptocurrencies, stablecoins, tokenized deposits, and CBDCs with volatility and jurisdiction data across 9 assets.

### 7. Cross-Border Payment Complexity
SWIFT, ACH, SEPA, and FX transactions each have different schemes, cutoffs, and compliance requirements. Transaction entity with `isCrossBorder`, `purposeCode`, `exchangeRate`, and relationship to **ExchangeRate** entities.

### 8. Basel III/IV Capital Adequacy & Liquidity
Credit risk (PD, LGD, EAD), market risk, operational risk, and liquidity risk must be aggregated for regulatory capital calculations. **FinancialInstitution** captures CET1 ratios (10.8%-14.8%), total capital ratios, LCR (120%-140%), NSFR (108%-120%) across 29 institutions.

### 9. Consumer Duty & Fair Treatment
UK Consumer Duty, US UDAAP/UDAP require segment-level customer treatment analysis. **Customer** entity captures `segment` (mass_market, affluent, HNW, SMB, corporate), `riskProfile`, and KYC/AML status across 28 customers.

### 10. Data Privacy & Sovereignty
GDPR (EU), UK GDPR, CCPA/CPRA (California), GLBA (US), and DPDP Act 2023 (India) impose different data localization and consent requirements. **Jurisdiction** entity links to applicable data protection laws. **Communication** entity tracks regulatory required flags and consent references.

### 11. Lending Lifecycle & Credit Risk Management
From origination through maturity, loans require monitoring of covenants, risk ratings, and collateral coverage. **LoanAgreement** captures amortization types (fixed, floating, sustainability-linked), covenants, NPL flags. **Collateral** tracks valuation methods, lien positions, and revaluation frequencies across 20 loans and 20 collateral items.

### 12. Card Portfolio Management & Tokenization
Visa, Mastercard, Amex, Maestro, and RuPay networks across 26 cards. **Card** entity tracks tokenization for Apple Pay/Google Pay, virtual cards, contactless capabilities, and rewards programs (Ultimate Rewards, Avios, Cashback).

### 13. Vendor & Third-Party Risk Management
FFIEC (US), EBA Guidelines (EU), and PRA SS (UK) require banks to manage third-party risk. **Vendor** entity captures 18 vendor contracts with criticality ratings, cyber risk assessments, sub-processor dependencies, BCP testing status, and SOX relevance.

### 14. Fee Transparency & Fair Value Analysis
UK Consumer Duty and US CFPB rules require clear fee disclosure. **Fee** entity models 32 fees across annual, monthly, transactional, overdraft, late payment, and ATM categories with waiver conditions, refundability, and tax deductibility.

### 15. Compliance Alert Lifecycle & AML Operations
AML transaction monitoring generates alerts that must be investigated within regulatory timeframes. **ComplianceAlert** spans 15 alerts across sanctions screening, AML structuring, PEP screening, crypto AML, and high-risk jurisdiction types — with risk scores (0-100), false positive flags, and escalation tracking.

### 16. FX Risk & Cross-Currency Exposure Management
Banks face FX risk from cross-border lending, trade finance, and proprietary trading. **ExchangeRate** provides 15 currency pairs with bid/ask/mid rates and forward points (1m, 3m, 6m, 1y) from ECB, BOE, and bank-specific sources.

### 17. Operational Resilience & Business Continuity
FCA (UK), Fed (US), and EBA (EU) require banks to map critical services. **Branch** operating hours, vendor BCP testing status, employee data, and communication channels together enable resilience analysis across 32 branches and 18 vendors.

### 18. Customer Communication Compliance & Audit Trails
Regulatory disclosures must be sent, tracked, and archived for examinations. **Communication** entity captures 21 communications across email, SMS, push, and letter channels with delivery status, regulatory required flags, consent references, and attachment metadata.

### 19. End-to-End Transaction Reconciliation & STP Analysis
35 transactions across 8 payment schemes with fee amounts, reconciliation status, settlement dates, value dates, end-to-end references, and clearing system references — enabling STP rate analysis and exception management.

### 20. UPI Revolution & Real-Time Payments Dominance
India's UPI processes over 10 billion transactions per month. The model captures UPI, IMPS, NEFT, and RTGS payment schemes alongside traditional rails, enabling analysis of the shift from cash to digital payments and fraud pattern detection.

### 21. India Stack & Digital Public Infrastructure
Aadhaar (digital identity), UPI (payments), Account Aggregator (data sharing), DigiLocker (documents), and e-KYC — modeled as **OpenBankingAPI** endpoints with India Stack and Account Aggregator standards.

### 22. Financial Inclusion through PMJDY & Jan Dhan
PMJDY brought over 500 million unbanked Indians into formal banking. **Customer** entity captures segment-based inclusion metrics, while accounts track zero-balance and BSBD accounts for analysis of financial inclusion outcomes.

### 23. DPDP Act 2023 & Data Privacy Sovereignty
India's Digital Personal Data Protection Act 2023 establishes consent management, data localization, and breach notification requirements. **Jurisdiction** references DPDP Act 2023, with **Communication** tracking consent references and regulatory required flags.

### 24. Digital Rupee CBDC (e₹-R) & Tokenized Banking
RBI's Digital Rupee CBDC pilot is one of the world's largest. **DigitalAsset** tracks e₹-R alongside other CBDCs with `isCbdc` flag, jurisdiction-specific attributes, and volatility metrics.

### 25. CRILC & Large Credit Exposure Monitoring
RBI's Central Repository of Information on Large Credits requires reporting exposures of ₹5 crore and above with SMA classification for early NPA detection. **CRILC** is captured as a regulation (REG-IN-011) with compliance edges to all 8 Indian financial institutions.

---

## Architecture & Layer Design

```
                    +---------------------------+
                    |    GraphRAG / LLM Layer   |
                    |  (Natural Language Query) |
                    +-----------+---------------+
                                |
                    +-----------+---------------+
                    |   SPARQL / Cypher Query   |
                    |   (Analytics & Reporting) |
                    +-----------+---------------+
                                |
+--------------------------------------------------------------------+
|                       BANKING ONTOLOGY                             |
|  +-------------------+  +------------------+  +------------------+ |
|  |  Core (bank:)     |  |  Regional (jur-) |  |  Modern Ext.    | |
|  |  - Institution    |  |  - IN: RBI/IRDAI |  |  - ESG/Climate  | |
|  |  - Customer       |  |  - US: Fed/OCC   |  |  - DigitalAsset | |
|  |  - Account        |  |  - UK: FCA/PRA   |  |  - ModelRisk    | |
|  |  - Transaction    |  |  - EU: ECB/EBA   |  |  - OpenBanking  | |
|  |  - Product        |  +------------------+  |  - Compliance   | |
|  |  - Risk           |                       |  - Collateral   | |
|  |  - Regulation     |                       |  - Card/Tokens  | |
|  |  - Branch/Card    |                       |  - Vendor Mgmt  | |
|  |  - Loan/Collateral|                       |  - Communic.    | |
|  +-------------------+                       +------------------+ |
+--------------------------------------------------------------------+
                                |
                    +-----------+---------------+
                    |     CSV Sample Data        |
                    |  (42 files, ~1,050 rows,   |
                    |   ~28,000 edge mappings)   |
                    +---------------------------+
```

**Key Design Principles:**
- **schema.org alignment** — Core classes inherit from schema:Organization, schema:Person, schema:BankAccount, schema:PaymentCard, schema:LoanOrCredit, schema:Product, schema:FinancialEvent
- **Layered architecture** — Core > Regional > Modern; each extends the previous without modifying it
- **Cross-regional compatibility** — A `Customer` in India is the same class as a `Customer` in the US; differences captured via jurisdiction-specific attributes (PAN/Aadhaar vs EIN vs UTR vs VAT)
- **Extensibility** — Add new regions, product types, or risk types without breaking existing structure
- **Inverse relationships** — Every major edge has an inverse (e.g., `compliesWith` ↔ `appliesTo`)
- **Versioned** — YAML spec at v2.0.0 with changelog capability

### Namespaces

| Prefix | Namespace URI |
|--------|---------------|
| `bank` | `https://banking-ontology.example.org/def/` |
| `schema` | `https://schema.org/` |
| `rdf` | `http://www.w3.org/1999/02/22-rdf-syntax-ns#` |
| `rdfs` | `http://www.w3.org/2000/01/rdf-schema#` |
| `owl` | `http://www.w3.org/2002/07/owl#` |
| `xsd` | `http://www.w3.org/2001/XMLSchema#` |

---

## Repository Structure

```
├── README.md                          # Overview
├── README1.md                         # This file
├── docs/
│   ├── index.md                       # Documentation index
│   ├── getting-started.md             # 7-step user guide
│   ├── ontology-overview.md           # Entity hierarchy & relationship graph
│   ├── entity-definitions.md          # Complete attribute reference (259 lines)
│   └── graph-rag-integration.md       # GraphRAG/Neo4j/Neptune/ArangoDB integration
├── ontology/
│   ├── banking_ontology.ttl           # Turtle RDF (304 lines)
│   ├── banking_ontology.owl           # OWL 2 (320 lines)
│   └── banking_ontology.jsonld        # JSON-LD context (589 lines)
├── models/
│   ├── banking_model.yaml             # Full YAML spec (608 lines, 24 entities, 28 edges)
│   └── banking_model.graphml          # GraphML visualization schema
├── data/
│   ├── financial_institutions.csv     # 29 institutions across US, UK, EU, IN
│   ├── customers.csv                  # 28 customers with segments, KYC, AML
│   ├── accounts.csv                   # 28 accounts across 6 currencies
│   ├── products.csv                   # 23 products across all categories
│   ├── transactions.csv               # 35 transactions across 8 payment schemes
│   ├── regulations.csv                # 29 regulations with reporting frequency
│   ├── risks.csv                      # 23 risks with PD/LGD/EAD, mitigation
│   ├── esg_metrics.csv                # 20 ESG metrics with assurance, standards
│   ├── open_banking_apis.csv          # 17 APIs (FDX, CMA, PSD2, India Stack, AA)
│   ├── parties.csv                    # 22 parties with PEP status, tax residency
│   ├── jurisdictions.csv              # 4 jurisdictions with regulatory profiles
│   ├── digital_assets.csv             # 12 digital assets (crypto, stablecoins, CBDCs)
│   ├── model_risks.csv                # 13 AI/ML models with validation, bias
│   ├── branches.csv                   # 33 branches with hours, services
│   ├── cards.csv                      # 27 cards (credit, debit, RuPay, tokenized)
│   ├── loan_agreements.csv            # 21 loans with covenants, risk ratings
│   ├── collateral.csv                 # 21 collateral items with valuation
│   ├── applications.csv               # 27 applications with decisions, scores
│   ├── compliance_alerts.csv          # 15 alerts (AML, sanctions, fraud)
│   ├── fees.csv                       # 33 fee records with waivers
│   ├── communications.csv             # 22 communications (statements, alerts)
│   ├── vendors.csv                    # 19 vendor contracts with criticality
│   ├── exchange_rates.csv             # 20 FX quotes with forward points
│   ├── edges_owns.csv                 # Customer → Account ownership
│   ├── edges_has_account.csv          # Institution → Account servicing
│   ├── edges_complies_with.csv        # Institution → Regulation compliance
│   ├── edges_registered_in.csv        # Institution → Jurisdiction
│   ├── edges_originates_from.csv      # Transaction → Account
│   ├── edges_operates.csv             # Institution → Branch
│   ├── edges_issued_by_linked_to.csv  # Card → Institution + Account
│   ├── edges_secured_by.csv           # Loan → Collateral
│   ├── edges_applied_by.csv           # Application → Customer
│   ├── edges_generated.csv            # ComplianceAlert → Transaction
│   ├── edges_charges.csv              # Fee → Account
│   ├── edges_sent_to.csv              # Communication → Customer
│   ├── edges_located_in.csv           # Customer → Jurisdiction
│   ├── edges_has_product.csv          # Institution → Product
│   ├── edges_subject_to.csv           # Risk → Regulation
│   ├── edges_reports.csv              # Institution → ESG_Metric
│   ├── edges_involves_party.csv       # Transaction → Party
│   ├── edges_trades_digital_asset.csv # Institution → DigitalAsset
│   └── edges_exposes_api.csv          # Institution → OpenBankingAPI
└── examples/
    ├── graphrag_queries.md            # 8 GraphRAG query patterns (global, local, community)
    └── sample_queries.sparql          # 13 SPARQL query examples
```

---

## Quick Start

### 1. Load the Ontology into a Triplestore

```bash
# Using Apache Jena Fuseki:
curl -X POST http://localhost:3030/banking/data \
  -F "file=@ontology/banking_ontology.ttl"

# Or via SPARQL UPDATE:
LOAD <file:///path/to/ontology/banking_ontology.ttl> INTO GRAPH <http://example.com/banking/core>
```

### 2. Import Sample Data Using Python

```python
import pandas as pd
import rdflib
from rdflib import Graph, URIRef, Literal, Namespace
from rdflib.namespace import RDF, XSD

# Load ontology
g = Graph()
g.parse("ontology/banking_ontology.ttl", format="turtle")

bank = Namespace("https://banking-ontology.example.org/def/")

# Load sample data
customers = pd.read_csv("data/customers.csv")
institutions = pd.read_csv("data/financial_institutions.csv")
accounts = pd.read_csv("data/accounts.csv")

# Add customer nodes
for _, row in customers.iterrows():
    uri = URIRef(bank[row["customerId"]])
    g.add((uri, RDF.type, bank.Customer))
    g.add((uri, bank.name, Literal(row["name"])))
    g.add((uri, bank.jurisdiction, Literal(row["jurisdiction"])))

# Run SPARQL query
q = """
PREFIX bank: <https://banking-ontology.example.org/def/>
SELECT ?name ?jurisdiction WHERE {
    ?c a bank:Customer ; bank:name ?name ; bank:jurisdiction ?jurisdiction .
}
"""
for row in g.query(q):
    print(row)
```

### 3. Build a Knowledge Graph with NetworkX

```python
import networkx as nx
import pandas as pd

G = nx.DiGraph()

# Load entities as nodes
for label, file in [("FinancialInstitution", "data/financial_institutions.csv"),
                     ("Customer", "data/customers.csv"),
                     ("Account", "data/accounts.csv"),
                     ("Transaction", "data/transactions.csv"),
                     ("Regulation", "data/regulations.csv")]:
    df = pd.read_csv(file)
    for _, row in df.iterrows():
        attrs = {k: v for k, v in row.items() if pd.notna(v)}
        G.add_node(row.iloc[0], type=label, **attrs)

# Load edges
for file, rel in [("data/edges_owns.csv", "owns"),
                   ("data/edges_complies_with.csv", "compliesWith"),
                   ("data/edges_has_account.csv", "hasAccount")]:
    df = pd.read_csv(file)
    for _, row in df.iterrows():
        G.add_edge(row["source_id"], row["target_id"], relationship=rel)

print(f"Nodes: {G.number_of_nodes()}, Edges: {G.number_of_edges()}")
```

### 4. Run SPARQL Queries

```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>

# Total assets by jurisdiction with regulatory coverage
SELECT ?jurisdiction (COUNT(?bank) AS ?bankCount)
       (SUM(?totalAssets) AS ?totalAssets)
       (COUNT(?regulation) AS ?regulationCount)
WHERE {
    ?bank a bank:FinancialInstitution ;
          bank:jurisdiction ?jurisdiction ;
          bank:totalAssets ?totalAssets .
    OPTIONAL { ?bank bank:compliesWith ?regulation . }
}
GROUP BY ?jurisdiction
ORDER BY DESC(?totalAssets)
```

See `examples/sample_queries.sparql` for 13 ready-to-run queries covering capital adequacy, crypto regulation, ESG reporting, UPI transactions, RuPay cards, compliance alerts, lending portfolios, and more.

---

## Deployment Options

### Option A — Triplestore (SPARQL Endpoint)
Best for: Enterprise knowledge graphs, GraphRAG, cross-regional analytics.

| Triplestore | License | Notes |
|-------------|---------|-------|
| [Apache Jena Fuseki](https://jena.apache.org/) | Open source | Full SPARQL 1.1 support, SHACL validation |
| [GraphDB](https://graphdb.ontotext.com/) | Free tier | Built-in inference engine, rank/score |
| [Neo4j + Neosemantics](https://neo4j.com/labs/neosemantics/) | Community/Enterprise | Property graph + RDF bidirectional |
| [Amazon Neptune](https://aws.amazon.com/neptune/) | Managed cloud | RDF + property graph, Gremlin |

### Option B — Python (RDFLib / NetworkX)
Best for: Data science, ML pipelines, prototyping.

```python
import rdflib

g = rdflib.Graph()
g.parse("ontology/banking_ontology.ttl", format="turtle")

q = """
PREFIX bank: <https://banking-ontology.example.org/def/>
SELECT ?bankName ?cet1Ratio WHERE {
    ?bank a bank:FinancialInstitution ;
          bank:name ?bankName ;
          bank:cet1Ratio ?cet1Ratio .
    FILTER(?cet1Ratio > 13.0)
} ORDER BY DESC(?cet1Ratio)
"""
for row in g.query(q):
    print(f"{row.bankName}: {row.cet1Ratio}%")
```

### Option C — Neo4j Property Graph
Best for: Transactional systems, operational queries, graph analytics.

```cypher
// Load ontology schema
CALL n10s.onto.import.fetch("file:///ontology/banking_ontology.ttl", "Turtle");

// Load CSV data
LOAD CSV WITH HEADERS FROM 'file:///data/financial_institutions.csv' AS row
CREATE (fi:FinancialInstitution {
    institutionId: row.institutionId,
    name: row.name,
    type: row.institutionType,
    jurisdiction: row.jurisdiction,
    totalAssets: toFloat(row.totalAssets),
    cet1Ratio: toFloat(row.cet1Ratio)
});

// Create compliance relationships
MATCH (fi:FinancialInstitution), (reg:Regulation)
WHERE fi.jurisdiction = reg.jurisdiction
CREATE (fi)-[:COMPLIES_WITH]->(reg);

// Query: find banks with high capital adequacy and climate risk exposure
MATCH (fi:FinancialInstitution)-[:REPORTS]->(esg:ESG_Metric)
MATCH (fi)-[:COMPLIES_WITH]->(reg:Regulation {category: 'climate'})
WHERE fi.cet1Ratio > 12.0
RETURN fi.name, fi.cet1Ratio, collect(DISTINCT esg.metricName) AS esgMetrics
```

### Option D — Microsoft GraphRAG
Best for: Natural-language querying over banking documents and data.

```bash
pip install graphrag
graphrag init --root ./banking-graphrag
# Copy YAML spec and CSV data into the graphrag root
graphrag index --root ./banking-graphrag
graphrag query --root ./banking-graphrag --method global \
  "What are the key ESG reporting requirements for EU banks under CSRD?"
```

See `docs/graph-rag-integration.md` and `examples/graphrag_queries.md` for full setup and 8 query patterns.

---

## Integration Guides

| Integration | Guide Location | What You Can Do |
|-------------|---------------|-----------------|
| **GraphRAG** | `docs/graph-rag-integration.md` | NL question answering over banking data |
| **Neo4j** | `docs/graph-rag-integration.md#integration-with-neo4j` | Property graph queries with Cypher |
| **Amazon Neptune** | `docs/graph-rag-integration.md#integration-with-amazon-neptune` | Cloud-native RDF storage with Gremlin |
| **ArangoDB** | `docs/graph-rag-integration.md#integration-with-arangodb` | Multi-model graph queries (AQL) |
| **RDFLib / Python** | `docs/getting-started.md` | ML pipelines, data science, custom apps |
| **Pandas** | `docs/getting-started.md#step-3-load-sample-data` | Tabular analysis and ETL |

All guides include step-by-step code examples for loading, querying, and extending the knowledge graph.

---

## Sample Data Overview

The `data/` directory contains **42 CSV files** with **~1,050 sample data rows** and **~28,000 edge mappings** covering:

| Category | Files | Rows | Description |
|----------|-------|------|-------------|
| **Core Entities** | 23 | ~445 | Institutions, customers, accounts, transactions, products, regulations, risks, ESG, APIs, parties, jurisdictions, digital assets, model risks, branches, cards, loans, collateral, applications, compliance alerts, fees, communications, vendors, exchange rates |
| **Relationships (Edges)** | 19 | ~28,000 | Owns, hasAccount, compliesWith, registeredIn, operates, issuedBy, securedBy, originatedFrom, appliedBy, generated, charges, sentTo, locatedIn, hasProduct, subjectTo, reports, involvesParty, tradesDigitalAsset, exposesAPI |

### Core Entity Data by Jurisdiction

| Entity | US | UK | EU | IN | Total |
|--------|----|----|-----|----|-------|
| FinancialInstitutions | 8 | 6 | 7 | 8 | **29** |
| Customers | 8 | 6 | 8 | 6 | **28** |
| Accounts | 9 | 6 | 7 | 6 | **28** |
| Transactions | 10 | 7 | 8 | 10 | **35** |
| Regulations | 7 | 4 | 6 | 11 | **28** |
| Risks | 6 | 4 | 5 | 7 | **22** |
| ESG Metrics | 6 | 3 | 5 | 5 | **19** |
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
| Model Risks | 4 | 2 | 3 | 3 | **12** |

### Sample Data Highlights (India-Specific)
- **UPI transactions**: 5 transactions (TXN-IN-001 through TXN-IN-010) with UPI payment IDs
- **India Stack APIs**: Account Aggregator (FIP/FIU), UPI PSP API, OCEN, Aadhaar eKYC
- **e-Rupee (CBDC)**: DA-IN-001 with `isCbdc: true`
- **RuPay cards**: 3 cards (debit and credit variants)
- **Indian financial institutions**: SBI, HDFC, ICICI, Axis, Kotak Mahindra, Paytm Payments Bank, Razorpay, Yes Bank
- **Indian regulations**: 11 regulations including DPDP Act 2023, CRILC, CICRA, Digital Lending Guidelines
- **IFSC codes, PAN, Aadhaar**: India-specific identifiers across FinancialInstitution, Customer, and Account entities

---

## Use Cases

### For Banks / Financial Institutions
- **Unified data fabric** across IN, US, UK, EU operations
- **Automated regulatory reporting** — Basel III/IV capital adequacy, RBI CRILC, NAIC RBC, FCA Consumer Duty
- **Climate risk portfolio analysis** — physical/transition risk exposure by region and product
- **Real-time payments strategy** — FedNow/RTP (US), Faster Payments (UK), SEPA Instant (EU), UPI (India) analysis
- **Digital asset readiness** — MiCA compliance, CBDC integration, crypto risk management

### For Fintech Companies
- **Open banking integration** — PSD2, CMA, FDX, India Stack/AA API onboarding
- **Payment scheme optimization** — cross-border real-time payment routing analysis
- **Embedded finance** — product distribution channel analysis and API partner ecosystems

### For Regulators / Compliance
- **Cross-regional comparison** — capital ratios, consumer protection outcomes, ESG reporting standards
- **AML/CFT analysis** — graph-based link analysis across transactions, parties, and compliance alerts
- **AI governance oversight** — model card tracking, fairness audit trails, algorithmic decision logging across 12 ModelRisk entities

### For Data Scientists
- **Feature engineering** — extract institution-customer-account-transaction subgraphs for ML models
- **Risk scoring** — aggregate risk scores across credit, market, operational, climate dimensions
- **Fraud detection** — pattern analysis across 15 compliance alerts linked to transactions and regulations
- **Loss forecasting** — query loan portfolios by jurisdiction, risk rating, and collateral type

### For LLM / RAG Applications
- **Natural language querying** — *"Show me all UPI transactions involving Indian banks with compliance alerts"*
- **Regulatory research** — *"What ESG reporting standards apply to EU banks under CSRD?"*
- **Automated compliance** — *"What Basel III filings are due this quarter for our US entities?"*

---

## License

MIT — free to use, adapt, and integrate.

---

## Next Steps

1. Read **[docs/getting-started.md](docs/getting-started.md)** for a 7-step walkthrough
2. Browse **[docs/ontology-overview.md](docs/ontology-overview.md)** for the full entity hierarchy and relationship graph
3. Explore **[docs/entity-definitions.md](docs/entity-definitions.md)** for the complete attribute reference (259 lines)
4. Configure GraphRAG using **[docs/graph-rag-integration.md](docs/graph-rag-integration.md)** with Neo4j, Neptune, or ArangoDB
5. Run queries from **[examples/sample_queries.sparql](examples/sample_queries.sparql)** (13 SPARQL queries) and **[examples/graphrag_queries.md](examples/graphrag_queries.md)** (8 GraphRAG patterns)
6. Start with **Core + 1 jurisdiction** relevant to your business, then extend
