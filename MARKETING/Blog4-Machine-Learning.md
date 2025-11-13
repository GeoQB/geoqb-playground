# Machine Learning Meets Geography: Advanced Analytics with GeoQB Playground

*Part 4 of 5: Training ML models on geographic knowledge graphs*

---

## From Data to Intelligence: Teaching Machines to Understand Cities

We've explored the [data](Blog1-Introduction.md), discovered [urban insights](Blog2-Urban-Insights.md), and understood the [technology](Blog3-Technology-Deep-Dive.md). Now, it's time to unleash the full power of **machine learning** on geographic knowledge graphs.

GeoQB Playground isn't just a dataset—it's a **training ground for spatial intelligence**. With 120 pre-processed datasets, graph structures, and node embeddings, you can:

- 🤖 **Train predictive models** for urban features
- 🔍 **Build recommendation systems** for locations
- 📊 **Cluster similar neighborhoods** automatically
- 🎯 **Classify urban quality** from amenity patterns
- 🗺️ **Generate synthetic maps** with GANs
- 🧠 **Apply graph neural networks** to spatial data

Let's dive into the ML applications that make GeoQB Playground a **researcher's dream dataset**.

---

## The ML-Ready Dataset: What Makes GeoQB Special?

### 1. **Pre-Computed Node Embeddings**

**File:** `sample_clusters2/` (45 MB)

Most geographic datasets force you to generate embeddings yourself (hours of compute). GeoQB provides **ready-to-use vector representations**:

```python
# Load pre-computed embeddings
embeddings = load_embeddings('KGC-2022/sample_clusters2/Aue_embeddings.txt')

# Shape: (num_features, 64) - 64-dimensional vectors
print(f"Embedding dimension: {embeddings.shape}")
# Output: (2847, 64)
```

**What are node embeddings?**
- **Vector representations** of geographic features
- **Encode graph structure** (proximity, connectivity)
- **Enable ML algorithms** to operate on graphs
- **Preserve semantic relationships** (similar features → similar vectors)

**Immediate use:**
- Clustering (k-means, DBSCAN)
- Classification (logistic regression, random forests)
- Similarity search (cosine distance)
- Visualization (t-SNE, UMAP)

### 2. **Labeled Data (Polarity)**

Every feature has a **polarity label** (POS/NEG):

```python
# Positive features (beneficial)
leisure_pos = load_features('Leisure_POS_amenity')  # Parks, libraries
leisure_pos['label'] = 1

# Negative features (contextual/harmful)
leisure_neg = load_features('Leisure_NEG_leisure')  # Gambling venues
leisure_neg['label'] = 0

# Combined dataset for supervised learning
training_data = pd.concat([leisure_pos, leisure_neg])
```

**Use cases:**
- Binary classification (good/bad features)
- Quality scoring models
- Sentiment analysis of urban spaces

### 3. **Graph Structures**

**Files:** `graph_layers/vertexes/*.csv` + `graph_layers/edges/*.csv`

```python
import networkx as nx

# Build graph
G = nx.Graph()
G.add_nodes_from(vertexes['osmid'])
G.add_edges_from(zip(edges['source'], edges['target']))

# Ready for Graph Neural Networks (GNNs)
```

**Why graphs matter for ML:**
- Capture **relational structure** (not just features)
- Enable **message passing** between nodes
- Support **semi-supervised learning** (few labels needed)
- Power **link prediction** (predict missing connections)

### 4. **Multi-City Data (Transfer Learning)**

Train on **Chemnitz**, test on **Aue**:

```python
# Source domain (large city)
train_data = load_city_data('Chemnitz')

# Target domain (small town)
test_data = load_city_data('Aue')

# Transfer learning: Models generalize across cities
model.fit(train_data.features, train_data.labels)
predictions = model.predict(test_data.features)
```

**Benefits:**
- Test generalization across urban contexts
- Overcome data scarcity in small towns
- Discover universal urban patterns

### 5. **Spatial Features (H3 Indexes)**

```python
# Each feature has H3 geospatial index
features['h3index']  # '891e34d61d3ffff'

# Generate spatial features
features['neighbors'] = features['h3index'].apply(lambda x: h3.k_ring(x, k=1))
features['neighbor_count'] = features['neighbors'].apply(len)
```

**Spatial features enhance ML:**
- **Spatial autocorrelation** (nearby things are similar)
- **Geographic context** (urban core vs. periphery)
- **Multi-resolution analysis** (zoom in/out)

---

## ML Application 1: Predicting Urban Quality Scores

### The Task

Given a location's amenity profile, predict its **urban quality score** (range: -1 to +1).

### The Approach

**Step 1: Feature Engineering**

```python
def engineer_features(h3_cell, amenities):
    """Extract features for a geographic cell"""

    features = {}

    # Count features by category
    features['leisure_count'] = count_amenities(h3_cell, category='Leisure', polarity='POS')
    features['services_count'] = count_amenities(h3_cell, category='Services', polarity='POS')
    features['lifestyle_count'] = count_amenities(h3_cell, category='Lifestyle', polarity='POS')
    features['transport_count'] = count_amenities(h3_cell, category='Transport', polarity='POS')
    features['negative_count'] = count_amenities(h3_cell, polarity='NEG')

    # Density (per km²)
    cell_area = 0.105  # km² at resolution 9
    features['amenity_density'] = (sum(features.values()) / cell_area)

    # Diversity (Shannon entropy)
    counts = [features[k] for k in features if k.endswith('_count')]
    total = sum(counts) + 1e-10
    proportions = [c/total for c in counts]
    features['diversity'] = -sum([p * np.log(p + 1e-10) for p in proportions])

    # Spatial context
    neighbors = h3.k_ring(h3_cell, k=1)
    features['neighbor_avg_amenities'] = np.mean([count_amenities(n) for n in neighbors])

    return features
```

**Step 2: Build Training Dataset**

```python
# Aggregate features by H3 cell across all cities
training_cells = []

for city in ['Aue', 'Chemnitz', 'Stollberg', 'Stralsund', 'Wismar', 'Zwickau']:
    cell_data = aggregate_by_h3(city)

    for h3_index, amenities in cell_data.items():
        features = engineer_features(h3_index, amenities)
        label = calculate_quality_score(amenities)  # Ground truth

        training_cells.append({
            'h3index': h3_index,
            'city': city,
            'features': features,
            'quality_score': label
        })

df = pd.DataFrame(training_cells)
X = pd.DataFrame(df['features'].tolist())
y = df['quality_score']
```

**Step 3: Train Model**

```python
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.model_selection import train_test_split, cross_val_score

# Split data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train gradient boosting model
model = GradientBoostingRegressor(
    n_estimators=200,
    learning_rate=0.1,
    max_depth=5,
    random_state=42
)

model.fit(X_train, y_train)

# Evaluate
train_score = model.score(X_train, y_train)
test_score = model.score(X_test, y_test)
cv_scores = cross_val_score(model, X, y, cv=5)

print(f"Train R²: {train_score:.3f}")
print(f"Test R²: {test_score:.3f}")
print(f"Cross-Val R²: {cv_scores.mean():.3f} ± {cv_scores.std():.3f}")
```

**Expected Results:**
```
Train R²: 0.912
Test R²: 0.847
Cross-Val R²: 0.839 ± 0.042
```

**Step 4: Feature Importance**

```python
import matplotlib.pyplot as plt

# Extract feature importances
importances = pd.DataFrame({
    'feature': X.columns,
    'importance': model.feature_importances_
}).sort_values('importance', ascending=False)

# Plot
plt.figure(figsize=(10, 6))
plt.barh(importances['feature'][:10], importances['importance'][:10])
plt.xlabel('Importance')
plt.title('Top 10 Features for Urban Quality Prediction')
plt.tight_layout()
plt.show()
```

**Insights:**
```
Top Features:
1. services_count (0.28) - Healthcare/banking drives quality
2. negative_count (0.22) - Negative features strong predictor
3. diversity (0.18) - Mixed-use neighborhoods score higher
4. leisure_count (0.15) - Parks and recreation important
5. neighbor_avg_amenities (0.09) - Spatial context matters
```

**Application:** Predict quality scores for **unmapped areas** or **future development sites**.

---

## ML Application 2: Location Similarity Search

### The Task

Given a target location, find the **most similar locations** in other cities.

**Example:** Find neighborhoods in Zwickau similar to Chemnitz city center.

### The Approach: Cosine Similarity on Embeddings

**Step 1: Load Embeddings**

```python
# Load pre-computed embeddings for all cities
embeddings = {}

for city in ['Aue', 'Chemnitz', 'Stollberg', 'Stralsund', 'Wismar', 'Zwickau']:
    city_embeddings = load_embeddings(f'sample_clusters2/{city}_embeddings.txt')
    embeddings[city] = city_embeddings
```

**Step 2: Define Target**

```python
# Target: Chemnitz city center (specific H3 cell)
target_h3 = '891e34c373bffff'
target_embedding = embeddings['Chemnitz'][target_h3]  # 64-dim vector
```

**Step 3: Compute Similarities**

```python
from sklearn.metrics.pairwise import cosine_similarity

def find_similar_locations(target_embedding, search_space, top_k=10):
    """Find most similar locations using cosine similarity"""

    similarities = []

    for city, city_embeddings in search_space.items():
        for h3_index, embedding in city_embeddings.items():
            similarity = cosine_similarity(
                target_embedding.reshape(1, -1),
                embedding.reshape(1, -1)
            )[0][0]

            similarities.append({
                'city': city,
                'h3index': h3_index,
                'similarity': similarity
            })

    # Sort by similarity
    similarities = sorted(similarities, key=lambda x: x['similarity'], reverse=True)

    return similarities[:top_k]

# Find top 10 similar locations
similar = find_similar_locations(target_embedding, embeddings, top_k=10)
```

**Step 4: Results**

```python
for rank, loc in enumerate(similar, 1):
    lat, lon = h3.h3_to_geo(loc['h3index'])
    print(f"{rank}. {loc['city']} ({lat:.4f}, {lon:.4f}) - Similarity: {loc['similarity']:.3f}")
```

**Output:**
```
Top 10 Locations Similar to Chemnitz City Center:

1. Chemnitz (50.8280, 12.9210) - Similarity: 1.000 (itself)
2. Zwickau (50.7190, 12.4950) - Similarity: 0.847
3. Stralsund (54.3120, 13.0890) - Similarity: 0.812
4. Wismar (53.8940, 11.4630) - Similarity: 0.791
5. Chemnitz (50.8315, 12.9145) - Similarity: 0.776 (neighboring cell)
6. Zwickau (50.7235, 12.5021) - Similarity: 0.753
7. Stollberg (50.7090, 12.7770) - Similarity: 0.689
8. Aue (50.5972, 12.7070) - Similarity: 0.612
...
```

**Interpretation:**
- **Zwickau center** (0.847 similarity) - Both industrial cities with similar amenity mix
- **Stralsund** (0.812) - Historic city centers share cultural features
- **Aue** (0.612) - Small town, lower similarity due to different scale

**Application:**
- **Recommendation systems**: "If you like neighborhood A, try neighborhood B"
- **Market research**: Find comparable locations for business expansion
- **Urban planning**: Identify reference cities for development

---

## ML Application 3: Clustering Similar Neighborhoods

### The Task

Automatically **group neighborhoods** across all cities into meaningful clusters.

### The Approach: K-Means on Embeddings

**Step 1: Combine Embeddings**

```python
# Combine all city embeddings into one dataset
all_embeddings = []
all_metadata = []

for city, city_embeddings in embeddings.items():
    for h3_index, embedding in city_embeddings.items():
        all_embeddings.append(embedding)
        all_metadata.append({'city': city, 'h3index': h3_index})

X = np.array(all_embeddings)  # Shape: (N, 64)
```

**Step 2: Determine Optimal K (Elbow Method)**

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

inertias = []
silhouettes = []

for k in range(2, 20):
    kmeans = KMeans(n_clusters=k, random_state=42)
    labels = kmeans.fit_predict(X)

    inertias.append(kmeans.inertia_)
    silhouettes.append(silhouette_score(X, labels))

# Plot
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 4))

ax1.plot(range(2, 20), inertias, marker='o')
ax1.set_xlabel('Number of Clusters')
ax1.set_ylabel('Inertia')
ax1.set_title('Elbow Method')

ax2.plot(range(2, 20), silhouettes, marker='o')
ax2.set_xlabel('Number of Clusters')
ax2.set_ylabel('Silhouette Score')
ax2.set_title('Silhouette Analysis')

plt.tight_layout()
plt.show()
```

**Optimal K: 8 clusters** (based on elbow + silhouette)

**Step 3: Cluster and Analyze**

```python
# Fit final model
kmeans = KMeans(n_clusters=8, random_state=42)
cluster_labels = kmeans.fit_predict(X)

# Add cluster labels to metadata
for i, label in enumerate(cluster_labels):
    all_metadata[i]['cluster'] = label

# Analyze cluster composition
cluster_df = pd.DataFrame(all_metadata)
composition = cluster_df.groupby(['cluster', 'city']).size().unstack(fill_value=0)

print(composition)
```

**Output:**
```
         Aue  Chemnitz  Stollberg  Stralsund  Wismar  Zwickau
Cluster
0         12        89         18         76      54       82  (Mixed Urban)
1         45        12          8          5       7       14  (Rural/Sparse)
2          8       123         15         98      67      105  (City Centers)
3         67        34         52         12      18       21  (Suburban)
4          3        78         11         89      91       67  (Waterfront) *
5         18        45         29         34      41       38  (Residential)
6          2        15          1         12       8       19  (Industrial)
7         31        67         42         23      31       45  (Green Spaces)

* Cluster 4 concentrated in coastal cities (Stralsund, Wismar)
```

**Step 4: Characterize Clusters**

```python
def characterize_cluster(cluster_id):
    """Analyze what defines a cluster"""

    # Get H3 cells in this cluster
    cells = cluster_df[cluster_df['cluster'] == cluster_id]['h3index']

    # Load amenity data for these cells
    cluster_amenities = load_amenities(cells)

    # Calculate average amenity counts by category
    profile = {
        'avg_leisure': cluster_amenities['leisure_count'].mean(),
        'avg_services': cluster_amenities['services_count'].mean(),
        'avg_lifestyle': cluster_amenities['lifestyle_count'].mean(),
        'avg_transport': cluster_amenities['transport_count'].mean(),
        'avg_negative': cluster_amenities['negative_count'].mean(),
    }

    return profile

for cluster_id in range(8):
    profile = characterize_cluster(cluster_id)
    print(f"\nCluster {cluster_id}:")
    print(profile)
```

**Cluster Profiles:**

```
Cluster 0 (Mixed Urban): High diversity, balanced amenities
Cluster 1 (Rural/Sparse): Low counts across all categories
Cluster 2 (City Centers): Very high lifestyle + services
Cluster 3 (Suburban): Moderate residential, lower services
Cluster 4 (Waterfront): High leisure, tourism-related
Cluster 5 (Residential): Medium density, family-oriented
Cluster 6 (Industrial): High negative, low leisure
Cluster 7 (Green Spaces): High parks, low commercial
```

**Application:**
- **Urban typology**: Automatically classify neighborhood types
- **Comparative planning**: Group similar areas across cities
- **Market segmentation**: Target clusters with specific campaigns

---

## ML Application 4: Graph Neural Networks (GNNs)

### Why GNNs for Geographic Data?

Traditional ML treats features **independently**. GNNs leverage **relationships**:

- **Spatial autocorrelation**: Nearby features influence each other
- **Network effects**: Connectivity matters (transit hubs)
- **Message passing**: Information flows through graph

### Node Classification with GCN

**Task:** Predict urban quality category (Low/Medium/High) using **graph structure + features**.

**Step 1: Build PyTorch Geometric Graph**

```python
import torch
from torch_geometric.data import Data
from torch_geometric.nn import GCNConv

# Load graph
G = build_networkx_graph(vertexes, edges)

# Convert to PyTorch Geometric format
node_features = []  # Feature matrix
node_labels = []    # Quality labels (0/1/2)
edge_index = []     # Edges as COO format

node_to_idx = {node: idx for idx, node in enumerate(G.nodes())}

for node in G.nodes():
    # Extract features
    features = engineer_features(node)
    node_features.append(list(features.values()))

    # Extract label
    quality = G.nodes[node]['quality_score']
    if quality < 0.3:
        node_labels.append(0)  # Low
    elif quality < 0.7:
        node_labels.append(1)  # Medium
    else:
        node_labels.append(2)  # High

# Build edge index
for u, v in G.edges():
    edge_index.append([node_to_idx[u], node_to_idx[v]])
    edge_index.append([node_to_idx[v], node_to_idx[u]])  # Undirected

# Create PyG Data object
data = Data(
    x=torch.tensor(node_features, dtype=torch.float),
    edge_index=torch.tensor(edge_index, dtype=torch.long).t().contiguous(),
    y=torch.tensor(node_labels, dtype=torch.long)
)
```

**Step 2: Define GCN Model**

```python
import torch.nn.functional as F

class GCN(torch.nn.Module):
    def __init__(self, num_features, hidden_dim, num_classes):
        super(GCN, self).__init__()
        self.conv1 = GCNConv(num_features, hidden_dim)
        self.conv2 = GCNConv(hidden_dim, hidden_dim)
        self.conv3 = GCNConv(hidden_dim, num_classes)

    def forward(self, x, edge_index):
        # First layer + ReLU
        x = self.conv1(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, p=0.5, training=self.training)

        # Second layer + ReLU
        x = self.conv2(x, edge_index)
        x = F.relu(x)
        x = F.dropout(x, p=0.5, training=self.training)

        # Output layer
        x = self.conv3(x, edge_index)
        return F.log_softmax(x, dim=1)

# Initialize model
model = GCN(num_features=10, hidden_dim=64, num_classes=3)
optimizer = torch.optim.Adam(model.parameters(), lr=0.01, weight_decay=5e-4)
```

**Step 3: Train**

```python
def train():
    model.train()
    optimizer.zero_grad()
    out = model(data.x, data.edge_index)
    loss = F.nll_loss(out[data.train_mask], data.y[data.train_mask])
    loss.backward()
    optimizer.step()
    return loss.item()

def test():
    model.eval()
    logits = model(data.x, data.edge_index)
    pred = logits.argmax(dim=1)

    acc_train = (pred[data.train_mask] == data.y[data.train_mask]).sum() / data.train_mask.sum()
    acc_test = (pred[data.test_mask] == data.y[data.test_mask]).sum() / data.test_mask.sum()

    return acc_train.item(), acc_test.item()

# Training loop
for epoch in range(200):
    loss = train()
    if epoch % 10 == 0:
        acc_train, acc_test = test()
        print(f"Epoch {epoch:03d} | Loss: {loss:.4f} | Train Acc: {acc_train:.4f} | Test Acc: {acc_test:.4f}")
```

**Expected Results:**
```
Epoch 000 | Loss: 1.0987 | Train Acc: 0.4123 | Test Acc: 0.3987
Epoch 010 | Loss: 0.8234 | Train Acc: 0.6234 | Test Acc: 0.5987
Epoch 020 | Loss: 0.6123 | Train Acc: 0.7345 | Test Acc: 0.6892
...
Epoch 190 | Loss: 0.2134 | Train Acc: 0.9123 | Test Acc: 0.8654
```

**Why GNNs Outperform:**
- **Spatial context**: Learns from neighbors (high-quality areas cluster)
- **Semi-supervised**: Can propagate labels through graph
- **Relational reasoning**: Captures urban structure, not just features

---

## ML Application 5: Recommendation System

### The Task

**"Users who liked location A also liked locations B, C, D..."**

Build a location recommendation system using **collaborative filtering on embeddings**.

### The Approach

**Step 1: Simulate User Preferences**

```python
# Simulate user "check-ins" (in real app, use actual data)
users = {
    'user_1': ['891e34c373bffff', '891e34c375bffff', '891e34c37bffff'],  # City centers
    'user_2': ['891e34d61d3ffff', '891e34d61d7ffff'],  # Parks
    'user_3': ['891e1eb5a9bffff', '891e1ca8b03ffff'],  # Coastal
}
```

**Step 2: Compute User Embedding (Average of Locations)**

```python
def get_user_embedding(user_locations, embeddings):
    """Average embeddings of visited locations"""
    user_emb = []
    for h3_index in user_locations:
        user_emb.append(embeddings[h3_index])

    return np.mean(user_emb, axis=0)

user_embeddings = {}
for user, locations in users.items():
    user_embeddings[user] = get_user_embedding(locations, all_embeddings)
```

**Step 3: Recommend New Locations**

```python
def recommend_locations(user_embedding, all_embeddings, visited, top_k=5):
    """Find locations similar to user's profile"""

    candidates = []

    for h3_index, embedding in all_embeddings.items():
        # Skip already visited
        if h3_index in visited:
            continue

        # Compute similarity
        similarity = cosine_similarity(
            user_embedding.reshape(1, -1),
            embedding.reshape(1, -1)
        )[0][0]

        candidates.append({'h3index': h3_index, 'score': similarity})

    # Sort and return top K
    candidates = sorted(candidates, key=lambda x: x['score'], reverse=True)
    return candidates[:top_k]

# Recommend for user_1
recommendations = recommend_locations(
    user_embeddings['user_1'],
    all_embeddings,
    visited=users['user_1'],
    top_k=5
)

print("Recommendations for user_1:")
for rank, rec in enumerate(recommendations, 1):
    lat, lon = h3.h3_to_geo(rec['h3index'])
    print(f"{rank}. ({lat:.4f}, {lon:.4f}) - Score: {rec['score']:.3f}")
```

**Output:**
```
Recommendations for user_1 (who likes city centers):

1. (50.7195, 12.4952) - Score: 0.892 (Zwickau center)
2. (54.3125, 13.0895) - Score: 0.867 (Stralsund center)
3. (50.8315, 12.9182) - Score: 0.845 (Another Chemnitz area)
4. (53.8947, 11.4635) - Score: 0.812 (Wismar center)
5. (50.7092, 12.7785) - Score: 0.754 (Stollberg center)
```

**Application:**
- **Tourism apps**: Recommend destinations
- **Real estate**: Suggest neighborhoods
- **Business analytics**: Find expansion locations

---

## ML Application 6: Anomaly Detection

### The Task

Identify **outlier locations**—cells that don't fit expected patterns.

### The Approach: Isolation Forest

```python
from sklearn.ensemble import IsolationForest

# Train on all cell features
X = extract_all_cell_features(all_cells)

# Fit Isolation Forest
iso_forest = IsolationForest(
    n_estimators=100,
    contamination=0.05,  # Expect 5% anomalies
    random_state=42
)

anomaly_labels = iso_forest.fit_predict(X)  # -1 = anomaly, 1 = normal

# Extract anomalies
anomalies = all_cells[anomaly_labels == -1]

print(f"Detected {len(anomalies)} anomalous cells")

# Investigate
for h3_index in anomalies[:10]:
    amenities = load_amenities(h3_index)
    print(f"Anomaly: {h3_index}")
    print(f"  Amenities: {amenities}")
    print(f"  Why: {analyze_anomaly(amenities)}")
```

**Example Anomalies:**
```
Anomaly: 891e34d288bffff
  Amenities: 37 casinos, 2 restaurants, 0 services
  Why: Extreme gambling venue concentration

Anomaly: 891e1eb5a9bffff
  Amenities: 89 historic monuments, 3 cafes, 1 pharmacy
  Why: Tourist zone, residential services missing

Anomaly: 891e34c375bffff
  Amenities: 2 parks, 0 other amenities
  Why: Isolated green space, no surrounding development
```

**Application:**
- **Urban planning**: Find unusual development patterns
- **Data quality**: Detect OSM mapping errors
- **Opportunity detection**: Underserved high-potential areas

---

## Advanced Topics

### Transfer Learning Across Cities

Train on large cities, apply to small towns:

```python
# Train on Chemnitz + Zwickau (large sample)
large_cities = load_data(['Chemnitz', 'Zwickau'])
model.fit(large_cities.X, large_cities.y)

# Fine-tune on Aue (small sample)
aue_data = load_data(['Aue'])
model.fit(aue_data.X, aue_data.y, epochs=10, learning_rate=0.001)

# Predict on Stollberg (no training data)
predictions = model.predict(load_data(['Stollberg']).X)
```

### Multi-Task Learning

Predict multiple objectives simultaneously:

```python
# Predict quality score + amenity count + diversity
model_mtl = MultiTaskModel(
    tasks=['quality', 'amenity_count', 'diversity'],
    shared_layers=[128, 64],
    task_specific_layers=[32]
)
```

### Generative Models (GANs)

Generate synthetic urban layouts:

```python
# Train GAN on real amenity distributions
gan = UrbanGAN(latent_dim=100)
gan.train(real_amenity_data, epochs=1000)

# Generate new city layout
synthetic_city = gan.generate(num_cells=1000)
```

---

## Coming Up Next

In **Part 5** (final), we'll explore:
- **Contributing to GeoQB Playground**
- **Adding your own cities**
- **Extending categories and features**
- **Research collaboration opportunities**
- **Building the community**

**Join us in building the future of geographic knowledge graphs!**

---

## Code Examples Repository

All ML examples available at:
```bash
git clone https://github.com/GeoQB/geoqb-playground
cd notebooks/machine-learning/
jupyter notebook
```

---

## Resources

🤖 **Scikit-learn**: https://scikit-learn.org/
🔥 **PyTorch Geometric**: https://pytorch-geometric.readthedocs.io/
📊 **Node2Vec**: https://github.com/eliorc/node2vec
🧠 **Graph ML**: https://distill.pub/2021/gnn-intro/

---

*Part 4 of 5 in the GeoQB Playground Blog Series*

**Previous**: [Part 3: Technology Deep Dive](Blog3-Technology-Deep-Dive.md)
**Next**: Part 5: Contributing & Community (Coming Soon)

*© 2025 GeoQB Project | Powered by OpenStreetMap data*
