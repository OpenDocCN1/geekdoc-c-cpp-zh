```
19. Delete cluster_j.
20. End if
21. Add cluster_i to the merged pool.
22. End for
23. While cluster_i ∩ cluster_j >= beta for i != j, cluster_i, cluster_j ∈ merged pool.
24. Add all existing clusters into list_result.
25. Return list_result.
```

In the RWR algorithm, when a walker randomly travels from a node in a cluster, the probability that the walker travels through the nodes in the same cluster is higher than the probability that the walker travels through the nodes in other clusters. In addition, the restart probability can prevent the walker from randomly going into dissimilar documents and thereby avoid an infinite loop.

A news event contains numerous topic feature words. Assume that a news article (node) involves several feature words pertaining to the news topic. When the node serves as the starting node in cluster deployment, it has a comparatively high probability of traveling to numerous other nodes within the same topic, indicating that the node is representative of the cluster. Therefore, as clusters generate and merge clusters, when a node travels to various nodes higher than the threshold value γ, the node is regarded as a major node, the information of which is stored in Major(e_t), where e_t represents a cluster.

The clustering process involving RWR that was used in this study was as follows: Let node i on each graph randomly travel. When the transition steady-state probability for the next node exceeds the threshold value γ, the node is classified into cluster e_i, in which node i serves as the starting node. When the number of documents in this cluster exceeds the threshold value δ, node i is grouped into Major(e_t), signifying the set of major nodes. After the random walk of all nodes, different clusters may be overlapping because they may cover the same topics. A substantially high degree of overlapping between two clusters indicates that they may represent the same topic. Thus, when the proportion of nodes that overlapped between two clusters exceeds the merging threshold β, the two clusters are merged, as are the major node sets in the two clusters. Because the approach proposed in this paper allows a node to be simultaneously classified into various clusters, it is suitable for data sets in which a news article may contain numerous topics.

# 4 Experimental

In this study, news event detection accuracy was related to the feature similarity among documents and the document clustering results. Therefore, an experiment was conducted by simultaneously employing the RWR clustering algorithm, improved from that proposed by [3], and LDA and the traditional K-means clustering [12]; the influences of the three approaches on the clustering effect were compared. The experiment was performed to investigate the influence word classification and the use of