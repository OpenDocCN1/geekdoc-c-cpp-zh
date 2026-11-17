
- [45] Andrakhanov, A.A. (2013). Technology of autonomous mobile robot control based on the inductive method of self-organization of models, in Proceedings of 7th International Symposium “Robotics for Risky Environment — Extreme Robotics”, 7th IARP RISE-ER’2013, Saint-Petersburg, Russia, pp. 361-368.
- [46] Tyryshkin, A.V. and Andrakhanov, A.A. (2009). Application of GMDH algorithms in obstacle recognition problem for autonomous mobile robots, Pattern Recognition and Image Analysis, 19, No.1, pp. 197-203.
- [47] Tyryshkin, A.V., Andrakhanov, A.A. and Orlov, A.A. (2008). GMDH application for autonomous mobile robot’s control system construction, in Proceedings of 2nd International Conference on Inductive Modelling (ICIM-2008), Kiev, Ukraine, pp. 306-309.
- [48] Tyryshkin, A.V., Andrakhanov, A.A. and Orlov, A.A. (2009). GMDH application for autonomous cranberry harvester navigation on basis of objective function prediction, in Proceedings of 9th International Workshop on Inductive Modelling, Krynica, Poland, pp. 94-99.
- [49] Andrakhanov, A.A. (2013). Navigation of autonomous mobile robot in homogeneous environment based on GMDH neural networks, in Proceedings of 4th International Conference on Inductive Modelling (ICIM-2013), Kiev, Ukraine, pp. 133-138.
- [50] Samarin, A.I. (2003). Mobile robot adaptive behaviour model implemented using self-organising neural structures, MEPhI Scientific Session, Moscow, Neuroinformatics 2002, pp.106-120, [In Russian].
- [51] Tyryshkin, A.V., Andrakhanov, A.A. and Orlov, A.A. (2009). GMDH application for autonomous mobile robot’s control system construction, Control Systems and computers, 1, pp. 62-68, [In Russian].
- [52] Tyryshkin, A.V., Andrakhanov, A.A. and Orlov, A.A. (2011). Autonomous mobile robot for wild berries harvesting and method of its control, Patent No. 2424892, published 27.07.2011, official bulletin of Federal Institute of Industrial Property “Inventions. Utility models” No. 21.
- [53] Andrakhanov, A.A. (2008). Usage of natural resources in hard-to-reach areas on basis of autonomous mobile robots applying, Geology, geography and global energy, 3, pp. 84-90, [In Russian].
- [54] Adam, A.M., Talosov, A.I., Timoshok, E.E., Skorokhodov, S.N., Beh, LA., Agafonova, N.N., Kibish, V.I., Sabitov, R.H. and Nekhoroshev, O.G. (2006). Handbook on provision of wild plants in Tomsk Region, Tomsk, p. 11, [In Russian].
- [55] Laumond, J.-P. (1998). (ed.) Robot motion planning and control, Lecture Notes in Control and Information Sciences, 229, pp. 141-153.
- [56] Orlov, A.A. (2013). Non-stationary time series forecasting on basis of analysis and prediction of forecasting models efficiency, in Proceedings of 4th International Conference on Inductive Modelling (ICIM-2013), Kiev, Ukraine, pp. 192-199.

## Chapter 7 GMDH-Clustering

Lyudmyla Sarycheva and Alexander Sarychev

This chapter presents the objective cluster analysis of data on the basis of the self-organization of clusterizations according to group method of data handling (GMDH) principles. New external criteria for the estimation of clustering quality (GMDH-criteria) are proposed. The GMDH-criteria are based on splitting the initial sample X containing n clustered objects into two not intersecting equivalent subsamples A and B. Each subsample A for an object corresponds to a subsample B of the object. Together they form a pair named a dipole. The clustering for both subsamples A and B is carried out simultaneously; the sum of the intercluster distances for sample A, using the results of the clustering of sample B, and the same value for B using the results of the clustering of A, is calculated.

The GMDH-criteria generate a minimum value of underfitted clusterizations and allow the determination of the clusterization of optimal complexity in the case of noisy data.

### 7.1 Quality Criteria for GMDH-Clustering

### 7.1.1 Introduction

> “Cluster analysis is a system of mathematical methods, aimed at the formation of relatively ‘distant’ from each other groups of objects ‘close’ among themselves, by information about distances or connections (measures of closeness) between them.”
> (Statistical dictionary, 1989)

The class of methods and algorithms of cluster analysis is extensive, namely agglomerative and divisional algorithms of hierarchical clusterization, k-average, ISODATA, FOREL, PAM, KLARA, CHAMELEON, objective computer clusterization (OCC) and others [1–9]. In every specific case, one uses methods which take into account peculiarities of the initial data, namely sampling size, the number of attributes, a priori information and so on. The number of clusters, into which it is necessary to divide objects and the number of object attributes, in most algorithms are the input parameters.

The variety of cluster-analysis algorithms results in the property that, in general, different classifications can be generated on the same data. Therefore, validation of the model structure (model, group) is required, which the cluster analysis inserts into the data; it is necessary to analyze the properties of clusters such as density, variance, size, form and separability. The unique quantitative characteristics of these properties are absent from the literature. The extent of universal software for data analysis (Statistica, MatLab, SPSS) suggests a wide spectrum of clusterization methods, but they have no procedures for the verification of the quality of the obtained solution in their arsenal.

If we consider clusterization as the model then we can extend all basic notions and techniques of the theory of the GMDH to the theory of cluster analysis [9, 10]. The greater the uncertainty regarding the data, the simpler the optimal clusterization becomes (complexity is measured by the number of clusters and the number of attributes). In the algorithms of objective cluster analysis, clusters are generated according to internal criteria (the more complicated, the more exact); their optimal number and content of the ensemble of attributes are defined by an external criterion (forming a minimum in the domain of undercomplicated clusterization, which is optimal for the given level of noise variance).

The objective of this chapter is the development of methods for the objective cluster analysis of data according to the main principles of GMDH, namely a multistage search of: the best clustering, evaluation of the clusterization quality by means of internal and external criteria, application of a system of methods for cluster generation and selection of informative attributes, measures of similarity between two objects, an object and a cluster, two clusters and two clusterizations.

### 7.1.2 Problem statement

Let $x_{ij}$ be the measurements of the features describing a given set of objects-observations $X$ ($i = 1, 2, ..., n$ is the number of observations, $n$ is the quantity of observations, j = 1, 2, ..., m is the number of features, m is the feature index). Input data represent an “object-feature” matrix ($x_{ij}$): $\mathbf{X}^j = (x_{1j}, x_{2j}, ..., x_{nj})^T$ is a column vector of the $j$th feature values for $n$ objects, $\mathbf{X}_i = (x_{i1}, x_{i2}, ..., x_{im})$ is a row vector of $m$ indices values of the $i$th object.

We call set $X$ clustering $K = \{K_1, K_2, ..., K_k\}, 1 \le k \le n$ the family of non-empty, non-intersecting subsets (clusters) $K_q, q = 1, 2, ..., k$, of the set $X$, the union of which coincides with $X$:

$K_1 \cup K_2 \cup ... \cup K_k = X, K_i \cap K_j = \emptyset, i \neq j; K_q \neq \emptyset, i, j, q = 1, 2, ..., k$

Let $\Phi$ be the set of all possible partitions (clusterizations) of the given set $X$. For the best clusterization, the following is carried out:

$K^* = \arg \max_{K \in \Phi} J(K) \text{ or } K^* = \arg \min_{K \in \Phi} J(K) \quad (7.1)$

Generating a clusterization (7.1) using the selected observations with further analysis of its properties, is the problem of cluster analysis in a narrow sense. If we know a priori which components of set $X$ (the optimal set of attributes) are necessary to include in the quality criterion for clustering objects of set $X$, then this gives a wider sense regarding the problem of cluster analysis. The number of clusters $k$ can be unknown in advance of the statement of the clusterization problem, both in the narrow and wider sense.

For solving the clusterization problem it is necessary to:

- 1. Determine the cluster, i.e., specify properties which are general for all objects of a certain cluster (measure of the similarity between objects);
- 2. Specify a way of cluster generation (sorting, regrouping, integration, partition, supplement and search) [3, 4, 8];
- 3. Specify the quality criterion $J$ for clusterization (measure of the similarity between clusters);
- 4. Organize a motion to a minimum (maximum) of the $J$ criterion (hence, the ensemble of attributes and number of clusters are determined).

We note that ways of cluster generation, selection of the optimal subset of attributes, measures of similarity (between objects, clusters, an object and a cluster, and clusterizations) and methods of the search of criteria optimums, as a rule, are independent of one another and can be applied in different combinations (Figure 7.1). Therefore, it is possible to suggest different methods for solving the problem of clusterization.
