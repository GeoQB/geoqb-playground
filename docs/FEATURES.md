# GeoQB Playground - Feature Overview

## Table of Contents
- [Introduction](#introduction)
- [Core Features](#core-features)
- [Data Extraction Features](#data-extraction-features)
- [Analysis Features](#analysis-features)
- [Visualization Features](#visualization-features)
- [Geospatial Features](#geospatial-features)
- [Feature Classification](#feature-classification)
- [Advanced Capabilities](#advanced-capabilities)
- [Use Case Scenarios](#use-case-scenarios)

## Introduction

GeoQB Playground provides a comprehensive suite of features for extracting, analyzing, and visualizing geographic knowledge from OpenStreetMap data. This document describes all capabilities, from SPARQL query generation to advanced graph analysis.

---

## Core Features

### 1. SPARQL-Based Geographic Queries

**Description:** Automated generation and execution of SPARQL queries against the Sophox endpoint to extract OSM features.

**Capabilities:**
- **Proximity Search** - Find features within specified radius (15 km)
- **Tag-Based Filtering** - Query specific OSM tag types (amenity, leisure, etc.)
- **Multi-Tag Queries** - Search multiple tag values in single query
- **Distance Calculation** - Precise distance from geographic center
- **WKT Geometry** - Well-Known Text format for coordinates

**Query Components:**
```sparql
VALUES ?tag { "park" "playground" "sports_centre" }  # Multiple tags
?osmid osmt:leisure ?tag .                           # Tag namespace
SERVICE wikibase:around { ... }                      # Proximity service
FILTER(?distance < 15)                               # Distance constraint
```

**Supported Tag Types:**
- `amenity` - Community services and facilities
- `leisure` - Recreational features
- `shop` - Retail establishments
- `craft` - Artisan businesses
- `historic` - Cultural heritage sites
- `sport` - Sports facilities
- `geological` - Natural geological features
- `landuse` - Land classification
- `emergency` - Emergency services
- `aeroway` - Aviation infrastructure
- `highway` - Road network
- `public_transport` - Transit facilities

### 2. Multi-City Analysis

**Description:** Parallel analysis of multiple geographic locations with consistent methodology.

**Current Coverage:**
- **6 German Cities:** Aue, Chemnitz, Stollberg, Stralsund, Wismar, Zwickau
- **Consistent Radius:** 15 km search area for all cities
- **Uniform Categories:** 5 domains × 2 polarities = 10 layers per city
- **Total Datasets:** 120 query combinations (60 per layer pair)

**Benefits:**
- Comparative urban analysis
- Cross-city benchmarking
- Regional pattern identification
- Urban-rural comparison (smaller vs larger cities)

### 3. Semantic Feature Categorization

**Description:** Classification of geographic features into meaningful semantic domains.

**Categories:**

#### Environment
**Focus:** Natural and built environment quality
- Water features (fountains, drinking water)
- Waste management (recycling, waste baskets)
- Land use patterns (industrial, geological)

#### Leisure
**Focus:** Recreational and cultural opportunities
- Parks and green spaces
- Sports facilities
- Cultural heritage sites
- Entertainment venues

#### Lifestyle
**Focus:** Daily life amenities and social spaces
- Food & beverage (cafes, restaurants)
- Craft businesses (bakeries, artisans)
- Shopping facilities

#### Services
**Focus:** Essential public and private services
- Healthcare (hospitals, clinics, pharmacies)
- Finance (banks, post offices)
- Emergency services (fire, ambulance)

#### Transport
**Focus:** Mobility and accessibility infrastructure
- Public transit (bus, taxi)
- Sustainable transport (bike rental, charging stations)
- Road network (highways, motorways)

### 4. Polarity-Based Classification

**Description:** Binary classification of features as beneficial (POS) or contextual/negative (NEG).

**Positive Features (POS, weight: +1):**
- Desirable amenities (hospitals, parks, schools)
- Essential services (public transit, emergency services)
- Quality of life enhancers (cafes, cultural sites)

**Negative Features (NEG, weight: -1):**
- Potentially harmful (gambling, adult venues)
- Nuisance sources (industrial areas, major roads)
- Hazard indicators (prisons, detention centers)

**Use Cases:**
- Urban quality scoring
- Neighborhood desirability assessment
- Service gap identification
- Planning optimization

---

## Data Extraction Features

### 5. Automated Data Pipeline

**Description:** End-to-end automated extraction from query definition to structured data.

**Pipeline Stages:**
1. **Metadata Generation** - Query definition with parameters
2. **API Execution** - Sophox SPARQL endpoint calls
3. **Response Storage** - Raw JSON preservation
4. **Graph Extraction** - CSV node/edge generation
5. **Analysis Processing** - Clustering, scoring, embeddings
6. **Visualization Rendering** - PNG map generation

**Automation Benefits:**
- Reproducible results
- Version-controlled queries
- Consistent data formats
- Traceable provenance

### 6. Raw Data Preservation

**Description:** Complete storage of original API responses for reprocessing and validation.

**Features:**
- **Full Response Storage** - All query results preserved
- **JSON Format** - Machine-readable structured data
- **Empty Result Tracking** - Queries with zero results documented
- **Fallback Data** - Duplicate storage in `default/` directory

**Benefits:**
- Data reproducibility
- Pipeline reprocessing without re-querying
- Validation and quality control
- Historical comparison capability

### 7. Graph Network Extraction

**Description:** Conversion of geographic features into graph data structures.

**Node (Vertex) Features:**
- **H3 Geospatial Index** - Hexagonal spatial binning
- **Geographic Coordinates** - Latitude and longitude
- **OSM Object Reference** - Direct links to OSM database
- **Resolution Tracking** - H3 resolution level (9)

**Edge (Link) Features:**
- Tag relationship connections
- Spatial proximity links
- Semantic similarity edges

**File Outputs:**
- **Vertexes:** `places_nodes.csv` (60 files)
- **Edges:** `tag_links.csv` (60 files)

---

## Analysis Features

### 8. Clustering Analysis

**Description:** Unsupervised grouping of similar geographic features.

**Two-Level Clustering:**

#### Basic Clustering (`sample_clusters/`)
- **Size:** 9.9 MB
- **Method:** Standard clustering algorithms
- **Output:** Cluster assignments per feature
- **Use:** Spatial pattern detection

#### Advanced Clustering (`sample_clusters2/`)
- **Size:** 45 MB (largest module)
- **Method:** Clustering with node embeddings
- **Output:** Clusters + vector representations
- **Use:** Machine learning, similarity search

**Applications:**
- Urban zone identification
- Feature grouping by type
- Spatial pattern recognition
- Anomaly detection

### 9. Node Embeddings

**Description:** Vector representations of geographic features for machine learning.

**Embedding Characteristics:**
- **High-Dimensional Vectors** - Capture feature relationships
- **Semantic Similarity** - Similar features have similar vectors
- **Spatial Context** - Incorporate geographic proximity
- **Graph-Based** - Leverage network structure

**Potential Methods:**
- Node2Vec - Random walk embeddings
- DeepWalk - Graph traversal sampling
- Graph2Vec - Whole-graph embeddings

**Use Cases:**
- Feature similarity search
- Recommendation systems
- Predictive modeling
- Transfer learning

### 10. Quality Scoring

**Description:** Quantitative assessment of geographic feature quality and OSM data completeness.

**Module:** `sample_score/` (20 MB)

**Potential Metrics:**
- **Completeness Score** - Tag richness and detail level
- **Spatial Coverage** - Distribution uniformity
- **Data Currency** - Freshness of OSM edits
- **Tagging Consistency** - Schema adherence
- **Contribution Quality** - Editor reputation and experience

**Applications:**
- OSM quality assessment
- Data gap identification
- Editor feedback
- Mapping priorities

### 11. Tag Layer Extraction

**Description:** Specialized extraction and processing of OSM tag hierarchies.

**Module:** `extract-stage/` (21 MB)

**Features:**
- **Tag Hierarchy Analysis** - Parent-child relationships
- **Tag Frequency** - Usage statistics per tag
- **Spatial Distribution** - Tag prevalence by area
- **Schema Compliance** - Validation against OSM wiki

**File Format:** JSON with processed tag data

**Use Cases:**
- OSM tagging pattern analysis
- Schema evolution tracking
- Data quality monitoring
- Contributor guidance

### 12. Population Enrichment

**Description:** Integration of demographic data with geographic features.

**Data Source:** German Census 2019 (254 MB, Git LFS)

**File:** `stage/data4good/population_deu_2019-07-01.csv.zip`

**Enrichment Capabilities:**
- **Population Density** - People per area unit
- **Service Accessibility** - Population within feature radius
- **Demand Estimation** - Population-based service needs
- **Demographic Profiling** - Age, income, household characteristics

**Analysis Possibilities:**
- Per-capita amenity ratios
- Service coverage gaps
- Population-weighted centrality
- Accessibility indices

---

## Visualization Features

### 13. Single-Layer Maps

**Description:** Individual map visualizations for each query layer.

**Module:** `single_layer_images/` (199 PNG files, 16 MB)

**Characteristics:**
- **One Map Per Query** - Dedicated visualization per dataset
- **Geographic Context** - Base map with features overlay
- **Color Coding** - Visual distinction by category/polarity
- **Legend Integration** - Clear feature identification

**File Naming:** `{Location}_{Category}_{Polarity}_{Tag}.png`

**Visual Elements:**
- Base map (road network, boundaries)
- Feature markers (dots, icons)
- Distance circles (radius visualization)
- City center marker
- Legend and title

### 14. Multi-Layer Composite Maps

**Description:** Combined visualizations showing multiple feature layers simultaneously.

**Module:** `multi_layer_images/` (9.0 MB)

**Benefits:**
- **Relationship Visualization** - See feature co-location
- **Pattern Recognition** - Identify spatial correlations
- **Comparative Analysis** - Positive vs negative features
- **Holistic View** - Complete urban structure

**Use Cases:**
- Urban planning presentations
- Neighborhood profiling
- Service gap analysis
- Policy visualization

---

## Geospatial Features

### 15. H3 Hexagonal Indexing

**Description:** Uber's hierarchical hexagonal geospatial indexing system for efficient spatial operations.

**H3 Specifications:**
- **Resolution:** 9 (used throughout project)
- **Hexagon Area:** ~0.1 km² per cell
- **Edge Length:** ~174 meters
- **Index Format:** 15 hexadecimal characters (e.g., `891e34d61d3ffff`)

**Benefits:**
- **Uniform Cell Shapes** - No edge effects like squares
- **Hierarchical Structure** - Parent-child relationships
- **Efficient Indexing** - Fast spatial lookups
- **Aggregation Support** - Easy multi-resolution analysis

**Operations Supported:**
- Point-to-H3 conversion
- Neighbor finding
- Distance calculation
- K-ring generation (neighboring cells)
- Resolution changes (zoom levels)

### 16. Coordinate System Support

**Description:** Multiple geographic coordinate representations.

**Formats:**

#### WKT (Well-Known Text)
```
Point(12.707037 50.597179)
```
- Standard: ISO 19125
- Format: Longitude first, then latitude
- Used in: SPARQL queries, raw responses

#### Decimal Degrees
```json
"center": [50.597179, 12.707037]
```
- Format: [latitude, longitude] (array)
- Used in: Metadata, CSV files

#### H3 Index
```
891e34d61d3ffff
```
- Format: 15 hex characters
- Used in: Graph vertexes, spatial queries

### 17. Proximity Search

**Description:** Distance-based feature queries within specified radius.

**Parameters:**
- **Center Point** - Geographic coordinates (lat/lon)
- **Search Radius** - Distance in kilometers (15 km)
- **Distance Calculation** - Haversine formula (great-circle)
- **Boundary Filtering** - FILTER clause ensures hard cutoff

**Query Service:**
```sparql
SERVICE wikibase:around {
  ?osmid osmm:loc ?loc .
  bd:serviceParam wikibase:center "Point(12.707037 50.597179)"^^geo:wktLiteral .
  bd:serviceParam wikibase:radius "15" .
  bd:serviceParam wikibase:distance ?distance .
}
FILTER(?distance < 15)
```

**Use Cases:**
- Service area analysis
- Catchment zone calculation
- Accessibility measurement
- Isochrone generation

---

## Feature Classification

### 18. Comprehensive Tag Taxonomy

**Description:** Detailed classification of OSM features by semantic meaning.

#### Environment Category

**Positive Tags:**
- `amenity=fountain` - Public water features
- `amenity=drinking_water` - Potable water access
- `amenity=waste_basket` - Waste disposal
- `amenity=recycling` - Recycling facilities

**Negative Tags:**
- `geological=volcanic_*` - Volcanic features (hazard)
- `landuse=industrial` - Industrial zones (pollution)
- `landuse=quarry` - Extraction sites (noise, dust)
- `landuse=landfill` - Waste disposal sites
- `landuse=brownfield` - Contaminated land

#### Leisure Category

**Positive Tags:**
- `amenity=community_centre` - Community facilities
- `amenity=social_facility` - Social services
- `amenity=library` - Public libraries
- `historic=memorial` - Monuments and memorials
- `historic=monument` - Historic structures
- `historic=castle` - Castles and fortifications
- `historic=archaeological_site` - Archaeological sites
- `leisure=park` - Public parks
- `leisure=playground` - Children's playgrounds
- `leisure=sports_centre` - Sports facilities
- `leisure=garden` - Gardens
- `leisure=swimming_pool` - Swimming facilities
- `sport=soccer` - Soccer fields
- `sport=tennis` - Tennis courts
- `sport=swimming` - Swimming facilities
- `sport=basketball` - Basketball courts

**Negative Tags:**
- `leisure=adult_gaming_centre` - Adult gambling
- `leisure=gambling` - Gambling venues

#### Lifestyle Category

**Positive Tags:**
- `amenity=cafe` - Cafes
- `amenity=restaurant` - Restaurants
- `amenity=bar` - Bars
- `amenity=pub` - Pubs
- `amenity=fast_food` - Fast food outlets
- `craft=bakery` - Bakeries
- `craft=butcher` - Butcher shops
- `craft=carpenter` - Carpentry services
- `craft=electrician` - Electrical services

**Negative Tags:**
- `amenity=brothel` - Brothels
- `amenity=gambling` - Gambling establishments
- `amenity=casino` - Casinos
- `amenity=stripclub` - Strip clubs
- `craft=funeral_directors` - Funeral services
- `shop=alcohol` - Alcohol stores
- `shop=tobacco` - Tobacco shops
- `shop=weapons` - Weapon dealers

#### Services Category

**Positive Tags:**
- `amenity=hospital` - Hospitals
- `amenity=clinic` - Medical clinics
- `amenity=pharmacy` - Pharmacies
- `amenity=doctors` - Doctor offices
- `amenity=dentist` - Dental practices
- `amenity=post_office` - Post offices
- `amenity=bank` - Banks
- `emergency=fire_station` - Fire departments
- `emergency=ambulance_station` - Ambulance bases

**Negative Tags:**
- `amenity=prison` - Prisons
- `amenity=detention_center` - Detention facilities
- `emergency=life_ring` - Water hazard indicators

#### Transport Category

**Positive Tags:**
- `amenity=bus_station` - Bus terminals
- `amenity=taxi` - Taxi stands
- `amenity=bicycle_rental` - Bike sharing
- `amenity=charging_station` - EV chargers

**Negative Tags:**
- `aeroway=aerodrome` - Airports (noise)
- `aeroway=heliport` - Heliports (noise)
- `highway=motorway` - High-speed roads (barriers)
- `highway=trunk` - Major roads (traffic)

### 19. Polarity Weighting System

**Description:** Numerical weights for feature contribution to urban quality.

**Weight Values:**
- **+1 (Positive)** - Beneficial features, enhance quality of life
- **-1 (Negative)** - Contextual features, potential drawbacks

**Applications:**
- Neighborhood scoring algorithms
- Weighted accessibility indices
- Multi-criteria decision analysis
- Urban quality rankings

**Example Calculation:**
```
Urban Quality Score = Σ(Positive Features × +1) + Σ(Negative Features × -1)
                      ────────────────────────────────────────────────────────
                                      Total Features
```

---

## Advanced Capabilities

### 20. Graph Network Analysis

**Description:** Apply graph theory algorithms to geographic feature networks.

**Potential Analyses:**

#### Centrality Measures
- **Degree Centrality** - Most connected features
- **Betweenness Centrality** - Features on shortest paths
- **Closeness Centrality** - Average distance to all features
- **Eigenvector Centrality** - Influence-based importance

#### Community Detection
- **Modularity Optimization** - Natural groupings
- **Label Propagation** - Fast community detection
- **Louvain Method** - Hierarchical communities

#### Path Analysis
- **Shortest Paths** - Optimal routes between features
- **Network Diameter** - Maximum distance in graph
- **Average Path Length** - Typical separation

#### Structural Properties
- **Clustering Coefficient** - Local connectivity
- **Assortativity** - Homophily patterns
- **Degree Distribution** - Network topology

### 21. Temporal Analysis Capability

**Description:** Framework supports time-series analysis (not yet implemented).

**Potential Extensions:**
- **Historical Snapshots** - Query OSM at different dates
- **Change Detection** - Identify added/removed features
- **Growth Patterns** - Urban development tracking
- **Seasonal Variation** - Temporary features (markets, events)

**Implementation Path:**
- Use OSM history API
- Add timestamp to metadata
- Create temporal graph layers
- Visualize change over time

### 22. Multi-Resolution Spatial Analysis

**Description:** H3 indexing enables analysis at multiple spatial scales.

**Resolution Levels:**
- **Res 7:** ~5 km² per hexagon (regional)
- **Res 8:** ~0.7 km² per hexagon (district)
- **Res 9:** ~0.1 km² per hexagon (neighborhood) ← **Current**
- **Res 10:** ~0.015 km² per hexagon (block)
- **Res 11:** ~0.002 km² per hexagon (building)

**Use Cases:**
- Zoom-based visualization
- Hierarchical aggregation
- Multi-scale statistics
- Adaptive detail levels

### 23. Cross-Dataset Integration

**Description:** Population enrichment demonstrates capability for external data integration.

**Current Integration:**
- German census population data (2019)
- H3-indexed demographic statistics

**Future Integration Possibilities:**
- **Economic Data** - Income, employment, GDP
- **Environmental Data** - Air quality, noise pollution
- **Real Estate** - Property values, rental prices
- **Transit Data** - GTFS feeds, timetables
- **Social Media** - Check-ins, sentiment
- **Weather** - Climate and seasonal data

### 24. Machine Learning Ready

**Description:** Data formats and embeddings support ML applications.

**ML-Friendly Features:**
- **Node Embeddings** - Vector representations
- **Feature Matrices** - CSV format for pandas/NumPy
- **Labels** - Polarity classification (supervised learning)
- **Graph Structure** - Network-based algorithms

**Supported ML Tasks:**

#### Supervised Learning
- Feature type classification
- Quality prediction
- Missing tag imputation

#### Unsupervised Learning
- Clustering (already implemented)
- Anomaly detection
- Dimensionality reduction (PCA, t-SNE)

#### Graph Neural Networks
- Node classification
- Link prediction
- Graph classification

#### Recommendation Systems
- Similar location suggestion
- Feature-based recommendations
- Collaborative filtering

---

## Use Case Scenarios

### Scenario 1: Urban Planning

**Goal:** Identify underserved neighborhoods for new park development.

**Workflow:**
1. Load `Leisure_POS_leisure` layer (parks, playgrounds)
2. Calculate H3 cells with zero features
3. Overlay population data for demand estimation
4. Rank gaps by population density
5. Visualize priority areas

**Output:** Heat map of park-deficient areas with population overlay

### Scenario 2: Real Estate Analysis

**Goal:** Score neighborhoods by amenity accessibility.

**Workflow:**
1. For each H3 cell, count nearby features
2. Apply polarity weights (+1 POS, -1 NEG)
3. Calculate weighted amenity score
4. Normalize by population density
5. Generate neighborhood rankings

**Output:** Desirability index for all neighborhoods

### Scenario 3: OSM Quality Assessment

**Goal:** Find areas with incomplete OSM data.

**Workflow:**
1. Compare query results to expected feature density
2. Identify H3 cells with unusually low counts
3. Cross-reference with satellite imagery
4. Generate mapping tasks for OSM contributors
5. Track improvement over time

**Output:** Priority list for OSM mapping efforts

### Scenario 4: Accessibility Study

**Goal:** Measure healthcare access for elderly populations.

**Workflow:**
1. Load `Services_POS_amenity` (hospitals, pharmacies)
2. Filter population data for age 65+
3. Calculate distance to nearest healthcare
4. Identify areas beyond 5 km threshold
5. Estimate underserved population

**Output:** Healthcare accessibility report with gap areas

### Scenario 5: Business Intelligence

**Goal:** Find optimal location for new cafe.

**Workflow:**
1. Load `Lifestyle_POS_amenity` (existing cafes)
2. Identify H3 cells with low cafe density
3. Filter for high foot traffic areas (transit, offices)
4. Avoid negative features (industrial, highways)
5. Rank by opportunity score

**Output:** Top 10 location recommendations

### Scenario 6: Research Study

**Goal:** Analyze relationship between green space and urban density.

**Workflow:**
1. Extract `Leisure_POS_leisure` (parks) node counts per H3
2. Calculate population density per H3 cell
3. Compute correlation coefficient
4. Perform regression analysis
5. Visualize scatter plot with trend line

**Output:** Academic paper on urban green space distribution

---

## Feature Comparison Matrix

| Feature | Supported | Data Size | Output Format | ML Ready |
|---------|-----------|-----------|---------------|----------|
| SPARQL Queries | ✅ | 192 KB | JSON | ⚠️ |
| Raw Data Storage | ✅ | 2.2 MB | JSON | ✅ |
| Graph Extraction | ✅ | 2.3 MB | CSV | ✅ |
| H3 Indexing | ✅ | All modules | CSV/JSON | ✅ |
| Basic Clustering | ✅ | 9.9 MB | TXT | ✅ |
| Node Embeddings | ✅ | 45 MB | TXT | ✅ |
| Quality Scoring | ✅ | 20 MB | TXT | ✅ |
| Tag Extraction | ✅ | 21 MB | JSON | ✅ |
| Population Data | ✅ | 254 MB | CSV/ZIP | ✅ |
| Single-Layer Maps | ✅ | 16 MB | PNG | ⚠️ |
| Multi-Layer Maps | ✅ | 9 MB | PNG | ⚠️ |
| Temporal Analysis | ❌ | - | - | - |
| Real-time Queries | ❌ | - | - | - |
| Interactive Web UI | ❌ | - | - | - |
| API Access | ❌ | - | - | - |

**Legend:**
- ✅ Fully supported
- ⚠️ Partially supported (requires preprocessing)
- ❌ Not yet implemented

---

## Performance Characteristics

### Query Performance
- **Average Query Time:** Unknown (data pre-generated)
- **Result Set Size:** 0-100 features per query
- **Empty Results:** ~30% of queries (sparse features like volcanoes)

### Data Processing
- **Total Processing Time:** Unknown (historical data)
- **Graph Extraction:** CSV format enables fast pandas/R processing
- **H3 Operations:** Efficient spatial queries (millisecond scale)

### Storage Efficiency
- **Compression Ratio:** Git LFS for large files (population data)
- **File Format:** JSON for flexibility, CSV for performance
- **Total Size:** 175 MB (+ 254 MB Git LFS) for 6 cities

### Scalability Potential
- **Cities:** Linear scaling (each city independent)
- **Categories:** Easy to add new domains
- **Resolution:** H3 supports 16 resolution levels
- **Time:** Can extend to historical/temporal analysis

---

## Feature Roadmap

### Short-Term (Potential)
- [ ] Additional German cities (top 50)
- [ ] More granular H3 resolutions (10, 11)
- [ ] Interactive map viewer (Leaflet/Mapbox)
- [ ] REST API for data access
- [ ] CSV export with combined data

### Medium-Term (Potential)
- [ ] Temporal analysis (OSM history)
- [ ] Real-time query execution
- [ ] Web-based visualization dashboard
- [ ] Automated pipeline containerization
- [ ] Multi-country expansion

### Long-Term (Potential)
- [ ] Machine learning models (trained)
- [ ] Predictive analytics
- [ ] Recommendation engine
- [ ] Collaboration platform
- [ ] Integration with GIS systems (QGIS, ArcGIS)

---

## Related Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) - System design and data flow
- [MODULES.md](MODULES.md) - Detailed module descriptions
- [DEPLOYMENT.md](DEPLOYMENT.md) - Pipeline deployment guide
- [README.md](../README.md) - Project overview

---

**Last Updated:** 2025-11-13
**Version:** 1.0
**Feature Count:** 24 documented features
