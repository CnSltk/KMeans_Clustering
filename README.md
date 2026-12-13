# K-Means Clustering from Scratch

The K-Means clustering algorithm written in **plain Java** with no ML libraries, tested on the **Iris flower dataset**. A small Python script then plots the results.

## What is K-Means?
K-Means groups similar data points together without being told the right answers.
1. Randomly split the points into **k** groups.
2. Find the center (centroid) of each group.
3. Move each point to the group with the closest center.
4. Repeat steps 2–3 until nothing changes.

## Project structure
| File | What it does |
|---|---|
| `src/KMeans.java` | The algorithm itself |
| `src/Point.java` | A data point, plus distance and mean calculations |
| `src/Cluster.java` | A group of points and its centroid |
| `src/Helper.java` | Finds the closest cluster for a point |
| `src/EvaluationMetrics.java` | Calculates **WCSS** (how tight the clusters are; lower is better) |
| `src/Utils.java` | Saves the results to a CSV file |
| `src/iris.csv` | The dataset (150 flowers, 4 measurements each) |
| `KMeans_Plot.py` | Plots the clusters |

## How to use it
```java
KMeans kmeans = new KMeans(3);          // 3 clusters
kmeans.fit(points);                     // run the algorithm
double wcss = EvaluationMetrics.calculateWCSS(kmeans.getClusters());
Utils.saveClustersToCSV(kmeans.getClusters(), "output_clusters.csv");
```

Then visualize the results:
```bash
pip install pandas matplotlib seaborn
python KMeans_Plot.py
```
This shows a pair plot of all 4 features, colored by cluster.
