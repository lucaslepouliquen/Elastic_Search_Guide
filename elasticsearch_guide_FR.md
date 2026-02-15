# Elasticsearch - Guide Concis pour Entretien DevOps

## Table des matières
1. [Introduction](#introduction)
2. [Concepts de base](#concepts-de-base)
3. [Architecture](#architecture)
4. [Indexation et recherche](#indexation-et-recherche)
5. [Requêtes](#requêtes)
6. [Opérations DevOps](#opérations-devops)
7. [Performance et optimisation](#performance-et-optimisation)
8. [Monitoring](#monitoring)
9. [Haute disponibilité](#haute-disponibilité)
10. [Commandes essentielles](#commandes-essentielles)

---

## Introduction

### Qu'est-ce qu'Elasticsearch?

**Définition:** Moteur de recherche et d'analyse distribué basé sur Apache Lucene

**Fonction principale:** 
- Recherche full-text
- Analyse de logs (avec ELK stack)
- Métriques et monitoring
- Analyse de données en temps réel

**Stack ELK:**
```
Logstash → Elasticsearch → Kibana
(Collecte)  (Indexation)   (Visualisation)
```

**Cas d'usage:**
- Centralisation logs applicatifs
- Moteur de recherche (e-commerce, documentation)
- Monitoring infrastructure (metrics)
- Analyse de sécurité (SIEM)

---

## Concepts de base

### 1. Document

**Définition:** Unité de base de données dans Elasticsearch (équivalent à une ligne en SQL)

**Format:** JSON

**Exemple:**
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

**Définition:** Collection de documents similaires (équivalent à une table en SQL)

**Caractéristiques:**
- Nom en minuscules
- Peut contenir des millions de documents
- Optimisé pour la recherche

**Exemples:**
- `logs-app-2024.02.15` (logs du jour)
- `products` (catalogue produits)
- `users` (utilisateurs)

---

### 3. Mapping

**Définition:** Schéma définissant la structure des documents et les types de champs

**Types de champs courants:**
- `text` : Texte analysé pour recherche full-text
- `keyword` : Chaîne non analysée (exact match, filtres, agrégations)
- `date` : Date/timestamp
- `long`, `integer`, `float` : Nombres
- `boolean` : true/false
- `object` : Objet JSON imbriqué
- `nested` : Array d'objets

**Exemple:**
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

**Définition:** Fragment d'un index distribué sur un ou plusieurs nœuds

**Types:**

**Primary Shard:**
- Shard principal contenant les données
- Nombre défini à la création de l'index (non modifiable)

**Replica Shard:**
- Copie d'un primary shard
- Pour haute disponibilité et performance lecture
- Nombre modifiable après création

**Exemple configuration:**
```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}
```

**Résultat:** 3 primary shards + 3 replica shards = 6 shards total

---

### 5. Node

**Définition:** Instance Elasticsearch (serveur)

**Types de nœuds:**

**Master Node:**
- Gère le cluster (création/suppression index, tracking nodes)
- Pas de données

**Data Node:**
- Stocke les données (shards)
- Exécute les recherches et agrégations

**Coordinating Node:**
- Route les requêtes vers les bons nœuds
- Agrège les résultats

**Ingest Node:**
- Prétraite les documents avant indexation
- Pipelines (parsers, transformations)

---

### 6. Cluster

**Définition:** Ensemble de nœuds Elasticsearch

**Caractéristiques:**
- Nom unique
- Master élu automatiquement
- Distribution automatique des shards
- Rébalancement automatique

---

## Architecture

### Cluster typique (3 nœuds)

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

**Avantages:**
- Si un nœud tombe, les replicas assurent la continuité
- Les requêtes sont distribuées sur tous les nœuds

---

### Flux d'indexation

```
Application
    ↓
POST /logs-app/_doc
    ↓
Coordinating Node
    ↓
Détermine le shard (hash du _id)
    ↓
Primary Shard (indexation)
    ↓
Replica Shards (réplication)
    ↓
Succès retourné
```

---

### Flux de recherche

```
Application
    ↓
GET /logs-app/_search
    ↓
Coordinating Node
    ↓
Envoie requête à TOUS les shards (primary ou replica)
    ↓
Chaque shard cherche localement
    ↓
Résultats agrégés par Coordinating Node
    ↓
Top N résultats retournés
```

---

## Indexation et recherche

### 1. Créer un index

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

### 2. Indexer un document

**Avec ID automatique:**
```bash
POST /logs-app/_doc
{
  "timestamp": "2024-02-15T10:30:00",
  "level": "ERROR",
  "message": "Connection failed",
  "service": "api"
}
```

**Avec ID spécifique:**
```bash
PUT /logs-app/_doc/1
{
  "timestamp": "2024-02-15T10:30:00",
  "level": "ERROR",
  "message": "Connection failed"
}
```

---

### 3. Recherche simple

**Tous les documents:**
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

### 4. Filtres

**Range (plage):**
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

**Bool query (combinaisons):**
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
      ]
      "must_not": [
        { "term": { "level": "DEBUG" } }
      ]
    }
  }
}
```

**Clauses bool:**
- `must` : Doit matcher (contribue au score)
- `filter` : Doit matcher (pas de score, plus rapide)
- `should` : Devrait matcher (bonus score)
- `must_not` : Ne doit pas matcher

---

### 5. Agrégations

**Compter par niveau de log:**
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

**Moyenne du temps de réponse:**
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

**Histogramme temporel:**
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

## Requêtes

### Types de requêtes courants

#### 1. Match (full-text)
Recherche analysée (tokens, stemming...)

```json
{ "match": { "message": "connection timeout" } }
```

#### 2. Term (exact)
Valeur exacte (keyword, nombres, dates)

```json
{ "term": { "status": 404 } }
```

#### 3. Range (plage)
Intervalles numériques ou dates

```json
{ "range": { "age": { "gte": 18, "lte": 65 } } }
```

#### 4. Wildcard (joker)
Patterns avec * et ?

```json
{ "wildcard": { "user": "john*" } }
```

#### 5. Exists (existence)
Vérifie présence d'un champ

```json
{ "exists": { "field": "email" } }
```

---

## Opérations DevOps

### 1. Index Lifecycle Management (ILM)

**Définition:** Gestion automatique du cycle de vie des index

**Phases:**
- **Hot:** Données récentes, écritures actives
- **Warm:** Données plus anciennes, lectures seulement
- **Cold:** Rarement accédées
- **Delete:** Suppression automatique

**Exemple politique ILM:**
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

**Use case:** Logs applicatifs
- J-0 à J-7: Hot (écritures + lectures)
- J-7 à J-30: Warm (lectures occasionnelles)
- J+30: Suppression automatique

---

### 2. Index Templates

**Définition:** Modèle appliqué automatiquement aux nouveaux index

**Exemple:**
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

**Résultat:** Tout nouvel index `logs-*` utilisera ce template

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

**Créer snapshot:**
```bash
PUT _snapshot/backup_repo/snapshot_1
{
  "indices": "logs-*",
  "include_global_state": false
}
```

**Restaurer:**
```bash
POST _snapshot/backup_repo/snapshot_1/_restore
{
  "indices": "logs-app-2024.02.15"
}
```

---

### 4. Reindex

**Copier données d'un index à un autre:**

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
- Changer le mapping
- Migrer vers nouveau cluster
- Nettoyer/transformer données

---

## Performance et optimisation

### 1. Sharding strategy

**Recommandations:**
- Taille de shard: 20-50 GB idéal
- Pas plus de 20 shards par GB de heap
- Nombre de shards = anticiper la croissance

**Mauvais exemple:**
```
1 TB de données → 100 shards de 10 GB
= Trop de shards, overhead important
```

**Bon exemple:**
```
1 TB de données → 20 shards de 50 GB
= Équilibré, performant
```

---

### 2. Heap memory

**Règle:** Max 50% de la RAM du serveur, max 32 GB

**Exemples:**
- Serveur 64 GB RAM → 30 GB heap
- Serveur 16 GB RAM → 8 GB heap

**Configuration:**
```bash
# jvm.options
-Xms8g
-Xmx8g
```

---

### 3. Refresh interval

**Défaut:** 1 seconde (rend documents visibles pour recherche)

**Optimisation pour indexation bulk:**
```json
PUT /logs-app/_settings
{
  "index": {
    "refresh_interval": "30s"
  }
}
```

**Désactiver temporairement:**
```json
{ "refresh_interval": "-1" }
```

---

### 4. Bulk indexing

**Insérer plusieurs documents à la fois:**

```bash
POST _bulk
{ "index": { "_index": "logs-app" } }
{ "timestamp": "2024-02-15T10:00:00", "level": "INFO" }
{ "index": { "_index": "logs-app" } }
{ "timestamp": "2024-02-15T10:01:00", "level": "ERROR" }
```

**Beaucoup plus rapide que des insertions individuelles**

---

## Monitoring

### 1. Cluster Health

```bash
GET _cluster/health
```

**Résultat:**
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
- **Green:** Tous les shards assignés ✅
- **Yellow:** Tous primary OK, certains replicas manquants ⚠️
- **Red:** Certains primary shards manquants ❌

---

### 2. Node Stats

```bash
GET _nodes/stats
```

**Métriques importantes:**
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

**Infos:**
- Nombre de documents
- Taille sur disque
- Temps de recherche
- Temps d'indexation

---

### 4. Hot Threads

**Debug performance issues:**

```bash
GET _nodes/hot_threads
```

Montre les threads CPU les plus actifs

---

## Haute disponibilité

### 1. Split brain prevention

**Minimum master nodes:**
```
minimum_master_nodes = (nombre_total_nodes / 2) + 1
```

**Exemple:** 3 nœuds → minimum 2 pour élire un master

**Configuration:**
```yaml
discovery.zen.minimum_master_nodes: 2
```

---

### 2. Replicas

**Recommandation:** Au moins 1 replica pour chaque shard

**Modification:**
```bash
PUT /logs-app/_settings
{
  "number_of_replicas": 2
}
```

---

### 3. Cross-cluster replication (CCR)

**Réplication entre clusters (différents datacenters)**

**Use case:** Disaster recovery

```
Cluster Paris (Primary)
    ↓ (réplication)
Cluster Londres (Standby)
```

---

## Commandes essentielles

### Gestion du cluster

```bash
# Health du cluster
GET _cluster/health

# Statistiques cluster
GET _cluster/stats

# Paramètres cluster
GET _cluster/settings

# Liste des nœuds
GET _cat/nodes?v

# Liste des index
GET _cat/indices?v

# Shards par nœud
GET _cat/shards?v
```

---

### Gestion des index

```bash
# Créer index
PUT /my-index

# Supprimer index
DELETE /my-index

# Ouvrir index (activer)
POST /my-index/_open

# Fermer index (désactiver, économiser ressources)
POST /my-index/_close

# Informations index
GET /my-index

# Mapping
GET /my-index/_mapping

# Settings
GET /my-index/_settings
```

---

### CRUD documents

```bash
# Create/Update (PUT avec ID)
PUT /logs-app/_doc/1
{ "message": "test" }

# Create (POST sans ID)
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

### Recherche

```bash
# Search all
GET /logs-app/_search

# Search avec query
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

### Opérations

```bash
# Reindex
POST _reindex
{
  "source": { "index": "old" },
  "dest": { "index": "new" }
}

# Refresh (force visibility)
POST /logs-app/_refresh

# Force merge (optimise segments)
POST /logs-app/_forcemerge

# Clear cache
POST /logs-app/_cache/clear
```

---

## Elasticsearch dans Kubernetes

### Déploiement StatefulSet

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

### Service Headless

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

## Résumé pour l'entretien

### Concepts clés

**Architecture:**
- Cluster → Nodes → Index → Shards → Documents
- Primary shards + Replica shards
- Master nodes vs Data nodes

**Données:**
- Document = JSON
- Index = Collection de documents
- Mapping = Schéma

**Recherche:**
- Match query (full-text)
- Term query (exact)
- Bool query (combinaisons)
- Agrégations (stats, grouping)

**Opérations:**
- ILM (cycle de vie)
- Snapshots (backups)
- Reindex (migration)
- Monitoring (health, stats)

**Performance:**
- Sharding strategy (20-50 GB par shard)
- Heap memory (50% RAM, max 32 GB)
- Bulk indexing
- Replicas pour HA

---

### Ton expérience à mentionner

> "J'ai travaillé avec Elasticsearch dans le cadre de la stack ELK pour la centralisation des logs applicatifs. On indexait les logs de nos 12 clusters Kubernetes via Filebeat/Logstash vers Elasticsearch, avec des index rotatifs par jour et une politique ILM pour gérer la rétention (hot 7 jours, warm 30 jours, puis suppression). On utilisait Kibana pour visualiser les logs et créer des dashboards de monitoring. On avait un cluster Elasticsearch à 3 nœuds avec réplication pour la haute disponibilité."

---

**Prêt pour les questions Elasticsearch ! 🚀**
