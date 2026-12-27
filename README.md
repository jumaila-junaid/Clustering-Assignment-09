# Clustering Assignment 09

MarsTech AI course, Assignment 09: remaining scikit-learn clustering algorithms.
Reference: https://scikit-learn.org/stable/modules/clustering.html

## Dataset
Mall_Customers.csv (200 customers). Features used: Annual Income (k$) and Spending Score (1-100).
Clustering is unsupervised, so there is no train/test split.

## Files (folder: clustering)
| File | Algorithm |
| --- | --- |
| 01.MeanShift.ipynb | Mean Shift |
| 02.SpectralClustering.ipynb | Spectral Clustering |
| 03.DBSCAN.ipynb | DBSCAN |
| 04.HDBSCAN.ipynb | HDBSCAN |
| 05.OPTICS.ipynb | OPTICS |
| 06.BIRCH.ipynb | BIRCH |
| 07.Clustering_Performance_Evaluation.ipynb | Silhouette, Davies-Bouldin and Calinski-Harabasz scores for all algorithms |
| Mall_Customers.csv | Dataset |
| finalized_model_*.sav | Saved models (pickle) |

## Settings chosen
| Algorithm | Setting | Clusters | Noise points |
| --- | --- | --- | --- |
| Mean Shift | quantile = 0.15 | 5 | 0 |
| Spectral Clustering | n_clusters = 5, affinity = nearest_neighbors | 5 | 0 |
| DBSCAN | eps = 8, min_samples = 5 | 6 | 35 |
| HDBSCAN | min_cluster_size = 5 | 6 | 26 |
| OPTICS | min_samples = 10 | 6 | 92 |
| BIRCH | n_clusters = 5 | 5 | 0 |

## Performance evaluation
Noise points (-1) are excluded when scoring. Silhouette and Calinski-Harabasz: higher is better. Davies-Bouldin: lower is better.

| Algorithm | Clusters | Noise | Silhouette | Davies-Bouldin | Calinski-Harabasz |
| --- | --- | --- | --- | --- | --- |
| K-Means | 5 | 0 | 0.554 | 0.573 | 247.4 |
| Agglomerative | 5 | 0 | 0.553 | 0.578 | 243.1 |
| Affinity Propagation | 11 | 0 | 0.432 | 0.753 | 264.5 |
| Mean Shift | 5 | 0 | 0.549 | 0.570 | 245.4 |
| Spectral | 5 | 0 | 0.541 | 0.598 | 240.1 |
| DBSCAN | 6 | 35 | 0.565 | 0.461 | 209.0 |
| HDBSCAN | 6 | 26 | 0.555 | 0.530 | 245.3 |
| OPTICS | 6 | 92 | 0.610 | 0.470 | 368.0 |
| BIRCH | 5 | 0 | 0.542 | 0.585 | 240.6 |

## Conclusion
- K-Means, Agglomerative, Mean Shift, Spectral Clustering and BIRCH all found 5 clusters with very similar scores, so the data has 5 natural customer groups.
- Affinity Propagation gave 11 clusters, which is too many.
- OPTICS has the highest scores, but it labelled 92 of 200 points as noise, so it cannot be compared fairly with algorithms that cluster every point.
- Density-based algorithms (DBSCAN, HDBSCAN, OPTICS) are useful when we also want to find noise points.
