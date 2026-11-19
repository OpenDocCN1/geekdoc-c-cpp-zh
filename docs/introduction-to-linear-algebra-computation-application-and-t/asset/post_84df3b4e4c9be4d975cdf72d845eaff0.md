
![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_365_0.png)

Figure 6.10 The result of keeping the first two principal components of the three dimensional data.

The distance we defined for univariate normal distributions generalizes to $d$-dimensional Gaussian distributions as

$$
d(\vec{x}, \vec{\mu}) = \sqrt{\sum_{k=1}^d \frac{(x_i - \mu_i)^2}{\sigma_i^2}}.
$$

This distance is sometimes called **standardized Euclidean distance**. Now consider a collection of data points $X = \{ \vec{x}_1, \vec{x}_2, \dots, \vec{x}_n \} \subseteq \mathbb{R}^d$ with mean $\vec{\mu}$ and standard deviation $\vec{\sigma}$. The **covariance matrix** for $X$ is the scatter matrix $S$ divided by the number of data points $n$. Set $C = S/n$ to be the covariance matrix.

We define a particular distance from a point $\vec{x}$ to a set $X$, Mahal($\vec{x}, X$), called **Mahalanobis** distance. It is defined as follows:

$$
\text{Mahal}(\vec{x}, X) = \sqrt{(\vec{x} - \vec{\mu})^T C^{-1} (\vec{x} - \vec{\mu})}.
$$

Suppose $\vec{x}$ and $X$ are such that $\vec{\mu} = \vec{0}$ with the PCA directions coinciding with the principal axes. In this case the inverse of the covariance matrix is diagonal with diagonal entries consisting of the reciprocal of the variance in each of the PCA directions. If we set $\vec{x} = [x_1, x_2, \dots, x_d]$ and the entries in $C^{-1}$ to be $1/\sigma_1^2, 1/\sigma_2^2, \dots, 1/\sigma_d^2$ then

$$
\text{Mahal}(\vec{x}, X) = \sqrt{\sum_{k=1}^d \frac{x_k^2}{\sigma_k^2}}
$$

Hence, Mahalanobis distance is in fact standardized Euclidean distance, since shifting and transforming a data set does not affect Mahalanobis distance (exercise).

**Example 6.5** Consider the 212 points of data we used in Example 6.4, which we will designate as $X$ with mean $\mu = \vec{0}$. We can skip subtracting the mean of the data from each data point, since it is zero. We put the data in the rows of a matrix which we shall designate by $A$. Then the covariance matrix is approximately

$C = \frac{1}{212} A^T A = \begin{bmatrix} 10.2170 & 1.2838 & -0.0047 \\ 1.2838 & 14.2170 & -0.0068 \\ -0.0047 & -0.0068 & 0.0002 \end{bmatrix} .$

Consider the point $\vec{x} = (15, 20, 0.1)$ (see Figure 6.11). Then the Mahalanobis distance from $\vec{x}$ to the data X is approximately.

$\text{Mahal}(\vec{x}, X) = \sqrt{\vec{x}^T C^{-1} \vec{x}} = 11.4658.$

Note that there was no need to subtract the mean of the data from $\vec{x}$ since the mean is zero. Compare this to the Euclidean distance from $\vec{x}$ to $X$ (i.e. to the mean of the data which is zero) which is approximately $\sqrt{\vec{x}^T \vec{x}} = 25.0002$. One way to interpret the fact that the Mahalanobis distance is smaller is that the data is spread more so in the direction of the point $\vec{x}$, loosely speaking.

## EXERCISES

- 1. Consider the following two dimensional data:

  { (0, 0), (0, 1), (1, 1), (1, 2), (2, 3) }.

  As in Example 6.5,

  - a. Compute the Mahalanobis distance from (3, 2) to this data set.
  - b. Compute the Euclidean distance from (3, 2) to this data set.

- 2. Consider the following three dimensional data:

  { (0, 0, 0), (0, 1, 1), (1, 1, 1), (1, 2, 1), (1, 2, 3) }.

  As in Example 6.5,

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_367_0.png)

Figure 6.11 Plot of the data set $X$ and the point $\vec{x}$.

  - a. Compute the Mahalanobis distance from $(3, 2, 1)$ to this data set.
  - b. Compute the Euclidean distance from $(3, 2, 1)$ to this data set.

- 3. Prove that rigidly shifting a point and a data set does not change the Mahalanobis distance from the point to the data set.

- 4. Prove that transforming a point and a data set via an orthogonal matrix does not change the Mahalanobis distance from the point to the data set.

## 6.6 DATA SPHERING

Data sphering is loosely speaking a way to normalize data so that different data can be compared and also so that one can compute invariants.

In the case of feature data, data sphering levels the playing field of the various features so that no feature plays a stronger role than the others. Mathematically, it results in data that has variance equal to one in any direction through the mean of the data. Equivalently, it transforms the data so that Mahalanobis distance has been reduced to Euclidean distance (exercise).

Let $A \in M_{nd}$ be a matrix whose rows consist of points in the data and let's assume the mean is $\vec{0}$. We must also assume that the points have distinct values in each of its given coordinates in order for $A^T A$ to be invertible (which is often the case with data sets). Since $A^T A$ is symmetric, it is diagonalizable by an orthogonal matrix, i.e. there exists $P \in M_{dd}$ with $P^T P = I = PP^T$ such that $P^T (A^T A) P = D$, where $D$ is a diagonal matrix. If we set $S = APD^{-1/2}$, we have

$$
S^T S = (APD^{-1/2})^T(APD^{-1/2}) = D^{-1/2}P^T A^T APD^{-1/2} = D^{-1/2}DD^{-1/2} = I.
$$

Hence, $S$ is sphered data, since the variance in every direction equals one. Recall in Section 6.3 that $AP$ is the data transformed so that the its coordinates are in terms of the data's principal components. Therefore, when we multiply $AP$ by $D^{-1/2}$ we are dividing each coordinate by the standard deviation of that coordinate.

**Example 6.6** Consider again the four data points $(0, 1), (0, -1), (1, 2), (3, 2)$ from Example 6.1. In that example we subtracted the mean of the data from each point and inserted them in the rows of a matrix

$$
B = \begin{bmatrix} -1 & 0 \\ -1 & -2 \\ 0 & 1 \\ 2 & 1 \end{bmatrix}.
$$

In Example 6.3. we computed

$$
P = \begin{bmatrix} 1/\sqrt{2} & -1/\sqrt{2} \\ 1/\sqrt{2} & 1/\sqrt{2} \end{bmatrix} \quad \text{and} \quad D = \begin{bmatrix} 10 & 0 \\ 0 & 2 \end{bmatrix}.
$$

Therefore, the sphered data will be

$$
S = BPD^{-1/2} = \begin{bmatrix} -1 & 0 \\ -1 & -2 \\ 0 & 1 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1/\sqrt{2} & -1/\sqrt{2} \\ 1/\sqrt{2} & 1/\sqrt{2} \end{bmatrix} \begin{bmatrix} 10 & 0 \\ 0 & 2 \end{bmatrix}^{-1/2} = \begin{bmatrix} -\sqrt{5}/10 & 1/2 \\ -3\sqrt{5}/10 & -1/2 \\ \sqrt{5}/10 & 1/2 \\ 3\sqrt{5}/10 & -1/2 \end{bmatrix}.
$$

One can easily check that $S^T S = I$.

**Example 6.7** Let's return to the data with mean $\vec{0}$ explored in Example 6.4. If $A$ is a matrix whose rows consist of the points in the data, we computed for the scatter matrix $A^T A$ that (approximately)

$$
P = \begin{bmatrix} 0.0004 & -0.9596 & -0.2815 \\ 0.0004 & 0.2815 & -0.9596 \\ 1.0000 & 0.0003 & 0.0005 \end{bmatrix} \quad \text{and} \quad D = \begin{bmatrix} 0.03 & 0 & 0 \\ 0 & 2086.18 & 0 \\ 0 & 0 & 3093.84 \end{bmatrix}.
$$

One can again check that $S^T S \approx I$. In Figure 6.12, we plot the original data versus the sphered data. We set the axes to have the same aspect ratio. As you can see the original data is very flat in the z direction, however after sphering we removed the flatness of the data.

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_369_0.png)

Figure 6.12 On the left is the original data while on the right is the resulting sphered data.

## EXERCISES

- 1. Consider the following two dimensional data:

  { (0,0), (0,1), (1,1), (1,2), (2,3) }.

  As was done in Example 6.6, sphere this data.

- 2. Consider the following three dimensional data:

  { (0,0,0), (0,1,1), (1,1,1), (1,2,1), (1,2,3) }.

  As was done in Example 6.6, sphere this data.

- 3. Prove that for sphered data, Mahalanobis distance and Euclidean distance coincide.

## 6.7 FISHER LINEAR DISCRIMINANT FUNCTION

The Fisher LDF is one example of a linear discriminant function and has a very intuitive definition which we explain now. Consider two different classes of objects C1 and C2 each of which is represented by a data set of features. As a first step we shall project all the data in both classes onto a line thus creating univariate data P1 and P2. Figure 6.13 illustrates two classes with two possible lines (above) and their corresponding projections (below).

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_370_0.png)

Figure 6.13 Two classes projected onto two different lines.

Notice that in the figure on the top left the line of projection better separates the projected data into two separate distributions as opposed to the projection on the right. Our goal is to find the line of projection that “best” separates the two classes of projected data. Once we find the “best” separation, a line perpendicular to that line of projection will be our Fisher LDF. All this will become clear in Example 6.8. Let \(\vec{a}\) be a unit vector parallel to the line on which we project the data and \(\vec{\mu}_i\) be the mean of class \(C_i\) for \(i = 1, 2\) and \(\mu_i\) be the mean of projection \(P_i\) for \(i = 1, 2\). The projection \(x\) of any vector \(\vec{x}\) onto a line parallel to \(\vec{a}\) is defined by

\(x = comp_{\vec{a}}\vec{x} = \frac{\vec{a} \cdot \vec{x}}{|\vec{a}|} = \vec{a} \cdot \vec{x} = \vec{a}^T \vec{x}\).

We now define two measures on the two classes. Recall, our goal is the find the line which “best” separates the two classes \(C_1\) and \(C_2\).

- (1.) **Scatter between two classes:** This will simply be the Euclidean distance between the two projected means, i.e.

\(|\mu_1 - \mu_2| = |\vec{a}^T \vec{\mu}_1 - \vec{a}^T \vec{\mu}_2| = |\vec{a}^T (\vec{\mu}_1 - \vec{\mu}_2)|\)

A line which “best” separates the classes should maximize this measure, or equivalently maximize
