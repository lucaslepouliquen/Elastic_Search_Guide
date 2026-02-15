# Elasticsearch - Concise Guide for DevOps Interview

## Table of Contents
1. [Introduction](#introduction)
2. [Core Concepts](#core-concepts)
3. [Architecture](#architecture)
4. [Indexing and Search](#indexing-and-search)
5. [Queries](#queries)
6. [DevOps Operations](#devops-operations)
7. [Performance and Optimization](#performance-and-optimization)
8. [Monitoring](#monitoring)
9. [High Availability](#high-availability)
10. [Essential Commands](#essential-commands)

---

## Introduction

### What is Elasticsearch?

**Definition:** Distributed search and analytics engine based on Apache Lucene

**Main functions:**
- Full-text search
- Log analysis (with ELK stack)
- Metrics and monitoring
- Real-time data analysis

**ELK Stack:**
```
Logstash → Elasticsearch → Kibana
(Collect)   (Index)        (Visualize)
```

**Use cases:**
- Application log centralization
- Search engine (e-commerce, documentation)
- Infrastructure monitoring (metrics)
- Security analysis (SIEM)

---

## Core Concepts

### 1. Document

**Definition:** Basic unit of data in Elasticsearch (equivalent to a row in SQL)

**Format:** JSON

**Example:**
```json
{
  "_index": "logs-app",
  "_id": "1",
  "_source": {
    "timestamp": "2024-02-15T10:30:00",
    "level": "ERROR",
    "message": "Connection timeout",
    "service": "api-backend",
    "host": "web-01"
  }
}
```

---

### 2. Index

**Definition:** Collection of similar documents (equivalent to a table in SQL)

**Characteristics:**
- Lowercase name
- Can contain millions of documents
- Optimized for search

**Examples:**
- `logs-app-2024.02.15` (daily logs)
- `products` (product catalog)
- `users` (users)

---

### 3. Mapping

**Definition:** Schema defining document structure and field types

**Common field types:**
- `text`: Analyzed text for full-text search
- `keyword`: Non-analyzed string (exact match, filters, aggregations)
- `date`: Date/timestamp
- `long`, `integer`, `float`: Numbers
- `boolean`: true/false
- `object`: Nested JSON object
- `nested`: Array of objects

**Example:**
```json
{
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "level": { "type": "keyword" },
      "message": { "type": "text" },
      "service": { "type": "keyword" },
      "response_time": { "type": "long" }
    }
  }
}
```

---

### 4. Shard

**Definition:** Fragment of an index distributed across one or more nodes

**Types:**

**Primary Shard:**
- Main shard containing data
- Number set at index creation (non-modifiable)

**Replica Shard:**
- Copy of a primary shard
- For high availability and read performance
- Number modifiable after creation

**Example configuration:**
```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}
```

**Result:** 3 primary shards + 3 replica shards = 6 total shards

---

### 5. Node

**Definition:** Elasticsearch instance (server)

**Node types:**

**Master Node:**
- Manages cluster (index creation/deletion, tracking nodes)
- No data storage

**Data Node:**
- Stores data (shards)
- Executes searches and aggregations

**Coordinating Node:**
- Routes requests to appropriate nodes
- Aggregates results

**Ingest Node:**
- Pre-processes documents before indexing
- Pipelines (parsers, transformations)

---

### 6. Cluster

**Definition:** Collection of Elasticsearch nodes

**Characteristics:**
- Unique name
- Auto-elected master
- Automatic shard distribution
- Automatic rebalancing

---

## Architecture

### Typical cluster (3 nodes)

```
┌─────────────────────────────────────────┐
│            CLUSTER: prod-es             │
│                                         │
│  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │ Node 1   │  │ Node 2   │  │ Node 3 ││
│  │ (Master) │  │          │  │        ││
│  │          │  │          │  │        ││
│  │ Shard 0P │  │ Shard 1P │  │Shard 2P││
│  │ Shard 1R │  │ Shard 2R │  │Shard 0R││
│  └──────────┘  └──────────┘  └────────┘│
└─────────────────────────────────────────┘

P = Primary Shard
R = Replica Shard
```

**Benefits:**
- If one node fails, replicas ensure continuity
- Requests distributed across all nodes

---

### Indexing flow

```
Application
    ↓
POST /logs-app/_doc
    ↓
Coordinating Node
    ↓
Determines shard (hash of _id)
    ↓
Primary Shard (indexing)
    ↓
Replica Shards (replication)
    ↓
Success returned
```

---

### Search flow

```
Application
    ↓
GET /logs-app/_search
    ↓
Coordinating Node
    ↓
Sends request to ALL shards (primary or replica)
    ↓
Each shard searches locally
    ↓
Results aggregated by Coordinating Node
    ↓
Top N results returned
```

---

## Indexing and Search

### 1. Create an index

```bash
PUT /logs-app
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "level": { "type": "keyword" },
      "message": { "type": "text" },
      "service": { "type": "keyword" }
    }
  }
}
```

---

### 2. Index a document

**With auto ID:**
```bash
POST /logs-app/_doc
{
  "timestamp": "2024-02-15T10:30:00",
  "level": "ERROR",
  "message": "Connection failed",
  "service": "api"
}
```

**With specific ID:**
```bash
PUT /logs-app/_doc/1
{
  "timestamp": "2024-02-15T10:30:00",
  "level": "ERROR",
  "message": "Connection failed"
}
```

---

### 3. Simple search

**All documents:**
```bash
GET /logs-app/_search
```

**Match query (full-text):**
```bash
GET /logs-app/_search
{
  "query": {
    "match": {
      "message": "connection failed"
    }
  }
}
```

**Term query (exact match):**
```bash
GET /logs-app/_search
{
  "query": {
    "term": {
      "level": "ERROR"
    }
  }
}
```

---

### 4. Filters

**Range:**
```bash
GET /logs-app/_search
{
  "query": {
    "range": {
      "timestamp": {
        "gte": "2024-02-15T00:00:00",
        "lte": "2024-02-15T23:59:59"
      }
    }
  }
}
```

**Bool query (combinations):**
```bash
GET /logs-app/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "message": "error" } }
      ],
      "filter": [
        { "term": { "service": "api" } },
        { "range": { "timestamp": { "gte": "now-1h" } } }
      ],
      "must_not": [
        { "term": { "level": "DEBUG" } }
      ]
    }
  }
}
```

**Bool clauses:**
- `must`: Must match (contributes to score)
- `filter`: Must match (no scoring, faster)
- `should`: Should match (score bonus)
- `must_not`: Must not match

---

### 5. Aggregations

**Count by log level:**
```bash
GET /logs-app/_search
{
  "size": 0,
  "aggs": {
    "levels": {
      "terms": {
        "field": "level"
      }
    }
  }
}
```

**Average response time:**
```bash
GET /logs-app/_search
{
  "size": 0,
  "aggs": {
    "avg_response_time": {
      "avg": {
        "field": "response_time"
      }
    }
  }
}
```

**Time histogram:**
```bash
GET /logs-app/_search
{
  "size": 0,
  "aggs": {
    "errors_over_time": {
      "date_histogram": {
        "field": "timestamp",
        "calendar_interval": "1h"
      }
    }
  }
}
```

---

## Queries

### Common query types

#### 1. Match (full-text)
Analyzed search (tokens, stemming...)

```json
{ "match": { "message": "connection timeout" } }
```

#### 2. Term (exact)
Exact value (keyword, numbers, dates)

```json
{ "term": { "status": 404 } }
```

#### 3. Range
Numeric or date intervals

```json
{ "range": { "age": { "gte": 18, "lte": 65 } } }
```

#### 4. Wildcard
Patterns with * and ?

```json
{ "wildcard": { "user": "john*" } }
```

#### 5. Exists
Checks field presence

```json
{ "exists": { "field": "email" } }
```

---

## DevOps Operations

### 1. Index Lifecycle Management (ILM)

**Definition:** Automatic index lifecycle management

**Phases:**
- **Hot:** Recent data, active writes
- **Warm:** Older data, reads only
- **Cold:** Rarely accessed
- **Delete:** Automatic deletion

**Example ILM policy:**
```json
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "50GB",
            "max_age": "1d"
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "shrink": { "number_of_shards": 1 }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

**Use case:** Application logs
- D-0 to D-7: Hot (writes + reads)
- D-7 to D-30: Warm (occasional reads)
- D+30: Automatic deletion

---

### 2. Index Templates

**Definition:** Template automatically applied to new indices

**Example:**
```json
PUT _index_template/logs-template
{
  "index_patterns": ["logs-*"],
  "template": {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1
    },
    "mappings": {
      "properties": {
        "timestamp": { "type": "date" },
        "level": { "type": "keyword" },
        "message": { "type": "text" }
      }
    }
  }
}
```

**Result:** Every new `logs-*` index uses this template

---

### 3. Snapshots (Backups)

**Repository:**
```bash
PUT _snapshot/backup_repo
{
  "type": "fs",
  "settings": {
    "location": "/mnt/backups/elasticsearch"
  }
}
```

**Create snapshot:**
```bash
PUT _snapshot/backup_repo/snapshot_1
{
  "indices": "logs-*",
  "include_global_state": false
}
```

**Restore:**
```bash
POST _snapshot/backup_repo/snapshot_1/_restore
{
  "indices": "logs-app-2024.02.15"
}
```

---

### 4. Reindex

**Copy data from one index to another:**

```bash
POST _reindex
{
  "source": {
    "index": "old-logs"
  },
  "dest": {
    "index": "new-logs"
  }
}
```

**Use cases:**
- Change mapping
- Migrate to new cluster
- Clean/transform data

---

## Performance and Optimization

### 1. Sharding strategy

**Recommendations:**
- Shard size: 20-50 GB ideal
- No more than 20 shards per GB of heap
- Number of shards = anticipate growth

**Bad example:**
```
1 TB data → 100 shards of 10 GB
= Too many shards, significant overhead
```

**Good example:**
```
1 TB data → 20 shards of 50 GB
= Balanced, performant
```

---

### 2. Heap memory

**Rule:** Max 50% of server RAM, max 32 GB

**Examples:**
- 64 GB RAM server → 30 GB heap
- 16 GB RAM server → 8 GB heap

**Configuration:**
```bash
# jvm.options
-Xms8g
-Xmx8g
```

---

### 3. Refresh interval

**Default:** 1 second (makes documents visible for search)

**Optimization for bulk indexing:**
```json
PUT /logs-app/_settings
{
  "index": {
    "refresh_interval": "30s"
  }
}
```

**Temporarily disable:**
```json
{ "refresh_interval": "-1" }
```

---

### 4. Bulk indexing

**Insert multiple documents at once:**

```bash
POST _bulk
{ "index": { "_index": "logs-app" } }
{ "timestamp": "2024-02-15T10:00:00", "level": "INFO" }
{ "index": { "_index": "logs-app" } }
{ "timestamp": "2024-02-15T10:01:00", "level": "ERROR" }
```

**Much faster than individual inserts**

---

## Monitoring

### 1. Cluster Health

```bash
GET _cluster/health
```

**Result:**
```json
{
  "cluster_name": "prod-es",
  "status": "green",
  "number_of_nodes": 3,
  "number_of_data_nodes": 3,
  "active_primary_shards": 15,
  "active_shards": 30,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 0
}
```

**Status:**
- **Green:** All shards assigned ✅
- **Yellow:** All primaries OK, some replicas missing ⚠️
- **Red:** Some primary shards missing ❌

---

### 2. Node Stats

```bash
GET _nodes/stats
```

**Important metrics:**
- CPU usage
- Heap memory usage
- Disk usage
- Indexing rate
- Search rate

---

### 3. Index Stats

```bash
GET /logs-app/_stats
```

**Info:**
- Number of documents
- Size on disk
- Search time
- Indexing time

---

### 4. Hot Threads

**Debug performance issues:**

```bash
GET _nodes/hot_threads
```

Shows most CPU-active threads

---

## High Availability

### 1. Split brain prevention

**Minimum master nodes:**
```
minimum_master_nodes = (total_nodes / 2) + 1
```

**Example:** 3 nodes → minimum 2 to elect master

**Configuration:**
```yaml
discovery.zen.minimum_master_nodes: 2
```

---

### 2. Replicas

**Recommendation:** At least 1 replica for each shard

**Modification:**
```bash
PUT /logs-app/_settings
{
  "number_of_replicas": 2
}
```

---

### 3. Cross-cluster replication (CCR)

**Replication between clusters (different datacenters)**

**Use case:** Disaster recovery

```
Paris Cluster (Primary)
    ↓ (replication)
London Cluster (Standby)
```

---

## Essential Commands

### Cluster management

```bash
# Cluster health
GET _cluster/health

# Cluster stats
GET _cluster/stats

# Cluster settings
GET _cluster/settings

# Node list
GET _cat/nodes?v

# Index list
GET _cat/indices?v

# Shards per node
GET _cat/shards?v
```

---

### Index management

```bash
# Create index
PUT /my-index

# Delete index
DELETE /my-index

# Open index (activate)
POST /my-index/_open

# Close index (deactivate, save resources)
POST /my-index/_close

# Index info
GET /my-index

# Mapping
GET /my-index/_mapping

# Settings
GET /my-index/_settings
```

---

### CRUD documents

```bash
# Create/Update (PUT with ID)
PUT /logs-app/_doc/1
{ "message": "test" }

# Create (POST without ID)
POST /logs-app/_doc
{ "message": "test" }

# Read
GET /logs-app/_doc/1

# Update (partial)
POST /logs-app/_update/1
{
  "doc": {
    "message": "updated"
  }
}

# Delete
DELETE /logs-app/_doc/1
```

---

### Search

```bash
# Search all
GET /logs-app/_search

# Search with query
GET /logs-app/_search
{
  "query": {
    "match": { "message": "error" }
  }
}

# Count
GET /logs-app/_count

# Multi-index search
GET /logs-*/_search
```

---

### Operations

```bash
# Reindex
POST _reindex
{
  "source": { "index": "old" },
  "dest": { "index": "new" }
}

# Refresh (force visibility)
POST /logs-app/_refresh

# Force merge (optimize segments)
POST /logs-app/_forcemerge

# Clear cache
POST /logs-app/_cache/clear
```

---

## Elasticsearch in Kubernetes

### StatefulSet deployment

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: elasticsearch
spec:
  serviceName: elasticsearch
  replicas: 3
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
        env:
        - name: cluster.name
          value: prod-cluster
        - name: node.name
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: discovery.seed_hosts
          value: "elasticsearch-0.elasticsearch,elasticsearch-1.elasticsearch,elasticsearch-2.elasticsearch"
        - name: cluster.initial_master_nodes
          value: "elasticsearch-0,elasticsearch-1,elasticsearch-2"
        - name: ES_JAVA_OPTS
          value: "-Xms2g -Xmx2g"
        volumeMounts:
        - name: data
          mountPath: /usr/share/elasticsearch/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 100Gi
```

---

### Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: elasticsearch
spec:
  clusterIP: None
  selector:
    app: elasticsearch
  ports:
  - port: 9200
    name: http
  - port: 9300
    name: transport
```

---

## Interview Summary

### Key concepts

**Architecture:**
- Cluster → Nodes → Index → Shards → Documents
- Primary shards + Replica shards
- Master nodes vs Data nodes

**Data:**
- Document = JSON
- Index = Document collection
- Mapping = Schema

**Search:**
- Match query (full-text)
- Term query (exact)
- Bool query (combinations)
- Aggregations (stats, grouping)

**Operations:**
- ILM (lifecycle)
- Snapshots (backups)
- Reindex (migration)
- Monitoring (health, stats)

**Performance:**
- Sharding strategy (20-50 GB per shard)
- Heap memory (50% RAM, max 32 GB)
- Bulk indexing
- Replicas for HA

---

### Your experience to mention

> "I worked with Elasticsearch as part of the ELK stack for application log centralization. We indexed logs from our 12 Kubernetes clusters via Filebeat/Logstash to Elasticsearch, with daily rotating indices and an ILM policy managing retention (hot 7 days, warm 30 days, then deletion). We used Kibana to visualize logs and create monitoring dashboards. We had a 3-node Elasticsearch cluster with replication for high availability."

---

**Ready for Elasticsearch questions! 🚀**
