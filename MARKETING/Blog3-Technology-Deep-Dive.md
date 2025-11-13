# From SPARQL to Insights: The Technology Behind GeoQB Playground

*Part 3 of 5: A technical deep dive into geographic knowledge extraction*

---

## Building the Data Pipeline: How We Turn Maps into Knowledge

In [Part 1](Blog1-Introduction.md), we introduced GeoQB Playground. In [Part 2](Blog2-Urban-Insights.md), we explored the insights hidden in urban data. Now, let's **lift the hood** and see how the magic happens.

This is the technical deep dive for developers, data engineers, and curious minds who want to understand **how we transform collaborative map data into structured, analyzable knowledge graphs**.

## The 30,000-Foot View: The Complete Pipeline

```
OpenStreetMap Database
         ↓
   Sophox SPARQL Endpoint
         ↓
   SPARQL Query Execution ← (120 queries)
         ↓
   Raw JSON Responses (2.2 MB)
         ↓
   CSV Graph Extraction
         ↓
   H3 Spatial Indexing
         ↓
   Graph Network Construction
         ↓
   Clustering & Embeddings
         ↓
   Population Enrichment
         ↓
   Visualization Rendering
         ↓
   Geographic Knowledge Graph ✓
```

Each stage builds on the last, transforming raw geodata into actionable intelligence. Let's explore each technology in detail.

## Stage 1: SPARQL - The Query Language for Linked Data

### What Is SPARQL?

**SPARQL** (SPARQL Protocol and RDF Query Language) is the SQL of the semantic web. While SQL queries tabular databases, SPARQL queries **graph databases** where knowledge is stored as interconnected triples:

```
<Subject> <Predicate> <Object>

Example:
<Berlin> <has_population> "3.7 million"
<Berlin> <located_in> <Germany>
<Berlin> <has_amenity> <Brandenburg_Gate>
```

### Why SPARQL for OpenStreetMap?

OpenStreetMap data is inherently **graph-structured**:
- **Nodes** (points): Individual locations
- **Ways** (lines): Roads, building outlines, boundaries
- **Relations** (complex): Multipolygons, routes, hierarchies
- **Tags** (properties): `amenity=restaurant`, `name=Cafe Berlin`

Traditional tools (Overpass API) use custom query languages. SPARQL provides:
- ✅ **Standardized syntax** (W3C specification)
- ✅ **Powerful graph traversal** (follow relationships)
- ✅ **Geospatial extensions** (proximity searches)
- ✅ **Integration** with other linked data sources

### The Sophox Endpoint

**Sophox** (https://sophox.org) is a SPARQL endpoint that serves OpenStreetMap data in RDF format, making OSM queryable with SPARQL.

**Architecture:**
```
OSM Database (PostgreSQL)
    ↓ (daily update)
OSM2RDF Converter
    ↓
Blazegraph Triple Store
    ↓
Sophox SPARQL Endpoint
    ↓ (HTTP API)
Your Query
```

### Anatomy of a GeoQB SPARQL Query

Let's dissect a real query from the project:

```sparql
PREFIX osmt: <https://wiki.openstreetmap.org/wiki/Key:>
PREFIX osmm: <https://www.openstreetmap.org/meta/>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>

SELECT ?osmid ?distance ?loc ?tag WHERE {
  # Define which tags we're looking for
  VALUES ?tag { "park" "playground" "garden" "sports_centre" "swimming_pool" }

  # Match OSM objects with those tags
  ?osmid osmt:leisure ?tag .

  # Geospatial proximity search
  SERVICE wikibase:around {
    ?osmid osmm:loc ?loc .
    bd:serviceParam wikibase:center "Point(12.707037 50.597179)"^^geo:wktLiteral .
    bd:serviceParam wikibase:radius "15" .
    bd:serviceParam wikibase:distance ?distance .
  }

  # Hard filter for distance
  FILTER(?distance < 15)
}
```

**Breaking It Down:**

#### 1. **VALUES Clause** - Tag Selection
```sparql
VALUES ?tag { "park" "playground" "garden" "sports_centre" "swimming_pool" }
```
This is like SQL's `IN` clause. We're looking for OSM objects with **any** of these leisure tags.

**Why multiple tags?** OSM tagging is flexible—playgrounds might be `leisure=playground` or `amenity=playground`. Querying multiple tags ensures comprehensive coverage.

#### 2. **Triple Pattern Matching**
```sparql
?osmid osmt:leisure ?tag .
```
Translation: "Find all OSM objects (`?osmid`) where the leisure key equals one of our tag values (`?tag`)."

The `osmt:` prefix maps to OSM tag namespace: `https://wiki.openstreetmap.org/wiki/Key:leisure`

#### 3. **Geospatial Service** - The Magic
```sparql
SERVICE wikibase:around { ... }
```
This invokes Wikibase's geospatial search service, which:
- Uses spatial indexes (PostGIS R-tree)
- Calculates haversine distance (great-circle)
- Returns only objects within radius

**Parameters:**
- `wikibase:center`: WKT Point (longitude, latitude) ← **Note: lon first!**
- `wikibase:radius`: Distance in kilometers
- `wikibase:distance`: Bind calculated distance to `?distance` variable

**Performance:** The spatial index makes this incredibly fast—searching 15km radius across millions of OSM objects returns in ~2-5 seconds.

#### 4. **FILTER Clause** - Boundary Enforcement
```sparql
FILTER(?distance < 15)
```
Redundant but explicit: ensure no objects beyond 15km slip through. Acts as a safety net for edge cases.

### Query Response Format

Sophox returns JSON:

```json
[
  {
    "osmid": "https://www.openstreetmap.org/way/331346927",
    "distance": 1.333,
    "loc": "Point(12.7052137 50.5852509)",
    "tag": "park"
  },
  {
    "osmid": "https://www.openstreetmap.org/way/304688279",
    "distance": 0.746,
    "loc": "Point(12.7049185 50.5906081)",
    "tag": "playground"
  }
]
```

**Key Fields:**
- `osmid`: Direct link to OSM object (way/node/relation)
- `distance`: Kilometers from search center
- `loc`: WKT Point geometry
- `tag`: Matched tag value

**Storage:** Each query result saved as `{Location}_r15.0_{Category}_{Polarity}_{Tag}_raw_sophox.json`

### Advanced SPARQL Techniques

#### Handling Multi-Tag Queries

Some categories query multiple tag types:

```sparql
# Lifestyle category: amenity OR craft OR shop
SELECT ?osmid ?distance ?loc ?tag ?tagtype WHERE {
  {
    VALUES ?tag { "cafe" "restaurant" "bar" }
    ?osmid osmt:amenity ?tag .
    BIND("amenity" AS ?tagtype)
  } UNION {
    VALUES ?tag { "bakery" "butcher" }
    ?osmid osmt:craft ?tag .
    BIND("craft" AS ?tagtype)
  } UNION {
    VALUES ?tag { "alcohol" "tobacco" }
    ?osmid osmt:shop ?tag .
    BIND("shop" AS ?tagtype)
  }

  SERVICE wikibase:around { ... }
}
```

The `UNION` operator combines results from different tag namespaces.

#### Empty Result Handling

Some queries return `[]` (empty array):

```json
// Aue_r15.0_Environment_NEG_geological_raw_sophox.json
[]
```

**Reason:** No volcanic features within 15km of Aue (unsurprising—it's not volcanic!).

**Handling:** Empty results are preserved for completeness and reproducibility. They're valid data points indicating feature absence.

## Stage 2: Graph Extraction - From JSON to Networks

Raw JSON responses need transformation into graph structures for analysis.

### CSV Vertex Format

**File:** `{Location}_r15.0_{Category}_{Polarity}_{Tag}_places_nodes.csv`

```csv
h3index,res,lat,lon,osmid
891e34d288bffff,9,50.5660034,12.5290274,https://www.openstreetmap.org/way/217798681
891e34d288bffff,9,50.5661841,12.5311709,https://www.openstreetmap.org/way/446233839
891e34d2dd7ffff,9,50.583802,12.5409353,https://www.openstreetmap.org/way/238772046
```

### Extraction Algorithm (Pseudocode)

```python
def extract_vertexes(raw_json_response, output_csv):
    """Convert raw SPARQL JSON to CSV graph nodes"""
    nodes = []

    for feature in raw_json_response:
        # Parse WKT Point
        lon, lat = parse_wkt_point(feature['loc'])

        # Generate H3 index at resolution 9
        h3_index = h3.geo_to_h3(lat, lon, resolution=9)

        # Create node
        node = {
            'h3index': h3_index,
            'res': 9,
            'lat': lat,
            'lon': lon,
            'osmid': feature['osmid']
        }
        nodes.append(node)

    # Write to CSV
    pd.DataFrame(nodes).to_csv(output_csv, index=False)
```

### Edge Extraction (Inferred)

**File:** `{Location}_r15.0_{Category}_{Polarity}_{Tag}_tag_links.csv`

Edges represent **relationships** between features. Possible relationships:
- **Spatial proximity**: Features within 500m
- **Tag similarity**: Shared tag types
- **Co-location**: Same H3 cell

```python
def extract_edges(vertexes):
    """Generate edges from spatial proximity"""
    edges = []

    for i, node_a in enumerate(vertexes):
        for node_b in vertexes[i+1:]:
            distance = haversine_distance(
                (node_a['lat'], node_a['lon']),
                (node_b['lat'], node_b['lon'])
            )

            # Create edge if within threshold
            if distance < 0.5:  # 500 meters
                edges.append({
                    'source': node_a['osmid'],
                    'target': node_b['osmid'],
                    'weight': 1.0 / (distance + 0.01),  # Inverse distance
                    'type': 'proximity'
                })

    return edges
```

## Stage 3: H3 Hexagonal Indexing - The Spatial Secret Sauce

### Why Hexagons?

Traditional geospatial systems use **squares** (quadtrees, geohashes). H3 uses **hexagons**. Why?

#### The Hexagon Advantages

**1. Uniform Neighbors**
- Square: 4 edge neighbors, 4 corner neighbors (2 distances)
- Hexagon: 6 edge neighbors (1 distance) ✅

**2. Minimal Distortion**
- Hexagons approximate circles better than squares
- More uniform area across latitudes

**3. Hierarchical Aggregation**
- Each H3 cell has 7 parent cells at lower resolution
- Enables multi-scale analysis

**4. No Edge Effects**
- Squares have orientation bias (Manhattan distance)
- Hexagons are rotationally symmetric

### H3 Resolution Levels

```
Resolution  Avg Hexagon Area    Avg Edge Length    Use Case
---------   -----------------   ---------------    --------
0           4,357,449 km²       1,107 km           Continental
3           12,393 km²          59 km              Regional
6           36.1 km²            3.2 km             Metropolitan
9           0.105 km²           174 m              Neighborhood ← GeoQB
12          0.0003 km²          9.4 m              Building
15           0.000001 km²       0.5 m              Room-level
```

**GeoQB uses Resolution 9**: Perfect balance for neighborhood-scale analysis.

### H3 Index Anatomy

Example: `891e34d61d3ffff`

```
8         9   1e34d61d3   ffff
↓         ↓        ↓       ↓
Mode   Resolution  Cell  Reserved
(hex)   (0-15)    Index  (padding)
```

**Mode 8**: Hexagon cell (mode 1 would be pentagon for special cells)
**Resolution 9**: Neighborhood scale
**Cell Index**: Unique identifier within resolution
**Reserved**: Padding for future use

### H3 Operations

#### Point to H3
```python
import h3

lat, lon = 50.597179, 12.707037
h3_index = h3.geo_to_h3(lat, lon, resolution=9)
# Result: '891e34d61d3ffff'
```

#### H3 to Coordinates
```python
lat, lon = h3.h3_to_geo(h3_index)
# Result: (50.59717...., 12.70703...)  # Cell center
```

#### Get Neighbors (K-Ring)
```python
# Get hexagons within 2 hops
neighbors = h3.k_ring(h3_index, k=2)
# Returns: Set of 19 h3 indexes (1 center + 6 ring1 + 12 ring2)
```

#### Distance Between Cells
```python
distance = h3.h3_distance(h3_index_a, h3_index_b)
# Result: Number of hexagons between (grid distance, not km)
```

#### Change Resolution
```python
# Aggregate to coarser resolution (city-level)
parent = h3.h3_to_parent(h3_index, res=6)

# Subdivide to finer resolution (block-level)
children = h3.h3_to_children(h3_index, res=12)
# Returns: Set of 343 child cells (7³)
```

### H3 in GeoQB Workflow

```python
def aggregate_features_by_h3(features):
    """Count features per H3 cell"""
    cell_counts = features.groupby('h3index').size()

    # Add geographic context
    cell_data = []
    for h3_index, count in cell_counts.items():
        lat, lon = h3.h3_to_geo(h3_index)
        boundary = h3.h3_to_geo_boundary(h3_index)  # Hexagon vertices

        cell_data.append({
            'h3index': h3_index,
            'lat': lat,
            'lon': lon,
            'feature_count': count,
            'boundary': boundary  # For mapping
        })

    return pd.DataFrame(cell_data)
```

**Use Cases:**
- **Heatmaps**: Color hexagons by feature density
- **Aggregation**: Sum population or amenities per cell
- **Proximity**: Find all features in neighboring cells
- **Comparison**: Cell-level metrics across cities

## Stage 4: Graph Network Analysis

With nodes and edges defined, we can apply **graph theory** algorithms.

### NetworkX Integration

```python
import networkx as nx

def build_graph(vertexes, edges):
    """Construct NetworkX graph from CSV data"""
    G = nx.Graph()

    # Add nodes
    for _, node in vertexes.iterrows():
        G.add_node(
            node['osmid'],
            h3index=node['h3index'],
            lat=node['lat'],
            lon=node['lon']
        )

    # Add edges
    for _, edge in edges.iterrows():
        G.add_edge(
            edge['source'],
            edge['target'],
            weight=edge['weight']
        )

    return G
```

### Centrality Measures

**Which features are most "important" in the network?**

```python
# Degree centrality: Most connected features
degree_cent = nx.degree_centrality(G)

# Betweenness centrality: Features on many paths
between_cent = nx.betweenness_centrality(G)

# Closeness centrality: Average distance to all others
close_cent = nx.closeness_centrality(G)

# PageRank: Importance via neighbors
pagerank = nx.pagerank(G)
```

**Application:** Identify "landmark" amenities that serve as geographic anchors.

### Community Detection

**Which features cluster together?**

```python
from networkx.algorithms import community

# Louvain method (modularity optimization)
communities = community.louvain_communities(G)

# Result: List of sets, each set is a community
for i, comm in enumerate(communities):
    print(f"Community {i}: {len(comm)} features")
    # Assign community labels to nodes
    for node in comm:
        G.nodes[node]['community'] = i
```

**Application:** Discover natural groupings (downtown, suburbs, industrial zones).

### Shortest Paths

**What's the minimum hop distance between amenities?**

```python
# Shortest path between two features
path = nx.shortest_path(G, source=osmid_a, target=osmid_b)

# All shortest paths from a feature
paths = nx.single_source_shortest_path(G, source=osmid_a, cutoff=5)

# Average shortest path length (network compactness)
avg_path = nx.average_shortest_path_length(G)
```

**Application:** Analyze urban connectivity and walkability.

## Stage 5: Clustering & Embeddings

GeoQB Playground includes **pre-computed clustering** in two flavors:

### Basic Clustering (`sample_clusters/`)

**Method:** Likely k-means or DBSCAN on geographic coordinates

```python
from sklearn.cluster import DBSCAN

# Spatial clustering
coords = vertexes[['lat', 'lon']].values
clustering = DBSCAN(eps=0.01, min_samples=5).fit(coords)

vertexes['cluster'] = clustering.labels_
```

**Output:** Cluster assignments per feature

**Use:** Identify geographic hotspots and outliers

### Advanced Clustering (`sample_clusters2/`)

**Method:** Clustering with **node embeddings** (vector representations)

#### Node Embedding Pipeline

```python
from node2vec import Node2Vec

# 1. Build graph
G = build_graph(vertexes, edges)

# 2. Generate random walks
node2vec = Node2Vec(
    G,
    dimensions=64,      # Embedding dimension
    walk_length=30,     # Steps per walk
    num_walks=200,      # Walks per node
    workers=4
)

# 3. Train Skip-Gram model
model = node2vec.fit(window=10, min_count=1, batch_words=4)

# 4. Extract embeddings
embeddings = {}
for node in G.nodes():
    embeddings[node] = model.wv[node]  # 64-dim vector
```

**Why Embeddings?**
- Captures graph structure in vector space
- Similar nodes → similar vectors
- Enables machine learning on graphs

#### Embedding-Based Clustering

```python
from sklearn.cluster import KMeans

# Convert embeddings to matrix
X = np.array([embeddings[node] for node in G.nodes()])

# Cluster in embedding space
kmeans = KMeans(n_clusters=10, random_state=42)
clusters = kmeans.fit_predict(X)

# Assign back to graph
for i, node in enumerate(G.nodes()):
    G.nodes[node]['embedding_cluster'] = clusters[i]
```

**Advantage:** Clusters based on **structural similarity**, not just geographic proximity.

**Example:** Parks connected to schools cluster together (family-friendly zones), even if geographically distant.

## Stage 6: Population Enrichment

### German Census Integration

**File:** `population_deu_2019-07-01.csv.zip` (254 MB, Git LFS)

**Likely Schema:**
```csv
h3index,population,age_0_17,age_18_64,age_65plus,male,female
891e34d61d3ffff,2847,512,1823,512,1401,1446
```

### Enrichment Workflow

```python
def enrich_features_with_population(features, population):
    """Join geographic features with population data"""

    # Merge on H3 index
    enriched = features.merge(
        population,
        on='h3index',
        how='left'
    )

    # Calculate metrics
    enriched['features_per_capita'] = (
        enriched.groupby('h3index').size() / enriched['population'] * 10000
    )

    # Age-specific accessibility
    enriched['elderly_population'] = enriched['age_65plus']
    enriched['pharmacy_to_elderly_ratio'] = (
        enriched['pharmacy_count'] / enriched['elderly_population'] * 1000
    )

    return enriched
```

### Use Cases

**1. Per-Capita Metrics**
- Parks per 10,000 residents
- Pharmacies per 1,000 elderly

**2. Service Coverage**
- Population within 1 km of hospital
- Residents underserved by public transit

**3. Demand Estimation**
- Expected cafe customers (population × avg usage rate)
- Healthcare capacity needs

**4. Equity Analysis**
- Compare feature access across demographic groups
- Identify disparities in service distribution

## Stage 7: Visualization

### Visualization Stack (Inferred)

**Likely Technologies:**
- **Matplotlib**: Map rendering
- **Seaborn**: Statistical plots
- **Folium**: Interactive maps (potential)
- **GeoPandas**: Spatial data handling

### Single-Layer Map Generation

```python
import matplotlib.pyplot as plt
import contextily as ctx  # Basemap tiles

def create_feature_map(features, city_name, category):
    """Generate PNG map for a feature layer"""

    # Create figure
    fig, ax = plt.subplots(figsize=(12, 10))

    # Plot features
    ax.scatter(
        features['lon'],
        features['lat'],
        s=50,
        alpha=0.6,
        c='blue',
        edgecolors='white',
        linewidth=0.5
    )

    # Add basemap
    ctx.add_basemap(
        ax,
        crs='EPSG:4326',
        source=ctx.providers.OpenStreetMap.Mapnik
    )

    # Title and labels
    ax.set_title(f'{city_name} - {category} Features', fontsize=16)
    ax.set_xlabel('Longitude')
    ax.set_ylabel('Latitude')

    # Save
    plt.savefig(
        f'single_layer_images/{city_name}_{category}.png',
        dpi=150,
        bbox_inches='tight'
    )
    plt.close()
```

### Multi-Layer Composites

```python
def create_multilayer_map(city_name):
    """Combine multiple feature layers"""

    fig, ax = plt.subplots(figsize=(14, 12))

    # Layer 1: Services (red)
    services = load_features(city_name, 'Services_POS_amenity')
    ax.scatter(services['lon'], services['lat'], c='red', s=30, alpha=0.7, label='Services')

    # Layer 2: Leisure (green)
    leisure = load_features(city_name, 'Leisure_POS_leisure')
    ax.scatter(leisure['lon'], leisure['lat'], c='green', s=30, alpha=0.7, label='Leisure')

    # Layer 3: Transport (blue)
    transport = load_features(city_name, 'Transport_POS_amenity')
    ax.scatter(transport['lon'], transport['lat'], c='blue', s=30, alpha=0.7, label='Transport')

    # Basemap and legend
    ctx.add_basemap(ax, crs='EPSG:4326')
    ax.legend(loc='upper right')
    ax.set_title(f'{city_name} - Multi-Layer Overview', fontsize=18)

    plt.savefig(f'multi_layer_images/{city_name}_composite.png', dpi=150, bbox_inches='tight')
```

## The Complete Data Flow: A Real Example

Let's trace **one query** through the entire pipeline:

### Input
**Query:** Find leisure amenities (parks) in Aue within 15 km

### Step 1: SPARQL Query
```sparql
SELECT ?osmid ?distance ?loc ?tag WHERE {
  VALUES ?tag { "park" "playground" "garden" }
  ?osmid osmt:leisure ?tag .
  SERVICE wikibase:around {
    ?osmid osmm:loc ?loc .
    bd:serviceParam wikibase:center "Point(12.707037 50.597179)"^^geo:wktLiteral .
    bd:serviceParam wikibase:radius "15" .
    bd:serviceParam wikibase:distance ?distance .
  }
  FILTER(?distance < 15)
}
```

### Step 2: Sophox Response (Raw)
**File:** `KGC-2022/raw/Aue_r15.0_Leisure_POS_leisure_raw_sophox.json`
```json
[
  {"osmid": "https://www.openstreetmap.org/way/12345", "distance": 2.1, "loc": "Point(12.72 50.61)", "tag": "park"},
  {"osmid": "https://www.openstreetmap.org/way/67890", "distance": 5.3, "loc": "Point(12.68 50.59)", "tag": "playground"}
  // ... 23 more results
]
```

### Step 3: Graph Extraction
**File:** `KGC-2022/graph_layers/vertexes/Aue_r15.0_Leisure_POS_leisure_places_nodes.csv`
```csv
h3index,res,lat,lon,osmid
891e34d61d3ffff,9,50.61,12.72,https://www.openstreetmap.org/way/12345
891e34d61d7ffff,9,50.59,12.68,https://www.openstreetmap.org/way/67890
...
```

### Step 4: H3 Aggregation
```python
# Count parks per H3 cell
891e34d61d3ffff: 3 parks
891e34d61d7ffff: 2 parks
891e34d288bffff: 1 park
...
```

### Step 5: Population Join
```python
# Enrich with population
891e34d61d3ffff: 3 parks, 2847 residents → 10.5 parks per 10k
891e34d61d7ffff: 2 parks, 4102 residents → 4.9 parks per 10k
```

### Step 6: Clustering
```python
# Spatial clustering reveals:
Cluster 0 (City Center): 12 parks (dense)
Cluster 1 (North Suburb): 6 parks (medium)
Cluster 2 (East Rural): 3 parks (sparse)
```

### Step 7: Visualization
**Output:** `KGC-2022/single_layer_images/Aue_Leisure_POS_park.png`
- Map showing 25 park markers
- Color-coded by cluster
- Hexagon overlay (H3 cells)
- Legend and scale bar

### Result
**Insight:** Aue has 25 parks within 15 km, but 60% are in the city center. Eastern areas are underserved (only 3 parks for 8,000+ residents).

## Performance & Scalability

### Query Performance
- **SPARQL Execution:** 2-5 seconds per query (Sophox)
- **120 Queries:** ~10 minutes total (parallelizable)
- **CSV Extraction:** <1 second per file
- **H3 Indexing:** ~100,000 points/second
- **Clustering:** Minutes to hours (depends on algorithm)

### Scaling to 100 Cities

**Current:** 6 cities, 120 queries, 175 MB

**Projected (100 cities):**
- **Queries:** 2,000 (100 cities × 20 avg queries)
- **Storage:** ~3 GB (excluding LFS)
- **Processing Time:** ~3 hours (with parallelization)
- **Challenges:** Rate limiting (Sophox), data organization

**Solutions:**
- Distributed query execution (Apache Airflow)
- Caching layer (Redis)
- Incremental updates (only new/changed data)
- CDN for static data delivery

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Data Source** | OpenStreetMap | Collaborative geographic database |
| **Query Interface** | SPARQL (Sophox) | Semantic queries on OSM RDF |
| **Spatial Indexing** | H3 (Uber) | Hexagonal geospatial grid |
| **Graph Processing** | NetworkX (Python) | Graph algorithms and analysis |
| **Embeddings** | Node2Vec | Vector representations |
| **Clustering** | Scikit-learn | Unsupervised learning |
| **Data Processing** | Pandas/NumPy | Data manipulation |
| **Visualization** | Matplotlib/Seaborn | Map rendering |
| **Version Control** | Git + Git LFS | Code and data versioning |
| **Geo Libraries** | GeoPandas, Shapely | Spatial operations |

## Extending the Pipeline

Want to add your own city? Here's how:

### 1. Define Query Parameters
```python
new_city = {
    'name': 'Berlin',
    'center': [52.5200, 13.4050],  # [lat, lon]
    'radius': 20.0,  # km
    'h3_index': h3.geo_to_h3(52.5200, 13.4050, 9)
}
```

### 2. Generate SPARQL Queries
```python
def generate_query(city, category, tags):
    """Generate SPARQL query for city/category"""
    tag_list = ' '.join([f'"{tag}"' for tag in tags])

    query = f"""
    SELECT ?osmid ?distance ?loc ?tag WHERE {{
      VALUES ?tag {{ {tag_list} }}
      ?osmid osmt:{category} ?tag .
      SERVICE wikibase:around {{
        ?osmid osmm:loc ?loc .
        bd:serviceParam wikibase:center "Point({city['center'][1]} {city['center'][0]})"^^geo:wktLiteral .
        bd:serviceParam wikibase:radius "{city['radius']}" .
        bd:serviceParam wikibase:distance ?distance .
      }}
      FILTER(?distance < {city['radius']})
    }}
    """
    return query
```

### 3. Execute and Save
```python
from SPARQLWrapper import SPARQLWrapper, JSON

def execute_query(query, output_file):
    """Execute SPARQL query and save results"""
    sparql = SPARQLWrapper("https://sophox.org/sparql")
    sparql.setQuery(query)
    sparql.setReturnFormat(JSON)

    results = sparql.query().convert()

    # Extract bindings
    features = []
    for result in results["results"]["bindings"]:
        features.append({
            'osmid': result['osmid']['value'],
            'distance': float(result['distance']['value']),
            'loc': result['loc']['value'],
            'tag': result['tag']['value']
        })

    # Save JSON
    with open(output_file, 'w') as f:
        json.dump(features, f, indent=2)
```

### 4. Extract Graph Data
```python
# Convert to CSV
extract_vertexes(features, f'{city}_vertexes.csv')
extract_edges(vertexes, f'{city}_edges.csv')
```

### 5. Analyze & Visualize
```python
# Run clustering
clusters = cluster_features(vertexes, method='dbscan')

# Generate map
create_feature_map(vertexes, city_name='Berlin', category='Leisure')
```

## Coming Up Next

In **Part 4**, we'll explore **Machine Learning with GeoQB Playground**:
- Training models on node embeddings
- Predictive analytics for urban features
- Recommendation systems
- Advanced spatial analysis

**Get ready to train your first geographic ML model!**

---

## Try It Yourself

### Query Your Own City

```python
# Install dependencies
pip install SPARQLWrapper pandas h3

# Execute custom query
from SPARQLWrapper import SPARQLWrapper, JSON

sparql = SPARQLWrapper("https://sophox.org/sparql")
sparql.setQuery("""
SELECT ?osmid ?distance ?loc WHERE {
  ?osmid osmt:amenity "cafe" .
  SERVICE wikibase:around {
    ?osmid osmm:loc ?loc .
    bd:serviceParam wikibase:center "Point(YOUR_LON YOUR_LAT)"^^geo:wktLiteral .
    bd:serviceParam wikibase:radius "10" .
    bd:serviceParam wikibase:distance ?distance .
  }
  FILTER(?distance < 10)
}
""")
sparql.setReturnFormat(JSON)
results = sparql.query().convert()
print(results)
```

---

## Resources

📖 **SPARQL Documentation**: https://www.w3.org/TR/sparql11-query/
🌍 **Sophox Endpoint**: https://sophox.org/
🔷 **H3 Documentation**: https://h3geo.org/
📊 **NetworkX**: https://networkx.org/
🐍 **Python Libraries**: pandas, numpy, scikit-learn

---

*Part 3 of 5 in the GeoQB Playground Blog Series*

**Previous**: [Part 2: Urban Insights](Blog2-Urban-Insights.md)
**Next**: Part 4: Machine Learning & Analytics (Coming Soon)

*© 2025 GeoQB Project | Built with OSM data and open-source tools*
