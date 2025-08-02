# Graphiti Neo4j Quickstart Notebook

This Jupyter notebook provides a hands-on introduction to using Graphiti with Neo4j for knowledge graph construction and querying. It demonstrates how to create episodes, perform searches, and explore relationships in your graph database.

## 🚀 What This Notebook Does

The notebook walks you through the complete Graphiti workflow:
- **Setting up** a connection to Neo4j database
- **Adding episodes** (both text and JSON structured data)
- **Performing searches** using hybrid semantic + BM25 retrieval
- **Reranking results** based on graph distance
- **Node-specific searches** using predefined search recipes

## 📋 Prerequisites

### Software Requirements
- Python 3.8+
- Jupyter Notebook or JupyterLab
- Neo4j Database (local or remote instance)

### Python Dependencies
```bash
pip install graphiti-core python-dotenv
```

### Neo4j Setup
1. **Install Neo4j Desktop** or set up a Neo4j instance
2. **Create a new database** or use an existing one
3. **Start your Neo4j instance**
4. **Note your connection details**:
   - URI (typically `bolt://localhost:7687` for local)
   - Username (default: `neo4j`)
   - Password (set during Neo4j setup)

## ⚙️ Configuration

Before running the notebook, update the connection parameters in **Cell 1**:

```python
# Neo4j connection parameters - Set these directly
neo4j_uri = 'bolt://localhost:7687'  # Change to your Neo4j URI
neo4j_user = 'neo4j'                 # Change to your Neo4j username
neo4j_password = 'your_password'     # Change to your Neo4j password
```

## 📖 Notebook Structure

### Cell 0: Imports
- Imports all required libraries
- No `dotenv` dependency - all configuration is direct

### Cell 1: Configuration
- Sets up logging for debugging
- Defines Neo4j connection parameters
- Validates required parameters

### Cell 2: Main Function
- Creates Graphiti instance
- Builds necessary indices and constraints
- Returns connected Graphiti client

### Cell 3: Initialize Connection
- Establishes connection to Neo4j
- Confirms successful setup

### Cell 4: Adding Episodes
- Creates sample episodes (mix of text and JSON)
- Demonstrates both `EpisodeType.text` and `EpisodeType.json`
- Episodes include information about California politicians

### Cell 5: Basic Search
- Performs hybrid search (semantic + BM25)
- Query: "Who was the California Attorney General?"
- Shows basic search results with metadata

### Cell 6: Center Node Search
- Demonstrates reranking based on graph distance
- Uses top search result as center node
- Shows how proximity affects result ordering

### Cell 7: Node Search with Recipes
- Uses predefined `NODE_HYBRID_SEARCH_RRF` recipe
- Searches for nodes rather than relationships
- Query: "California Governor"

### Cell 8: Cleanup
- Properly closes Neo4j connection
- Releases database resources

## 🏃‍♂️ How to Run

1. **Start Neo4j**: Ensure your Neo4j database is running
2. **Update Configuration**: Modify connection parameters in Cell 1
3. **Run Sequentially**: Execute cells in order from top to bottom
4. **Monitor Output**: Each cell provides feedback on its operations

### Expected Output Examples

**After Cell 3:**
```
✅ Successfully connected to Neo4j and built indices
```

**After Cell 4:**
```
✅ Added episode: Freakonomics Radio 0 (text)
✅ Added episode: Freakonomics Radio 1 (text)
✅ Added episode: Freakonomics Radio 2 (json)
✅ Added episode: Freakonomics Radio 3 (json)
```

## 🔧 Troubleshooting

### Connection Issues
- **Error**: `ServiceUnavailable` or connection timeout
  - **Solution**: Verify Neo4j is running and URI is correct
  - **Check**: Firewall settings, port availability (7687)

### Authentication Issues
- **Error**: `AuthError` or authentication failed
  - **Solution**: Verify username/password are correct
  - **Check**: Neo4j user permissions

### Missing Dependencies
- **Error**: `ModuleNotFoundError`
  - **Solution**: Install required packages:
    ```bash
    pip install graphiti-core
    ```

### Index Building Issues
- **Error**: Constraint or index creation fails
  - **Solution**: Ensure database is empty or compatible
  - **Alternative**: Drop existing constraints if rebuilding

## 🎯 Customization Ideas

### Add Your Own Episodes
Replace the sample episodes in Cell 4 with your own data:
```python
episodes = [
    {
        'content': 'Your text content here...',
        'type': EpisodeType.text,
        'description': 'your description',
    }
]
```

### Try Different Queries
Modify search queries in Cells 5-7:
```python
results = await graphiti.search('Your custom search query')
```

### Experiment with Search Recipes
Try different search configurations:
```python
from graphiti_core.search.search_config_recipes import EDGE_HYBRID_SEARCH_RRF
# Use different recipes for varied search behaviors
```

## 📚 Learn More

- [Graphiti Documentation](https://docs.graphiti.ai/)
- [Neo4j Documentation](https://neo4j.com/docs/)
- [Neo4j Cypher Query Language](https://neo4j.com/docs/cypher-manual/)

## 🤝 Contributing

Feel free to extend this notebook with:
- Additional search examples
- Different data types
- Advanced querying patterns
- Visualization components

## 📝 License

MIT License