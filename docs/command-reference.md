# FollowTheMoney-Store Command Reference

Complete reference for all CLI commands with detailed usage examples.

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Command Overview](#command-overview)
4. [Command Details](#command-details)
   - [ftm store write](#ftm-store-write)
   - [ftm store iterate](#ftm-store-iterate)
   - [ftm store aggregate](#ftm-store-aggregate)
   - [ftm store list](#ftm-store-list)
   - [ftm store delete](#ftm-store-delete)
5. [Common Workflows](#common-workflows)
6. [Error Handling](#error-handling)
7. [Performance Tips](#performance-tips)

---

## Installation

### Basic Installation

```bash
pip install followthemoney-store
```

### With PostgreSQL Support

```bash
pip install followthemoney-store[postgresql]
```

### From Source

```bash
git clone https://github.com/alephdata/followthemoney-store.git
cd followthemoney-store
pip install -e .
```

### Verify Installation

```bash
ftm store --help
```

---

## Configuration

### Environment Variables

The following environment variables control the store behavior:

```bash
# Database connection URI (required for non-SQLite)
export FTM_STORE_URI="postgresql://user:password@localhost:5432/ftmstore"

# Or for SQLite (default)
export FTM_STORE_URI="sqlite:///path/to/database.db"

# Table prefix (default: "ftm")
export FTM_STORE_PREFIX="investigation"
```

### Database URI Formats

**SQLite:**
```bash
# Absolute path
export FTM_STORE_URI="sqlite:////absolute/path/to/database.db"

# Relative path
export FTM_STORE_URI="sqlite:///relative/path/database.db"

# In-memory (testing only)
export FTM_STORE_URI="sqlite://"
```

**PostgreSQL:**
```bash
# Basic
export FTM_STORE_URI="postgresql://localhost/database_name"

# With credentials
export FTM_STORE_URI="postgresql://user:password@localhost/database_name"

# With port
export FTM_STORE_URI="postgresql://user:password@localhost:5432/database_name"

# With SSL
export FTM_STORE_URI="postgresql://user:password@host/db?sslmode=require"
```

---

## Command Overview

| Command | Purpose | Input | Output |
|---------|---------|-------|--------|
| `write` | Store entities in database | JSONL from stdin/file | Status messages |
| `iterate` | Retrieve merged entities | Dataset name | JSONL to stdout/file |
| `aggregate` | Write then iterate | JSONL from stdin/file | JSONL to stdout/file |
| `list` | Show all datasets | None | Dataset list |
| `delete` | Delete entities/dataset | Entity ID, origin, or dataset | Status message |

---

## Command Details

### ftm store write

**Purpose:** Store FollowTheMoney entities from JSONL input into a dataset.

**Syntax:**
```bash
ftm store write -d DATASET [OPTIONS]
```

**Options:**

| Flag | Long Form | Description | Required | Default |
|------|-----------|-------------|----------|---------|
| `-d` | `--dataset` | Dataset name | Yes | - |
| `-i` | `--infile` | Input file path | No | stdin |
| `-o` | `--origin` | Data origin identifier | No | "null" |

**Examples:**

**1. Basic Usage - Read from stdin:**
```bash
cat entities.json | ftm store write -d my-investigation
```

**2. Read from file:**
```bash
ftm store write -d my-investigation -i entities.json
```

**3. Specify data origin:**
```bash
ftm store write -d corruption-case -i leaked-docs.json -o "panama-papers"
```

**4. Pipeline from mapping:**
```bash
cat companies.csv | ftm map mapping.yml | ftm store write -d companies-2024
```

**5. Multiple sources into one dataset:**
```bash
# Source 1
ftm store write -d investigation -i source-a.json -o "official-registry"

# Source 2
ftm store write -d investigation -i source-b.json -o "leaked-documents"

# Source 3
ftm store write -d investigation -i source-c.json -o "media-reports"
```

**6. Large file import:**
```bash
# Use pv to monitor progress
pv large-entities.json | ftm store write -d large-import
```

**Input Format:**

Entities must be in JSONL format (one JSON object per line):

```json
{"id":"person-1","schema":"Person","properties":{"name":["John Doe"],"nationality":["US"]}}
{"id":"company-1","schema":"Company","properties":{"name":["Acme Corp"],"jurisdiction":["US"]}}
{"id":"payment-1","schema":"Payment","properties":{"amount":["1000000"],"currency":["USD"]}}
```

**Output:**

```
Wrote 1000 entities to dataset 'my-investigation'
```

**Error Handling:**

```bash
# Redirect errors to file
ftm store write -d test -i entities.json 2> errors.log

# Continue on errors (entities are validated by ftm library)
cat entities.json | ftm store write -d test || echo "Some entities failed"
```

---

### ftm store iterate

**Purpose:** Retrieve and output merged entities from a dataset.

**Syntax:**
```bash
ftm store iterate -d DATASET [OPTIONS]
```

**Options:**

| Flag | Long Form | Description | Required | Default |
|------|-----------|-------------|----------|---------|
| `-d` | `--dataset` | Dataset name | Yes | - |
| `-o` | `--outfile` | Output file path | No | stdout |

**Examples:**

**1. Basic Usage - Write to stdout:**
```bash
ftm store iterate -d my-investigation
```

**2. Write to file:**
```bash
ftm store iterate -d my-investigation -o output.json
```

**3. Count entities:**
```bash
ftm store iterate -d my-investigation | wc -l
```

**4. Search entities:**
```bash
ftm store iterate -d my-investigation | grep "John Doe"
```

**5. Pipeline to Aleph:**
```bash
ftm store iterate -d investigation | alephclient write-entities -f investigation
```

**6. Pretty print entities:**
```bash
ftm store iterate -d investigation | jq '.'
```

**7. Filter by schema:**
```bash
ftm store iterate -d investigation | jq 'select(.schema == "Person")'
```

**8. Extract specific properties:**
```bash
ftm store iterate -d investigation | \
  jq -r '"\(.id)\t\(.properties.name[0])\t\(.schema)"'
```

**9. Export to CSV:**
```bash
ftm store iterate -d investigation | \
  jq -r '[ .id, .schema, .properties.name[0] ] | @csv' > entities.csv
```

**10. Statistics:**
```bash
# Count by schema type
ftm store iterate -d investigation | \
  jq -r '.schema' | \
  sort | \
  uniq -c | \
  sort -rn
```

**Output Format:**

Entities are output in JSONL format (one JSON object per line):

```json
{"id":"person-1","schema":"Person","properties":{"name":["John Doe","J. Doe"],"nationality":["US"]}}
{"id":"company-1","schema":"Company","properties":{"name":["Acme Corp"],"jurisdiction":["US"]}}
```

**Notes:**
- Entities are automatically merged from all fragments
- Properties from multiple fragments are combined
- Duplicate property values are deduplicated

---

### ftm store aggregate

**Purpose:** Combined write and iterate operation - useful for deduplication and merging.

**Syntax:**
```bash
ftm store aggregate [OPTIONS]
```

**Options:**

| Flag | Long Form | Description | Required | Default |
|------|-----------|-------------|----------|---------|
| `-i` | `--infile` | Input file path | No | stdin |
| `-o` | `--outfile` | Output file path | No | stdout |

**Examples:**

**1. Basic deduplication:**
```bash
cat entities-with-duplicates.json | ftm store aggregate > deduplicated.json
```

**2. File to file:**
```bash
ftm store aggregate -i input.json -o output.json
```

**3. Merge entities from multiple files:**
```bash
cat file1.json file2.json file3.json | ftm store aggregate > merged.json
```

**4. Pipeline integration:**
```bash
cat raw-data.csv | \
  ftm map mapping.yml | \
  ftm store aggregate | \
  alephclient write-entities -f dataset
```

**How It Works:**

1. Creates a temporary in-memory SQLite database
2. Writes all input entities to the temporary dataset
3. Iterates the dataset (merging fragments)
4. Outputs merged entities

**Use Cases:**
- Deduplicating entity files
- Merging partial entity information
- Testing entity mappings
- Quick entity aggregation without persistent storage

**Notes:**
- Uses in-memory SQLite (no persistent storage)
- Suitable for small to medium datasets
- For large datasets, use `write` followed by `iterate`

---

### ftm store list

**Purpose:** List all datasets in the store with entity counts.

**Syntax:**
```bash
ftm store list
```

**Options:**

None.

**Examples:**

**1. List all datasets:**
```bash
ftm store list
```

**2. Count datasets:**
```bash
ftm store list | wc -l
```

**3. Find specific dataset:**
```bash
ftm store list | grep "corruption"
```

**Output Format:**

```
Dataset: investigation-2023 (1523 entities)
Dataset: panama-papers (5847 entities)
Dataset: companies-registry (12394 entities)
```

**Scripting Example:**

```bash
#!/bin/bash
# Export all datasets

for dataset in $(ftm store list | awk '{print $2}'); do
    echo "Exporting $dataset..."
    ftm store iterate -d "$dataset" -o "${dataset}.json"
done
```

---

### ftm store delete

**Purpose:** Delete entities from a dataset or drop entire dataset.

**Syntax:**
```bash
ftm store delete -d DATASET [OPTIONS]
```

**Options:**

| Flag | Long Form | Description | Required | Default |
|------|-----------|-------------|----------|---------|
| `-d` | `--dataset` | Dataset name | Yes | - |
| `-e` | `--entity` | Entity ID to delete | No | - |
| `-o` | `--origin` | Origin to delete | No | - |

**Examples:**

**1. Delete specific entity:**
```bash
ftm store delete -d investigation -e "person-123"
```

**2. Delete all entities from a specific origin:**
```bash
ftm store delete -d investigation -o "unreliable-source"
```

**3. Drop entire dataset:**
```bash
ftm store delete -d old-investigation
```

**4. Bulk delete entities:**
```bash
#!/bin/bash
# Delete multiple entities from file

while read entity_id; do
    ftm store delete -d investigation -e "$entity_id"
done < entities-to-delete.txt
```

**5. Delete old imports:**
```bash
# If using dated origins
ftm store delete -d investigation -o "import-2023-01"
```

**Warning:**
- Delete operations are permanent
- No confirmation prompt
- Always backup before bulk deletes

**Verification:**

```bash
# Before delete
ftm store iterate -d investigation | wc -l

# Delete
ftm store delete -d investigation -o "old-source"

# After delete
ftm store iterate -d investigation | wc -l
```

---

## Common Workflows

### Workflow 1: Basic Data Import

```bash
# 1. Set up environment
export FTM_STORE_URI="postgresql://localhost/investigations"

# 2. Import data
cat entities.json | ftm store write -d case-2024

# 3. Verify import
ftm store list

# 4. Check entity count
ftm store iterate -d case-2024 | wc -l

# 5. Export sample
ftm store iterate -d case-2024 | head -10 | jq '.'
```

### Workflow 2: Multi-Source Integration

```bash
# Import from multiple sources
ftm store write -d investigation -i source-a.json -o "public-records"
ftm store write -d investigation -i source-b.json -o "leaked-docs"
ftm store write -d investigation -i source-c.json -o "media"

# Export merged result
ftm store iterate -d investigation -o merged-investigation.json

# Statistics by origin
ftm store iterate -d investigation | \
  jq -r '.id' | \
  sort -u | \
  wc -l
```

### Workflow 3: CSV to FtM to Store

```bash
# Step 1: Create mapping file (mapping.yml)
cat > mapping.yml << 'EOF'
entities:
  person:
    schema: Person
    keys:
      - id
    properties:
      name:
        column: full_name
      nationality:
        column: country
      birthDate:
        column: dob
EOF

# Step 2: Convert and store
cat people.csv | \
  ftm map mapping.yml | \
  ftm store write -d people-database

# Step 3: Verify
ftm store iterate -d people-database | head -5 | jq '.'
```

### Workflow 4: Incremental Updates

```bash
# Initial import
ftm store write -d companies -i initial-data.json -o "import-2024-01"

# Update with new data (merges with existing)
ftm store write -d companies -i updates.json -o "import-2024-02"

# More updates
ftm store write -d companies -i more-updates.json -o "import-2024-03"

# Export complete merged dataset
ftm store iterate -d companies -o complete-companies.json
```

### Workflow 5: Data Quality Check

```bash
#!/bin/bash
# Check data quality

DATASET="investigation"

echo "=== Dataset Statistics ==="
ftm store iterate -d "$DATASET" | \
  jq -r '.schema' | \
  sort | \
  uniq -c | \
  sort -rn

echo -e "\n=== Entities Without Names ==="
ftm store iterate -d "$DATASET" | \
  jq 'select(.properties.name == null or .properties.name == []) | .id' | \
  head -10

echo -e "\n=== Schema Distribution ==="
ftm store iterate -d "$DATASET" | \
  jq -r '.schema' | \
  sort | \
  uniq -c | \
  awk '{print $2": "$1}'
```

### Workflow 6: Migration Between Databases

```bash
#!/bin/bash
# Migrate from SQLite to PostgreSQL

# Export from SQLite
export FTM_STORE_URI="sqlite:///old-database.db"
ftm store iterate -d investigation -o backup.json

# Import to PostgreSQL
export FTM_STORE_URI="postgresql://localhost/ftmstore"
ftm store write -d investigation -i backup.json

# Verify counts match
export FTM_STORE_URI="sqlite:///old-database.db"
OLD_COUNT=$(ftm store iterate -d investigation | wc -l)

export FTM_STORE_URI="postgresql://localhost/ftmstore"
NEW_COUNT=$(ftm store iterate -d investigation | wc -l)

echo "Old: $OLD_COUNT, New: $NEW_COUNT"
```

### Workflow 7: Entity Deduplication

```bash
# Method 1: Using aggregate
cat entities-with-dupes.json | ftm store aggregate > clean.json

# Method 2: Using temporary dataset
ftm store write -d temp-dedup -i entities-with-dupes.json
ftm store iterate -d temp-dedup -o clean.json
ftm store delete -d temp-dedup
```

### Workflow 8: Integration with Aleph

```bash
#!/bin/bash
# Complete pipeline to Aleph

DATASET="investigation-2024"
ALEPH_COLLECTION="investigation-2024"

# 1. Import to store
cat raw-entities.json | ftm store write -d "$DATASET"

# 2. Process and enhance (example)
ftm store iterate -d "$DATASET" | \
  # Add custom processing here
  ftm store write -d "${DATASET}-processed"

# 3. Upload to Aleph
ftm store iterate -d "${DATASET}-processed" | \
  alephclient write-entities -f "$ALEPH_COLLECTION"

echo "Uploaded to Aleph collection: $ALEPH_COLLECTION"
```

### Workflow 9: Batch Processing Large Files

```bash
#!/bin/bash
# Process large file in chunks

CHUNK_SIZE=10000
INPUT="large-entities.json"
DATASET="large-import"

# Split into chunks
split -l $CHUNK_SIZE "$INPUT" chunk_

# Process each chunk
for chunk in chunk_*; do
    echo "Processing $chunk..."
    ftm store write -d "$DATASET" -i "$chunk" -o "batch-$(date +%Y%m%d-%H%M%S)"
    rm "$chunk"
done

echo "Total entities: $(ftm store iterate -d $DATASET | wc -l)"
```

### Workflow 10: Regular Backup

```bash
#!/bin/bash
# Backup script

BACKUP_DIR="/backups/ftmstore"
DATE=$(date +%Y%m%d)

mkdir -p "$BACKUP_DIR"

# Backup each dataset
for dataset in $(ftm store list | awk '{print $2}'); do
    echo "Backing up $dataset..."
    ftm store iterate -d "$dataset" -o "$BACKUP_DIR/${dataset}_${DATE}.json"
    gzip "$BACKUP_DIR/${dataset}_${DATE}.json"
done

echo "Backup complete: $BACKUP_DIR"
```

---

## Error Handling

### Common Errors and Solutions

**1. Connection Errors**

```bash
# Error: Could not connect to database
# Solution: Check FTM_STORE_URI

echo $FTM_STORE_URI
# Verify database is running (PostgreSQL)
pg_isready -h localhost
```

**2. Permission Errors**

```bash
# Error: Permission denied on table
# Solution: Grant permissions

psql -d ftmstore -c "GRANT ALL ON ALL TABLES IN SCHEMA public TO ftmstore_user;"
```

**3. Invalid JSON**

```bash
# Error: Invalid JSON in input
# Solution: Validate JSON

# Check for invalid JSON lines
jq empty < entities.json || echo "Invalid JSON"

# Find problematic lines
while IFS= read -r line; do
    echo "$line" | jq empty || echo "Error on line: $line"
done < entities.json
```

**4. Dataset Not Found**

```bash
# Error: Dataset not found
# Solution: List available datasets

ftm store list

# Create dataset by writing to it
ftm store write -d new-dataset -i entities.json
```

**5. Out of Memory**

```bash
# Error: Memory error on large files
# Solution: Process in chunks

split -l 10000 large-file.json chunk_
for chunk in chunk_*; do
    ftm store write -d dataset -i "$chunk"
done
```

---

## Performance Tips

### 1. Bulk Loading

For large imports, use pipes instead of files when possible:

```bash
# Faster
cat large.json | ftm store write -d dataset

# Slower (file I/O overhead)
ftm store write -d dataset -i large.json
```

### 2. PostgreSQL Optimization

```sql
-- Create indexes for better performance
CREATE INDEX idx_entity_id ON ftm_investigation(id);
CREATE INDEX idx_origin ON ftm_investigation(origin);
CREATE INDEX idx_fragment ON ftm_investigation(fragment);

-- Use JSONB GIN index for entity searches
CREATE INDEX idx_entity_gin ON ftm_investigation USING GIN (entity);
```

### 3. Batch Processing

Process large datasets in batches:

```bash
#!/bin/bash
BATCH_SIZE=50000

ftm store iterate -d large-dataset | \
  split -l $BATCH_SIZE - batch_

for batch in batch_*; do
    process_batch "$batch"
done
```

### 4. Parallel Processing

Use GNU parallel for multiple datasets:

```bash
ftm store list | \
  awk '{print $2}' | \
  parallel -j 4 "ftm store iterate -d {} -o {}.json"
```

### 5. Compression

Compress large exports:

```bash
ftm store iterate -d large-dataset | gzip > dataset.json.gz

# Later decompress and use
zcat dataset.json.gz | ftm store write -d restored-dataset
```

### 6. Progress Monitoring

Use `pv` to monitor progress:

```bash
# Install pv
apt-get install pv  # or brew install pv

# Monitor input
pv large-entities.json | ftm store write -d dataset

# Monitor output
ftm store iterate -d dataset | pv -l > output.json
```

---

## Advanced Usage

### Custom Scripts

**Python Script Example:**

```python
#!/usr/bin/env python3
from ftmstore import init
import sys
import json

# Initialize dataset
dataset = init("my-dataset")

# Process from stdin
bulk = dataset.bulk(size=1000)

for line in sys.stdin:
    entity = json.loads(line)
    bulk.put(entity, fragment="python-import")

bulk.flush()

print(f"Imported {len(dataset)} entities", file=sys.stderr)
```

**Bash Helper Functions:**

```bash
# ~/.bashrc or ~/.zshrc

# Quick dataset stats
ftm-stats() {
    local dataset=$1
    echo "Dataset: $dataset"
    echo "Total entities: $(ftm store iterate -d $dataset | wc -l)"
    echo "Schema distribution:"
    ftm store iterate -d $dataset | jq -r '.schema' | sort | uniq -c | sort -rn
}

# Quick export
ftm-export() {
    local dataset=$1
    local output="${dataset}_$(date +%Y%m%d).json"
    ftm store iterate -d $dataset -o $output
    echo "Exported to: $output"
}

# Quick backup
ftm-backup() {
    local backup_dir="$HOME/ftm-backups/$(date +%Y%m%d)"
    mkdir -p "$backup_dir"
    for dataset in $(ftm store list | awk '{print $2}'); do
        ftm store iterate -d "$dataset" | gzip > "$backup_dir/${dataset}.json.gz"
    done
    echo "Backed up to: $backup_dir"
}
```

---

## Troubleshooting

### Debug Mode

Enable SQLAlchemy logging:

```python
import logging
logging.basicConfig()
logging.getLogger('sqlalchemy.engine').setLevel(logging.INFO)
```

### Check Database Contents

```bash
# PostgreSQL
psql -d ftmstore -c "SELECT tablename FROM pg_tables WHERE schemaname='public';"
psql -d ftmstore -c "SELECT COUNT(*) FROM ftm_investigation;"

# SQLite
sqlite3 database.db ".tables"
sqlite3 database.db "SELECT COUNT(*) FROM ftm_investigation;"
```

### Validate Entities

```bash
# Check entity structure
ftm store iterate -d dataset | jq 'select(.id == null)' | head

# Validate FtM schema
ftm store iterate -d dataset | ftm validate
```

---

## Additional Resources

- **FollowTheMoney CLI:** `ftm --help`
- **Documentation:** https://github.com/alephdata/followthemoney-store
- **FtM Docs:** https://followthemoney.tech
- **Aleph:** https://docs.alephdata.org

---

**Last Updated:** 2025-11-16
**Version:** 1.0
