- In predicting phase:

+   1. Split the array containing samples to be predicted into several portions for parallel processing the later steps and fork the process. For maximum performance, the number of process/thread forked should be equal to the total number of threads the CPU(s) can handle simultaneously.

+   2. For each sample to be predicted, query the tree built in the training phase to find the k1 nearest neighbors of that sample.

+   3. If the k1 nearest neighbors have all the same labels, the query is labeled and exit; else, train an SVM classifier with k2 nearest neighbors and use it to label the testing points.

+   4. Join labeled results from processes/threads to form the final result.

# 2.2 Finding the Nearest Neighbors

To perform efficient search of k nearest neighbors, we need a data structure that is able to represent the relationship between the data points. However, the best data structure for the task will depend on the number of points in the dataset, dimensionality, and the distribution of the points.

K nearest neighbors search is defined as follow. Consider two samples a and b in the same R^s space, we use ||a-b|| to denote their Euclidean distance. Given a set of N training samples T and a target point p, we want to find a set Sp subset T such that Sp contains k points with the smallest Euclidean distances from p. That is,

```
Sp = {rp(1), ..., rp(k)} where rp(i) ∈ T such that
||rp(i) - p|| <= ||rp(i+1) - p||, ∀i, 1 <= i <= N-1 and rp(i) != rp(i+1) (1)
```

Kd-tree [11] is the simplest space-partitioning data structure enables a O(log N) average time complexity to a nearest neighbor search (here N denotes the number of nodes in the tree). A kd-tree is a binary tree that uses hyperplanes to divide the multidimensional space in every non-leaf node. Moore[13] has done a research on the empirical behavior of kd-tree and has shown that kd-trees scale well with large N.

Although kd-trees generally yield great performance on datasets with N >> 2^n, the performance can be no better than brute-force approach when N << 2^n. Thus, for datasets with high dimensionality, a ball tree[12] is often adopted. Instead of using hyperplanes to divide the space, each non-leaf node of a ball tree divides the data points into two sets contained in two different hypersphere. By this way, a ball tree can scale better with dimensionality. However, despite the average time complexity is the same as kd-tree, the actual cost of building or querying a ball tree is slightly higher due to the more complicated computation.

To sum up, in order to perform nearest neighbors search in an efficient way, a kd-tree or a ball tree should be chosen depending on the dimensionality and the size of the dataset. Given a training dataset with N samples and dimensionality n, and a ball tree is preferred if N << 2^n, a kd-tree is preferred otherwise.