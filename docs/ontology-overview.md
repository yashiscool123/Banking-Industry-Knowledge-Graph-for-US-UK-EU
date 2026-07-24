# Ontology Overview

## Conceptual Model v2.0

The Banking Industry Ontology defines **23 entity types** (nodes) and **28 relationship types**
(edges) organized around the key domains of modern banking. All entity types inherit from
schema.org base types where applicable.

### Entity Hierarchy

```
schema:Organization
  ├── FinancialInstitution
  └── Vendor

schema:Person
  ├── Customer
  ├── Party
  └── Employee

schema:LocalBusiness
  └── Branch

schema:BankAccount
  └── Account

schema:PaymentCard
  └── Card

schema:LoanOrCredit
  └── LoanAgreement

schema:Product
  └── Product

schema:FinancialEvent
  └── Transaction

Risk (standalone)
  └── ModelRisk

Regulation (standalone)
Jurisdiction (standalone)
ESG_Metric (standalone)
OpenBankingAPI (standalone)
DigitalAsset (standalone)
Collateral (standalone)
Application (standalone)
ComplianceAlert (standalone)
Fee (standalone)
Communication (standalone)
ExchangeRate (standalone)
```

## Domain Coverage

| Domain | Entities | Key Relationships |
|---|---|---|
| **Core Banking** | FinancialInstitution, Customer, Account, Party, Branch, Card | owns, hasAccount, registeredIn, operatedBy, issuedBy |
| **Lending** | Product, LoanAgreement, Collateral, Application, Fee | securedBy, appliedBy, appliesFor, charges |
| **Payments** | Transaction, ExchangeRate | originatesFrom, involvesParty, providesRate |
| **Regulatory Compliance** | Regulation, Jurisdiction, ComplianceAlert, Communication | compliesWith, appliesTo, sentTo, generated, triggers |
| **Risk Management** | Risk, ModelRisk | subjectTo, classifiedAs |
| **ESG & Sustainability** | ESG_Metric | reports |
| **Open Banking** | OpenBankingAPI | exposesAPI |
| **India Stack** | OpenBankingAPI (AA, UPI) | exposesAPI |
| **Digital Assets** | DigitalAsset | tradesDigitalAsset, hasDigitalAsset |
| **Third Party** | Vendor, Employee | engages, employs |

## Complete Relationship Graph

```
Customer --[owns]--> Account
Branch <--[operates]-- FinancialInstitution --[hasAccount]--> Account
FinancialInstitution --[registeredIn]--> Jurisdiction
Customer --[locatedIn]--> Jurisdiction
FinancialInstitution --[hasProduct]--> Product
FinancialInstitution --[compliesWith]--> Regulation
Regulation --[appliesTo]--> FinancialInstitution
Regulation --[governs]--> Transaction
Regulation --[triggers]--> ComplianceAlert
Transaction --[originatesFrom]--> Account
Transaction --[generated]--> ComplianceAlert
Transaction --[involvesParty]--> Party
Risk --[classifiedAs]--> Transaction
Risk --[subjectTo]--> Regulation
FinancialInstitution --[reports]--> ESG_Metric
FinancialInstitution --[exposesAPI]--> OpenBankingAPI
FinancialInstitution --[tradesDigitalAsset]--> DigitalAsset
Customer --[hasDigitalAsset]--> DigitalAsset
Customer --[sentTo]--> Communication
FinancialInstitution --[engages]--> Vendor
FinancialInstitution --[providesRate]--> ExchangeRate
FinancialInstitution --[employs]--> Employee
Card --[issuedBy]--> FinancialInstitution
Card --[linkedTo]--> Account
LoanAgreement --[securedBy]--> Collateral
Application --[appliedBy]--> Customer
Application --[appliesFor]--> Product
Fee --[charges]--> Account
```

## Sample Data Volume

| Jurisdiction | Banks | Customers | Accounts | Transactions | Branches | Cards | Loans | Applications | Fees |
|---|---|---|---|---|---|---|---|---|---|---|
| US | 7 | 8 | 9 | 10 | 10 | 8 | 6 | 8 | 10 |
| UK | 6 | 6 | 6 | 7 | 6 | 5 | 4 | 5 | 6 |
| EU | 8 | 8 | 7 | 8 | 8 | 6 | 6 | 6 | 7 |
| IN | 8 | 6 | 6 | 10 | 8 | 7 | 4 | 7 | 9 |
| **Total** | **29** | **28** | **28** | **35** | **32** | **26** | **20** | **26** | **32** |
