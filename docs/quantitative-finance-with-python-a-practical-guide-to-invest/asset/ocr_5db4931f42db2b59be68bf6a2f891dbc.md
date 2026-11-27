Further, if we have a prior about what the distribution of our data should closely resemble, then we can use a QQ plot to see how well the actual data lines up with that distribution. A QQ plot compares the CDF of one data against a benchmark distribution, which is often a normal distribution⁹.

Additionally, the skewness and kurtosis of our dataset can help identify the presence of outliers. Both of these measures are likely to be heavily swayed by outliers, so if we find our empirical distribution has high amounts of kurtosis, that might be a clue that we should look and see if that is being driven by one or more outliers.

# ## 6.7.5 Distance from K-Nearest Neighbor

Another approach for detecting outliers leverages a Machine Learning technique that we introduced in the last section, K-Nearest Neighbor. In particular, one characterization of outliers is that they are far removed from the data. Said differently, they will be very far away from their neighboring data points. As a result, we can use the K-Nearest Neighbor algorithm to find a set of one or more close data points, and measure the distance between the point and its neighbors. Points with large distances from their neighbors are then natural outlier candidates, and should be examined more thoroughly.

To accomplish this, we start by iterating through each data point and running the KNN algorithm to find its neighboring points. Next, we can use a metric, such as Euclidean distance¹⁰ to measure the distance between the original data points and its neighbor.

The following equation can be used to find the distance between each point x and a single neighbor n:

```
D(x, n) = \frac{1}{d} \sum_{i=1}^d (x_i - n_i)^2  (6.3)
```

where d is the number of dimensions. We can then average this over the desired N closest nearest neighbors to obtain an aggregate distance matrix:

```
D(x, n) = \frac{1}{N} \sum_{j=1}^N \left( \frac{1}{d} \sum_{i=1}^d (x_i - n_{i,j})^2 \right)  (6.4)
```

Values that have larger average distance metric values in this equation would then be identified as outliers and would be investigated in further detail.

# ## 6.7.6 Outlier Detection in Practice: Identifying Anomalies in ETF Returns

In this section, we leverage the density analysis portion of the coding example presented in the supplementary coding repository to show how we might look for outliers in the returns of the technology ETF XLK. We can do this by looking at the