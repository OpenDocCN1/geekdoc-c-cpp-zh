![](bbox=[0.25, 0.12, 0.75, 0.45])

**FIGURE 9.23** Clustering on two data sets each consisting of two clusters with 100 data points each. k-Means computes the correct result on spherical Gaussians (upper left) but fails to predict the clusters on the nonlinearly separable circles (lower left). However, Kernel k means (plots on the right) predicts the correct clusters on both data sets using a radial basis function kernel matrix K(x, y) = exp(-0.5 * (x - y)^2). The circles can be untangled in higher dimensional feature space (simply move the inner circle out of the x - y plane).

Euclidean distance measure (see Fig. 9.23). This drawback can be fixed using a kernelized variant of the described algorithm. Assume we could map the data points x -> phi(x) by some function phi to a high (possibly infinite) dimensional space, then clusters might be separable by planes. The key idea of Kernel k-Means is to apply k-Means in feature space instead of the data domain. Substituting the feature map and the equation for the centers in the objective function

```
min_{C_i} sum_{k=0}^{k-1} sum_{x in C_k} (phi(x) - 1/|C_i| sum_{y in C_i} phi(y))^2
= min_{C_i} sum_{k=0}^{k-1} sum_{x in C_k} (phi(x)^2 - 2/|C_i| sum_{y in C_i} phi(x) * phi(y) + 1/|C_i|^2 sum_{y,z in C_i} phi(y) * phi(z))
```

the whole expression can be rewritten exclusively in terms of scalar products K(x, y) := phi(x) * phi(y) in feature space. Surprisingly, we do not even need to know the feature map phi if someone provides us a valid (symmetric and positive definite) kernel matrix K of shape n x n.4

4Note, the choice phi(x) = x, K(x, y) = x * y is the special case of traditional k-Means.