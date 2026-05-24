# Elizabeth Wanjiru | Network Science & Machine Learning Engineer

> Specialized in extracting insights from complex relational data, building Graph Neural Networks (GNNs), and modeling large-scale network topologies.

[📧 liz.wanjirue@gmail.com](mailto:liz.wanjirue@gmail.com) | 📱 0716510725 | [💻 GitHub](https://github.com)

---

## 🛠️ Technical Toolkit

*   **Graph Frameworks:** PyTorch Geometric (PyG), DGL, NetworkX, python-igraph, Snap.py
*   **Machine Learning:** PyTorch, Scikit-Learn, XGBoost, Optuna, Hugging Face
*   **Data & Graph Databases:** Pandas, NumPy, SQL, Neo4j (Cypher)
*   **Infrastructure & Tools:** Git, Docker, AWS (S3/EC2), Linux/Bash

---

## 🚀 Highlighted Projects

### 1. Scaling Node Classification via Graph Neural Networks (GNNs)
**Objective:** Predict entity attributes in an interconnected network using deep spatial graph embeddings.

*   Built a **GraphSAGE** and **GCN** pipeline using `PyTorch Geometric` to classify nodes on an open-source citation network dataset.
*   Implemented neighborhood sampling techniques to handle large-scale graph structures efficiently, overcoming local memory bottlenecks.
*   **Impact:** Achieved an **87.4% F1-score**, outperforming traditional tabular baselines (Random Forests) by **14.2%** by successfully leveraging structural neighborhood data.
*   *Stack: Python, PyTorch Geometric, Optuna, Scikit-Learn*
*   [🔗 View Code Repository](https://github.com/gnn-node-classification)

---

### 2. Topological Vulnerability & Community Detection in Mass Networks
**Objective:** Identify critical single points of failure and hidden functional structures within complex interaction systems.

*   Engineered a high-performance script using `python-igraph` to process network interaction logs containing over 1M edges.
*   Computed global and local structural metrics including **Betweenness Centrality**, **PageRank**, and **Effective Diameter**.
*   Executed the **Louvain** and **Infomap** community detection algorithms to isolate and map dense sub-network structures.
*   **Impact:** Isolated top 1% of bottleneck nodes which, if removed, would increase network diameter by over 45%, providing actionable risk mitigation data.
*   *Stack: Python, python-igraph, NetworkX, Gephi*
*   [🔗 View Code Repository](https://github.com/network-topology-analytics)

---

### 3. Dynamic Link Prediction for Behavioral and Relation Forecasting
**Objective:** Predict future edge formation and missing relationships within a dynamic social graph ecosystem.

*   Extracted unsupervised structural features (Adamic-Adar, Jaccard Coefficient) combined with learned node embeddings via **Node2Vec**.
*   Trained a gradient-boosted classifier (`XGBoost`) on edge-level feature vectors to evaluate connection probabilities.
*   Designed a negative sampling strategy to resolve extreme class imbalances in sparse network structures.
*   **Impact:** Achieved a **0.91 ROC-AUC** score for link prediction across dynamic, evolving graphs.
*   *Stack: Python, Node2Vec, XGBoost, LinkPred, Pandas*
*   [🔗 View Code Repository](https://github.com/link-prediction-engine)

---

## 🎓 Education & Background

*   **B.S./M.S. in Medical Laboratory Sciences
*B.S. Artificial Intelligence
