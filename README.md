# Clustering & Dimensionality Reduction

An Unsupervised Machine Learning project exploring different clustering techniques and dimensionality reduction using the Iris dataset.

In this project, I explored how machine learning algorithms can group similar data points without relying on predefined labels. I also experimented with reducing the number of features while preserving important information from the original dataset.

## Project Overview

The project focuses on understanding and comparing four important techniques:

- K-Means Clustering
- Principal Component Analysis (PCA)
- Hierarchical Clustering
- DBSCAN Clustering

The main goal was to understand how these algorithms work, visualize their results, and compare clustering performance using the Silhouette Score.

## Dataset

**Dataset:** Iris Dataset

**Source:** Scikit-learn (`sklearn.datasets.load_iris`)

The dataset contains 150 samples, four numerical features, and three flower species:

- Setosa
- Versicolor
- Virginica

### Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The dataset was loaded directly from Scikit-learn, so no external dataset file is required.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab

## Project Workflow

### 1. K-Means Clustering & Elbow Method

Applied K-Means clustering to group similar Iris samples.

- Standardized the dataset using StandardScaler.
- Used the Elbow Method to examine the optimal number of clusters.
- Applied K-Means with three clusters.
- Visualized clusters and their centroids.

**Cluster Distribution:**

| Cluster | Samples |
|---|---:|
| Cluster 0 | 53 |
| Cluster 1 | 50 |
| Cluster 2 | 47 |

### 2. Principal Component Analysis (PCA)

Applied PCA to reduce the original four-dimensional dataset to two dimensions.

The explained variance results were:

| Component | Explained Variance |
|---|---:|
| PC1 | 72.96% |
| PC2 | 22.85% |
| Total | 95.81% |

The two principal components retained approximately 95.81% of the original dataset's variance.

I also compared K-Means clustering on the original and PCA-reduced datasets.

| Dataset | Dimensions | Silhouette Score |
|---|---:|---:|
| Original Data | 4 | 0.4599 |
| PCA-Reduced Data | 2 | 0.5092 |

In this experiment, the PCA-reduced data achieved a higher Silhouette Score while using fewer dimensions.

### 3. Hierarchical Clustering

Applied Agglomerative Hierarchical Clustering using Ward linkage.

- Standardized the Iris dataset.
- Generated a linkage matrix.
- Visualized the hierarchical relationships using a dendrogram.
- Created three clusters.
- Compared the results with K-Means clustering.

**Silhouette Score Comparison:**

| Method | Silhouette Score |
|---|---:|
| K-Means | 0.4599 |
| Hierarchical Clustering | 0.4467 |

K-Means achieved a slightly higher Silhouette Score in this experiment.

### 4. DBSCAN Clustering

Applied DBSCAN to identify clusters based on data-point density and detect noise points.

I experimented with different values of `eps` and `min_samples` to observe how parameter changes affect clustering results.

**Final Configuration:**

- eps: 0.5
- min_samples: 5
- Number of Clusters: 2
- Noise Points: 34

**Silhouette Score Comparison:**

| Method | Clusters | Noise Points | Silhouette Score |
|---|---:|---:|---:|
| K-Means | 3 | 0 | 0.4599 |
| DBSCAN | 2 | 34 | 0.6559 |

DBSCAN achieved a higher Silhouette Score on the non-noise samples in this experiment. However, its score was calculated after excluding noise points, whereas the K-Means score used all samples. Therefore, these scores are not directly comparable.

## Key Learnings

Through this project, I gained practical experience with:

- Understanding unsupervised learning concepts.
- Applying and comparing different clustering algorithms.
- Using the Elbow Method to explore cluster numbers.
- Reducing dimensionality with PCA.
- Interpreting explained variance ratios.
- Visualizing clusters and hierarchical relationships.
- Identifying noise points using DBSCAN.
- Evaluating clustering results using the Silhouette Score.

## Repository Structure

```text
clustering-dimensionality-reduction/
│
├── images/
│   ├── elbow_method.png
│   ├── kmeans_clustering.png
│   ├── kmeans_clustering_centroids.png
│   ├── pca_visualization.png
│   ├── explained_variance.png
│   ├── kmeans_pca_centroids.png
│   ├── hierarchical_dendrogram.png
│   ├── hierarchical_clustering.png
│   ├── kmeans_hierarchical_comparison.png
│   ├── dbscan_clustering.png
│   └── kmeans_dbscan_comparison.png
│
├── clustering_dimensionality_reduction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Future Improvements

- Experiment with additional clustering algorithms.
- Explore different distance metrics and linkage methods.
- Perform more systematic hyperparameter tuning.
- Compare clustering results using additional evaluation metrics.
- Visualize high-dimensional datasets using other dimensionality reduction techniques.


- GitHub: [salmanfarsiali](https://github.com/salmanfarsiali)
- LinkedIn: [Salman Farsi](https://www.linkedin.com/in/salmanfarsiali/)
