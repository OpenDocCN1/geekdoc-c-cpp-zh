where $X$ is a matrix of demeaned historical return data that is used to estimate the covariance matrix, $D$ is a diagonal matrix with \(\lambda_i\)’s on the diagonal. These diagonal elements, \(\lambda_i\), are known as the eigenvalues of the matrix $V$. Each row in the matrix $C$, by contrast, is an orthogonal eigenvector. The fact that these eigenvectors are orthogonal is an important and useful property for PCA. It means that when we combine them, we do not need to account for correlation terms.

Additionally, the magnitude of the eigenvalues, \(\lambda_i\), in $D$ play an important role in understanding the underlying matrix. The larger eigenvalues, in particular, are the eigenvalues that explain most of the movements in the covariance matrix. The smaller eigenvalues, by contrast, explain very little movement in the underlying matrix. The percent of variance explained by each principal component, $P_i$, can then be written as:

\(P_i = \frac{\lambda_i}{\sum_{i=1}^N \lambda_i}\) (3.75)

This means that the larger eigenvalues are likely to be most important and explain the structural elements of the data. The smaller eigenvalues, conversely, are far more likely to be noise.

Once we have performed the above decomposition on \(\Sigma\), matrix operations such as the square root and inverse will be easier to compute. For example, if we consider the inverse, it can be expressed as:

\(\Sigma^{-1} = C D^{-1} C^T\) (3.76)

Further, since $D$ is a diagonal matrix its inverse will also be diagonal with values \(\frac{1}{\lambda_i}\). Importantly, we can see that when we invert the matrix $D$, the smaller eigenvalues have the highest weight when inverting \(\Sigma\).

This illustrates the next useful feature of PCA, which is that it can help us reduce the dimensionality of a matrix and identify a set of orthogonal main driving factors. To do this, we can use the relationship in (3.75) and choose the largest principal components, ignoring the rest which are more likely to be noise. In practice, this can either be done by choosing a fixed number of components that we think explain the majority of the movement in the underlying matrix, or setting a fixed percentage of the variance that we would like to explain, most commonly 90 or 95%. If we choose the first approach, then we have the benefit of a consistent number of principal components as we repeat the analysis over time, however, over time we may explain a substantially different proportion of the variance. In the second approach, the reverse will be true. Over time the number of principal components will vary, however, the proportion of variance explained will be consistent.

Throughout the text, we will see several examples of principal component analysis. For example, in chapter 13, we will see how PCA can be used to help better understand the behavior or a yield curve. In chapter 17, we will see how we can use PCA to increase the stability of matrix inverse operations that are used to help solve portfolio optimization problems. Additionally, in chapter 20, we will see how PCA might be used to help construct trading strategies.