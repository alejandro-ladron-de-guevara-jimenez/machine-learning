# Machine Learning Report: Clustering Analysis on the Seeds Dataset
### Alejandro Ladrón de Guevara Jiménez

## 1. Introduction
This project analyzes the *Seeds* dataset using several unsupervised learning techniques.  
The goal is to identify natural groupings in the data, evaluate different clustering algorithms, and compare the resulting clusters with the original seed classes.  
The project applies dimensionality reduction, multiple clustering methods, and cluster quality metrics to determine the most suitable approach.

---

## 2. Dataset Overview
The dataset is loaded from `semillas.csv` and contains numerical measurements of wheat seeds, along with a final column indicating the original class (1, 2, or 3).

### Key feature categories:
- **Numerical features:** All columns except the last one (e.g., area, perimeter, compactness, kernel length, kernel width, asymmetry coefficient, groove length).
- **Categorical features:** Only the final column (`clase`), used exclusively for evaluation, not for clustering.

### Data quality checks:
- The dataset contains no missing values.
- All features are numerical, so no encoding is required.
- PCA was applied to reduce dimensionality to 2 components for visualization.
- Three scalers were tested: MinMaxScaler, StandardScaler, and RobustScaler.

---

## 3. Exploratory Data Analysis (EDA)
Key findings:
- PCA projections show that the dataset naturally forms **three distinguishable groups**.
- StandardScaler produces the clearest separation in PCA space, with elongated and well‑spread clusters.
- The original classes (1, 2, 3) appear visually separable, although class 1 shows more dispersion.
- No categorical variables exist aside from the target class, so EDA focuses on numerical structure and PCA visualization.

---

## 4. Data Preprocessing
The preprocessing pipeline includes:
1. **Scaling numerical variables** using MinMaxScaler, StandardScaler, and RobustScaler.
2. **Dimensionality reduction** using PCA (2 components) for visualization and clustering.
3. **Pipeline integration** to ensure consistent preprocessing across clustering methods.

---

## 5. Baseline Model: K-Means
K-Means was applied to the PCA‑transformed data.

### Results:
- Best configuration:  
  - `n_clusters = 3`  
  - `n_init = 25`
- Elbow method: clear elbow at **k = 3**.
- Silhouette score: ~0.50 for k = 2 and k = 3, but k = 3 provides more meaningful structure.
- Clusters are well separated, with clearly identifiable centroids.

K-Means successfully captures the three natural groups in the dataset.

---

## 6. Basic Models: Hierarchical Clustering and DBSCAN
A systematic evaluation was performed using:

### **Hierarchical Clustering (Agglomerative)**
- Linkage methods tested: **average**, **complete**, **ward**.
- Ward linkage produced the cleanest dendrogram and most compact clusters.
- Cutting the dendrogram at height 7 yields **3 balanced clusters**.
- Silhouette score: ~0.48 for 3 clusters.

### **DBSCAN**
- Best parameters found:  
  - `eps = 0.5`  
  - `min_samples = 3`  
  - `metric = euclidean`
- Results:
  - 3 clusters detected, but **highly unbalanced**.
  - **9 outliers** identified.
  - Silhouette score: **0.24**, significantly lower than other methods.

### Findings:
- Hierarchical clustering (Ward) performs better than K-Means in compactness and alignment with true classes.
- DBSCAN performs poorly on this dataset due to uneven density and cluster imbalance.

---

## 7. Hyperparameter Optimization for Clustering Methods
Although clustering does not use supervised hyperparameter tuning, several evaluations were performed:

### K-Means:
- Tested k = 1 to 14 (Elbow method).
- Silhouette analysis for k = 2 to 14.
- Best choice: **k = 3**.

### Hierarchical Clustering:
- Tested 3 linkage methods.
- Silhouette analysis for n_clusters = 2 to 14.
- Best choice: **Ward linkage with 3 clusters**.

### DBSCAN:
- Grid‑like manual search over eps and min_samples.
- Best configuration still produced low Silhouette score.

K-Means and Hierarchical clustering show stable performance; DBSCAN does not.

---

## 8. Advanced Evaluation: Comparison with Original Classes
After clustering, results were compared with the true seed classes.

### K-Means:
- Classes 2 and 3 are well captured.
- Class 1 shows dispersion and overlaps with other clusters.
- Overall: **good alignment** with original labels.

### Hierarchical Clustering (Ward):
- Best alignment with true classes.
- Classes 2 and 3 form compact, well‑defined groups.
- Class 1 remains the most difficult but still better grouped than in K-Means.
- Overall: **best method for this dataset**.

### DBSCAN:
- Poor alignment with original classes.
- Many class‑2 points marked as outliers.
- Cluster sizes extremely unbalanced.

- Although K-Means also performs reasonably well, Hierarchical Clustering (Ward) was selected as the final method due to its superior cluster compactness, better alignment with original classes, and higher Silhouette score.

---

## 9. Cluster Interpretation
Boxplots of PC1 for each clustering method show:

### K-Means:
- Clear separation between clusters.
- Moderate overlap in class‑1 region.

### Hierarchical Clustering:
- Most compact and well‑separated distributions.
- Best visual interpretability.

### DBSCAN:
- Irregular distributions due to unbalanced clusters and outliers.

These visualizations confirm that **Hierarchical Clustering (Ward)** provides the most meaningful and stable cluster structure.

---

## 10. Conclusions
- The Seeds dataset naturally forms **three clusters**, consistent across PCA, K-Means, and Hierarchical Clustering.
- **Hierarchical Clustering with Ward linkage** is the best-performing method:
  - Most compact clusters
  - Best Silhouette score among hierarchical methods
  - Best alignment with true classes
  - Silhouette scores: K-Means (k=3) ≈ 0.50, Hierarchical Clustering (Ward) ≈ 0.48, DBSCAN ≈ 0.24, reinforcing the choice of Ward linkage as the most meaningful clustering.
- **K-Means** also performs well and provides clear, interpretable clusters.
- **DBSCAN** is not suitable for this dataset due to density imbalance and low Silhouette score.
- PCA and scaling were essential for visualizing and understanding the cluster structure.

Overall, the project demonstrates a complete unsupervised learning workflow: preprocessing, dimensionality reduction, clustering, evaluation, and interpretability.

## Author

Alejandro Ladrón de Guevara Jiménez
