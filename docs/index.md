# FollowTheMoney-Store Documentation Index

Welcome to the comprehensive documentation for the **followthemoney-store** project.

## Documentation Structure

### 1. Main Documentation
- **[claude.md](../claude.md)** - Complete deep analysis of the project
  - Executive Summary
  - Architecture Analysis
  - Core Components
  - Data Flow
  - API Documentation
  - Technical Recommendations

### 2. Quick Reference
- **[Command Reference](command-reference.md)** - CLI commands with usage examples
  - `ftm store write` - Store entities
  - `ftm store iterate` - Retrieve entities
  - `ftm store aggregate` - Combined operations
  - `ftm store list` - List datasets
  - `ftm store delete` - Delete operations

### 3. Articles
- **[Artikel (Deutsch)](artikel-de.md)** - German language article about the project (2000 words)
  - Project overview
  - Technical architecture
  - Use cases
  - Implementation details

## Quick Start

### Installation

```bash
# Basic installation
pip install followthemoney-store

# With PostgreSQL support
pip install followthemoney-store[postgresql]
```

### Basic Usage

```python
from ftmstore import init

# Initialize dataset
dataset = init("my-investigation")

# Store entity
entity = {
    "id": "entity-1",
    "schema": "Person",
    "properties": {"name": ["John Doe"]}
}
dataset.put(entity)

# Retrieve entity
retrieved = dataset.get("entity-1")
print(retrieved.caption)
```

### CLI Usage

```bash
# Store entities from file
cat entities.json | ftm store write -d investigation

# Retrieve entities
ftm store iterate -d investigation > output.json

# List all datasets
ftm store list
```

## Project Information

- **Version:** 3.1.0
- **License:** MIT
- **Repository:** https://github.com/alephdata/followthemoney-store
- **Maintainer:** OCCRP (data@occrp.org)
- **Status:** Alpha

## Key Features

1. **Fragment-Based Storage** - Store and merge entity fragments from multiple sources
2. **Multi-Database Support** - SQLite for development, PostgreSQL for production
3. **Resilient Bulk Loading** - Automatic retry logic with exponential backoff
4. **Streaming Architecture** - Memory-efficient processing of large datasets
5. **CLI Integration** - Seamless integration with FollowTheMoney CLI tools

## Architecture Overview

```
Store (Database Connection)
  └── Dataset (Entity Collection)
        └── Entity Fragments
              └── Merged Entities
```

## Core Components

| Component | Purpose | File |
|-----------|---------|------|
| **Store** | Database connection manager | `ftmstore/store.py` |
| **Dataset** | Entity fragment repository | `ftmstore/dataset.py` |
| **BulkLoader** | Efficient batch insertion | `ftmstore/loader.py` |
| **CLI** | Command-line interface | `ftmstore/cli.py` |
| **Utils** | Helper functions | `ftmstore/utils.py` |

## Supported Databases

### SQLite (Default)
- File-based, no external dependencies
- Ideal for development and testing
- Connection: `sqlite:///database.db`

### PostgreSQL (Recommended for Production)
- Full ACID compliance
- JSONB support for efficient storage
- Native UPSERT operations
- Connection: `postgresql://user:pass@host/db`

## Common Operations

### Storing Data

```python
# Single entity
dataset.put(entity, fragment="source-1")

# Bulk loading
bulk = dataset.bulk(size=1000)
for entity in entities:
    bulk.put(entity)
bulk.flush()
```

### Retrieving Data

```python
# Single entity
entity = dataset.get("entity-id")

# All entities
for entity in dataset.iterate():
    process(entity)

# Filtered by ID
for entity in dataset.iterate(entity_id=["id1", "id2"]):
    process(entity)
```

### Deleting Data

```python
# Delete specific entity
dataset.delete(entity_id="entity-1")

# Delete by origin
dataset.delete(origin="old-source")

# Drop entire dataset
dataset.drop()
```

## Configuration

### Environment Variables

```bash
# Database URI
export FTM_STORE_URI="postgresql://localhost/ftmstore"

# Table prefix (default: "ftm")
export FTM_STORE_PREFIX="investigation"
```

## Testing

```bash
# Run all tests
make build db test

# Run specific tests
pytest tests/test_sqlite.py
pytest tests/test_postgres.py
```

## Development Setup

```bash
# Clone repository
git clone https://github.com/alephdata/followthemoney-store.git
cd followthemoney-store

# Install dependencies
pip install -e .
pip install -r requirements.txt

# Run tests
make test
```

## Docker Setup

```bash
# Start services
docker-compose up -d

# Run tests
docker-compose run --rm ftmstore pytest

# Stop services
docker-compose down
```

## Use Cases

### 1. Investigative Data Lake
Build a repository of entities from multiple investigations:

```python
dataset = init("corruption-investigations")

# Import from various sources
bulk = dataset.bulk()
for source in data_sources:
    for entity in source.entities():
        bulk.put(entity, fragment=source.name)
bulk.flush()
```

### 2. Entity Resolution
Merge information about the same entity from different sources:

```python
# Source A: Basic info
dataset.put({
    "id": "person-1",
    "schema": "Person",
    "properties": {"name": ["John Doe"]}
}, fragment="source-a")

# Source B: Additional info
dataset.put({
    "id": "person-1",
    "schema": "Person",
    "properties": {"nationality": ["US"]}
}, fragment="source-b")

# Merged result contains both name and nationality
merged = dataset.get("person-1")
```

### 3. Data Pipeline
Integrate with FollowTheMoney ecosystem:

```bash
# Extract → Transform → Store → Export
cat raw-data.csv | \
  ftm map mapping.yml | \
  ftm store write -d investigation | \
  ftm store iterate | \
  alephclient write-entities -f investigation
```

## Best Practices

### 1. Use PostgreSQL for Production
SQLite is great for development, but PostgreSQL provides better performance and concurrent access for production.

### 2. Meaningful Fragment Names
Use descriptive fragment names for data lineage:

```python
fragment = f"{source}-{date}-{batch}"
# Example: "companies-house-2024-11-15-001"
```

### 3. Error Handling
Use `skip_errors=True` for robustness:

```python
for entity in dataset.iterate(skip_errors=True):
    try:
        process(entity)
    except Exception as e:
        log.error(f"Error: {e}")
```

### 4. Resource Management
Always close connections:

```python
try:
    store = get_store(uri)
    # ... operations ...
finally:
    store.close()
```

## Performance Tips

### 1. Batch Processing
Use bulk loaders for large imports:

```python
bulk = dataset.bulk(size=10000)  # Larger batches
```

### 2. Database Indexing
Create indexes on frequently queried columns:

```sql
CREATE INDEX idx_entity_id ON ftm_dataset(id);
CREATE INDEX idx_origin ON ftm_dataset(origin);
```

### 3. Connection Pooling
Configure appropriate pool sizes:

```python
store = get_store(
    uri,
    pool_size=20,
    max_overflow=40
)
```

## Troubleshooting

### Common Issues

**1. Connection Errors**
```python
# Enable SQL logging
import logging
logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)
```

**2. Memory Issues**
```python
# Use streaming with smaller batches
bulk = dataset.bulk(size=500)
```

**3. Slow Queries**
```sql
-- Add indexes
CREATE INDEX idx_entity_id ON ftm_dataset(id);
```

## Additional Resources

- **FollowTheMoney Documentation:** https://followthemoney.tech
- **OCCRP:** https://www.occrp.org
- **Aleph Platform:** https://docs.alephdata.org
- **GitHub Issues:** https://github.com/alephdata/followthemoney-store/issues

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Write tests for new features
4. Submit a pull request

## License

MIT License - See LICENSE file for details

## Contact

For questions or support:
- Email: data@occrp.org
- GitHub: https://github.com/alephdata/followthemoney-store

---

**Last Updated:** 2025-11-16
**Documentation Version:** 1.0
