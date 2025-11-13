# GeoQB Playground - Architecture Overview

## Table of Contents
- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Data Flow](#data-flow)
- [Directory Structure](#directory-structure)
- [Technology Stack](#technology-stack)
- [Data Pipeline](#data-pipeline)
- [Geographic Coverage](#geographic-coverage)

## Project Overview

**GeoQB Playground** is a research data repository focused on geographic knowledge extraction and quality assessment from OpenStreetMap (OSM). The project analyzes urban features across German cities using SPARQL queries to build knowledge graphs from geospatial data.

**Project Type:** Data Repository & Analysis Pipeline
**License:** Apache 2.0
**Primary Data Source:** OpenStreetMap via Sophox SPARQL endpoint
**Total Dataset Size:** ~175 MB (949 files)

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    GeoQB Analysis Pipeline                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Stage 1: Query Definition & Execution                          │
│  ┌──────────────┐         ┌─────────────────┐                  │
│  │ SPARQL Query │────────>│  Sophox API     │                  │
│  │ Generation   │         │ (OSM Endpoint)  │                  │
│  └──────────────┘         └─────────────────┘                  │
│                                    │                             │
│                                    ▼                             │
│                           ┌─────────────────┐                  │
│                           │ Raw JSON        │                  │
│                           │ Responses       │                  │
│                           └─────────────────┘                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Stage 2: Data Extraction & Graph Construction                  │
│  ┌──────────────┐         ┌─────────────────┐                  │
│  │ CSV Extract  │────────>│ Graph Layers    │                  │
│  │ (Nodes/Edges)│         │ Construction    │                  │
│  └──────────────┘         └─────────────────┘                  │
│                                    │                             │
│                                    ▼                             │
│                           ┌─────────────────┐                  │
│                           │ Vertexes (CSVs) │                  │
│                           │ Edges (CSVs)    │                  │
│                           └─────────────────┘                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Stage 3: Analysis & Enrichment                                 │
│  ┌──────────────┐    ┌────────────┐    ┌──────────────┐       │
│  │ Clustering   │    │ Scoring    │    │ Population   │       │
│  │ Analysis     │    │ Metrics    │    │ Enrichment   │       │
│  └──────────────┘    └────────────┘    └──────────────┘       │
│         │                   │                   │               │
│         └───────────────────┴───────────────────┘               │
│                             │                                    │
│                             ▼                                    │
│                    ┌─────────────────┐                          │
│                    │ Enriched        │                          │
│                    │ Graph Data      │                          │
│                    └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Stage 4: Visualization & Output                                │
│  ┌──────────────┐         ┌─────────────────┐                  │
│  │ Single Layer │         │ Multi-Layer     │                  │
│  │ Images       │         │ Composites      │                  │
│  └──────────────┘         └─────────────────┘                  │
│         │                          │                            │
│         └──────────┬───────────────┘                            │
│                    ▼                                             │
│           ┌─────────────────┐                                   │
│           │ PNG Outputs     │                                   │
│           │ (199 images)    │                                   │
│           └─────────────────┘                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Component Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Data Repository                           │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Metadata  │  │  Raw Data    │  │ Graph Layers │       │
│  │   (md/)     │  │  (raw/)      │  │              │       │
│  │             │  │              │  │ • Vertexes   │       │
│  │ 120 JSON    │  │ 120 JSON     │  │ • Edges      │       │
│  │ descriptors │  │ responses    │  │              │       │
│  └─────────────┘  └──────────────┘  └──────────────┘       │
│                                                               │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │  Analysis   │  │ Visualizations│  │  Enrichment  │       │
│  │             │  │               │  │              │       │
│  │ • Clusters  │  │ • Single      │  │ • Population │       │
│  │ • Scores    │  │ • Multi       │  │ • Data4Good  │       │
│  │ • Extract   │  │ • 199 PNGs    │  │              │       │
│  └─────────────┘  └──────────────┘  └──────────────┘       │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

## Data Flow

### 1. Query Execution Flow

```
Query Metadata (md/*.json)
    │
    ├─> Contains:
    │   • SPARQL query definition
    │   • Geographic center (lat/lon)
    │   • H3 geospatial index
    │   • Search radius (15 km)
    │   • Tag categories
    │   • File references
    │
    ▼
Sophox API Request
    │
    ▼
Raw JSON Response (raw/*.json)
    │
    └─> Contains:
        • OSM object IDs
        • Distance from center
        • Geographic coordinates
        • Feature tags
```

### 2. Graph Construction Flow

```
Raw JSON Data
    │
    ▼
CSV Extraction
    │
    ├─> Vertexes (graph_layers/vertexes/*.csv)
    │   • H3 geospatial index
    │   • Resolution level
    │   • Latitude/Longitude
    │   • OSM ID reference
    │
    └─> Edges (graph_layers/edges/*.csv)
        • Tag relationships
        • Node connections
        • Link properties
```

### 3. Analysis Flow

```
Graph Data
    │
    ├─> Clustering Analysis
    │   │
    │   ├─> sample_clusters/ (basic)
    │   └─> sample_clusters2/ (with embeddings)
    │
    ├─> Quality Scoring
    │   └─> sample_score/
    │
    ├─> Tag Layer Extraction
    │   └─> extract-stage/
    │
    └─> Population Enrichment
        └─> stage/data4good/
```

### 4. Visualization Flow

```
Analyzed Data
    │
    ├─> Single Layer Rendering
    │   └─> single_layer_images/ (199 PNG files)
    │
    └─> Multi-Layer Composition
        └─> multi_layer_images/
```

## Directory Structure

```
geoqb-playground/
│
├── KGC-2022/                          # Main data directory (137 MB)
│   │
│   ├── md/                            # Metadata (192 KB)
│   │   └── {Location}_r15.0_{Category}_{Polarity}_{Tag}_MD.json
│   │                                  # Query definitions & file references
│   │
│   ├── raw/                           # Raw API responses (2.2 MB)
│   │   └── {Location}_r15.0_{Category}_{Polarity}_{Tag}_raw_sophox.json
│   │                                  # Unprocessed Sophox responses
│   │
│   ├── graph_layers/                  # Network graph data (2.3 MB)
│   │   ├── vertexes/                  # Place nodes (60 CSV files)
│   │   │   └── {Location}_r15.0_{Category}_{Polarity}_{Tag}_places_nodes.csv
│   │   │
│   │   └── edges/                     # Tag relationships (60 CSV files)
│   │       └── {Location}_r15.0_{Category}_{Polarity}_{Tag}_tag_links.csv
│   │
│   ├── sample_clusters/               # Clustering results (9.9 MB)
│   │   └── {Location}_cluster_*.txt   # Basic cluster assignments
│   │
│   ├── sample_clusters2/              # Extended clustering (45 MB)
│   │   └── {Location}_cluster_*.txt   # Clusters with node embeddings
│   │
│   ├── sample_score/                  # Quality metrics (20 MB)
│   │   └── {Location}_score_*.txt     # Feature quality scores
│   │
│   ├── extract-stage/                 # Tag layer data (21 MB)
│   │   └── osm_tag_layer_*.json       # Processed tag layers
│   │
│   ├── single_layer_images/           # Individual visualizations (16 MB)
│   │   └── {Location}_{Category}_*.png # 199 visualization images
│   │
│   ├── multi_layer_images/            # Composite visualizations (9.0 MB)
│   │   └── {Location}_multi_*.png     # Multi-layer composites
│   │
│   └── stage/                         # Enrichment data (218 KB)
│       └── data4good/                 # Population & demographic data
│           └── population_deu_2019-07-01.csv.zip
│
├── default/                           # Default/fallback data (38 MB)
│   └── {Location}_r15.0_*.json        # 120 alternative raw responses
│
├── docs/                              # Documentation
│   ├── ARCHITECTURE.md                # This file
│   ├── MODULES.md                     # Module descriptions
│   ├── FEATURES.md                    # Feature overview
│   ├── DEPLOYMENT.md                  # Deployment guide
│   └── SECURITY.md                    # Security recommendations
│
├── LICENSE                            # Apache 2.0 License
├── README.md                          # Project overview
└── .gitignore                         # Python gitignore
```

## Technology Stack

### Data Formats
- **JSON** - Metadata and raw API responses (271 files)
- **CSV** - Structured graph data (183 files)
- **PNG** - Visualization outputs (199 images)
- **TXT** - Clustering and embedding results
- **TSV** - Demographic enrichment data
- **ZIP** - Large population datasets

### Geographic Technologies
- **H3 (Uber's Hexagonal Hierarchical Geospatial Index)** - Geospatial binning
- **WKT (Well-Known Text)** - Geographic coordinate representation
- **SPARQL** - Query language for OSM data
- **Sophox** - SPARQL endpoint for OpenStreetMap

### Data Standards
- **OpenStreetMap (OSM)** - Primary data source
- **Wikibase** - Geospatial service APIs
- **OSM Tagging Schema** - Feature classification system

### Inferred Processing Stack
Based on the `.gitignore` file and data characteristics:
- **Python** - Primary processing language
- **Pandas/NumPy** - Data manipulation (inferred)
- **NetworkX** - Graph analysis (inferred)
- **Matplotlib/Seaborn** - Visualization generation (inferred)

### Version Control
- **Git** - Version control system
- **Git LFS** - Large file storage for population data

## Data Pipeline

### Stage 1: Query Definition
**Input:** Geographic parameters (city, radius, categories)
**Output:** `md/*.json` metadata files
**Process:**
1. Define SPARQL query for specific OSM tags
2. Set geographic center and search radius (15 km)
3. Specify positive/negative classification
4. Generate H3 geospatial index
5. Create metadata descriptor

### Stage 2: Data Acquisition
**Input:** Metadata files with SPARQL queries
**Output:** `raw/*.json` raw responses
**Process:**
1. Execute SPARQL query against Sophox endpoint
2. Retrieve OSM objects within radius
3. Calculate distance from center
4. Store raw JSON response
5. Create fallback copy in `default/`

### Stage 3: Graph Extraction
**Input:** Raw JSON responses
**Output:** CSV files (vertexes & edges)
**Process:**
1. Parse JSON responses
2. Extract place nodes with H3 indexes
3. Generate vertex CSV with coordinates
4. Create edge CSV with tag relationships
5. Store in `graph_layers/`

### Stage 4: Analysis
**Input:** Graph CSV files
**Output:** Clustering, scoring, and enrichment data
**Process:**
1. **Clustering**: Group similar geographic features
2. **Embedding**: Create vector representations
3. **Scoring**: Calculate quality metrics
4. **Tag Extraction**: Process OSM tag layers
5. **Enrichment**: Combine with population data

### Stage 5: Visualization
**Input:** Analyzed graph data
**Output:** PNG visualizations
**Process:**
1. Render single-layer maps (199 images)
2. Create multi-layer composites
3. Apply color coding by category
4. Export to `single_layer_images/` and `multi_layer_images/`

## Geographic Coverage

### Analyzed Cities (6 German locations)

| City       | State            | Coordinates           | H3 Index         |
|------------|------------------|-----------------------|------------------|
| Aue        | Saxony           | 50.597°N, 12.707°E   | 891e34d61d3ffff  |
| Chemnitz   | Saxony           | 50.828°N, 12.921°E   | 891e34c373bffff  |
| Stollberg  | Saxony           | 50.709°N, 12.777°E   | 891e34d0b87ffff  |
| Stralsund  | Mecklenburg-Vorp.| 54.312°N, 13.089°E   | 891e1eb5a9bffff  |
| Wismar     | Mecklenburg-Vorp.| 53.894°N, 11.463°E   | 891e1ca8b03ffff  |
| Zwickau    | Saxony           | 50.719°N, 12.495°E   | 891e34f4227ffff  |

### Analysis Parameters
- **Search Radius:** 15.0 kilometers
- **H3 Resolution:** 9 (hexagons ~0.1 km² area)
- **Query Domains:** 5 categories × 2 polarities = 10 layers per city
- **Total Queries:** 6 cities × 10 layers × 2 files = 120 metadata files

### Feature Categories

#### 1. Environment (2 layers)
- **NEG:** `geological`, `landuse`
- **POS:** `amenity`

#### 2. Leisure (2 layers)
- **NEG:** `leisure`
- **POS:** `amenity`, `historic`, `leisure`, `sport`

#### 3. Lifestyle (2 layers)
- **NEG:** `amenity`, `craft`, `shop`
- **POS:** `amenity`, `craft`

#### 4. Services (2 layers)
- **NEG:** `amenity`, `emergency`
- **POS:** `amenity`, `emergency`

#### 5. Transport (2 layers)
- **NEG:** `aeroway`, `highway`
- **POS:** `public_transport`

**Polarity Classification:**
- **POS (+1 weight):** Features considered beneficial/desirable
- **NEG (-1 weight):** Features considered neutral or contextual

## Data Characteristics

### Volume Distribution
```
sample_clusters2:      45 MB (26%)  │████████████████████████████
extract-stage:         21 MB (12%)  │█████████████
sample_score:          20 MB (11%)  │████████████
single_layer_images:   16 MB (9%)   │██████████
multi_layer_images:    9.0 MB (5%)  │██████
sample_clusters:       9.9 MB (6%)  │███████
graph_layers:          2.3 MB (1%)  │██
raw:                   2.2 MB (1%)  │██
stage:                 218 KB (<1%) │
md:                    192 KB (<1%) │
```

### File Type Summary
- **271 JSON files** - Metadata and raw responses
- **199 PNG images** - Visualizations
- **183 CSV files** - Graph data
- **10+ TXT files** - Clustering results
- **1 ZIP file** - Population data (Git LFS)

### Processing Scale
- **Total files:** 949
- **Total size:** ~175 MB (excluding Git LFS)
- **Cities analyzed:** 6
- **Feature categories:** 5
- **Total query combinations:** 60 (per city)
- **Total datasets:** 120 (with NEG/POS variants)

## Design Principles

### 1. Reproducibility
Every dataset includes:
- Original SPARQL query
- Source API endpoint
- Execution timestamp
- Geographic parameters

### 2. Traceability
File naming convention preserves:
- Location identifier
- Search radius
- Category classification
- Polarity label
- Tag type
- Processing stage

### 3. Modularity
Data pipeline stages are independent:
- Raw responses can be reprocessed
- Graph layers can be re-extracted
- Visualizations can be regenerated

### 4. Enrichment-Ready
Data structure supports:
- External dataset integration
- Population demographics
- Multi-source analysis
- Temporal comparison

## Research Applications

This architecture supports:
- **Urban Feature Analysis** - Spatial distribution of amenities
- **OSM Quality Assessment** - Data completeness and accuracy
- **Knowledge Graph Construction** - Geographic relationship modeling
- **Comparative Urban Studies** - Cross-city feature comparison
- **Geospatial Clustering** - Feature grouping and pattern detection
- **Tag Relationship Analysis** - OSM tagging patterns and correlations

## Next Steps

For implementation details, see:
- [MODULES.md](MODULES.md) - Detailed module descriptions
- [FEATURES.md](FEATURES.md) - Feature analysis and capabilities
- [DEPLOYMENT.md](DEPLOYMENT.md) - Data pipeline deployment
- [SECURITY.md](SECURITY.md) - Security considerations

---

**Last Updated:** 2025-11-13
**Version:** 1.0
**Maintained by:** GeoQB Project Team
