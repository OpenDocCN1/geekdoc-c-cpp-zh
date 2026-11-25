gives the Moore/Penrose inverse of $A$. This generalised matrix inverse coincides with the classical matrix inverse when the latter exists, i.e. when $A$ is square and has full rank. The function

```
void MoorePenroseInverse(const Array<double,2>& A,
                         Array<double,2>& inverseA,
                         double eps = 1e-6);
```

calculates the Moore/Penrose inverse, where the parameter eps means that all elements of $\Sigma$ less than eps are considered to be numerically zero.

The eigenvalues and eigenvectors of a symmetric matrix $A$ are calculated by the function

```
void SymmetricEigenvalueProblem(const Array<double,2>& A,
                                Array<double,1>& eigval,
                                Array<double,2>& eigvec,
                                double eps = 1e-12);
```

The output Array<double,1>& eigval contains the non-zero eigenvalues of $A$ and the corresponding columns of eigvec contain the corresponding eigenvectors. The parameter eps sets the magnitude threshold below which an eigenvalue is considered to be numerically zero.

For a full list of interface functions to CLAPACK routines, see Interface-CLAPACK.hpp and its accompanying documentation. Interface functions are only provided for those CLAPACK functions, which are required by the quantitative finance algorithms discussed in this book. However, an experienced C++ programmer could easily adapt existing interface functions in order to access further CLAPACK functionality.

# 2.4 Numerical integration

Prices of derivative financial instruments can typically be represented as expectations, which in turn can typically be represented as (possibly multidimensional) integrals. The literature on numerical integration is vast and it is beyond the scope of this book to even attempt to present an overview. However, two methods are used in the implementation of quantitative finance models in this book, namely Gaussian quadrature for one-dimensional integrals and, for multidimensional integrals, cubature of vector-valued integrands over hypercubes. Gaussian quadrature is discussed below, while for cubature we restrict ourselves to interfacing with the C-code written by Steven G. Johnson.22 The key application of the latter in the quantitative finance context is to evaluate the cumulative distribution function of the multivariate normal distribution.

# 2.4.1 Gaussian quadrature

The idea behind Gaussian quadrature is to approximate an integral by a weighted sum of the integrand evaluated at a chosen set of points (abscissas).