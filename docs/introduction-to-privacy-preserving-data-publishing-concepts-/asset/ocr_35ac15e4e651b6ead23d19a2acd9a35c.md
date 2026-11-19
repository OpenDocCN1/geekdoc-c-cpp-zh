![](bbox=[0.15, 0.09, 0.85, 0.54])

# FIGURE 7.2: The framework

3. Clustering on the masked \( T'_I^* \). Remove the labels from the masked \( T'_I^* \) and then apply a clustering algorithm to the masked \( T'_I^* \), where the number of clusters is the same as in Step 1. By default, the clustering algorithm in this step is the same as the clustering algorithm in Step 1, but can be replaced with the recipient's choice if this information is available. See more discussion below.

4. Evaluate the masked \( T'_I^* \). Compute the similarity between the cluster structure found in Step 3 and the raw cluster structure found in Step 1. The similarity measures the loss of cluster quality due to masking. If the evaluation is unsatisfactory, the data holder may repeat Steps 1-4 with different specification of taxonomy trees, choice of clustering algorithms, masking operations, number of clusters, and anonymity thresholds if possible.

5. Release the masked \( T'_I^* \). If the evaluation in Step 4 is satisfactory, the data holder can release the masked \( T'_I^* \) together with some optional supplementary information: all the taxonomy trees (including those gener-