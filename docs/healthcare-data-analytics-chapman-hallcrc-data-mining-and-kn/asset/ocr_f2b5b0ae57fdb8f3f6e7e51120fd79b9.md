| Feature Name | Definition |
| :--- | :--- |
| **Shape Features** ($f$ is a binary image in Equation 3.10) | |
| Volume | $M_{0,0}$ |
| Centroid | $\begin{bmatrix} M_{1,0} \\ M_{0,0} \end{bmatrix}, \begin{bmatrix} M_{0,1} \\ M_{0,0} \end{bmatrix}$ |
| Axes length | $4\sqrt{\lambda_i / \lambda_0}, i=0, ..., D-1$ |
| Eccentricity | $\sqrt{\frac{\lambda_1 - \lambda_0}{\lambda_1}}$ |
| Elongation | $\frac{\lambda_1}{\lambda_0}$ |
| Orientation | $\tan^{-1} (\frac{v_1(1)}{v_1(0)})$ |
| **Intensity Features** ($f$ is an intensity image in Equation 3.10) | |
| Integrated intensity | $M_{0,0}$ |
| Intensity mean | $\frac{M_{0,0}}{M_{0,0}}$ |
| Weighted centroid | $\begin{bmatrix} M_{1,0} \\ M_{0,0} \end{bmatrix}, \begin{bmatrix} M_{0,1} \\ M_{0,0} \end{bmatrix}$ |
| **Bounding Boxes** | |
| Bounding box | [min(X), max(X), min(Y), max(Y), ...] |
| Bounding box size | [(max(X)-min(X)+1), (max(Y)-min(Y)+1), ...] |
| Oriented bounding box vertices | Bounding box along the major axis of the object |
| Oriented bounding box size | Bounding box size in rotated space |

Notes: X and Y are the set of coordinates of the pixels of an object, \(M_{pq}\) are the image moments, \(\lambda_1, \lambda_2, ..., \lambda_N\) are the eigenvalues, and \([v_0 \ v_1 \ ... \ v_N]\) are the eigenvectors. Further descriptions are given in the text.

# 3.6.2 Feature Selection and Dimensionality Reduction

Given that a large number of size, shape, texture, and other features can be measured, this can result in an explosion of features and begs the question: How many features should be used? For example, if we can get 90% accuracy in separating various classes of objects (such as tumor versus benign nodules) with 3 features, is it worth using 4, 5, or 1,000 features? This depends on whether the additional features provide additional discriminatory value.

A good feature is (1) discriminatory: significantly different for each class, (2) information rich: has a small variance/spread within each class, (3) easy to compute, and (4) statistically independent: not correlated with another feature in use. The last point that features should be statistically independent is important because correlated features are redundant and increase dimensionality without adding value. Each feature increases the dimensionality of the features space, which increases the complexity of the search and the need for additional samples, known as the “curse of dimensionality.” Thus, redundant and useless features unnecessarily add to the complexity. The dimensionality of the features and the complexity of the model can thus be viewed in light of Occam’s Razor, which states that, when in doubt, choose the simpler model. For example, Figure 3.14 shows two classes of points and three different models for separating those points. While the more convoluted curve is more accurate than the line, it also may be overfitting the data.

The best approach for reducing the dimensionality of the features while retaining the most significant ones is to use an exhaustive approach that considers all subsets of features and picks the best one. While this yields the best approach, it is computationally expensive, especially for large numbers of features. A method referred to as a top-down approach that is much faster but guar-