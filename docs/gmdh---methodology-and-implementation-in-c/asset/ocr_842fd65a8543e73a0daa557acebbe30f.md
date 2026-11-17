Table 1.3 Case where k = 4.

| A | Numbering | (1) | (2) | (3) | (4) | (5) |
|---|-----------|-----|-----|-----|-----|-----|
|   |           | (4) |     |     | (1) |     |
| B | Numbering | (1) | (2) | (3) | (4) | (5) |
|   |           | (5) |     |     | (2) |     |

between the closest samples from the two clusters. The \( A \cup B \) set is still partitioned into \( k \) columns. Continue this process until the subsets \( A \) and \( B \) are clustered into two clusters respectively.

Step 3.4: When \( \eta_c = 0 \), the numbering of all corresponding clusters is identical, hence each pair of corresponding clusters can be merged into a cluster among the cluster candidates.

Step 4: Determine the unique optimal clustering scheme.

Clustering is performed again, this time using testing subsets \( C \) and \( D \) in the same way as that we used in the clustering process on the training subsets \( A \) and \( B \). Then we observe the clustering schemes with \( \eta_c = 0 \) on sets \( A \) and \( B \). If the clustering scheme with the same clustering number also satisfies the condition \( \eta_c = 0 \) on sets \( C \) and \( D \), then this one is the optimal clustering scheme we are seeking.

It should be remarked that at the beginning of the clustering process, the value of the first scheme criterion \( \eta_k \) is always zero. However, this scheme cannot be taken as the optimal clustering candidate since each cluster is now only composed of a single dipole. When \( \eta_k \neq 0 \), we are not sure that the smaller the value of \( \eta_c \), the better the effect of the clustering. Therefore, it could be concluded that no optimal clustering scheme can be determined.

# 1.4.2.2 Analogue complexing (AC)

Analogue complexing can be considered as a sequential pattern recognition method for stepwise predicting and qualitatively explaining fuzzy objects or multidimensional random processes inherently by the complexing (weighted addition) of analogues (similar patterns) taken from historical data. The analogue complexing method was developed by Lorence [14] and was first successfully applied to meteorological forecasts. Recently, it has been enhanced by an inductive self-organizing approach and by an advanced selection procedure to make it applicable to evolutionary processes too [15]. This method is based on the assumption that typical situations of a time period will repeat in some form. That is, each actual period of state development of a given multidimensional time process may have one