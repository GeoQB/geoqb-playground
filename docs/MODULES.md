# GeoQB Playground - Module Documentation

## Table of Contents
- [Overview](#overview)
- [Data Modules](#data-modules)
- [Geographic Domains](#geographic-domains)
- [File Structure & Naming](#file-structure--naming)
- [Data Schemas](#data-schemas)
- [Module Dependencies](#module-dependencies)
- [Usage Examples](#usage-examples)

## Overview

The GeoQB Playground project is organized into **data modules** rather than traditional code modules. Each module represents a specific stage in the geographic knowledge extraction pipeline, from raw SPARQL queries to analyzed and visualized results.

### Module Categories

1. **Metadata Module** (`md/`) - Query definitions and file references
2. **Raw Data Module** (`raw/`) - Unprocessed API responses
3. **Graph Layer Module** (`graph_layers/`) - Structured network data
4. **Analysis Modules** - Clustering, scoring, and extraction
5. **Visualization Module** - Image generation and rendering
6. **Enrichment Module** (`stage/`) - External data integration

---

## Data Modules

### 1. Metadata Module

**Location:** `KGC-2022/md/`
**File Count:** 120 JSON files
**Size:** 192 KB

#### Purpose
Serves as the master index for all datasets, containing query definitions, geographic parameters, and file references for downstream processing.

#### Responsibilities
- Define SPARQL queries for OSM data extraction
- Specify geographic search parameters (center, radius)
- Map file relationships across pipeline stages
- Provide H3 geospatial indexing
- Classify features by category and polarity

#### File Naming Convention
```
{Location}_r{Radius}_{Category}_{Polarity}_{Tag}_MD.json
```

**Examples:**
- `Aue_r15.0_Environment_NEG_geological_MD.json`
- `Chemnitz_r15.0_Leisure_POS_amenity_MD.json`
- `Wismar_r15.0_Transport_NEG_highway_MD.json`

#### Data Schema

```json
{
  "location_name": "string",        // City name (e.g., "Aue")
  "run_id": "string",               // Unique execution identifier
  "center": [float, float],         // [latitude, longitude]
  "centerURI": "string|null",       // Optional URI reference
  "myBBCenter_h3index": "string",   // H3 geospatial index (resolution 9)
  "bb": "string",                   // Bounding box coordinates
  "area": "string|null",            // Optional area parameter
  "l": number,                      // Parameter l (value: 30)
  "zoom": number,                   // Map zoom level (typically 9)
  "title": "string",                // Human-readable title
  "qn": "string",                   // Query name
  "query": "string",                // Full SPARQL query
  "fnLinks": "string",              // Path to edges CSV
  "fnPlaces": "string",             // Path to vertexes CSV
  "fnGrid": "string",               // Path to grid CSV
  "fnRawOSMResponse": "string|null", // Optional OSM raw data
  "fnRawSophoxResponse": "string",  // Path to raw Sophox JSON
  "fnMD": "string",                 // Path to this metadata file
  "weight": number,                 // Feature weight (-1 or +1)
  "label": "string"                 // Category label (e.g., "Environment_NEG")
}
```

#### Example Metadata Entry

**File:** `KGC-2022/md/Aue_r15.0_Environment_NEG_geological_MD.json`

```json
{
  "location_name": "Aue",
  "run_id": "du___Aue___30___891e34d61d3ffff___latest",
  "center": [50.597179, 12.707037],
  "myBBCenter_h3index": "891e34d61d3ffff",
  "zoom": 9,
  "title": "Environment_NEG_geological around (Aue) radius=15.0",
  "query": "
SELECT ?osmid ?distance ?loc ?tag WHERE {
  VALUES ?tag { \"volcanic_caldera\" \"volcanic_vent\" \"volcanic_lava_field\" }
  ?osmid osmt:geological ?tag .
  SERVICE wikibase:around {
    ?osmid osmm:loc ?loc .
    bd:serviceParam wikibase:center \"Point(12.707037 50.597179)\"^^geo:wktLiteral .
    bd:serviceParam wikibase:radius \"15\" .
    bd:serviceParam wikibase:distance ?distance .
  }
  FILTER(?distance < 15)
}",
  "fnRawSophoxResponse": "raw/Aue_r15.0_Environment_NEG_geological_raw_sophox.json",
  "fnPlaces": "graph_layers/vertexes/Aue_r15.0_Environment_NEG_geological_places_nodes.csv",
  "fnLinks": "graph_layers/edges/Aue_r15.0_Environment_NEG_geological_tag_links.csv",
  "weight": -1,
  "label": "Environment_NEG"
}
```

#### SPARQL Query Structure

All queries follow this pattern:

```sparql
SELECT ?osmid ?distance ?loc ?tag WHERE {
  VALUES ?tag { "tag1" "tag2" "tag3" ... }  # OSM tags to search
  ?osmid osmt:{tag_type} ?tag .              # Tag type (e.g., amenity, leisure)

  SERVICE wikibase:around {                  # Geographic proximity service
    ?osmid osmm:loc ?loc .                   # Location binding
    bd:serviceParam wikibase:center "{WKT_POINT}"^^geo:wktLiteral .
    bd:serviceParam wikibase:radius "{RADIUS}" .
    bd:serviceParam wikibase:distance ?distance .
  }

  FILTER(?distance < {RADIUS})               # Distance constraint
}
```

**Query Components:**
- `VALUES ?tag` - List of specific OSM tag values to match
- `osmt:{tag_type}` - OSM tag namespace (amenity, leisure, geological, etc.)
- `wikibase:around` - Geospatial proximity search service
- `wikibase:center` - WKT (Well-Known Text) point geometry
- `wikibase:radius` - Search radius in kilometers
- `FILTER` - Distance constraint (redundant but ensures boundary)

---

### 2. Raw Data Module

**Location:** `KGC-2022/raw/`
**File Count:** 120 JSON files
**Size:** 2.2 MB

#### Purpose
Stores unprocessed responses from the Sophox SPARQL endpoint, preserving the original query results for reproducibility and reprocessing.

#### Responsibilities
- Store raw API responses
- Enable data reprocessing without re-querying
- Preserve original data provenance
- Support data validation and quality checks

#### File Naming Convention
```
{Location}_r{Radius}_{Category}_{Polarity}_{Tag}_raw_sophox.json
```

**Examples:**
- `Aue_r15.0_Leisure_POS_amenity_raw_sophox.json`
- `Stralsund_r15.0_Services_NEG_amenity_raw_sophox.json`

#### Data Schema

Array of objects with OSM query results:

```json
[
  {
    "osmid": "string",       // OSM object URL (way/node/relation)
    "distance": float,       // Distance from center in km
    "loc": "string",         // WKT Point geometry
    "tag": "string"          // Matched OSM tag value
  },
  ...
]
```

#### Example Raw Data

**File:** `KGC-2022/raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json` (excerpt)

```json
[
  {
    "osmid": "https://www.openstreetmap.org/way/331346927",
    "distance": 1.333,
    "loc": "Point(12.7052137 50.5852509)",
    "tag": "place_of_worship"
  },
  {
    "osmid": "https://www.openstreetmap.org/way/304688279",
    "distance": 0.746,
    "loc": "Point(12.7049185 50.5906081)",
    "tag": "place_of_worship"
  },
  {
    "osmid": "https://www.openstreetmap.org/node/2441359004",
    "distance": 11.592,
    "loc": "Point(12.749689 50.4965128)",
    "tag": "place_of_worship"
  }
]
```

**OSM Object Types:**
- **way** - Linear or area features (roads, buildings, boundaries)
- **node** - Point features (POIs, standalone objects)
- **relation** - Complex features (multipolygons, routes)

#### Data Characteristics
- **Empty results:** Some queries return `[]` (no matching features found)
- **Result sizes:** Vary from 0 to 100+ objects per query
- **Distance range:** 0 km to 15 km from center
- **Coordinate format:** WKT Point with longitude first, then latitude

---

### 3. Graph Layer Module

**Location:** `KGC-2022/graph_layers/`
**Size:** 2.3 MB

Contains structured graph data extracted from raw Sophox responses, organized into vertexes (nodes) and edges (links).

#### 3a. Vertexes Submodule

**Location:** `KGC-2022/graph_layers/vertexes/`
**File Count:** 60 CSV files

##### Purpose
Represents geographic places as graph nodes with H3 geospatial indexing.

##### File Naming Convention
```
{Location}_r{Radius}_{Category}_{Polarity}_{Tag}_places_nodes.csv
```

##### Data Schema

```csv
h3index,res,lat,lon,osmid
```

**Field Descriptions:**
- `h3index` (string) - Uber H3 hexagonal index at resolution 9
- `res` (integer) - H3 resolution level (always 9)
- `lat` (float) - Latitude in decimal degrees
- `lon` (float) - Longitude in decimal degrees
- `osmid` (string) - Full OSM object URL

##### Example Vertex Data

**File:** `KGC-2022/graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv`

```csv
h3index,res,lat,lon,osmid
891e34d288bffff,9,50.5660034,12.5290274,https://www.openstreetmap.org/way/217798681
891e34d288bffff,9,50.5661841,12.5311709,https://www.openstreetmap.org/way/446233839
891e34d2dd7ffff,9,50.583802,12.5409353,https://www.openstreetmap.org/way/238772046
891f1a6d327ffff,9,50.5944603,12.5484177,https://www.openstreetmap.org/way/238535831
891f1a6c193ffff,9,50.6648792,12.6072893,https://www.openstreetmap.org/way/473193781
```

##### H3 Geospatial Index

**H3 Resolution 9:**
- Average hexagon area: ~0.1 km²
- Average hexagon edge length: ~174 meters
- Hexagons per H3 cell: 1 unique per location
- Total resolution levels: 0 (coarsest) to 15 (finest)

**H3 Index Format:** 15 hexadecimal characters
- Example: `891e34d288bffff`
- Prefix `89` indicates resolution 9

**Benefits:**
- Efficient spatial indexing
- Hierarchical aggregation
- Uniform cell shapes
- Fast proximity queries

#### 3b. Edges Submodule

**Location:** `KGC-2022/graph_layers/edges/`
**File Count:** 60 CSV files (some may be empty)

##### Purpose
Represents relationships between geographic features based on shared tags, proximity, or other graph connections.

##### File Naming Convention
```
{Location}_r{Radius}_{Category}_{Polarity}_{Tag}_tag_links.csv
```

##### Data Schema
Schema varies based on edge type and processing logic. Common fields may include:
- Source node identifier
- Target node identifier
- Edge weight or relationship type
- Tag similarity metrics

**Note:** Edge extraction logic is not fully documented in the available data. Further analysis of processing scripts would be needed to define the complete schema.

---

### 4. Analysis Modules

#### 4a. Sample Clusters Module

**Location:** `KGC-2022/sample_clusters/`
**Size:** 9.9 MB

##### Purpose
Contains basic clustering analysis results, grouping similar geographic features based on spatial proximity and tag similarity.

##### File Types
- Text files with cluster assignments
- Format: One cluster per line or structured cluster data

##### Naming Pattern
```
{Location}_cluster_{analysis_type}.txt
```

#### 4b. Sample Clusters2 Module (Extended)

**Location:** `KGC-2022/sample_clusters2/`
**Size:** 45 MB (largest module)

##### Purpose
Advanced clustering with node embeddings - vector representations of geographic features for machine learning applications.

##### Responsibilities
- Generate node embeddings (vector representations)
- Perform advanced clustering algorithms
- Support similarity searches
- Enable machine learning on geographic data

##### Data Characteristics
- Contains embedding vectors (high-dimensional)
- Likely uses techniques like Node2Vec, DeepWalk, or Graph2Vec
- Larger file sizes due to vector storage

#### 4c. Sample Score Module

**Location:** `KGC-2022/sample_score/`
**Size:** 20 MB

##### Purpose
Quality scoring and metrics for geographic features and OSM data completeness.

##### Potential Metrics
- Data completeness scores
- Tag quality assessments
- Spatial distribution metrics
- Feature density scores
- OSM contribution quality

#### 4d. Extract Stage Module

**Location:** `KGC-2022/extract-stage/`
**Size:** 21 MB

##### Purpose
Processed OSM tag layers with additional extraction and transformation.

##### File Types
- JSON files with processed tag data
- Naming pattern: `osm_tag_layer_*.json`

##### Responsibilities
- Extract specific tag layers from OSM data
- Transform and normalize tag information
- Prepare data for analysis and visualization

---

### 5. Visualization Module

#### 5a. Single Layer Images

**Location:** `KGC-2022/single_layer_images/`
**File Count:** 199 PNG files
**Size:** 16 MB

##### Purpose
Individual map visualizations for each query layer, showing geographic distribution of specific feature types.

##### Characteristics
- One image per tag type per location
- PNG format for high-quality rendering
- Likely includes map backgrounds, feature markers, and legends
- Color-coded by feature category or polarity

##### Naming Pattern
```
{Location}_{Category}_{details}.png
```

#### 5b. Multi Layer Images

**Location:** `KGC-2022/multi_layer_images/`
**Size:** 9.0 MB

##### Purpose
Composite visualizations combining multiple feature layers into single images for comparative analysis.

##### Benefits
- See relationships between feature types
- Identify spatial patterns across categories
- Compare positive and negative features
- Understand urban structure holistically

---

### 6. Enrichment Module

**Location:** `KGC-2022/stage/data4good/`
**Size:** 218 KB (+ 254 MB in Git LFS)

#### Purpose
Integration of external demographic and statistical data to enrich geographic analysis.

#### Data Sources

##### Population Data
**File:** `population_deu_2019-07-01.csv.zip` (254 MB, Git LFS)

- German population census data from July 2019
- Likely includes H3-indexed population counts
- Supports demographic enrichment of geographic features

##### Enrichment Capabilities
- Population density analysis
- Demographic profiling of areas
- Accessibility metrics (population within radius)
- Service coverage assessment
- Urban planning insights

---

## Geographic Domains

The project analyzes five semantic domains across urban areas:

### 1. Environment Domain

**Positive Tags (`Environment_POS_amenity`):**
- fountain
- drinking_water
- waste_basket
- recycling

**Negative Tags:**
- `Environment_NEG_geological`: volcanic features, geological formations
- `Environment_NEG_landuse`: industrial, quarry, landfill, brownfield

**Purpose:** Assess environmental features and land use patterns.

### 2. Leisure Domain

**Positive Tags (`Leisure_POS_*):**
- `amenity`: community_centre, social_facility, library
- `historic`: memorial, monument, castle, archaeological_site
- `leisure`: park, playground, sports_centre, garden, swimming_pool
- `sport`: soccer, tennis, swimming, basketball

**Negative Tags (`Leisure_NEG_leisure`):**
- adult_gaming_centre, gambling (potentially undesirable)

**Purpose:** Evaluate recreational opportunities and cultural amenities.

### 3. Lifestyle Domain

**Positive Tags (`Lifestyle_POS_*):**
- `amenity`: cafe, restaurant, bar, pub, fast_food
- `craft`: bakery, butcher, carpenter, electrician

**Negative Tags (`Lifestyle_NEG_*):**
- `amenity`: brothel, gambling, casino, stripclub
- `craft`: funeral_directors
- `shop`: alcohol, tobacco, weapons

**Purpose:** Analyze lifestyle amenities and potentially harmful services.

### 4. Services Domain

**Positive Tags (`Services_POS_*):**
- `amenity`: hospital, clinic, pharmacy, doctors, dentist, post_office, bank
- `emergency`: fire_station, ambulance_station

**Negative Tags (`Services_NEG_*):**
- `amenity`: prison, detention_center
- `emergency`: life_ring (indicator of water hazards)

**Purpose:** Evaluate essential services and safety infrastructure.

### 5. Transport Domain

**Positive Tags (`Transport_POS_amenity`):**
- bus_station, taxi, bicycle_rental, charging_station

**Negative Tags (`Transport_NEG_*):**
- `aeroway`: aerodrome, heliport (noise pollution)
- `highway`: motorway, trunk (high-speed roads, barriers)

**Purpose:** Assess transportation accessibility and infrastructure.

---

## File Structure & Naming

### Consistent Naming Convention

All files follow this pattern across modules:

```
{Location}_r{Radius}_{Category}_{Polarity}_{Tag}_{FileType}.{Extension}
```

**Components:**
- `{Location}` - City name (Aue, Chemnitz, Stollberg, Stralsund, Wismar, Zwickau)
- `r{Radius}` - Search radius in km (always 15.0)
- `{Category}` - Domain (Environment, Leisure, Lifestyle, Services, Transport)
- `{Polarity}` - Classification (POS/NEG)
- `{Tag}` - OSM tag type (amenity, leisure, geological, etc.)
- `{FileType}` - Module-specific suffix:
  - `MD` - Metadata
  - `raw_sophox` - Raw data
  - `places_nodes` - Vertexes
  - `tag_links` - Edges
- `{Extension}` - File format (json, csv, png, txt)

### Example File Set for One Query

For `Aue_r15.0_Leisure_POS_amenity`:

```
md/Aue_r15.0_Leisure_POS_amenity_MD.json
raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json
graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv
graph_layers/edges/Aue_r15.0_Leisure_POS_amenity_tag_links.csv
single_layer_images/Aue_Leisure_POS_amenity.png
```

---

## Data Schemas

### Summary Table

| Module | Format | Key Fields | Size Range |
|--------|--------|------------|------------|
| Metadata | JSON | query, center, weight, file references | 1-3 KB |
| Raw Data | JSON | osmid, distance, loc, tag | 0-100 KB |
| Vertexes | CSV | h3index, res, lat, lon, osmid | 0-50 KB |
| Edges | CSV | Varies | 0-20 KB |
| Clusters | TXT | Cluster assignments | 10-500 KB |
| Clusters2 | TXT | Embeddings, clusters | 50 KB-5 MB |
| Scores | TXT | Quality metrics | 10 KB-2 MB |
| Extract | JSON | Tag layers | 100 KB-2 MB |
| Images | PNG | Visual data | 50-200 KB |

---

## Module Dependencies

### Data Flow Dependencies

```
Metadata Module
    │
    ├─> Defines query
    │
    ▼
Raw Data Module
    │
    ├─> References in metadata
    │
    ▼
Graph Layer Module
    │
    ├─> Extracts from raw data
    │
    ├─> Vertexes ──┐
    │              │
    └─> Edges ─────┤
                   │
                   ▼
Analysis Modules (Clusters, Scores, Extract)
    │
    ├─> Use graph data
    │
    ├─> Combine with enrichment data
    │
    ▼
Visualization Module
    │
    └─> Renders analyzed data
```

### File Reference Chain

```
MD.json
  └─> fnRawSophoxResponse ─> raw_sophox.json
      └─> fnPlaces ─────────> places_nodes.csv ┐
          └─> fnLinks ──────> tag_links.csv    ├─> Analysis ──> Images
              └─> fnGrid ───> grid.csv ─────────┘
```

### Cross-Module Relationships

1. **Metadata → All Modules** - Provides file paths and parameters
2. **Raw Data → Graph Layers** - Source data for extraction
3. **Graph Layers → Analysis** - Input for clustering and scoring
4. **Analysis → Visualization** - Data for rendering
5. **Enrichment ↔ Analysis** - Population data joins with geographic features

---

## Usage Examples

### Example 1: Trace a Complete Dataset

**Goal:** Find all files related to leisure amenities in Aue

**Step 1:** Start with metadata
```bash
cat KGC-2022/md/Aue_r15.0_Leisure_POS_amenity_MD.json
```

**Step 2:** Extract file references from metadata
```json
{
  "fnRawSophoxResponse": "raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json",
  "fnPlaces": "graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv",
  "fnLinks": "graph_layers/edges/Aue_r15.0_Leisure_POS_amenity_tag_links.csv"
}
```

**Step 3:** Access raw data
```bash
cat KGC-2022/raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json | jq '.[0]'
```

**Step 4:** Read graph nodes
```bash
head KGC-2022/graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv
```

**Step 5:** Find visualization
```bash
ls KGC-2022/single_layer_images/Aue_Leisure_POS*.png
```

### Example 2: Compare Cities

**Goal:** Compare leisure amenity counts across all cities

```bash
# Count features per city
for city in Aue Chemnitz Stollberg Stralsund Wismar Zwickau; do
  count=$(wc -l < "KGC-2022/graph_layers/vertexes/${city}_r15.0_Leisure_POS_amenity_places_nodes.csv")
  echo "$city: $((count - 1)) amenities"  # Subtract header
done
```

### Example 3: Extract H3 Indexes

**Goal:** Get all unique H3 cells for a location

```bash
# Extract unique H3 indexes from vertex file
tail -n +2 KGC-2022/graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv | \
  cut -d',' -f1 | \
  sort -u
```

### Example 4: Analyze Query Results

**Goal:** Find queries with the most results

```bash
# Count objects in raw responses
for file in KGC-2022/raw/*.json; do
  count=$(jq 'length' "$file" 2>/dev/null || echo "0")
  basename "$file" | sed 's/_raw_sophox.json//' | xargs -I {} echo "{}: $count"
done | sort -t':' -k2 -rn | head -10
```

### Example 5: Geographic Analysis

**Goal:** Find features closest to city center

```bash
# Extract and sort by distance from raw data
jq -r '.[] | "\(.distance) \(.tag) \(.osmid)"' \
  KGC-2022/raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json | \
  sort -n | head -10
```

---

## Module Extensibility

### Adding New Locations

To add a new city:

1. Create metadata JSON with query definition
2. Execute SPARQL query against Sophox
3. Store raw response in `raw/`
4. Extract graph layers to `graph_layers/`
5. Run analysis pipeline
6. Generate visualizations

### Adding New Categories

To add new feature domains:

1. Define OSM tags for new category
2. Classify as POS/NEG polarity
3. Create SPARQL query in metadata
4. Follow standard processing pipeline

### Custom Analysis Modules

New analysis stages can be added by:

1. Reading from `graph_layers/` CSV files
2. Applying custom algorithms
3. Outputting to new subdirectory
4. Maintaining naming convention
5. Updating documentation

---

## Best Practices

### Working with Modules

1. **Always start with metadata** - Contains all file references
2. **Preserve naming conventions** - Enables automated processing
3. **Validate H3 indexes** - Ensure resolution 9 consistency
4. **Check for empty results** - Some queries return no data
5. **Use Git LFS for large files** - Population data requires LFS

### Data Integrity

1. **Verify OSM URLs** - Ensure links are valid and accessible
2. **Validate coordinates** - Check lat/lon ranges and WKT format
3. **Check distance constraints** - All results should be within radius
4. **Cross-reference files** - Metadata paths should match actual files

### Performance Optimization

1. **Filter by H3 index** - Use spatial indexing for fast queries
2. **Cache processed data** - Avoid re-extracting from raw files
3. **Batch operations** - Process multiple files in parallel
4. **Index CSV files** - Use tools like csvkit for efficient filtering

---

## Related Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) - System architecture overview
- [FEATURES.md](FEATURES.md) - Feature analysis and capabilities
- [DEPLOYMENT.md](DEPLOYMENT.md) - Pipeline deployment guide
- [README.md](../README.md) - Project introduction

---

**Last Updated:** 2025-11-13
**Version:** 1.0
**Module Count:** 6 primary modules, 12 submodules
