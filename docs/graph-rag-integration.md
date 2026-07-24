# GraphRAG & Knowledge Graph Integration

This model is designed from the ground up for compatibility with **GraphRAG** and
other knowledge graph platforms. Below are integration guides for popular tools.

## What is GraphRAG Compatibility?

GraphRAG (Graph-based Retrieval Augmented Generation) uses knowledge graphs to
enhance LLM responses with structured, domain-specific information. This model
supports:

1. **Node types** - Well-defined entity categories with clear attributes
2. **Edge types** - Explicit, labeled relationships between entities
3. **Community detection** - Natural groupings (by jurisdiction, risk type, etc.)
4. **Temporal fields** - Timestamps and dates for time-aware queries
5. **Geo fields** - Jurisdiction and country for spatial queries
6. **Embedding fields** - Text fields suitable for vector embeddings

## Integration with Microsoft GraphRAG

### Installation

```bash
pip install graphrag
```

### Configuration

Create a `settings.yaml` for GraphRAG:

```yaml
encoding_model: claude-3-haiku-20240307
skip_workflows: []
root_dir: ./banking_graphrag

node_types:
  - name: FinancialInstitution
    key_field: institutionId
    label_field: name
    attributes:
      - name: type
        type: string
      - name: jurisdiction
        type: string
      - name: totalAssets
        type: float

  - name: Customer
    key_field: customerId
    label_field: name
    attributes:
      - name: customerType
        type: string
      - name: jurisdiction
        type: string
      - name: segment
        type: string

  - name: Regulation
    key_field: regulationId
    label_field: name
    attributes:
      - name: jurisdiction
        type: string
      - name: category
        type: string
      - name: yearIntroduced
        type: int

edge_types:
  - name: owns
    source: Customer
    target: Account
    description: "Customer owns an account"
  - name: compliesWith
    source: FinancialInstitution
    target: Regulation
    description: "Bank complies with a regulation"
  - name: registeredIn
    source: FinancialInstitution
    target: Jurisdiction
    description: "Bank is registered in jurisdiction"
```

### Indexing

```bash
# Index the knowledge graph from CSV files
graphrag index --config settings.yaml
```

### Query Examples

```python
from graphrag import GraphRAG

# Initialize
rag = GraphRAG("./banking_graphrag")

# Global search - cross-jurisdiction
result = rag.search(
    "What are the key ESG reporting requirements for EU banks under CSRD?"
)

# Local search - entity-specific
result = rag.search(
    "What climate risks affect JPMorgan Chase's mortgage portfolio?"
)

# Community search - risk cluster
result = rag.search(
    "How do Basel III requirements differ between US, UK, and EU?"
)
```

## Integration with Neo4j

### Load CSV Data

```cypher
// Load financial institutions
LOAD CSV WITH HEADERS FROM 'file:///data/financial_institutions.csv' AS row
CREATE (fi:FinancialInstitution {
  institutionId: row.institutionId,
  name: row.name,
  type: row.institutionType,
  jurisdiction: row.jurisdiction,
  country: row.country,
  totalAssets: toFloat(row.totalAssets)
});

// Load customers
LOAD CSV WITH HEADERS FROM 'file:///data/customers.csv' AS row
CREATE (c:Customer {
  customerId: row.customerId,
  name: row.name,
  type: row.customerType,
  jurisdiction: row.jurisdiction,
  segment: row.segment,
  riskProfile: row.riskProfile
});

// Load regulations
LOAD CSV WITH HEADERS FROM 'file:///data/regulations.csv' AS row
CREATE (r:Regulation {
  regulationId: row.regulationId,
  name: row.name,
  jurisdiction: row.jurisdiction,
  category: row.category,
  yearIntroduced: toInteger(row.yearIntroduced)
});
```

### Create Relationships

```cypher
// Compliance relationships
MATCH (fi:FinancialInstitution), (reg:Regulation)
WHERE fi.jurisdiction = reg.jurisdiction
CREATE (fi)-[:COMPLIES_WITH]->(reg);

// Registration relationships
MATCH (fi:FinancialInstitution)
MATCH (j:Jurisdiction {code: fi.jurisdiction})
CREATE (fi)-[:REGISTERED_IN]->(j);
```

### Cypher Queries

```cypher
// Find all regulations for US banks with climate risk
MATCH (fi:FinancialInstitution {jurisdiction: 'US'})-[:COMPLIES_WITH]->(reg:Regulation)
MATCH (risk:Risk {jurisdiction: 'US', riskType: 'climate'})
RETURN fi.name, reg.name, risk.description;

// Find banks with ESG metrics and their compliance burden
MATCH (fi:FinancialInstitution)-[:REPORTS]->(esg:ESG_Metric)
MATCH (fi)-[:COMPLIES_WITH]->(reg:Regulation)
RETURN fi.name, count(DISTINCT esg) as esgMetrics, count(DISTINCT reg) as regulations;
```

## Integration with Amazon Neptune

### Load Using SPARQL Update

```sparql
PREFIX bank: <https://banking-ontology.example.org/def/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

INSERT DATA {
  bank:FI-US-001 a bank:FinancialInstitution ;
    bank:name "JPMorgan Chase" ;
    bank:institutionType "bank" ;
    bank:jurisdiction "US" ;
    bank:totalAssets "3874.0"^^xsd:float ;
    bank:registeredIn bank:JUR-US .
}
```

### Gremlin Traversals

```groovy
// Find all regulations applicable to banks with > $1T assets
g.V().hasLabel('FinancialInstitution')
  .has('totalAssets', gt(1000.0))
  .out('registeredIn')
  .has('code', 'US')
  .in('appliesTo')
  .values('name')
```

## Integration with ArangoDB

```javascript
// Graph query: find compliance path
db._query(`
  FOR fi IN FinancialInstitution
    FILTER fi.jurisdiction == @jurisdiction
    FOR reg IN 1..1 OUTBOUND fi compliesWith
      FOR risk IN 1..1 INBOUND reg subjectTo
        RETURN {
          bank: fi.name,
          regulation: reg.name,
          risk: risk.description
        }
`, { jurisdiction: 'EU' });
```

## GraphRAG Query Examples

### Challenge: "Which US regulations address climate risk?"

```python
rag.search("""
  Find regulations categorized under 'climate' in the US jurisdiction.
  Which financial institutions are subject to them?
  What ESG metrics are being reported in response?
""")
```

Expected knowledge graph traversal:
```
Regulation[jurisdiction:US, category:climate]
  ──[appliesTo]──> FinancialInstitution[jurisdiction:US]
  ──[reports]──> ESG_Metric[jurisdiction:US]
```

### Challenge: "What is the cross-border real-time payment landscape?"

```python
rag.search("""
  Compare real-time payment schemes across US (FedNow, RTP),
  UK (Faster Payments), and EU (SEPA Instant). Which banks support
  each scheme and what regulations apply?
""")
```

### Challenge: "Model risk and AI governance"

```python
rag.search("""
  Which banks have AI/ML models in production? What model types
  are being used? Have they been bias-tested? What regulations
  govern model risk in each jurisdiction?
""")
```

## Community Detection

The model naturally forms communities for GraphRAG analysis:

| Community | Members | Description |
|-----------|---------|-------------|
| **US Banking System** | US institutions, customers, US regulations, FedNow | US financial ecosystem |
| **UK Banking System** | UK institutions, UK customers, FCA/PRA regulations, Faster Payments | UK financial ecosystem |
| **EU Banking System** | EU institutions, EU customers, ECB/EBA regulations, SEPA | EU financial ecosystem |
| **Climate Risk** | ESG metrics, climate risks, green products, CSRD regulation | Cross-jurisdiction climate |
| **Digital Assets** | Crypto, stablecoins, CBDCs, MiCA regulation | Digital finance ecosystem |
| **Model Risk / AI** | ModelRisk entities, bias testing, explainability | AI governance cluster |
| **Open Banking** | OpenBankingAPIs, PSD2/CMA/FDX regulations | API economy domain |

## Vector Embedding Recommendations

For GraphRAG embedding, create vector representations using:

```python
embedding_fields = [
  # For FinancialInstitution
  "name", "institutionType", "jurisdiction",
  # For Customer
  "name", "segment", "riskProfile",
  # For Regulation
  "name", "description", "category",
  # For Risk
  "description", "riskType",
  # For ESG_Metric
  "metricName", "reportingStandard"
]
```
