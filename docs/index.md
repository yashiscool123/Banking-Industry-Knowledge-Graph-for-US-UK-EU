# Banking Industry Data Model - Documentation Index

Welcome to the **Banking Industry Data Model v2.0** for US, UK, EU, and India.
This expanded ontology features **23 entity types**, **28 relationship types**,
and **2,800+ data rows** across 65 files.

## Quick Links

| Document | Description |
|----------|-------------|
| [Getting Started](getting-started.md) | Step-by-step guide to begin using the model |
| [Ontology Overview](ontology-overview.md) | Detailed entity and relationship definitions |
| [Entity Definitions](entity-definitions.md) | Complete attribute reference for every entity |
| [GraphRAG Integration](graph-rag-integration.md) | How to use this model with knowledge graphs and GraphRAG |

## Repository Structure

```
Banking Industry Model for US UK EU/
├── README.md                           # Overview & challenges
├── ontology/
│   ├── banking_ontology.jsonld          # JSON-LD (23 classes, 28 properties)
│   ├── banking_ontology.ttl             # Turtle RDF
│   └── banking_ontology.owl             # OWL 2 ontology
├── models/
│   ├── banking_model.yaml              # YAML spec with full attribute definitions
│   └── banking_model.graphml           # GraphML visualization schema
├── data/
│   ├── *.csv                           # 23 entity CSV files
│   └── edges_*.csv                     # 19 edge/relationship CSV files
├── docs/                               # Full documentation
└── examples/                           # SPARQL & GraphRAG queries
```

## Entity Inventory (23 types)

| Entity | Description | Rows | Key Attributes |
|--------|-------------|------|----------------|
| FinancialInstitution | Banks, neo-banks, credit unions | 27 | Capital ratios, credit ratings, regulators |
| Customer | Retail, SMB, corporate, institutional | 29 | Credit score, income, segment, KYC/AML |
| Account | Checking, savings, current, ISA, CD | 28 | Balances, averages, interest, overdraft |
| Product | Loans, mortgages, cards, investments | 19 | APR, fees, term, segment targeting |
| Transaction | Payments, wires, UPI, NEFT, RTGS, FX | 33 | Scheme, status, fees, settlement dates |
| Regulation | Dodd-Frank, GDPR, PSD2, CSRD, MiCA, DPDP Act | 21 | Category, jurisdiction, reporting frequency |
| Risk | Credit, market, climate, model, cyber | 19 | PD, LGD, EAD, mitigation strategy |
| ESG_Metric | Scope 1/2/3, green asset ratio | 17 | Standards, assurance, targets |
| OpenBankingAPI | FDX, CMA, PSD2, India Stack, AA endpoints | 14 | Auth protocols, throttling |
| Party | Individuals, organizations | 17 | Roles, PEP status, tax residency |
| Jurisdiction | US, UK, EU, IN regulatory profiles | 4 | Laws, standards, rates |
| ModelRisk | AI/ML model inventory | 11 | Validation, bias, explainability |
| DigitalAsset | Crypto, stablecoins, CBDCs, e₹-R | 13 | Market cap, volatility, supply |
| **Branch** | Physical/digital offices | 30 | Hours, services, employee count |
| **Card** | Credit/debit/prepaid cards | 24 | Networks, limits, tokenization |
| **LoanAgreement** | Loan contracts | 20 | Principal, amortization, covenants |
| **Collateral** | Pledged assets | 20 | Type, value, lien position |
| **Application** | Product applications | 24 | Decision, scores, channel |
| **ComplianceAlert** | AML/sanctions/fraud alerts | 12 | Severity, regulation, false positive |
| **Fee** | Fee schedules and charges | 28 | Type, amount, frequency, waiver |
| **Communication** | Customer communications | 18 | Type, regulatory required, delivery |
| **Vendor** | Third-party providers | 15 | Criticality, cyber risk, contracts |
| **ExchangeRate** | FX rate quotes | 17 | Bid/ask/mid, forward points |

## Relationship Inventory (28 types)

| Relationship | Source | Target | Description |
|---|---|---|---|
| owns | Customer | Account | Customer holds an account |
| hasAccount | FinancialInstitution | Account | Bank services an account |
| compliesWith | FinancialInstitution | Regulation | Bank follows a regulation |
| registeredIn | FinancialInstitution | Jurisdiction | Bank's jurisdiction |
| originatesFrom | Transaction | Account | Transaction source account |
| operates | FinancialInstitution | Branch | Bank operates a branch |
| issuedBy | Card | FinancialInstitution | Card issuer |
| linkedTo | Card | Account | Card linked account |
| securedBy | LoanAgreement | Collateral | Loan collateral |
| appliedBy | Application | Customer | Application submitter |
| generated | ComplianceAlert | Transaction | Alert trigger |
| charges | Fee | Account | Fee applied to account |
| sentTo | Communication | Customer | Communication recipient |
| providesRate | FinancialInstitution | ExchangeRate | FX rate provider |
| engages | FinancialInstitution | Vendor | Vendor relationship |
| and 13 more... | | | |
