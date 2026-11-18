
\( P^T C P = \Lambda = \begin{pmatrix} \lambda_1 & & \\ & \lambda_2 & \\ & & \ddots \\ & & & \lambda_n \end{pmatrix} \) (3)

where \(\lambda_i\) is the eigenvalue, \(p_i\) is the corresponding eigenvector, and \(P = (p_1, p_2, \dots, p_n)\). Note that \(\lambda_1 > \lambda_2 > \dots > \lambda_n\).

To determine the number of principal components \(k\) to be selected, usually the cumulative proportion of variance is used:

\(\text{argmin}_k \{ k \mid \frac{\sum_{i=1}^k \lambda_i}{\sum_{i=1}^n \lambda_i} \ge t \}\) (4)

where \(t\) is the predefined threshold for the proportion of information preserved in the selected components.

After \(k\) is obtained, the original data set \(X\) will be transformed to \(X'\) with \(k\) representative attributes:

\( X'_{m \times k} = A_{m \times n} P_{n \times k} = (X_{m \times n} - E) P_{n \times k} \) (5)

### Feature Selection

The goal of PCA is to reduce the dimensionality as well as find out representative attributes from raw data set. In the raw log data, usually a large set of attributes are recorded and it is possible some attributes are highly correlated with others. The application of PCA eliminates redundant information in the original log data and also lower the computational cost for the upcoming clustering phase. Besides, a low dimension feature set can prevent data points from being too sparsely distributed in the feature space (which may happen if the dimension is very high), and thus hinder the detection of clusters in log data's feature space.

Log data with reduced feature set \(F_{reduced}\) can be obtained with the PCA method mentioned previously.

\( F_{reduced} = (F_{original} - E_{original})P \) (6)

where \(F_{original}\) is the original log data, \(E_{original}\) is the column mean matrix of the original log data, \(P\) is the transformation matrix and \(F_{reduced}\) is the log data after PCA transformation.

### 3.3 DBSCAN Based Anomaly Detection

**An Overview of DBSCAN** After the reduced feature set \(F_{reduced}\) is obtained via PCA, DBSCAN is applied to find the intrinsic patterns within log data.

Given the definitions in [5]:

**Definition 1. Eps-neighborhood of a point:** The Eps-neighborhood of a point $p$, denoted by $N_{Eps}(p)$, is defined by 
\( N_{Eps}(p) = \{q \in D | dist(p, q) \le Eps\} \)
where $D$ is the set of all data points, and \(dist(p, q)\) denotes distance between points \(p\) and \(q\).

**Definition 2. Directly Density-Reachable:** A point \(p\) is directly density-reachable from a point \(q\) w.r.t. \(Eps\), \(MinPts\) if
1) \(p \in N_{Eps}(q)\) and
2) \(|N_{Eps}(q)| \ge MinPts\)

**Definition 3. Density-Reachable:**
A point \(p\) is density-reachable from a point \(q\) w.r.t. \(Eps\) and \(MinPts\) if there is a chain of points \(p_1 ... p_n, p_1 = q, p_n = p\) such that \(p_{i+1}\) is directly density-reachable from \(p_i\).

**Definition 4. Density-Connected:**
A point \(p\) is density-connected to a point \(q\) w.r.t. \(Eps\) and \(MinPts\) if there is a point \(o\) such that both, \(p\) and \(q\) are density-reachable from \(o\) w.r.t. \(Eps\) and \(MinPts\)

The basic idea of DBSCAN clustering algorithm is to find sets of density-connected points, which form the dense areas in feature space. Points have no more than \(MinPts\) neighbors within their Eps-neighborhood will be excluded automatically during the clustering process. These points are regarded as noises in DBSCAN clustering.

### DBSCAN Clustering

In our method, we use DBSCAN clustering algorithm to find “dense” areas in the log data’s feature space, which indicating the normal behaviors on Hadoop clusters. The following reasons make DBSCAN perfectly suitable for anomaly detection on Hadoop clusters:

- **Noise insensitive**
  When finding clusters in log data’s feature space, the effects of noises will be automatically ignored, i.e., the anomalous points will have little effects on finding clusters indicating normal points. Thus, the goal to detect anomalies without explicitly stating the distinction between normal behaviors and anomalous behaviors can be achieved.

- **Arbitrary shape support**
  For statistical modeling methods where the distribution of log data should be estimated beforehand or clustering method like K-means, they are sensitive to the distribution or the “shape” of data sample. However, because DBSCAN find clusters via density and its connectivity, so it can detect normal behavior clusters with any shape. Thus, by using DBSCAN based anomaly detection method, we leverage more knowledge within the log data itself.

**Anomaly Detection** With the proposed method, anomalies can be detected in both batch way and online way.

_Batch Way_ When DBSCAN clustering algorithm is applied, the noises are automatically excluded, i.e., the anomalies are automatically detected at the same time when the clusters are found.

_Online Way_ The resulted clusters can be further regarded as a classifier to detect anomalies in an online way. Since the resulted clusters indicate the normal behaviors, if a new instance of log data can be classified to any cluster, it is a normal point; if it cannot, it should be an anomalous point.

## 4 Experiments and Discussion

In this section, experiments are conducted on some real-world Hadoop clusters from a large E-commerce company. Corresponding log data are collected via their Hadoop JobTracker service.

The collected log data from 3 clusters, namely C1, C2 and C3 for short.

We focused on 3 kind of typical jobs: 1) _word count_ on C1 and C3 2) _create index_ on C2 3) _insert table_ on C1.

Two groups of experiments are conducted, G1 for data collected within one week, and G2 for data collected in one month.

### 4.1 PCA

After the preprocessing phase stated in Section 3.1, log data of _word count_, _create index_ and _insert table_ has 18, 15, 18 attributes respectively for both log data in G1 and G2.

Using PCA based feature selection mentioned in Section 3.2, with the threshold value _t_ set to be 90 %, 3 attributes are selected for _word count_ job, 3 for _create index_ job, and 4 for _insert table_ job for both G1 and G2.

The results from PCA for G1 are listed in Table 1, Table 2 and Table 3. Due to the page limit, we omit the results from G2, which is similar to G1.

As can be seen from the results, over 90% of the information are retained with the selected 3 or 4 attributes, which means the effectiveness of the transformed data is 90% equivalent to the original data. But since dimensions are largely reduced, the computational overhead in the clustering phase will be lowered.

### 4.2 Anomaly Detection

DBSCAN based anomaly detection method is experimented in this section. The detection algorithm is applied to both log data in G1 and G2.

Clustering results from G1 and G2 are shown in Figure 2 and Figure 3. Here, only the first two principal components are selected for the purpose of visualization. Corresponding statistics are listed in Table 4 and Table 5.

Table 1: Principal Components of word count job on C1 and C3

| Attributes | Comp. 1 | Comp. 2 | Comp. 3 |
|---|---|---|---|
| numTotalMaps | -0.3 | | |
| numFinishedMaps | 0.2 | | |
| numTotalReduces | 0.204 | -0.299 | 0.117 |
| numFinishedReduces | 0.204 | -0.299 | 0.117 |
| FILE_BYTES_WRITTEN | -0.2 | | |
| HDFS_BYTES_READ | 0.4 | 0.415 | |
| HDFS_BYTES_WRITTEN | | 0.404 | |
| HDFS_READ_OPS | -0.3 | | |
| HDFS_WRITE_OPS | | | |
| COMMITTED_HEAP_BYTES | 0.204 | -0.299 | 0.117 |
| CPU_MILLISECONDS | -0.296 | | |
| MAP_INPUT_RECORDS | 0.116 | 0.483 | |
| MAP_OUTPUT_RECORDS | 0.152 | 0.557 | |
| PHYSICAL_MEMORY_BYTES | -0.208 | | |
| SPILLED_RECORDS | 0.168 | 0.343 | |
| SPLIT_RAW_BYTES | -0.3 | | |
| VIRTUAL_MEMORY_BYTES | -0.299 | | |
| duration | | | -0.968 |
| standard deviation | | | |
| Loadings | 3.334 | 2.407 | 1.021 |
| proportion of sd | 0.473 | 0.341 | 0.145 |
| cumulative proportion of sd | 0.473 | 0.814 | 0.959 |

Table 2: Principal Components of create index job on C2

| Attributes | Comp. 1 | Comp. 2 | Comp. 3 |
|---|---|---|---|
| numTotalMaps | -0.306 | | |
| numFinishedMaps | -0.306 | | |
| numTotalReduces | 0.13 | -0.411 | -0.886 |
| numFinishedReduces | 0.13 | -0.411 | -0.886 |
| FILE_BYTES_WRITTEN | -0.306 | 0.967 | -0.108 |
| HDFS_BYTES_READ | 0.224 | 0.334 | |
| HDFS_BYTES_WRITTEN | -0.306 | | |
| HDFS_READ_OPS | -0.306 | | |
| HDFS_WRITE_OPS | | | |
| COMMITTED_HEAP_BYTES | 0.461 | -0.317 | |
| CPU_MILLISECONDS | 0.213 | 0.312 | |
| MAP_INPUT_RECORDS | -0.317 | 0.119 | |
| MAP_OUTPUT_RECORDS | -0.208 | 0.358 | -0.193 |
| PHYSICAL_MEMORY_BYTES | -0.306 | | |
| SPILLED_RAW_BYTES | -0.306 | | |
| SPLIT_RAW_BYTES | -0.306 | | |
| VIRTUAL_MEMORY_BYTES | -0.289 | | |
| duration | 0.289 | | |
| standard deviation | | | |
| Loadings | 3.245 | 2.044 | 0.383 |
| proportion of sd | 0.517 | 0.326 | 0.061 |
| cumulative proportion of sd | 0.517 | 0.843 | 0.904 |

Table 3: Principal Components of insert table job on C1

| Attributes | Comp. 1 | Comp. 2 | Comp. 3 | Comp. 4 |
|---|---|---|---|---|
| numTotalMaps | -0.259 | 0.19 | -0.237 | |
| numFinishedMaps | -0.259 | 0.19 | -0.237 | |
| numTotalReduces | 0.305 | -0.121 | -0.155 | 0.115 |
| numFinishedReduces | 0.305 | -0.121 | -0.155 | 0.115 |
| FILE_BYTES_WRITTEN | 0.314 | -0.111 | -0.107 | -0.125 |
| HDFS_BYTES_READ | -0.296 | -0.111 | -0.307 | -0.125 |
| HDFS_BYTES_WRITTEN | -0.29 | -0.166 | 0.168 | 0.052 |
| HDFS_READ_OPS | -0.297 | -0.166 | 0.168 | 0.052 |
| HDFS_WRITE_OPS | 0.309 | | | |
| COMBINE_INPUT_RECORDS | -0.309 | -0.195 | -0.166 | |
| CPU_MILLISECONDS | -0.149 | -0.39 | -0.207 | -0.1 |
| MAP_INPUT_RECORDS | -0.203 | -0.297 | -0.2 | -0.203 |
| MAP_OUTPUT_RECORDS | -0.149 | -0.39 | -0.207 | -0.1 |
| PHYSICAL_MEMORY_BYTES | 0.114 | -0.215 | -0.429 | 0.12 |
| SPILLED_RECORDS | -0.14 | -0.388 | | |
| SPLIT_RAW_BYTES | -0.14 | -0.388 | | |
| FILE_BYTES_READ | -0.14 | -0.388 | -0.234 | |
| VIRTUAL_MEMORY_BYTES | 0.205 | -0.103 | -0.214 | 0.118 |
| duration | 0.184 | -0.271 | 0.242 | -0.697 |
| standard deviation | | | | |
| Loadings | 2.994 | 2.287 | 1.866 | 0.448 |
| proportion of sd | 0.368 | 0.281 | 0.229 | 0.055 |
| cumulative proportion of sd | 0.368 | 0.648 | 0.877 | 0.932 |

Compared the detection results gained from G1 (Figure 2) and G2 (Figure 3), log data from word count and create index have more stable distributions between the two groups, while the log data distributions from insert table are different from each other. And it is obvious that on both G1 and G2, the proposed method can well detect the intrinsic pattern which is convincing to be regarded as normal behaviors in the execution log data with respect to word count job and
