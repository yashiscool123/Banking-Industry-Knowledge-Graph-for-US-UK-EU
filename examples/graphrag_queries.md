# GraphRAG Query Examples

These examples demonstrate how to query the Banking Industry Knowledge Graph
using GraphRAG, SPARQL, and Cypher.

## Example 1: Cross-Jurisdiction Regulatory Comparison

### GraphRAG Query
```python
result = rag.search("""
  Compare capital adequacy regulations (Basel III) across US, UK, and EU.
  Which banks in each jurisdiction are affected? What are the implementation
  timelines and capital surcharges?
""")
```

### SPARQL
```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>

SELECT ?jurisdiction ?regulationName ?yearEffective ?bankName
WHERE {
  ?regulation a bank:Regulation ;
    bank:name ?regulationName ;
    bank:jurisdiction ?jurisdiction ;
    bank:yearEffective ?yearEffective ;
    bank:category ?category .
  FILTER(CONTAINS(?regulationName, "Basel") || CONTAINS(?regulationName, "CRR"))
  ?bank a bank:FinancialInstitution ;
    bank:compliesWith ?regulation ;
    bank:name ?bankName .
}
ORDER BY ?jurisdiction
```

## Example 2: Climate Risk Exposure Analysis

### GraphRAG Query
```python
result = rag.search("""
  Which banks in the EU have reported climate risks under CSRD?
  What are their financed emissions (Scope 3) and green asset ratios?
  What physical climate risks affect their mortgage portfolios?
""")
```

### Cypher (Neo4j)
```cypher
MATCH (fi:FinancialInstitution {jurisdiction: 'EU'})-[:REPORTS]->(esg:ESG_Metric)
WHERE esg.category = 'environmental'
MATCH (fi)-[:COMPLIES_WITH]->(reg:Regulation {category: 'climate'})
MATCH (risk:Risk {riskType: 'climate'})
OPTIONAL MATCH (risk)-[:SUBJECT_TO]->(reg)
RETURN fi.name,
       collect(DISTINCT esg.metricName) AS esgMetrics,
       collect(DISTINCT reg.name) AS climateRegulations,
       collect(DISTINCT risk.riskSubType) AS climateRiskTypes
```

## Example 3: Real-Time Payments Coverage

### GraphRAG Query
```python
result = rag.search("""
  Map real-time payment adoption: Which US banks support FedNow vs RTP?
  Which UK banks support Faster Payments? Which EU banks support SEPA Instant?
  What are the transaction limits and regulatory frameworks?
""")
```

### SPARQL
```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>

SELECT ?country ?bankName ?paymentScheme
WHERE {
  ?bank a bank:FinancialInstitution ;
    bank:name ?bankName ;
    bank:country ?country ;
    bank:registeredIn ?jurisdiction .
  ?jurisdiction bank:realTimePaymentScheme ?realTimeScheme .
  ?transaction a bank:Transaction ;
    bank:isRealTime true ;
    bank:paymentScheme ?paymentScheme .
  BIND(STR(?realTimeScheme) AS ?schemes)
}
```

## Example 4: AI/ML Model Risk & Governance

### GraphRAG Query
```python
result = rag.search("""
  Which models are currently being used across the banking ecosystem?
  Identify models that have NOT been bias-tested. Which jurisdictions
  have regulatory requirements for AI explainability? What model types
  are most common?
""")
```

### SPARQL
```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>

SELECT ?bankName ?modelName ?modelType ?modelUse ?biasTested ?validationStatus
WHERE {
  ?bank a bank:FinancialInstitution ;
    bank:name ?bankName .
  ?model a bank:ModelRisk ;
    bank:modelName ?modelName ;
    bank:modelType ?modelType ;
    bank:modelUse ?modelUse ;
    bank:biasTested ?biasTested ;
    bank:validationStatus ?validationStatus .
}
ORDER BY DESC(?biasTested)
```

## Example 5: ESG & Sustainable Finance

### GraphRAG Query
```python
result = rag.search("""
  Show the ESG reporting landscape across all three jurisdictions.
  Which standards are used (TCFD, SASB, GRI, CSRD)? What's the assurance
  level? How do mandatory vs voluntary disclosures compare between EU, UK, and US?
""")
```

### Cypher (Neo4j)
```cypher
MATCH (fi:FinancialInstitution)-[:REPORTS]->(esg:ESG_Metric)
RETURN fi.jurisdiction,
       esg.reportingStandard,
       count(*) AS metricCount,
       collect(DISTINCT esg.category) AS categories,
       collect(DISTINCT esg.assuranceLevel) AS assuranceLevels
ORDER BY fi.jurisdiction
```

## Example 6: Digital Assets & Crypto Regulation

### GraphRAG Query
```python
result = rag.search("""
  Which banks support digital assets (crypto, stablecoins, tokenized deposits)?
  What is the MiCA regulatory impact on EU banks? Are there CBDC initiatives
  in each jurisdiction? What are the associated risks?
""")
```

### SPARQL
```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>

SELECT ?bankName ?assetName ?assetType ?isCbdc ?jurisdiction
WHERE {
  ?bank a bank:FinancialInstitution ;
    bank:name ?bankName ;
    bank:tradesDigitalAsset ?asset .
  ?asset a bank:DigitalAsset ;
    bank:assetName ?assetName ;
    bank:assetType ?assetType ;
    bank:isCbdc ?isCbdc .
  OPTIONAL {
    ?asset bank:jurisdiction ?jurisdiction .
  }
}
```

## Example 7: Open Banking API Ecosystem

### GraphRAG Query
```python
result = rag.search("""
  Compare open banking API standards: FDX (US), CMA (UK), PSD2 (EU).
  What endpoint types are most common? Which auth protocols are used?
  How do throttling limits compare?
""")
```

### Cypher (Neo4j)
```cypher
MATCH (fi:FinancialInstitution)-[:EXPOSES_API]->(api:OpenBankingAPI)
RETURN api.jurisdiction,
       api.standard,
       api.endpointType,
       collect(DISTINCT fi.name) AS institutions,
       avg(api.throttlingLimit) AS avgThrottleLimit
ORDER BY api.standard
```

## Example 8: Customer Portfolio Risk Analysis

### GraphRAG Query
```python
result = rag.search("""
  Which customers (by segment and jurisdiction) are most exposed to
  credit risk in the current rate environment? Identify customers with
  high loan-to-value mortgages, variable rate products, and concentrated
  industry exposure.
""")
```

### SPARQL
```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>

SELECT ?customerName ?segment ?accountType ?balance ?productName
WHERE {
  ?customer a bank:Customer ;
    bank:name ?customerName ;
    bank:segment ?segment .
  ?customer bank:owns ?account .
  ?account a bank:Account ;
    bank:accountType ?accountType ;
    bank:balance ?balance .
  ?product a bank:Product ;
    bank:targetSegment ?segment .
}
ORDER BY DESC(?balance)
LIMIT 20
```
