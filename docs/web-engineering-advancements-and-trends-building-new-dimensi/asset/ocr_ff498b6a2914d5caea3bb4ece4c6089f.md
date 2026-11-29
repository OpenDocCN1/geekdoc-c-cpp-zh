# Figure 7. Visualising RGB values

![](bbox=[0.265, 0.162, 0.705, 0.372])

# Figure 8. These are the three images where the results for RGB clustering is different from that of single colour clustering (for k=2)

![](bbox=[0.305, 0.442, 0.665, 0.602])

k-means. In k-means, Cluster 2 is unchanged when the parameter k is changed from 3 to 7, and the next clustering results are always based on the previous clustering results. For example, when k changes from 3 to 4, Cluster 1 splits into Cluster 1 and 0. When k changes from 4 to 5, Cluster 1 splits into Cluster 1 and 0 as well. The other clusters did not change.

On the other hand, EM takes the entire 29 images into consideration and therefore the clusters are always considered. For example, when parameter k changes from 3 to 6, Cluster 1 changes to Cluster 3 (k from 3 to 4), and then changes to 4 (k from 4 to 5), and splits to two clusters: 4 and 5 (k from 5 to 6). In EM, all points being clustered are shuffled again when k changes. The result is still the same

as that of k-means, but when k is greater then 4, the difference starts to appear.

When k=6 and 7 (refer to Figure 12), using k-means, Cluster 2 still is unchanged. No matter how small the other clusters are, the size of optimum cluster is temporarily fixed. Unlike k-means, EM deals with these numbers differently. Noticeably, the size of Cluster 1 is becoming even larger when k value is increased. This definitely does not happen in k-means.

Instead of using classifications, EM uses classification probabilities. The results of EM clustering are different from those computed by k-means clustering. The latter will assign observations to clusters to maximise the distances between clusters. The EM algorithm does not