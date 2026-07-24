# Getting Started

This guide provides step-by-step instructions for using the Banking Industry Data Model.

## Prerequisites

- Python 3.8+ (for CSV processing and RDF parsing)
- NetworkX or similar (for graph operations)
- [GraphRAG](https://github.com/microsoft/graphrag) (optional, for GraphRAG integration)
- A triplestore (optional, for SPARQL queries)

## Step 1: Clone and Explore

```bash
# Navigate to the project directory
cd "Banking Industry Model for US UK EU"

# Explore the directory structure
ls -la
```

## Step 2: Understand the Ontology

Start by reading the ontology files in `ontology/`:

- **JSON-LD** (`banking_ontology.jsonld`) - Best for web integration and JSON-based workflows
- **Turtle** (`banking_ontology.ttl`) - Most readable RDF format, good for learning
- **OWL** (`banking_ontology.owl`) - Standard OWL format for ontology editors like Protégé

```bash
# Preview the ontology
head -50 ontology/banking_ontology.ttl
```

## Step 3: Load Sample Data

The sample CSV files in `data/` contain realistic banking data across US, UK, and EU
jurisdictions. Load them into your preferred data analysis tool:

### Using Python Pandas

```python
import pandas as pd

# Load entity data
customers = pd.read_csv('data/customers.csv')
accounts = pd.read_csv('data/accounts.csv')
transactions = pd.read_csv('data/transactions.csv')
regulations = pd.read_csv('data/regulations.csv')
risks = pd.read_csv('data/risks.csv')
esg = pd.read_csv('data/esg_metrics.csv')
institutions = pd.read_csv('data/financial_institutions.csv')
products = pd.read_csv('data/products.csv')
apis = pd.read_csv('data/open_banking_apis.csv')
parties = pd.read_csv('data/parties.csv')
jurisdictions = pd.read_csv('data/jurisdictions.csv')
digital_assets = pd.read_csv('data/digital_assets.csv')
model_risks = pd.read_csv('data/model_risks.csv')

# Preview data
print(customers.head())
print(f"\nTotal customers: {len(customers)}")
print(f"Jurisdictions represented: {customers['jurisdiction'].unique()}")
```

## Step 4: Build a Knowledge Graph

### Using NetworkX

```python
import networkx as nx
import pandas as pd

# Load data
institutions = pd.read_csv('data/financial_institutions.csv')
customers = pd.read_csv('data/customers.csv')
accounts = pd.read_csv('data/accounts.csv')

G = nx.DiGraph()

# Add nodes
for _, row in institutions.iterrows():
    G.add_node(row['institutionId'],
               type='FinancialInstitution',
               name=row['name'],
               jurisdiction=row['jurisdiction'])

for _, row in customers.iterrows():
    G.add_node(row['customerId'],
               type='Customer',
               name=row['name'],
               jurisdiction=row['jurisdiction'])

for _, row in accounts.iterrows():
    G.add_node(row['accountId'],
               type='Account',
               accountType=row['accountType'],
               currency=row['currency'],
               balance=row['balance'])

# Add relationships
for _, row in institutions.iterrows():
    G.add_edge(row['institutionId'], f"JUR-{row['jurisdiction']}",
               relationship='registeredIn')

# Analyze the graph
print(f"Total nodes: {G.number_of_nodes()}")
print(f"Total edges: {G.number_of_edges()}")
print(f"Is directed: {G.is_directed()}")
```

## Step 5: Load into GraphRAG

See the [GraphRAG Integration](graph-rag-integration.md) guide for detailed instructions
on using this model with Microsoft GraphRAG, Neo4j, Amazon Neptune, or other knowledge
graph platforms.

## Step 6: Run SPARQL Queries

If you have a triplestore loaded with the ontology and data:

```sparql
# Find all regulations applicable to US banks
PREFIX bank: <https://banking-ontology.example.org/def/>
SELECT ?bankName ?regulationName
WHERE {
  ?bank a bank:FinancialInstitution ;
        bank:name ?bankName ;
        bank:compliesWith ?regulation .
  ?regulation a bank:Regulation ;
              bank:name ?regulationName ;
              bank:jurisdiction "US" .
}
```

## Step 7: Extend the Model

To extend the model for your use case:

1. Add new entity types in the ontology files
2. Create corresponding CSV files in `data/`
3. Add relationships in the YAML model
4. Update the GraphML schema for visualization

## Next Steps

- Review the [Ontology Overview](ontology-overview.md) for complete entity details
- Read the [Entity Definitions](entity-definitions.md) for attribute specifications
- Try the [GraphRAG examples](../examples/graphrag_queries.md) to run real queries
