# Box 10.2 Matrix Norms

As developed in this section, Euclidean norms can be employed to quantify the size of a vector,
$$||X||_e = \sqrt{\sum_{i=1}^n x_i^2}$$
or matrix,
$$||A||_e = \sqrt{\sum_{i=1}^n \sum_{j=1}^n a_{ij}^2}$$

For vectors, there are alternatives called p norms that can be represented generally by
$$||X||_p = \left( \sum_{i=1}^n |x_i|^p \right)^{1/p}$$

We can also see that the Euclidean norm and the 2 norm, $||X||_2$, are identical for vectors. Other important examples are
$$||X||_1 = \sum_{i=1}^n |x_i|$$

which represents the norm as the sum of the absolute values of the elements. Another is the maximum-magnitude or uniform-vector norm.
$$||X||_\infty = \max_{1 \le i \le n} |x_i|$$

which defines the norm as the element with the largest absolute value. Using a similar approach, norms can be developed for matrices. For example,
$$||A|| = \max_{1 \le j \le n} \sum_{i=1}^n |a_{ij}|$$

That is, a summation of the absolute values of the coefficients is performed for each column, and the largest of these summations is taken as the norm. This is called the column-sum norm. A similar determination can be made for the rows, resulting in a uniform-matrix or row-sum norm,
$$||A||_\infty = \max_{1 \le i \le m} \sum_{j=1}^n |a_{ij}|$$

It should be noted that, in contrast to vectors, the 2 norm and the Euclidean norm for a matrix are not the same. Whereas the Euclidean norm $||A||_e$ can be easily determined by Eq. (10.24), the matrix 2 norm $||A||_2$ is calculated as
$$||A||_2 = (\mu_{\max})^{1/2}$$

where $\mu_{\max}$ is the largest eigenvalue of $[A]^T[A]$. In Chap. 27, we will learn more about eigenvalues. For the time being, the important point is that the $||A||_2$, or spectral, norm is the minimum norm and, therefore, provides the tightest measure of size (Ortega 1972).

![](bbox=[0.02, 0.65, 0.6, 0.95])