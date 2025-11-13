# GeoQB Playground

### Transform OpenStreetMap into Analyzable Geographic Knowledge Graphs

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Data Source](https://img.shields.io/badge/Data%20Source-OpenStreetMap-green.svg)](https://www.openstreetmap.org)
[![Cities](https://img.shields.io/badge/Cities-6%20German-orange.svg)](#geographic-coverage)
[![Datasets](https://img.shields.io/badge/Datasets-120-purple.svg)](#project-statistics)

**Skip months of data collection and jump straight to analysis.** GeoQB Playground provides ready-to-use geographic knowledge graphs extracted from OpenStreetMap, covering 6 German cities with comprehensive urban feature analysis.

---

## 🎯 What You Get

When you clone this repository, you receive:

### ✅ **Ready-to-Analyze Data** (175 MB + 254 MB population data)
- **120 Pre-executed Queries** - Already fetched from OpenStreetMap
- **949 Structured Files** - Metadata, raw data, graphs, analytics, visualizations
- **6 Cities Analyzed** - Aue, Chemnitz, Stollberg, Stralsund, Wismar, Zwickau
- **5 Semantic Domains** - Environment, Leisure, Lifestyle, Services, Transport

### ✅ **Graph-Ready Structures**
- **CSV Graph Data** - Nodes (vertexes) and edges ready for NetworkX, Neo4j, or any graph database
- **H3 Geospatial Indexes** - Hierarchical hexagonal spatial indexing for efficient analysis
- **Pre-computed Embeddings** - 64-dimensional vector representations for machine learning

### ✅ **Analysis Results**
- **Clustering Data** - Automatically grouped similar features
- **Quality Scores** - OSM data completeness metrics
- **199 Visualizations** - PNG maps showing feature distributions

### ✅ **Complete Documentation**
- **Architecture Guide** - How everything fits together
- **Module Descriptions** - Detailed data schemas and examples
- **Feature Analysis** - 24 documented capabilities
- **Deployment Guide** - How to process new cities
- **Security Best Practices** - OWASP analysis and recommendations

---

## 📊 Project Statistics at a Glance

| What | Count | Size |
|------|------:|-----:|
| 🏙️ **Cities Analyzed** | 6 German cities | 15 km radius each |
| 📁 **Total Files** | 949 files | ~175 MB |
| 🔍 **Query Combinations** | 120 datasets | 5 categories × 2 polarities |
| 🗺️ **Visualizations** | 199 PNG images | 16 MB |
| 📊 **Graph Data Files** | 120 CSV files | Nodes + edges |
| 🤖 **ML Embeddings** | Pre-computed | 45 MB |
| 👥 **Population Data** | German census 2019 | 254 MB (Git LFS) |

---

## 🚀 Quick Start (5 Minutes)

### Step 1: Clone and Setup

```bash
# Clone the repository
git clone https://github.com/GeoQB/geoqb-playground.git
cd geoqb-playground

# Get large files (population data)
git lfs install
git lfs pull

# Verify you have the data
ls -lh KGC-2022/
```

### Step 2: Explore a City (No Code Required!)

```bash
# See what leisure amenities exist in Aue
cat KGC-2022/raw/Aue_r15.0_Leisure_POS_amenity_raw_sophox.json | jq '.[] | {tag, distance}'

# Output example:
# {
#   "tag": "place_of_worship",
#   "distance": 1.333
# }
# {
#   "tag": "park",
#   "distance": 2.1
# }
```

### Step 3: Analyze with Python (3 lines)

```python
import pandas as pd

# Load graph data for Chemnitz leisure amenities
df = pd.read_csv('KGC-2022/graph_layers/vertexes/Chemnitz_r15.0_Leisure_POS_amenity_places_nodes.csv')

# See what you got
print(f"Found {len(df)} leisure amenities in Chemnitz")
print(df.head())

# Output:
# Found 847 leisure amenities in Chemnitz
#       h3index  res        lat        lon                                osmid
# 0  891e34c...    9  50.828012  12.921045  https://www.openstreetmap.org/way/...
```

**That's it!** You're now analyzing real urban data. 🎉

---

## 💡 What Can You Do With This?

### 🏛️ Urban Planning
- **Identify service gaps** - Find neighborhoods without parks, pharmacies, or schools
- **Measure accessibility** - Calculate distances to essential services
- **Compare cities** - Benchmark amenity distribution across locations
- **Plan new infrastructure** - Data-driven site selection for public facilities

**Example:** [Find where Aue should build its next park](MARKETING/Blog2-Urban-Insights.md#case-study-1-where-should-aue-build-its-next-park)

### 🔬 Research & Academia
- **Geographic Knowledge Graphs** - Pre-built semantic networks from spatial data
- **Urban Morphology** - Study city structure and organization patterns
- **OSM Quality Assessment** - Evaluate mapping completeness and consistency
- **Population-Amenity Correlation** - Link demographics with urban features

**Example:** Published research using this dataset (coming soon)

### 🤖 Machine Learning
- **Pre-trained Embeddings** - 64-dimensional vectors ready for your models
- **Urban Quality Prediction** - Train models to score neighborhoods
- **Location Similarity** - Find similar places using cosine similarity
- **Graph Neural Networks** - Apply GNNs to spatial data

**Example:** [6 ML Applications with Code](MARKETING/Blog4-Machine-Learning.md)

### 💼 Business Intelligence
- **Site Selection** - Find optimal locations for new stores/services
- **Market Analysis** - Understand competitive landscapes
- **Real Estate Scoring** - Rank neighborhoods by amenity access
- **Demand Estimation** - Population-based opportunity identification

**Example:** [Pharmacy chain expansion analysis](MARKETING/Blog2-Urban-Insights.md#case-study-2-optimizing-pharmacy-placement-in-zwickau)

---

## 🗺️ Geographic Coverage

### 6 German Cities Analyzed

| City | State | Population | Type | Coordinates |
|------|-------|------------|------|-------------|
| **Aue** | Saxony | ~17,000 | Small mountain town | 50.597°N, 12.707°E |
| **Chemnitz** | Saxony | ~245,000 | Industrial hub | 50.828°N, 12.921°E |
| **Stollberg** | Saxony | ~12,000 | Forest gateway | 50.709°N, 12.777°E |
| **Stralsund** | M-V | ~59,000 | Hanseatic port (UNESCO) | 54.312°N, 13.089°E |
| **Wismar** | M-V | ~43,000 | Coastal medieval | 53.894°N, 11.463°E |
| **Zwickau** | Saxony | ~89,000 | Automotive city | 50.719°N, 12.495°E |

**Search Radius:** 15 km from city center for all locations

### 5 Feature Categories × 2 Polarities = 10 Layers per City

#### 🌿 Environment
- ✅ **Positive:** Fountains, drinking water, recycling, waste management
- ⚠️ **Negative:** Industrial zones, geological hazards, quarries, brownfields

#### 🎭 Leisure
- ✅ **Positive:** Parks, sports facilities, museums, monuments, cultural sites
- ⚠️ **Negative:** Gambling venues, adult entertainment

#### ☕ Lifestyle
- ✅ **Positive:** Cafes, restaurants, bakeries, craft shops, local businesses
- ⚠️ **Negative:** Casinos, weapons shops, harmful services

#### 🏥 Services
- ✅ **Positive:** Hospitals, pharmacies, banks, post offices, emergency services
- ⚠️ **Negative:** Prisons, detention centers

#### 🚌 Transport
- ✅ **Positive:** Bus stations, bike rentals, EV charging, public transit
- ⚠️ **Negative:** Motorways (barriers), airports (noise pollution)

**Polarity System:** Each feature weighted +1 (beneficial) or -1 (contextual) for quality scoring

---

## 📂 What's in the Repository

```
geoqb-playground/
│
├── 📊 KGC-2022/                    # Main data (137 MB)
│   │
│   ├── 📝 md/                      # 120 Metadata JSONs
│   │   └── Contains: SPARQL queries, coordinates, file references
│   │
│   ├── 🔍 raw/                     # 120 Raw Sophox responses
│   │   └── Contains: Unprocessed OSM query results
│   │
│   ├── 🕸️ graph_layers/           # Graph data (2.3 MB)
│   │   ├── vertexes/              # 60 CSV files: Places with H3 indexes
│   │   └── edges/                 # 60 CSV files: Feature relationships
│   │
│   ├── 🎯 sample_clusters/        # Basic clustering (9.9 MB)
│   ├── 🧠 sample_clusters2/       # Advanced + embeddings (45 MB) ⭐
│   ├── 📈 sample_score/           # Quality metrics (20 MB)
│   ├── 🔬 extract-stage/          # Tag layer analysis (21 MB)
│   │
│   ├── 🖼️ single_layer_images/    # 199 PNG maps (16 MB)
│   ├── 🗺️ multi_layer_images/     # Composite maps (9 MB)
│   │
│   └── 👥 stage/data4good/        # Population data (254 MB Git LFS)
│
├── 📚 docs/                        # Complete documentation
│   ├── ARCHITECTURE.md            # System design & data flow
│   ├── MODULES.md                 # Data schemas & formats
│   ├── FEATURES.md                # 24 capabilities explained
│   ├── DEPLOYMENT.md              # Process new cities
│   └── SECURITY.md                # OWASP analysis
│
├── 📣 MARKETING/                   # 5-part blog series
│   ├── Blog1-Introduction.md      # What is GeoQB?
│   ├── Blog2-Urban-Insights.md    # City analysis case studies
│   ├── Blog3-Technology.md        # SPARQL, H3, graphs
│   ├── Blog4-Machine-Learning.md  # 6 ML applications
│   └── Blog5-Community.md         # How to contribute
│
└── 📄 README.md                   # You are here!
```

**⭐ Hot Tip:** The `sample_clusters2/` directory contains **pre-computed node embeddings** (64-dim vectors) that save hours of processing time for ML applications!

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Data Source** | OpenStreetMap | 7+ million contributors worldwide |
| **Query Language** | SPARQL | Semantic queries on OSM RDF graph |
| **API** | Sophox | SPARQL endpoint for OSM |
| **Spatial Index** | H3 (Uber) | Hexagonal hierarchical geospatial grid |
| **Graph Format** | CSV (NetworkX-ready) | Nodes & edges for analysis |
| **Embeddings** | Node2Vec (inferred) | 64-dim vector representations |
| **Population** | German Census 2019 | Demographic enrichment |
| **License** | Apache 2.0 + ODbL | Fully open-source |

---

## 📖 Complete Documentation

### Start Here
- 📘 **[README.md](README.md)** ← You are here - Overview and quick start
- 📗 **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - How the system works (data flow, pipeline stages)

### Deep Dives
- 📕 **[MODULES.md](docs/MODULES.md)** - Every file type explained with schemas
- 📙 **[FEATURES.md](docs/FEATURES.md)** - 24 capabilities and use cases
- 📔 **[DEPLOYMENT.md](docs/DEPLOYMENT.md)** - Add new cities, Docker, CI/CD
- 📓 **[SECURITY.md](docs/SECURITY.md)** - OWASP Top 10 analysis

### Learn by Example
- 🎯 **[Blog Series](MARKETING/)** - 5-part tutorial series (22,000+ words)
  - Part 1: Introduction & Overview
  - Part 2: Urban Insights & Case Studies
  - Part 3: Technology Deep Dive (SPARQL, H3, Graphs)
  - Part 4: Machine Learning Applications
  - Part 5: Contributing to the Project

**Total Documentation:** 30,000+ words, 100+ code examples

---

## 💻 Code Examples

### Example 1: Find Parks Within 5km

```bash
jq '.[] | select(.distance < 5 and .tag == "park")' \
  KGC-2022/raw/Chemnitz_r15.0_Leisure_POS_leisure_raw_sophox.json
```

### Example 2: Count Amenities by H3 Cell

```python
import pandas as pd

df = pd.read_csv('KGC-2022/graph_layers/vertexes/Wismar_r15.0_Services_POS_amenity_places_nodes.csv')
cell_counts = df.groupby('h3index').size().sort_values(ascending=False)

print("Top 5 H3 cells by amenity count:")
print(cell_counts.head())
```

### Example 3: Urban Quality Score

```python
import pandas as pd

# Load positive and negative features
pos = pd.read_csv('KGC-2022/graph_layers/vertexes/Zwickau_r15.0_Services_POS_amenity_places_nodes.csv')
neg = pd.read_csv('KGC-2022/graph_layers/vertexes/Zwickau_r15.0_Services_NEG_amenity_places_nodes.csv')

# Calculate quality by H3 cell
pos_counts = pos.groupby('h3index').size()
neg_counts = neg.groupby('h3index').size()

quality = (pos_counts - neg_counts) / (pos_counts + neg_counts)
print(f"Average urban quality score: {quality.mean():.3f}")
```

### Example 4: Interactive Map (with Folium)

```python
import pandas as pd
import folium

# Load data
df = pd.read_csv('KGC-2022/graph_layers/vertexes/Stralsund_r15.0_Leisure_POS_leisure_places_nodes.csv')

# Create map centered on Stralsund
m = folium.Map(location=[54.312, 13.089], zoom_start=12)

# Add markers
for _, row in df.iterrows():
    folium.CircleMarker(
        location=[row['lat'], row['lon']],
        radius=5,
        popup=row['osmid'],
        color='green',
        fill=True
    ).add_to(m)

# Save
m.save('stralsund_leisure_map.html')
print("Map saved! Open stralsund_leisure_map.html in your browser.")
```

**More Examples:** See [MODULES.md](docs/MODULES.md) and [FEATURES.md](docs/FEATURES.md)

---

## 🤝 Contributing

We welcome contributions! Whether you're adding cities, improving analysis, or fixing typos.

### Ways to Contribute

1. **🗺️ Add New Cities** - Expand coverage to 100+ cities
2. **🔧 Improve Features** - Better clustering, temporal analysis, real-time updates
3. **🛠️ Build Tools** - Web UI, REST API, Docker containers
4. **📝 Write Documentation** - Tutorials, examples, translations
5. **🔬 Research Collaboration** - Co-author papers, share findings
6. **🐛 Report Issues** - Found a bug? Let us know!

### Quick Start for Contributors

```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR_USERNAME/geoqb-playground.git
cd geoqb-playground

# Create a feature branch
git checkout -b add-berlin-data

# Make your changes
# ...

# Commit and push
git add .
git commit -m "feat: Add Berlin city data"
git push origin add-berlin-data

# Open a Pull Request on GitHub
```

**New Contributors Welcome!** We provide mentorship and support. See [Blog5-Community.md](MARKETING/Blog5-Community-Contribution.md) for detailed guide.

---

## 📜 License & Attribution

### Project License
**Apache 2.0** - You are free to use, modify, and distribute this project.

### Data License
**OpenStreetMap data** is licensed under **ODbL (Open Database License)**:
- ✅ Free to share and adapt
- ✅ Must attribute © OpenStreetMap contributors
- ✅ Derivative works must remain open (share-alike)

**Required Attribution:**
```
Data © OpenStreetMap contributors
Licensed under ODbL: https://opendatacommons.org/licenses/odbl/
```

### Citation

If you use this dataset in research, please cite:

```bibtex
@dataset{geoqb_playground_2022,
  author = {Kämpf, Mirko},
  title = {GeoQB Playground: Geographic Knowledge Extraction from OpenStreetMap},
  year = {2022},
  publisher = {GitHub},
  url = {https://github.com/GeoQB/geoqb-playground}
}
```

---

## 📧 Contact & Support

### Get Help
- 💬 **GitHub Discussions** - Ask questions, share ideas
- 🐛 **GitHub Issues** - Report bugs or request features
- 📖 **Documentation** - Check `docs/` directory first
- 📧 **Email** - mirko.kaempf@gmail.com

### Stay Updated
- ⭐ **Star this repo** on GitHub
- 👀 **Watch** for updates
- 📰 **Newsletter** - geoqb-announce@googlegroups.com (coming soon)

### Community
- 💼 **LinkedIn** - GeoQB Playground (coming soon)
- 🐦 **Twitter** - @GeoQBProject (coming soon)
- 💬 **Discord** - Join our server (coming soon)

---

## 🏆 Acknowledgments

This project wouldn't exist without:

- 🌍 **OpenStreetMap Community** - 7+ million volunteer mappers worldwide
- 🔷 **Sophox Project** - Providing SPARQL endpoint for OSM
- 📊 **Uber H3** - Hexagonal geospatial indexing system
- 🗺️ **Wikibase** - Geospatial service APIs
- 🇩🇪 **German Census Bureau** - Population data (data4good)

**Thank you to all contributors and supporters!**

---

## 🎯 Roadmap

### ✅ Completed (v1.0 - Current)
- 6 German cities analyzed
- 120 query datasets
- Complete documentation
- 5-part blog series

### 🎯 Next Steps (v1.1 - Q1 2025)
- [ ] Add 10 new cities (Berlin, Munich, Hamburg...)
- [ ] Web visualization platform (alpha)
- [ ] Processing scripts release
- [ ] First research paper submission

### 🚀 Future (v2.0 - 2025)
- [ ] 100+ cities worldwide
- [ ] REST API for programmatic access
- [ ] Temporal analysis (track changes over time)
- [ ] Real-time OSM updates
- [ ] Pre-trained ML models
- [ ] Mobile applications

**Want to help?** See [Contributing](#contributing) above!

---

## ❓ FAQ

### Q: Is this data current?
**A:** The data was collected in 2022. OSM is constantly updated by volunteers, so some features may have changed. We plan to add temporal updates in v2.0.

### Q: Can I use this for commercial purposes?
**A:** Yes! Apache 2.0 license allows commercial use. Just maintain OSM attribution as required by ODbL.

### Q: How do I add my own city?
**A:** See [DEPLOYMENT.md](docs/DEPLOYMENT.md) and [Blog5-Community.md](MARKETING/Blog5-Community-Contribution.md) for step-by-step guides. We provide support!

### Q: What if I don't know Python?
**A:** The raw data is in JSON and CSV formats - use any tool you like (Excel, R, Tableau, QGIS, etc.). Python examples are provided for convenience.

### Q: Can I use this for my thesis/paper?
**A:** Absolutely! That's what it's built for. Please cite the dataset (see [Citation](#citation) above).

### Q: Where's the processing code?
**A:** Currently, this is a data repository. Processing scripts will be released in v1.1 (Q1 2025). The pipeline is documented in [ARCHITECTURE.md](docs/ARCHITECTURE.md).

### Q: How accurate is OpenStreetMap?
**A:** OSM quality varies by region. German cities have excellent coverage. See [quality metrics](docs/FEATURES.md#10-quality-scoring) in the data.

---

## 🌟 Star History

**Help us grow!** ⭐ Star this repo if you find it useful.

Target milestones:
- ✅ 10 stars - Documentation complete
- 🎯 100 stars - Add 10 new cities
- 🎯 500 stars - Launch web platform
- 🎯 1,000 stars - REST API release

---

## 🔗 Related Resources

### OpenStreetMap
- **Main Site:** https://www.openstreetmap.org
- **Wiki:** https://wiki.openstreetmap.org
- **Quality Assurance:** https://wiki.openstreetmap.org/wiki/Quality_assurance

### Technologies
- **Sophox SPARQL:** https://sophox.org
- **H3 Geospatial Index:** https://h3geo.org
- **SPARQL Tutorial:** https://www.w3.org/TR/sparql11-query/
- **NetworkX (Python):** https://networkx.org

### Similar Projects
- **Overpass API:** https://overpass-api.de (alternative OSM query method)
- **OSMnx:** https://github.com/gboeing/osmnx (street networks from OSM)
- **Pyrosm:** https://github.com/HTenkanen/pyrosm (fast OSM data parser)

---

## 📊 Project Statistics

```
Lines of documentation:    30,000+
Code examples:             100+
Data files:                949
Cities:                    6
Countries:                 1 (Germany, expanding!)
Contributors:              Growing! (Join us!)
Research papers:           Coming soon
GitHub stars:              Counting on you! ⭐
```

---

<div align="center">

## 🚀 Ready to Explore?

**Get Started Now:**

```bash
git clone https://github.com/GeoQB/geoqb-playground.git
cd geoqb-playground
ls KGC-2022/
```

**Questions?** Open a [GitHub Discussion](https://github.com/GeoQB/geoqb-playground/discussions)

**Found this useful?** ⭐ Star the repo and spread the word!

---

**Built with ❤️ using OpenStreetMap data**

**© 2025 GeoQB Project** | **Data © OpenStreetMap contributors**

[Documentation](docs/) • [Blog Series](MARKETING/) • [Contribute](MARKETING/Blog5-Community-Contribution.md) • [Contact](mailto:mirko.kaempf@gmail.com)

</div>
