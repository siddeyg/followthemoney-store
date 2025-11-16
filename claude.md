# FollowTheMoney-Store: Deep Analysis Documentation

**Analysis Date:** 2025-11-16
**Project Version:** 3.1.0
**Status:** Alpha
**Maintainer:** OCCRP (Organized Crime and Corruption Reporting Project)

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Project Overview](#project-overview)
3. [Architecture Analysis](#architecture-analysis)
4. [Core Components](#core-components)
5. [Data Flow](#data-flow)
6. [Storage Backends](#storage-backends)
7. [API Documentation](#api-documentation)
8. [Configuration](#configuration)
9. [Testing Strategy](#testing-strategy)
10. [Notable Features](#notable-features)
11. [Technical Recommendations](#technical-recommendations)

---

## Executive Summary

**followthemoney-store** is a specialized Python library designed to persist FollowTheMoney (FtM) entity data in SQL databases. It serves as a critical data persistence layer for investigative journalism projects, particularly those dealing with tracking financial crimes, corruption, and organized crime.

### Key Capabilities

- **Multi-Source Entity Aggregation**: Combines fragmented entity data from multiple sources into unified, complete entities
- **Dual Database Support**: Production-ready support for SQLite (development) and PostgreSQL (production)
- **Fragment-Based Architecture**: Stores entity fragments that are merged on-demand, enabling incremental updates and multi-source data integration
- **Resilient Bulk Loading**: Handles large datasets with automatic retry logic and exponential backoff
- **CLI Integration**: Seamlessly integrates with the FollowTheMoney ecosystem via command-line tools

### Use Cases

1. **Data Lake Construction**: Build repositories of structured investigative data
2. **Entity Resolution**: Merge entity information from disparate sources
3. **Data Lineage Tracking**: Maintain origin information for audit trails
4. **Incremental Updates**: Update entity information without full replacements

---

## Project Overview

### What is FollowTheMoney?

FollowTheMoney (FtM) is a data model for anti-corruption investigations. It provides schemas for entities like:
- Persons
- Companies
- Legal Entities
- Contracts
- Payments
- Relationships

### What is followthemoney-store?

This library extends FollowTheMoney by providing persistent storage capabilities. It enables investigators to:

1. **Store** entity data from multiple investigations
2. **Aggregate** partial information about the same entity from different sources
3. **Query** and retrieve complete entity profiles
4. **Track** data provenance through origin metadata

### Project Metadata

```
Name:           followthemoney-store
Version:        3.1.0
License:        MIT
Repository:     https://github.com/alephdata/followthemoney-store
Contact:        data@occrp.org
Python:         3.6, 3.7, 3.8
Status:         Alpha (Development Status :: 3)
```

**Source:** `setup.py:7-30`

---

## Architecture Analysis

### Design Patterns

#### 1. Repository Pattern

The library implements a clean repository pattern with two levels:

```
Store (Repository of Datasets)
  └── Dataset (Repository of Entities)
        └── Entity Fragments (Raw Data)
```

**Implementation:**
- `Store` class manages database connections and dataset collections
- `Dataset` class manages entity fragments within a single dataset
- Each dataset maps to a database table

**Source:** `ftmstore/store.py:13-85`

#### 2. Factory Pattern with Caching

```python
@lru_cache(maxsize=6)
def get_store(database_uri, **config):
    return Store(database_uri=database_uri, **config)

@lru_cache(maxsize=128)
def get_dataset(name, origin=NULL_ORIGIN, database_uri=None, **config):
    store = get_store(database_uri, **config)
    return store.get(name, origin=origin)
```

**Benefits:**
- Reuses database connections
- Reduces overhead for repeated access
- Configurable cache sizes (6 stores, 128 datasets)

**Source:** `ftmstore/__init__.py:10-22`

#### 3. Bulk Loader Pattern

The `BulkLoader` class implements efficient batch insertion:

```python
class BulkLoader:
    def __init__(self, dataset, size=1000):
        self.dataset = dataset
        self.size = size
        self.buffer = []

    def put(self, entity, fragment=None, origin=None):
        self.buffer.append(...)
        if len(self.buffer) >= self.size:
            self.flush()
```

**Features:**
- Configurable buffer size (default: 1000)
- Automatic flushing when buffer is full
- Retry logic with exponential backoff
- Transaction-based for data integrity

**Source:** `ftmstore/loader.py:11-106`

#### 4. Adapter Pattern

Database-specific implementations are abstracted:

```python
if self.store.is_postgres:
    # PostgreSQL-specific: JSONB, UPSERT
    self._upsert_values(conn, values)
else:
    # SQLite-specific: JSON, manual conflict handling
    self._store_values(conn, values)
```

**Source:** `ftmstore/loader.py:60-89`

### Architectural Layers

```
┌─────────────────────────────────────┐
│   CLI Layer (ftmstore/cli.py)      │
│   - write, iterate, aggregate       │
│   - list, delete                    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Application Layer                 │
│   - Store (store.py)                │
│   - Dataset (dataset.py)            │
│   - BulkLoader (loader.py)          │
│   - Utils (utils.py)                │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   ORM Layer (SQLAlchemy)            │
│   - Table definitions               │
│   - Query construction              │
│   - Transaction management          │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Database Layer                    │
│   - SQLite (dev/small scale)        │
│   - PostgreSQL (production)         │
└─────────────────────────────────────┘
```

---

## Core Components

### 1. Store Class

**Purpose:** Database connection manager and dataset factory

**File:** `ftmstore/store.py`

**Key Responsibilities:**
- Initialize database engine with SQLAlchemy
- Detect database type (PostgreSQL vs SQLite)
- Create and retrieve datasets
- Manage connection lifecycle

**Critical Methods:**

```python
class Store:
    def __init__(self, database_uri, prefix="ftm", **config):
        """
        Args:
            database_uri: SQLAlchemy connection string
            prefix: Table name prefix (default: "ftm")
            **config: Additional SQLAlchemy engine options
        """

    def get(self, name, origin=NULL_ORIGIN):
        """Get or create a dataset by name"""

    def all(self, origin=NULL_ORIGIN):
        """Iterate all datasets in the store"""

    def close(self):
        """Dispose of database connections"""
```

**Usage Example:**

```python
from ftmstore import get_store

# SQLite (development)
store = get_store("sqlite:///investigations.db")

# PostgreSQL (production)
store = get_store(
    "postgresql://user:pass@localhost/ftm",
    pool_size=10,
    max_overflow=20
)

# List all datasets
for dataset in store.all():
    print(f"{dataset.name}: {len(dataset)} entities")

# Cleanup
store.close()
```

**Source:** `ftmstore/store.py:13-85`

### 2. Dataset Class

**Purpose:** Entity fragment repository for a single investigation/dataset

**File:** `ftmstore/dataset.py`

**Database Schema:**

```sql
CREATE TABLE ftm_<dataset_name> (
    id VARCHAR NOT NULL,           -- Entity ID
    origin VARCHAR NOT NULL,       -- Data source origin
    fragment VARCHAR NOT NULL,     -- Fragment identifier
    timestamp TIMESTAMP,           -- When stored
    entity JSON/JSONB,             -- Entity data
    UNIQUE (id, origin, fragment)
);
```

**Key Methods:**

```python
class Dataset:
    # Write operations
    def put(self, entity, fragment=NULL_ORIGIN, origin=NULL_ORIGIN):
        """Store a single entity fragment"""

    def bulk(self, size=1000):
        """Create a bulk loader for batch insertion"""

    # Read operations
    def get(self, entity_id):
        """Retrieve a single merged entity"""

    def iterate(self, entity_id=None, skip_errors=True):
        """Iterate all merged entities"""

    def fragments(self, entity_ids=None, fragment=None):
        """Retrieve raw fragments without merging"""

    def partials(self, entity_id=None, skip_errors=True):
        """Get EntityProxy objects from fragments"""

    # Delete operations
    def delete(self, entity_id=None, fragment=None, origin=None):
        """Delete entities by ID, fragment, or origin"""

    def drop(self):
        """Drop the entire dataset table"""

    # Metadata
    def __len__(self):
        """Count unique entities"""
```

**Usage Examples:**

```python
from ftmstore import init

# Initialize dataset
dataset = init("corruption-investigation")

# Store entity fragments
entity1 = {
    "id": "person-123",
    "schema": "Person",
    "properties": {
        "name": ["John Doe"],
        "nationality": ["US"]
    }
}

dataset.put(entity1, fragment="source-A")

# Add more information from another source
entity2 = {
    "id": "person-123",
    "schema": "Person",
    "properties": {
        "birthDate": ["1980-01-01"],
        "address": ["123 Main St"]
    }
}

dataset.put(entity2, fragment="source-B")

# Retrieve merged entity (combines both fragments)
merged = dataset.get("person-123")
# merged.properties contains: name, nationality, birthDate, address

# Iterate all entities
for entity in dataset.iterate():
    print(f"{entity.id}: {entity.caption}")

# Get count
print(f"Total entities: {len(dataset)}")

# Delete specific entity
dataset.delete(entity_id="person-123")

# Delete all data from a source
dataset.delete(origin="source-A")

# Drop entire dataset
dataset.drop()
```

**Source:** `ftmstore/dataset.py:15-191`

### 3. BulkLoader Class

**Purpose:** Efficient batch insertion with retry logic

**File:** `ftmstore/loader.py`

**Key Features:**

1. **Buffering**: Accumulates entities in memory before database writes
2. **Auto-flush**: Automatically flushes when buffer reaches size
3. **Retry Logic**: Up to 10 attempts with exponential backoff
4. **Database-Specific Optimization**: Uses native UPSERT for PostgreSQL

**Retry Mechanism:**

```python
for attempt in range(10):
    try:
        # Begin transaction
        tx = conn.begin()

        # Insert/update entities
        if self.store.is_postgres:
            self._upsert_values(conn, values)
        else:
            self._store_values(conn, values)

        # Commit
        tx.commit()
        return

    except EXCEPTIONS as exc:
        # Rollback
        tx.rollback()

        # Exponential backoff
        time.sleep(attempt * random.random())

        # Reset connection pool
        self.store.engine.dispose()
```

**Handled Exceptions:**
- DatabaseError
- DisconnectionError
- OperationalError
- ResourceClosedError
- TimeoutError
- UndefinedTable (PostgreSQL-specific)

**Usage Example:**

```python
from ftmstore import init
import json

dataset = init("large-import")
bulk = dataset.bulk(size=5000)  # Larger buffer for performance

# Stream from file
with open("entities.json") as f:
    for line in f:
        entity = json.loads(line)
        bulk.put(entity, fragment="import-2024")

# Final flush
bulk.flush()

print(f"Imported {len(dataset)} entities")
```

**Source:** `ftmstore/loader.py:11-106`

### 4. CLI Module

**Purpose:** Command-line interface for store operations

**File:** `ftmstore/cli.py`

**Available Commands:**

| Command | Purpose | Required Args | Optional Args |
|---------|---------|---------------|---------------|
| `write` | Store entities from stdin/file | `-d/--dataset` | `-i/--infile`, `-o/--origin` |
| `iterate` | Retrieve merged entities | `-d/--dataset` | `-o/--outfile` |
| `aggregate` | Write then iterate | - | `-i/--infile`, `-o/--outfile` |
| `list` | Show all datasets | - | - |
| `delete` | Delete entities/dataset | `-d/--dataset` | `-o/--origin`, `-e/--entity` |

**Integration:**

The CLI is registered as a FollowTheMoney plugin:

```python
# setup.py
entry_points = {
    "followthemoney.cli": [
        "store = ftmstore.cli:cli"
    ]
}
```

This enables usage as: `ftm store <command>`

**Source:** `ftmstore/cli.py:9-118`

### 5. Utility Functions

**Purpose:** Helper functions for I/O and data handling

**File:** `ftmstore/utils.py`

**Key Functions:**

```python
def write_stream(dataset, file, origin=NULL_ORIGIN):
    """
    Read JSONL from file and write to dataset using bulk loader.

    Args:
        dataset: Dataset instance
        file: File handle or path
        origin: Data origin identifier
    """

def iterate_stream(dataset, file, entity_id=None):
    """
    Read aggregated entities from dataset and write JSONL to file.

    Args:
        dataset: Dataset instance
        file: File handle or path
        entity_id: Optional filter by entity ID
    """

def safe_fragment(fragment):
    """
    Create SHA1 hash of fragment for safe identification.

    Args:
        fragment: Fragment string

    Returns:
        SHA1 hex digest
    """
```

**Source:** `ftmstore/utils.py:8-41`

---

## Data Flow

### Write Flow (Entity Ingestion)

```
┌─────────────────┐
│  Input Source   │
│  (JSONL file)   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  CLI: ftm store │
│      write      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  write_stream() │
│   (utils.py)    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  BulkLoader     │
│   .put()        │
│  Buffer: 0/1000 │
└────────┬────────┘
         │ (accumulate)
         ▼
┌─────────────────┐
│  BulkLoader     │
│  Buffer: 1000   │
│  → flush()      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  DB-Specific    │
│  Insert Logic   │
├─────────────────┤
│ PostgreSQL:     │
│  ON CONFLICT    │
│  DO UPDATE      │
│                 │
│ SQLite:         │
│  INSERT +       │
│  UPDATE on fail │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Database Table │
│  ftm_<dataset>  │
│                 │
│ Unique Key:     │
│ (id, origin,    │
│  fragment)      │
└─────────────────┘
```

### Read Flow (Entity Retrieval and Aggregation)

```
┌─────────────────┐
│  Database Table │
│  ftm_<dataset>  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Dataset         │
│  .fragments()   │
│                 │
│ SELECT * FROM   │
│ ORDER BY id     │
└────────┬────────┘
         │ (stream)
         ▼
┌─────────────────┐
│ Dataset         │
│  .partials()    │
│                 │
│ JSON → Entity   │
│ Proxy objects   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Dataset         │
│  .iterate()     │
│                 │
│ Group by ID     │
│ Merge fragments │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ EntityProxy     │
│  .merge()       │
│                 │
│ Combine props:  │
│ - Union lists   │
│ - Newest wins   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Complete Entity │
│ (all fragments  │
│  merged)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ iterate_stream()│
│ Write JSONL     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Output File     │
│ (JSONL)         │
└─────────────────┘
```

### Fragment Merging Example

```python
# Fragment 1 (source-A)
{
    "id": "entity-123",
    "schema": "Person",
    "properties": {
        "name": ["John Doe"],
        "nationality": ["US"]
    }
}

# Fragment 2 (source-B)
{
    "id": "entity-123",
    "schema": "Person",
    "properties": {
        "name": ["John M. Doe"],  # Additional name variant
        "birthDate": ["1980-01-01"]
    }
}

# Merged Result
{
    "id": "entity-123",
    "schema": "Person",
    "properties": {
        "name": ["John Doe", "John M. Doe"],  # Union of lists
        "nationality": ["US"],
        "birthDate": ["1980-01-01"]
    }
}
```

---

## Storage Backends

### SQLite Backend

**Configuration:**
```python
database_uri = "sqlite:///path/to/database.db"
# Or in-memory:
database_uri = "sqlite://"
```

**Characteristics:**

| Aspect | Details |
|--------|---------|
| **File-based** | Single `.db` file on disk |
| **Dependencies** | None (built into Python) |
| **Concurrency** | Limited (file-level locking) |
| **JSON Type** | Standard `JSON` column type |
| **UPSERT** | Manual (INSERT + UPDATE on conflict) |
| **Use Cases** | Development, testing, small datasets |

**Insert Logic:**

```python
# SQLite doesn't have native UPSERT, so:
for value in values:
    # Try insert
    stmt = insert(self.table).values(value)
    conn.execute(stmt)

    # On conflict (duplicate key), update if newer
    stmt = (
        update(self.table)
        .where(self.table.c.id == value["id"])
        .where(self.table.c.origin == value["origin"])
        .where(self.table.c.fragment == value["fragment"])
        .where(self.table.c.timestamp < value["timestamp"])
        .values(
            entity=value["entity"],
            timestamp=value["timestamp"]
        )
    )
    conn.execute(stmt)
```

**Source:** `ftmstore/loader.py:90-106`

### PostgreSQL Backend

**Configuration:**
```python
database_uri = "postgresql://user:password@host:port/database"
```

**Installation:**
```bash
pip install followthemoney-store[postgresql]
```

**Characteristics:**

| Aspect | Details |
|--------|---------|
| **Server-based** | Client-server architecture |
| **Dependencies** | `psycopg2-binary>=2.7` |
| **Concurrency** | Full ACID, multi-client support |
| **JSON Type** | Binary `JSONB` (more efficient) |
| **UPSERT** | Native `ON CONFLICT DO UPDATE` |
| **Use Cases** | Production, large datasets, concurrent access |

**Insert Logic:**

```python
# PostgreSQL native UPSERT
stmt = insert(self.table).values(values)

# ON CONFLICT clause
stmt = stmt.on_conflict_do_update(
    index_elements=["id", "origin", "fragment"],
    set_={
        "entity": stmt.excluded.entity,
        "timestamp": stmt.excluded.timestamp,
    },
    where=self.table.c.timestamp < stmt.excluded.timestamp,
)

conn.execute(stmt)
```

**JSONB Advantages:**
- Binary storage (faster than text JSON)
- Indexable with GIN indexes
- More efficient queries on JSON fields

**Source:** `ftmstore/loader.py:60-89`

### Comparison Table

| Feature | SQLite | PostgreSQL |
|---------|--------|------------|
| **Setup Complexity** | Low (no setup) | Medium (server required) |
| **Performance (small)** | Excellent | Good |
| **Performance (large)** | Moderate | Excellent |
| **Concurrent Writes** | Poor | Excellent |
| **Storage Efficiency** | Good | Excellent (JSONB) |
| **Production Ready** | For small scale | Yes |
| **Backup** | Copy file | pg_dump |
| **Scaling** | Vertical only | Vertical + replication |

**Recommendation:**
- **Development/Testing:** SQLite
- **Production:** PostgreSQL

---

## API Documentation

### Python Library API

#### Initialization

```python
from ftmstore import init, get_dataset, get_store

# Method 1: Simple initialization
dataset = init("investigation-name")

# Method 2: With custom database
dataset = init(
    "investigation-name",
    database_uri="postgresql://user:pass@localhost/ftm"
)

# Method 3: Via get_dataset (cached)
dataset = get_dataset(
    "investigation-name",
    origin="primary-source",
    database_uri="postgresql://..."
)

# Method 4: Via Store
store = get_store("postgresql://...")
dataset = store.get("investigation-name")
```

#### Storing Entities

```python
# Single entity
entity = {
    "id": "unique-id",
    "schema": "Person",
    "properties": {
        "name": ["John Doe"],
        "nationality": ["US"]
    }
}

dataset.put(entity, fragment="source-1", origin="data-provider")

# Bulk loading
bulk = dataset.bulk(size=5000)

for entity in entity_stream:
    bulk.put(entity, fragment="import-batch-1")

bulk.flush()  # Don't forget final flush!
```

#### Retrieving Entities

```python
# Get single entity (merged)
entity = dataset.get("entity-id")
if entity:
    print(entity.caption)
    print(entity.properties)

# Iterate all entities
for entity in dataset.iterate():
    print(f"{entity.id}: {entity.schema.name}")

# Filter by entity ID(s)
entity_ids = ["id1", "id2", "id3"]
for entity in dataset.iterate(entity_id=entity_ids):
    process(entity)

# Get raw fragments (no merging)
for fragment_data in dataset.fragments(entity_ids="entity-id"):
    print(fragment_data["fragment"])
    print(fragment_data["origin"])
    print(fragment_data["entity"])

# Get EntityProxy objects (parsed but not merged)
for partial in dataset.partials(entity_id="entity-id"):
    print(partial.to_dict())
```

#### Deleting Data

```python
# Delete specific entity
dataset.delete(entity_id="entity-123")

# Delete all entities from a specific source
dataset.delete(origin="old-import")

# Delete specific fragment
dataset.delete(
    entity_id="entity-123",
    fragment="outdated-fragment"
)

# Drop entire dataset
dataset.drop()
```

#### Store Operations

```python
from ftmstore import get_store

store = get_store("postgresql://...")

# List all datasets
for dataset in store.all():
    print(f"Dataset: {dataset.name}")
    print(f"  Entities: {len(dataset)}")

# Close connections
store.close()
```

#### Configuration Options

```python
# Custom SQLAlchemy engine options
store = get_store(
    "postgresql://...",
    pool_size=10,          # Connection pool size
    max_overflow=20,       # Additional connections
    pool_recycle=3600,     # Recycle after 1 hour
    echo=True,             # Log SQL statements
)

# Custom bulk loader size
bulk = dataset.bulk(size=10000)  # Larger batches

# Custom origin and fragment
dataset.put(
    entity,
    fragment="import-2024-11",
    origin="official-registry"
)
```

### Complete Example

```python
from ftmstore import init
import json

# Initialize
dataset = init(
    "corruption-case-2024",
    database_uri="postgresql://localhost/investigations"
)

# Import from file
bulk = dataset.bulk(size=1000)

with open("entities.json") as f:
    for line in f:
        entity = json.loads(line)
        bulk.put(entity, fragment="initial-import")

bulk.flush()

print(f"Imported {len(dataset)} entities")

# Query specific entity
person = dataset.get("person-xyz")
if person:
    print(f"Name: {person.first('name')}")
    print(f"Country: {person.first('country')}")

# Export all entities
with open("export.json", "w") as f:
    for entity in dataset.iterate():
        f.write(json.dumps(entity.to_dict()) + "\n")

# Cleanup old data
dataset.delete(origin="deprecated-source")

# Close
dataset.store.close()
```

---

## Configuration

### Environment Variables

```bash
# Database connection URI (required for non-default)
export FTM_STORE_URI="postgresql://user:password@localhost:5432/ftmstore"
# Or for SQLite:
export FTM_STORE_URI="sqlite:///path/to/database.db"

# Table prefix (default: "ftm")
export FTM_STORE_PREFIX="investigation"
# Tables will be named: investigation_<dataset_name>
```

**Source:** `ftmstore/settings.py:4-7`

### Database URI Examples

```bash
# SQLite - File-based
sqlite:///absolute/path/to/database.db
sqlite:///relative/path/database.db
sqlite://  # In-memory

# PostgreSQL - Local
postgresql://localhost/database_name
postgresql://user:password@localhost/database_name
postgresql://user:password@localhost:5432/database_name

# PostgreSQL - Remote
postgresql://user:password@example.com:5432/database_name?sslmode=require

# PostgreSQL - With custom options
postgresql://user:pass@host/db?connect_timeout=10&application_name=ftmstore
```

### Docker Configuration

**File:** `docker-compose.yml`

```yaml
version: "3.7"

services:
  postgres:
    image: postgres:10.0
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: ftmstore
      POSTGRES_PASSWORD: ftmstore
      POSTGRES_DATABASE: ftmstore
    volumes:
      - postgres-data:/var/lib/postgresql/data

  ftmstore:
    build: .
    environment:
      FTM_STORE_URI: postgresql://ftmstore:ftmstore@postgres/ftmstore
    depends_on:
      - postgres

volumes:
  postgres-data:
```

**Usage:**
```bash
# Start services
docker-compose up -d

# Run tests
docker-compose run --rm ftmstore pytest

# Run CLI commands
docker-compose run --rm ftmstore ftm store list

# Stop services
docker-compose down
```

**Source:** `docker-compose.yml:1-35`

---

## Testing Strategy

### Test Framework

**Tool:** pytest 8.1.1

**Test Files:**
- `tests/test_sqlite.py` - SQLite backend tests
- `tests/test_postgres.py` - PostgreSQL backend tests
- `tests/test_io.py` - I/O stream operations

**Fixtures:**
- `tests/fixtures/entities` - Sample FollowTheMoney entities (5 entities)

### Running Tests

```bash
# Local (requires PostgreSQL)
pytest tests/

# Docker (recommended)
make build db test

# Specific test file
pytest tests/test_sqlite.py -v

# With coverage
pytest --cov=ftmstore tests/
```

**Source:** `Makefile:1-21`

### Test Coverage

#### SQLite Tests (`test_sqlite.py`)

```python
def test_sqlite():
    # Test dataset initialization
    dataset = init("TEST-US-OFAC", database_uri="sqlite://")

    # Test entity insertion
    dataset.put(entity1)
    assert len(dataset) == 1

    # Test fragment insertion
    dataset.put(entity1f, fragment="f")

    # Test retrieval
    retrieved = dataset.get("key1")
    assert retrieved.schema.name == "Person"

    # Test iteration
    entities = list(dataset.iterate())
    assert len(entities) == 3

    # Test filtering
    filtered = list(dataset.iterate(entity_id="key1"))
    assert len(filtered) == 1

    # Test cleanup
    dataset.drop()
```

**Tested Scenarios:**
- Dataset creation
- Entity storage (single and fragmented)
- Entity retrieval and merging
- Schema inheritance (Person → LegalEntity)
- Counting and iteration
- Entity ID filtering
- Dataset deletion

**Source:** `tests/test_sqlite.py:1-42`

#### PostgreSQL Tests (`test_postgres.py`)

```python
def test_postgres():
    # ... (basic tests as SQLite) ...

    # Test entity deletion
    dataset.delete(entity_id="key1")
    assert len(list(dataset.iterate(entity_id="key1"))) == 0

    # Test bulk loading
    bulk = dataset.bulk()
    bulk.put(entity1)
    bulk.put(entity1)  # Duplicate
    bulk.put(entity1f, fragment="f")
    bulk.flush()

    # Test multiple entity filtering
    both = ["key1", "key3"]
    assert len(list(dataset.iterate(entity_id=both))) == 2

    # Test fragment retrieval
    fragments = list(dataset.fragments(entity_ids="key1"))
    assert len(fragments) == 2
```

**Additional PostgreSQL-Specific Tests:**
- Multiple entity ID filtering
- Bulk loader duplicate handling
- Raw fragment retrieval
- Entity deletion verification

**Source:** `tests/test_postgres.py:1-64`

#### I/O Stream Tests (`test_io.py`)

```python
def test_input_output():
    # Setup
    dataset = init("TEST-IO", database_uri="sqlite://")
    fixture_path = Path("./tests/fixtures/entities")

    # Test write_stream
    with open(fixture_path) as f:
        write_stream(dataset, f)

    assert len(dataset) == 5  # From fixture file

    # Test iterate_stream
    output_path = "/tmp/output.json"
    with open(output_path, "w+b") as f:
        iterate_stream(dataset, f)

    # Verify output
    with open(output_path) as f:
        lines = f.readlines()

    assert len(lines) == 5

    # Cleanup
    dataset.drop()
```

**Tested Scenarios:**
- JSONL file reading
- Bulk import via write_stream
- Entity export via iterate_stream
- Round-trip data integrity

**Source:** `tests/test_io.py:1-32`

### Test Fixtures

**File:** `tests/fixtures/entities`

Sample entities (1 per line, JSONL format):

```json
{"id":"637427924ad445058bd0f19d67add26a.b97aa090345d3f0725a2135954cba8d51a912e54","schema":"Person","properties":{"name":["Carlos Danger"],"nationality":["us"]}}
{"id":"98c8d8d56eb241ccb0996a9e6f69007a.80b47167fc0bb2551b90583596a23a54d75608be","schema":"LegalEntity","properties":{"name":["Carlos Danger"],"country":["gb"]}}
{"id":"caa695fa11c44488b064aa22971fccdc.4a41a3439e6d2ab55fba7f7fec1d8be53de21fa2","schema":"Note","properties":{"entity":["fbc529fbcee44a588438cdb2f3ff9b3f.e4fae2145ec67c7ed22a2ab38932e7c004ed29f7"],"description":["note"]}}
{"id":"d8fa04818236482693955c2d74acb7e8.68311e6a7c472bd286c01bf578d3dfd04e8458bd","schema":"Person","properties":{"name":["Pure Risk"],"nationality":["us"]}}
{"id":"fbc529fbcee44a588438cdb2f3ff9b3f.e4fae2145ec67c7ed22a2ab38932e7c004ed29f7","schema":"Company","properties":{"name":["KwaZulu"],"alias":["kwazulu"]}}
```

**Schemas Covered:**
- Person
- LegalEntity
- Company
- Note

### CI/CD Pipeline

**GitHub Actions Workflow:** `.github/workflows/build.yml`

```yaml
name: build

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build and test
        run: |
          make build
          make db
          make test

      - name: Build distribution
        run: python setup.py sdist bdist_wheel

      - name: Publish to PyPI
        if: startsWith(github.ref, 'refs/tags/')
        uses: pypa/gh-action-pypi-publish@release/v1
        with:
          password: ${{ secrets.PYPI_API_TOKEN }}
```

**Triggers:**
- All pushes (test)
- Tag pushes (test + publish to PyPI)

**Source:** `.github/workflows/build.yml:1-30`

---

## Notable Features

### 1. Fragment-Based Entity Aggregation

**Concept:** Entities are stored as fragments from multiple sources and merged on retrieval.

**Benefits:**
- **Incremental Updates**: Add information without replacing entire entity
- **Multi-Source Integration**: Combine data from various sources
- **Data Lineage**: Track which source contributed which information
- **Conflict Resolution**: Timestamp-based "newest wins" strategy

**Example:**

```python
# Source A provides basic info
dataset.put({
    "id": "company-abc",
    "schema": "Company",
    "properties": {"name": ["ABC Corp"]}
}, fragment="registry", origin="companies-house")

# Source B provides additional info
dataset.put({
    "id": "company-abc",
    "schema": "Company",
    "properties": {
        "jurisdiction": ["US"],
        "incorporationDate": ["2020-01-01"]
    }
}, fragment="filings", origin="sec-edgar")

# Source C provides more names
dataset.put({
    "id": "company-abc",
    "schema": "Company",
    "properties": {"name": ["ABC Corporation", "ABC Ltd"]}
}, fragment="news", origin="media-mentions")

# Retrieve merged entity
company = dataset.get("company-abc")
# company.properties["name"] = ["ABC Corp", "ABC Corporation", "ABC Ltd"]
# company.properties["jurisdiction"] = ["US"]
# company.properties["incorporationDate"] = ["2020-01-01"]
```

### 2. Database Polymorphism

**Feature:** Single codebase supports multiple database backends with optimizations.

**Adaptations:**

| Aspect | SQLite | PostgreSQL |
|--------|--------|------------|
| JSON Type | `JSON` | `JSONB` (binary) |
| Insert Strategy | Manual conflict handling | Native `ON CONFLICT` |
| Connection Pooling | File-based | Full pooling support |
| Concurrency | Limited | Full ACID |

**Detection:**
```python
self.is_postgres = self.engine.dialect.name == "postgresql"
```

### 3. Resilient Bulk Loading

**Feature:** Automatic retry with exponential backoff for transient errors.

**Retry Strategy:**
```python
for attempt in range(10):
    try:
        # Execute transaction
        tx = conn.begin()
        # ... insert/update ...
        tx.commit()
        return  # Success
    except EXCEPTIONS:
        tx.rollback()
        sleep_time = attempt * random.random()
        time.sleep(sleep_time)
        self.store.engine.dispose()  # Reset pool
```

**Handled Error Types:**
- Network disconnections
- Database deadlocks
- Connection timeouts
- Resource exhaustion
- Table locking conflicts

**Maximum Backoff:** ~9 seconds (attempt 9 * random 0-1)

### 4. Origin and Fragment Tracking

**Feature:** Every entity fragment tracks its data source and fragment identifier.

**Database Columns:**
- `origin`: Data source (e.g., "companies-house", "sec-edgar")
- `fragment`: Fragment identifier (e.g., "import-2024-11", "update-batch-5")
- `timestamp`: When the fragment was stored

**Use Cases:**

```python
# Delete all data from a specific source
dataset.delete(origin="unreliable-source")

# Delete specific import batch
dataset.delete(fragment="failed-import-2024")

# Track data lineage
for fragment in dataset.fragments(entity_ids="entity-123"):
    print(f"Origin: {fragment['origin']}")
    print(f"Fragment: {fragment['fragment']}")
    print(f"Timestamp: {fragment['timestamp']}")
```

### 5. Streaming Architecture

**Feature:** Memory-efficient processing of large datasets.

**Implementation:**
```python
# Database streaming
conn = conn.execution_options(stream_results=True)
for row in conn.execute(stmt):
    yield row

# File streaming
for line in file:
    entity = json.loads(line)
    bulk.put(entity)
```

**Benefits:**
- Process datasets larger than available RAM
- Constant memory usage regardless of dataset size
- Supports pipelines (read → transform → write)

### 6. Timestamp-Based Conflict Resolution

**Feature:** Automatic resolution of conflicting entity data.

**Strategy:** Newer data always wins.

**Implementation:**
```sql
-- PostgreSQL
ON CONFLICT (id, origin, fragment)
DO UPDATE SET
    entity = excluded.entity,
    timestamp = excluded.timestamp
WHERE ftm_dataset.timestamp < excluded.timestamp

-- SQLite
UPDATE ftm_dataset
SET entity = ?, timestamp = ?
WHERE id = ? AND origin = ? AND fragment = ?
  AND timestamp < ?
```

**Example:**

```python
# First import (timestamp: 2024-01-01)
dataset.put({
    "id": "person-1",
    "properties": {"name": ["John Doe"]}
}, fragment="import-1")

# Later update (timestamp: 2024-06-01)
dataset.put({
    "id": "person-1",
    "properties": {"name": ["Jonathan Doe"]}
}, fragment="import-1")

# The newer name is stored

# Older data is ignored
dataset.put({
    "id": "person-1",
    "properties": {"name": ["Old Name"]}
}, fragment="import-1")  # With old timestamp

# The newer name from 2024-06-01 is retained
```

### 7. LRU Caching

**Feature:** Intelligent caching of store and dataset instances.

**Configuration:**
```python
@lru_cache(maxsize=6)
def get_store(database_uri, **config):
    return Store(database_uri=database_uri, **config)

@lru_cache(maxsize=128)
def get_dataset(name, origin, database_uri, **config):
    return store.get(name, origin=origin)
```

**Benefits:**
- Reuse database connections
- Reduce initialization overhead
- Improve performance for repeated access
- Configurable cache sizes

### 8. Schema-Agnostic Storage

**Feature:** Works with any FollowTheMoney schema without modification.

**Supported Schemas (examples):**
- Person
- Company
- Organization
- LegalEntity
- Payment
- Contract
- Ownership
- Directorship
- And 100+ more...

**Flexibility:**
```python
# Store any schema
dataset.put(person_entity)      # Schema: Person
dataset.put(company_entity)     # Schema: Company
dataset.put(payment_entity)     # Schema: Payment
dataset.put(ownership_entity)   # Schema: Ownership

# All stored in same table, differentiated by schema field
```

### 9. CLI Integration with FollowTheMoney

**Feature:** Seamless integration with FollowTheMoney ecosystem.

**Architecture:**
```python
# setup.py
entry_points = {
    "followthemoney.cli": [
        "store = ftmstore.cli:cli"
    ]
}
```

**Result:**
```bash
$ ftm --help
# ... shows 'store' as a subcommand ...

$ ftm store write -d my-dataset < entities.json
$ ftm store iterate -d my-dataset > output.json
```

**Pipeline Example:**
```bash
# Extract → Transform → Load → Export
cat raw-data.csv | \
  ftm map mapping.yml | \
  ftm store write -d investigation | \
  ftm store iterate | \
  alephclient write-entities -f investigation
```

---

## Technical Recommendations

### 1. Production Deployment

**Database:**
- Use PostgreSQL for production workloads
- Configure connection pooling:
  ```python
  store = get_store(
      "postgresql://...",
      pool_size=20,
      max_overflow=40,
      pool_recycle=3600,
      pool_pre_ping=True
  )
  ```
- Enable JSONB indexing:
  ```sql
  CREATE INDEX idx_entity_props
  ON ftm_investigation
  USING GIN (entity);
  ```

**Bulk Loading:**
- Use larger buffer sizes: `dataset.bulk(size=10000)`
- Process in batches to avoid memory issues
- Monitor retry rates to detect systemic issues

**Monitoring:**
- Track dataset sizes: `len(dataset)`
- Monitor database connection pool utilization
- Log retry attempts for debugging

### 2. Schema Management

**Fragment Strategy:**
- Use meaningful fragment names: `"import-2024-11-15"` not `"f1"`
- Use consistent origin identifiers
- Document fragment naming conventions

**Example Convention:**
```python
fragment_name = f"{source_name}-{import_date}-{batch_number}"
# "companies-house-2024-11-15-001"

origin_name = f"{data_provider}-{dataset_type}"
# "uk-government-official-registry"
```

### 3. Data Quality

**Validation:**
```python
from followthemoney import model

# Validate before storing
entity = model.get_proxy(entity_dict)
if not entity.schema:
    log.error(f"Invalid schema: {entity_dict}")
    continue

dataset.put(entity, fragment=fragment_name)
```

**Error Handling:**
```python
# Use skip_errors for robustness
for entity in dataset.iterate(skip_errors=True):
    try:
        process(entity)
    except Exception as e:
        log.error(f"Failed to process {entity.id}: {e}")
```

### 4. Performance Optimization

**Indexing:**
```sql
-- PostgreSQL recommendations
CREATE INDEX idx_entity_id ON ftm_dataset(id);
CREATE INDEX idx_origin ON ftm_dataset(origin);
CREATE INDEX idx_timestamp ON ftm_dataset(timestamp DESC);
```

**Batch Processing:**
```python
# Process in chunks
CHUNK_SIZE = 1000
entity_ids = get_all_entity_ids()

for i in range(0, len(entity_ids), CHUNK_SIZE):
    chunk = entity_ids[i:i+CHUNK_SIZE]
    for entity in dataset.iterate(entity_id=chunk):
        process(entity)
```

**Connection Management:**
```python
# Always close stores when done
try:
    store = get_store(uri)
    # ... operations ...
finally:
    store.close()
```

### 5. Backup and Recovery

**SQLite:**
```bash
# Backup
cp database.db database.backup.db

# Restore
cp database.backup.db database.db
```

**PostgreSQL:**
```bash
# Backup
pg_dump -Fc ftmstore > backup.dump

# Restore
pg_restore -d ftmstore backup.dump

# Incremental backup (continuous archiving)
# Configure WAL archiving in postgresql.conf
```

### 6. Testing Strategy

**Unit Tests:**
```python
import pytest
from ftmstore import init

def test_entity_storage():
    dataset = init("test", database_uri="sqlite://")
    # ... test logic ...
    dataset.drop()  # Always cleanup

@pytest.fixture
def dataset():
    ds = init("test-fixture", database_uri="sqlite://")
    yield ds
    ds.drop()
```

**Integration Tests:**
```python
# Use test-specific database
TEST_URI = "postgresql://localhost/ftmstore_test"

def test_with_postgres():
    dataset = init("integration-test", database_uri=TEST_URI)
    # ... test logic ...
    dataset.drop()
```

### 7. Migration Strategy

**From SQLite to PostgreSQL:**

```python
from ftmstore import get_store

# Source (SQLite)
sqlite_store = get_store("sqlite:///old.db")

# Target (PostgreSQL)
pg_store = get_store("postgresql://localhost/ftm")

# Migrate each dataset
for sqlite_dataset in sqlite_store.all():
    pg_dataset = pg_store.get(sqlite_dataset.name)

    # Copy all entities
    bulk = pg_dataset.bulk(size=5000)
    for fragment in sqlite_dataset.fragments():
        bulk.put(
            fragment["entity"],
            fragment=fragment["fragment"],
            origin=fragment["origin"]
        )
    bulk.flush()

    print(f"Migrated {sqlite_dataset.name}: {len(pg_dataset)} entities")

# Cleanup
sqlite_store.close()
pg_store.close()
```

### 8. Debugging

**Enable SQL Logging:**
```python
import logging

logging.basicConfig()
logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)

store = get_store("postgresql://...", echo=True)
```

**Inspect Fragments:**
```python
# See all fragments for an entity
for fragment in dataset.fragments(entity_ids="entity-123"):
    print(f"Origin: {fragment['origin']}")
    print(f"Fragment: {fragment['fragment']}")
    print(f"Timestamp: {fragment['timestamp']}")
    print(f"Data: {fragment['entity']}")
    print("---")
```

**Check Database State:**
```python
from sqlalchemy import inspect

inspector = inspect(store.engine)
tables = inspector.get_table_names()
print(f"Tables: {tables}")

for table in tables:
    columns = inspector.get_columns(table)
    print(f"{table}: {[c['name'] for c in columns]}")
```

---

## Conclusion

The **followthemoney-store** library provides a robust, production-ready solution for persisting FollowTheMoney entity data. Its fragment-based architecture, multi-database support, and resilient bulk loading make it ideal for investigative journalism projects dealing with complex, multi-source data integration.

**Key Strengths:**
- Fragment-based entity aggregation
- Production-ready PostgreSQL support
- Resilient error handling
- Memory-efficient streaming
- Comprehensive testing
- Clean, well-documented API

**Ideal Use Cases:**
- Investigative journalism data lakes
- Multi-source entity resolution
- Large-scale data integration projects
- Data provenance tracking

**Getting Started:**
```bash
pip install followthemoney-store[postgresql]
export FTM_STORE_URI="postgresql://localhost/investigations"
ftm store write -d my-investigation < entities.json
```

For more information:
- Repository: https://github.com/alephdata/followthemoney-store
- FollowTheMoney: https://followthemoney.tech
- OCCRP: https://www.occrp.org
