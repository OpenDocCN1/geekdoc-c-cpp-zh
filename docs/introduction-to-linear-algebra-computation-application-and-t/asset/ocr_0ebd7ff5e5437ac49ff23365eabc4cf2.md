![](bbox=[0.21, 0.06, 0.79, 0.38])

Figure 6.11 Plot of the data set $X$ and the point $\vec{x}$.

+   a. Compute the Mahalanobis distance from $(3, 2, 1)$ to this data set.

+   b. Compute the Euclidean distance from $(3, 2, 1)$ to this data set.

+   3. Prove that rigidly shifting a point and a data set does not change the Mahalanobis distance from the point to the data set.

+   4. Prove that transforming a point and a data set via an orthogonal matrix does not change the Mahalanobis distance from the point to the data set.

# ## 6.6 DATA SPHERING

Data sphering is loosely speaking a way to normalize data so that different data can be compared and also so that one can compute invariants.

In the case of feature data, data sphering levels the playing field of the various features so that no feature plays a stronger role than the others. Mathematically, it results in data that has variance equal to one in any direction through the mean of the data. Equivalently, it transforms the data so that Mahalanobis distance has been reduced to Euclidean distance (exercise).

Let $A \in M_{nd}$ be a matrix whose rows consist of points in the data and let's assume the mean is $\vec{0}$. We must also assume that the points have distinct values in each of its given coordinates in order for $A^T A$ to be invertible (which is often the case with data sets). Since $A^T A$ is symmetric, it is diagonalizable by an orthogonal matrix, i.e. there exists $P \in M_{dd}$ with $P^T P = I = PP^T$ such that $P^T (A^T A) P = D$, where $D$ is a diagonal matrix. If we set $S = APD^{-1/2}$, we have