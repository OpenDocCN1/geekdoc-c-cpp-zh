
## 21.3 CLUSTERING

### 21.3.1 What is Clustering?

Clustering analysis, as previously mentioned, is an unsupervised learning technique that seeks to extract structure from a dataset. It is particularly helpful when there is some differentiation in the underlying data. For example, maybe the data comes from different regimes, and, within each regime, their statistical properties may be similar, but between regimes, may be highly differentiated. These regimes then would correspond to different clusters in the data. To see this, consider the following, hypothetical example of returns for a theoretical asset:

![](img/4b80eed2aec45e14a32c7bb728dac10f_642_0.png)

As we can clearly see in the chart, the returns data appears to come from multiple different underlying centers. Within each center, we can see a reasonably tight pattern of what the return expectation might be. But between these clusters, the data is fairly differentiated. Thus, if we were to simply use an average over the entire dataset, we might miss this multi-modal nature of the data, which might lead to suboptimal decisions.

We might also postulate that the same phenomenon exists across the cross section of assets. For example, stocks within the same industry, or sector, may display similar statistical characteristics but those across sectors may be more differentiated. Clustering algorithms can uncover these types of dependencies and similarities, including those that are more subtle and harder to identify subjectively. In the remainder of the section we discuss k-means and hierarchical clustering techniques, both of which are commonly used to break datasets into clusters, and in doing so find underlying relationships in the data.

### 21.3.2 K-Means Clustering

K-means is one of the simplest and also most commonly used clustering algorithms. It is used to break a dataset into k clusters, where each datapoint is uniquely identified as being from one of the $k$ clusters. The datapoints are assigned to clusters such that the distance between the datapoints and the means, or centroids of the clusters, is minimized. This can be written mathematically as the following equation:

$$\min_S \sum_{i=1}^k \sum_{j=1}^N \mathbb{1}_{x_j \in S_i} (x_j - \mu_i)^2$$ (21.1)

where $k$ is the number of clusters, $N$ is the number of observations in the dataset $X = \{x_1, x_2, \dots, x_N\}$, $\mu_i$ is the mean in cluster $i$, and $\mathbb{1}_{x_j \in S_i}$ is an indicator function equal to 1 if the datapoint is within the cluster and 0 otherwise. Further, $S$ is a vector of cluster assignments, $S_i$, corresponding to each observation in $X$. It can be shown that this can equivalently be written as a minimization against the sum of squared distances between all points within each cluster, as shown below:

$$\min_S \sum_{i=1}^k \left( \frac{1}{N_i} \sum_{x_j \in S_i} (x_j - \bar{x}_i)^2 \right)$$ (21.2)

where as before $k$ is the number of clusters, $N$ is the number of observations in the dataset $X = \{x_1, x_2, \dots, x_N\}$, and $N_i$ is now the number of observations in cluster $i$. Further, $S$ is a vector of cluster assignments, $S_i$, corresponding to each observation in $X$.

These minimization problems can be solved using the iterative techniques developed in chapter 9. However, in practice this is unnecessary as the sklearn package in Python has a built-in `sklearn.cluster.KMeans` function. This makes k-means an easy clustering technique to implement in practice. The function returns an output vector corresponding to $S$, which identifies the cluster associated with each observation, $i$ in the dataset. It should be noted that these clusters are chosen purely statistically such that the intra-cluster variance is minimized. As such, in some cases the clusters may have a natural interpretation, however, in other cases interpreting them may be more challenging.

### 21.3.3 Hierarchical Clustering

Another clustering technique is hierarchical clustering where multi-level clusters are created based on their similarity, or the distance between them. At the most granular level, each item may be placed in its own cluster, with only items that are very close to each other clustered together. At the other extreme, all items may be clustered together. A hierarchical clustering algorithm defines how items will be clustered from their most granular to roughest levels. Readers may have come across dendrograms in practice, which are common visualizations of hierarchical clustering algorithms. In a dendrogram we depict the closeness of each item to each other, and show how the linkages are performed by the algorithm. In the following chart, we show an example of a dendrogram applied to the US equity market sector ETFs:

![](img/4b80eed2aec45e14a32c7bb728dac10f_644_0.png)

Here we can see that the dendrogram is consistent with the return correlation matrix. Specifically, the highly correlated assets, such as XLB and XLI, and XLK and XLY, appear next to each other on the dendrogram.

Hierarchical clustering algorithms are defined by their underlying distance metrics as well as their underlying linkage criteria. Distance metrics, as explored in the next section, define closeness of the underlying data. Linkage criteria, conversely, refers to how the items are placed into clusters based on those distance metrics. For example, we might use the minimum, maximum or average distance from a cluster in order to decide which cluster to link a particular item to. The actual clusters in a hierarchical clustering algorithm are then formed based on the specified number of desired clusters passed to the algorithm, which defines where on the y-axis of the dendrogram the clusters should be cutoff. In practice, choice of different linkage criteria or distance metric can cause notable changes to the resulting clusters. As such, these choices must be made judiciously. Sensitivity analysis, in particular, to different time periods and universes, can help to gauge stability of the clusters.

### 21.3.4 Distance Metrics

Clustering methods inherently work by finding elements in a set that are closest to each other according to some metric. In order to do this, the algorithm needs to be able to define closeness, which requires computing the distance between each element. Some techniques, such as k-means implicitly work with a certain distance metric, as we saw the algorithm was minimizing the variance within each cluster. Hierarchical clustering techniques, in contrast, can use different types of distance metrics, including a sum of squared distance approach, or a correlation-based metric. In practice, the choice of a distance metric can lead to significantly different results, and as such, it is important to choose a metric that is stable in the context of the problem we are trying to solve.

The following list details a few of the most common distance metrics used in hierarchical clustering algorithms:

- **Euclidean Distance**: Uses a sum of squared distance approach. Mathematically speaking, this is referred to as minimizing the L2 norm, and can be written as:

  $$d_{euclidean} = \sqrt{\sum_{i=1}^{N} (x_i - y_i)^2}$$ (21.3)

- **Manhattan Distance**: Use the sum of the absolute deviations, which can equivalently be referred to as the L1 norm and written as:

  $$d_{manhattan} = \sum_{i=1}^{N} |x_i - y_i|$$ (21.4)

- **Pearson Correlation Distance**: Pearson correlation is based on the correlation coefficients between the underlying elements, and can be expressed as:

  $$d_{pearson} = 1 - \frac{\sum_{i=1}^{N} (x_i - \mu_x)(y_i - \mu_y)}{\sqrt{\sum_{i=1}^{N} (x_i - \mu_x)^2 \sum_{i=1}^{N} (y_i - \mu_y)^2}}$$ (21.5)

These are by no means the only distance metrics that exist in practice, but are some of the most commonly used. Lopez de Prado, in his work on hierarchical risk parity [55], suggested using a correlation-based distance metric.

### 21.3.5 Optimal Number of Clusters

When using k-means, or hierarchical clustering, the number of clusters is a required input into the algorithm. That is, it is an internal model parameter. This means that we as quants must choose the number of optimal clusters. One method for helping make this choice is to leverage an Information criteria, such as AIC [38]. Readers may recall that this same approach was used in chapter 3 when determining the number of lags to include in ARMA models. Using this approach, we can generate a visualization like the following where we plot the AIC vs. the number of clusters:

![](img/4b80eed2aec45e14a32c7bb728dac10f_645_0.png)
