C = VDV^T (20.22)

where C is the correlation matrix, or covariance matrix, of historical returns, D is a diagonal matrix of eigenvalues and V is a matrix of eigenvectors. Avellaneda proposed that we work with standardized returns, [17], however this is not required. More generally, performing PCA on the correlation matrix vs. covariance matrix helps to normalize each asset, in particular for differences in their levels of volatility. If we use a covariance matrix, conversely, we may find that the more volatile instruments dominate the embedded signal.

If we arrange the diagonal elements in the D matrix in descending order, we know from theory that they top eigenvalue, \lambda_1 explains the most variance, followed by \lambda_2, and so on. We further know that the eigenvalues, \lambda_t tell us precisely how much variance is explained by each principal component.

In practice, we tend to observe that the first principal component, corresponding to \lambda_1 explains a significant amount of the variation. It also tends to have a consistent structure and natural interpretation. That is, it tends to define the market factor, or risk-on/risk-off element in markets. This observation is fairly robust to the universe of asset classes that we include in our PCA. The remaining PCs, unfortunately, can then be harder to interpret, and more dependent on the universe and details of the problem.

When constructing a PCA-based trading strategy, our goal will be to build a factor model based on statistically chosen factors. These factors will be the principal components defined by the largest eigenvalues. We will then test to see if the residuals, once the top eigenvalues have been removed, are mean-reverting. In so, this can be the basis for a trading strategy analogous to the one we detailed in the last section, with the defining difference being how we built the factors.

A caveat here is that in doing this we have to choose how many PCs to include, and a theory this should depend on the structure of the eigenvalues. Essentially in this approach we hypothesize that the larger principal components represent the systematic market risks, and the smaller PCs instead represent transitory, idiosyncratic risks that are more likely to mean-revert. The choice of which PCs are systemic vs. idiosyncratic however, is not clear and is in practice a bit of an art form. Generally speaking there are two approaches. First, we could choose enough principal components to explain a given level of variation, say 95%. This would lead to a dynamic number of PCs being used over time. Alternatively, we could instead fix the number of PCs to a reasonable number. This would lead to deviations in how much of the variance our set of PCs explain over time, but would have the benefit of a static number of PCs.

Importantly, as we saw in chapter 3, the matrix V is comprised of a set of eigenvectors. Viewed differently, the elements of each eigenvector are the weights, or loadings on the asset universe:

\nu^j = (\nu_1^j, ... \nu_n^j) (20.23)

where n is the number of assets in our correlation matrix and PCA model.