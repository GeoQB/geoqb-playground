# GeoQB Playground

A research data repository for geographic knowledge extraction and quality assessment from OpenStreetMap (OSM) data. This project analyzes urban features across German cities using SPARQL queries to build knowledge graphs from geospatial data.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Data Source](https://img.shields.io/badge/Data%20Source-OpenStreetMap-green.svg)](https://www.openstreetmap.org)

## Overview

**GeoQB Playground** extracts and analyzes geographic features from OpenStreetMap using the Sophox SPARQL endpoint. The project focuses on six German cities, querying features within 15 km radius across five semantic domains (Environment, Leisure, Lifestyle, Services, Transport).

### Key Features

- **SPARQL-based OSM Queries** - Structured geographic data extraction
- **H3 Geospatial Indexing** - Uber's hierarchical hexagonal spatial index
- **Graph-based Analysis** - Network representation of geographic features
- **Multi-domain Coverage** - Five semantic categories with positive/negative classification
- **Clustering & Embeddings** - Advanced geographic feature analysis
- **Visualization Pipeline** - Automated map generation (199 images)
- **Population Enrichment** - Integration with German census data

### Project Statistics

| Metric | Value |
|--------|-------|
| **Total Files** | 949 |
| **Total Size** | ~175 MB (+ 254 MB Git LFS) |
| **Cities Analyzed** | 6 (German) |
| **Feature Categories** | 5 domains |
| **Query Combinations** | 120 datasets |
| **Visualizations** | 199 PNG images |
| **Graph Nodes** | Varies by location (1,000s) |

## Table of Contents

- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Geographic Coverage](#geographic-coverage)
- [Data Pipeline](#data-pipeline)
- [Documentation](#documentation)
- [Use Cases](#use-cases)
- [Data Formats](#data-formats)
- [Contributing](#contributing)
- [License](#license)

## Quick Start

### Prerequisites

- **Git** with **Git LFS** (for population data)
- **Python 3.x** (for data processing scripts)
- **jq** (optional, for JSON analysis)
- **csvkit** (optional, for CSV manipulation)

### Installation

```bash
# Clone the repository
git clone http://local_proxy@127.0.0.1:47597/git/GeoQB/geoqb-playground
cd geoqb-playground

# Install Git LFS and pull large files
git lfs install
git lfs pull

# Verify data integrity
ls -lh KGC-2022/
```

### Quick Data Access

```bash
# View metadata for a query
cat KGC-2022/md/Aue_r15.0_Leisure_POS_amenity_MD.json | jq '.'

# Check raw Sophox response
cat KGC-2022/raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json | jq '.[] | select(.distance < 5)'

# Examine graph nodes
head -20 KGC-2022/graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv

# View visualization
open KGC-2022/single_layer_images/Aue_Leisure_POS_amenity.png
```

## Project Structure

```
geoqb-playground/
├── KGC-2022/                      # Main data directory (137 MB)
│   ├── md/                        # Metadata & query definitions (120 files)
│   ├── raw/                       # Raw Sophox API responses (120 files)
│   ├── graph_layers/              # Graph data (vertexes & edges)
│   │   ├── vertexes/              # Place nodes with H3 indexes (60 CSV)
│   │   └── edges/                 # Tag relationship links (60 CSV)
│   ├── sample_clusters/           # Basic clustering analysis (9.9 MB)
│   ├── sample_clusters2/          # Extended clustering + embeddings (45 MB)
│   ├── sample_score/              # Quality/score metrics (20 MB)
│   ├── extract-stage/             # Processed OSM tag layers (21 MB)
│   ├── single_layer_images/       # Individual visualizations (199 PNG)
│   ├── multi_layer_images/        # Composite visualizations
│   └── stage/data4good/           # Population enrichment data
├── default/                       # Default/fallback data (38 MB)
├── docs/                          # Project documentation
│   ├── ARCHITECTURE.md            # System architecture overview
│   ├── MODULES.md                 # Detailed module descriptions
│   ├── FEATURES.md                # Feature analysis guide
│   ├── DEPLOYMENT.md              # Pipeline deployment guide
│   └── SECURITY.md                # Security recommendations
├── LICENSE                        # Apache 2.0 License
└── README.md                      # This file
```

## Geographic Coverage

### Analyzed Cities

| City | State | Coordinates | H3 Index | Search Radius |
|------|-------|-------------|----------|---------------|
| **Aue** | Saxony | 50.597°N, 12.707°E | `891e34d61d3ffff` | 15 km |
| **Chemnitz** | Saxony | 50.828°N, 12.921°E | `891e34c373bffff` | 15 km |
| **Stollberg** | Saxony | 50.709°N, 12.777°E | `891e34d0b87ffff` | 15 km |
| **Stralsund** | Mecklenburg-Vorpommern | 54.312°N, 13.089°E | `891e1eb5a9bffff` | 15 km |
| **Wismar** | Mecklenburg-Vorpommern | 53.894°N, 11.463°E | `891e1ca8b03ffff` | 15 km |
| **Zwickau** | Saxony | 50.719°N, 12.495°E | `891e34f4227ffff` | 15 km |

### Feature Categories

#### 1. Environment
- **Positive:** Fountains, drinking water, waste management, recycling
- **Negative:** Geological hazards, industrial land use, quarries

#### 2. Leisure
- **Positive:** Parks, sports facilities, cultural sites, monuments
- **Negative:** Gambling venues, adult entertainment

#### 3. Lifestyle
- **Positive:** Cafes, restaurants, bakeries, craft shops
- **Negative:** Harmful services (brothels, weapons, alcohol/tobacco)

#### 4. Services
- **Positive:** Healthcare, post offices, banks, emergency services
- **Negative:** Prisons, detention centers, hazard indicators

#### 5. Transport
- **Positive:** Public transit, bike rentals, charging stations
- **Negative:** Motorways, airports (noise/pollution sources)

## Data Pipeline

### Stage 1: Query Definition
Define SPARQL queries for specific OSM tags around geographic centers.

**Output:** `md/*.json` metadata files

### Stage 2: Data Acquisition
Execute queries against Sophox SPARQL endpoint for OpenStreetMap data.

**Output:** `raw/*.json` raw API responses

### Stage 3: Graph Extraction
Convert raw JSON to structured CSV graph data (nodes and edges).

**Output:** `graph_layers/vertexes/*.csv`, `graph_layers/edges/*.csv`

### Stage 4: Analysis
Perform clustering, scoring, embedding generation, and enrichment.

**Output:** `sample_clusters*/`, `sample_score/`, `extract-stage/`

### Stage 5: Visualization
Render single-layer and multi-layer map visualizations.

**Output:** `*_images/*.png`

## Documentation

Comprehensive documentation is available in the `docs/` directory:

### Architecture & Design
- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - System architecture, data flow, component design
- **[MODULES.md](docs/MODULES.md)** - Detailed module descriptions, schemas, examples

### Features & Deployment
- **[FEATURES.md](docs/FEATURES.md)** - Feature overview, capabilities, analysis methods
- **[DEPLOYMENT.md](docs/DEPLOYMENT.md)** - Pipeline deployment, configuration, best practices

### Security & Guidelines
- **[SECURITY.md](docs/SECURITY.md)** - OWASP analysis, security recommendations, data privacy

## Use Cases

### Urban Planning & Analysis
- **Amenity Accessibility** - Measure distance to essential services
- **Feature Distribution** - Analyze spatial patterns of urban features
- **Service Gaps** - Identify underserved areas
- **Comparative Analysis** - Compare cities across feature categories

### OSM Quality Assessment
- **Data Completeness** - Evaluate OSM coverage in different areas
- **Tag Consistency** - Analyze tagging patterns and quality
- **Contribution Patterns** - Understand OSM mapping activities

### Research & Academia
- **Geographic Knowledge Graphs** - Build semantic networks from spatial data
- **Spatial Clustering** - Study feature grouping and relationships
- **Urban Morphology** - Analyze city structure and form
- **Population-Feature Analysis** - Correlate demographics with amenities

### Machine Learning
- **Node Embeddings** - Vector representations of geographic features
- **Similarity Analysis** - Find similar locations or features
- **Prediction Models** - Forecast feature presence or quality
- **Recommendation Systems** - Suggest locations based on feature profiles

## Data Formats

### Metadata (JSON)
```json
{
  "location_name": "Aue",
  "center": [50.597179, 12.707037],
  "myBBCenter_h3index": "891e34d61d3ffff",
  "query": "SELECT ?osmid ?distance ?loc ?tag WHERE { ... }",
  "fnRawSophoxResponse": "raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json",
  "fnPlaces": "graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv",
  "weight": 1,
  "label": "Leisure_POS"
}
```

### Raw Data (JSON)
```json
[
  {
    "osmid": "https://www.openstreetmap.org/way/331346927",
    "distance": 1.333,
    "loc": "Point(12.7052137 50.5852509)",
    "tag": "place_of_worship"
  }
]
```

### Graph Nodes (CSV)
```csv
h3index,res,lat,lon,osmid
891e34d288bffff,9,50.5660034,12.5290274,https://www.openstreetmap.org/way/217798681
```

## Technology Stack

- **SPARQL** - Query language for semantic data
- **Sophox** - SPARQL endpoint for OpenStreetMap
- **H3** - Uber's Hexagonal Hierarchical Geospatial Indexing System
- **OpenStreetMap** - Collaborative global map data
- **Python** - Data processing (inferred)
- **Graph Analysis** - NetworkX or similar (inferred)
- **Visualization** - Matplotlib/Seaborn (inferred)

## Examples

### Find Closest Features

```bash
# Find leisure amenities within 2 km of Aue center
jq -r '.[] | select(.distance < 2) | "\(.distance) km - \(.tag) (\(.osmid))"' \
  KGC-2022/raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json
```

### Count Features by City

```bash
# Count nodes per city for leisure amenities
for city in Aue Chemnitz Stollberg Stralsund Wismar Zwickau; do
  count=$(tail -n +2 "KGC-2022/graph_layers/vertexes/${city}_r15.0_Leisure_POS_amenity_places_nodes.csv" | wc -l)
  echo "$city: $count features"
done
```

### Extract H3 Indexes

```bash
# Get unique H3 cells for a location
tail -n +2 KGC-2022/graph_layers/vertexes/Aue_r15.0_Leisure_POS_amenity_places_nodes.csv | \
  cut -d',' -f1 | sort -u
```

### Analyze Query Coverage

```bash
# Find which queries returned the most results
for file in KGC-2022/raw/*.json; do
  count=$(jq 'length' "$file" 2>/dev/null || echo "0")
  echo "$(basename "$file" _raw_sophox.json): $count results"
done | sort -t':' -k2 -rn | head -10
```

## File Naming Convention

All files follow a consistent naming pattern:

```
{Location}_r{Radius}_{Category}_{Polarity}_{Tag}_{Type}.{ext}
```

**Example:**
- `Aue_r15.0_Leisure_POS_amenity_MD.json` - Metadata
- `Aue_r15.0_Leisure_POS_amenity_raw_sophox.json` - Raw data
- `Aue_r15.0_Leisure_POS_amenity_places_nodes.csv` - Graph nodes

**Components:**
- **Location:** City name (Aue, Chemnitz, etc.)
- **Radius:** Search distance in km (15.0)
- **Category:** Domain (Environment, Leisure, Lifestyle, Services, Transport)
- **Polarity:** POS (positive/beneficial) or NEG (negative/contextual)
- **Tag:** OSM tag type (amenity, leisure, etc.)
- **Type:** File stage (MD, raw_sophox, places_nodes, tag_links)

## Contributing

This is a research data repository. Contributions are welcome in the following areas:

### Data Contributions
- Additional German cities
- New feature categories
- Updated OSM queries
- External enrichment datasets

### Analysis Contributions
- New clustering algorithms
- Alternative embedding methods
- Advanced visualization techniques
- Statistical analysis scripts

### Documentation Contributions
- Code examples
- Analysis tutorials
- Use case studies
- API documentation

### Getting Started

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-analysis`)
3. Commit your changes (`git commit -m 'Add new clustering method'`)
4. Push to the branch (`git push origin feature/new-analysis`)
5. Open a Pull Request

### Guidelines

- Follow the existing naming convention
- Document all new queries and parameters
- Provide examples and usage instructions
- Test data integrity and validate outputs
- Update documentation for new features

## Data Sources & Attribution

### OpenStreetMap
All geographic data is sourced from OpenStreetMap (OSM), © OpenStreetMap contributors.

- **Website:** https://www.openstreetmap.org
- **License:** ODbL (Open Database License)
- **Attribution:** © OpenStreetMap contributors

### Sophox SPARQL Endpoint
SPARQL queries executed via Sophox, a SPARQL endpoint for OpenStreetMap data.

- **Service:** https://sophox.org

### Population Data
German population data from official census (2019-07-01).

- **Source:** data4good / German Census Bureau
- **File:** `population_deu_2019-07-01.csv.zip` (Git LFS)

## License

This project is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE) file for details.

### Data License
OpenStreetMap data is licensed under the **Open Database License (ODbL)**:
- https://opendatacommons.org/licenses/odbl/

**You are free to:**
- Share, copy, and redistribute the data
- Adapt, transform, and build upon the data

**Under the conditions:**
- **Attribution** - Credit OpenStreetMap contributors
- **Share-Alike** - Derivative works must use the same license
- **Keep Open** - If you redistribute, keep data open

## Citation

If you use this dataset in research, please cite:

```bibtex
@dataset{geoqb_playground_2022,
  author = {Kämpf, Mirko},
  title = {GeoQB Playground: Geographic Knowledge Extraction from OpenStreetMap},
  year = {2022},
  publisher = {GitHub},
  url = {http://local_proxy@127.0.0.1:47597/git/GeoQB/geoqb-playground}
}
```

## Contact & Support

**Project Maintainer:** Mirko Kämpf
- **Email:** mirko.kaempf@gmail.com

**Issues & Questions:**
- Open an issue on the repository
- Check existing documentation in `docs/`
- Review examples in this README

## Acknowledgments

- **OpenStreetMap Community** - For collaborative mapping efforts
- **Sophox Project** - For providing SPARQL endpoint access
- **Uber H3** - For the hexagonal geospatial indexing system
- **Wikibase** - For geospatial service APIs

## Related Projects

- **OSM Quality Analysis** - https://wiki.openstreetmap.org/wiki/Quality_assurance
- **Uber H3** - https://h3geo.org/
- **Sophox** - https://sophox.org/
- **Wikidata SPARQL** - https://query.wikidata.org/

## Version History

- **v1.0** (2022-04-09) - Initial data release with KGC-2022 dataset
  - 6 German cities analyzed
  - 5 feature categories
  - 120 query combinations
  - 949 total files

## Future Directions

Potential expansions and improvements:

- [ ] Add more German cities (Berlin, Munich, Hamburg, etc.)
- [ ] Temporal analysis (compare OSM data over time)
- [ ] Real-time query updates
- [ ] Interactive web visualizations
- [ ] API for programmatic access
- [ ] Docker containerization for processing pipeline
- [ ] Automated CI/CD for data updates
- [ ] Machine learning model training
- [ ] Cross-country analysis (Austria, Switzerland, etc.)
- [ ] Integration with other geospatial datasets

---

**Built with data from OpenStreetMap** © OpenStreetMap contributors
**Processed with SPARQL queries via Sophox**
**Indexed using Uber H3 geospatial system**

For detailed information, see the [documentation](docs/) directory.
