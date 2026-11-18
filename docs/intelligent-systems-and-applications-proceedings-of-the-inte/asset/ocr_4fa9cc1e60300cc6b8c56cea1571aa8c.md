+   - **Definition 1. Eps-neighborhood of a point:** The Eps-neighborhood of a point $p$, denoted by $N_{Eps}(p)$, is defined by 
+   \( N_{Eps}(p) = \{q \in D | dist(p, q) \le Eps\} \)
+   , where $D$ is the set of all data points, and \(dist(p, q)\) denotes distance between points \(p\) and \(q\).

+   - **Definition 2. Directly Density-Reachable:** A point \(p\) is directly density-reachable from a point \(q\) w.r.t. \(Eps\), \(MinPts\) if
+   1) \(p \in N_{Eps}(q)\) and
+   2) \(|N_{Eps}(q)| \ge MinPts\)

+   - **Definition 3. Density-Reachable:**
+   A point \(p\) is density-reachable from a point \(q\) w.r.t. \(Eps\) and \(MinPts\) if there is a chain of points \(p_1 ... p_n, p_1 = q, p_n = p\) such that \(p_{i+1}\) is directly density-reachable from \(p_i\).

+   - **Definition 4. Density-Connected:**
+   A point \(p\) is density-connected to a point \(q\) w.r.t. \(Eps\) and \(MinPts\) if there is a point \(o\) such that both, \(p\) and \(q\) are density-reachable from \(o\) w.r.t. \(Eps\) and \(MinPts\)

The basic idea of DBSCAN clustering algorithm is to find sets of density-connected points, which forms the dense areas in feature space. Points have no more than \(MinPts\) neighbors within their \(Eps\) -neighborhood will be excluded automatically during the clustering process. These points are regarded as noises in DBSCAN clustering.

# **DBSCAN Clustering** In our method, we use DBSCAN clustering algorithm to find “dense” areas in the log data’s feature space, which indicating the normal behaviors on Hadoop clusters. The following reasons make DBSCAN prefectly suitable for anomaly detection on Hadoop clusters:

+   1. **Noise insensitive**
+   When finding clusters in log data’s feature space, the effects of noises will be automatically ignored, i.e., the anomalous points will have little effects on finding clusters indicating normal points. Thus, the goal to detect anomalies without explicitly stating the distinction between normal behaviors and anomalous behaviors can be achieved.

+   2. **Arbitrary shape support**
+   For statistical modeling methods where the distribution of log data should be estimated beforehand or clustering method like K-means, they are sensitive to the distribution or the “shape” of data sample. However, because DBSCAN find clusters via density and its connectivity, so it can detect normal behavior clusters with any shape. Thus, by using DBSCAN based anomaly detection method, we leverage more knowledge within the log data itself.