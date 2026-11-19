# EXERCISES

+   1. Redo Exercise 1 in Section 7.1 using the Eigenvalue Criterion, namely

+   a. \( A = \begin{bmatrix} 2 & 4 & 0 \\ 4 & 1 & 0 \\ 0 & 0 & -6 \end{bmatrix} \)

+   b. \( B = \begin{bmatrix} -1 & 1 & 1 \\ 1 & -2 & 0 \\ 1 & 0 & -3 \end{bmatrix} \)

+   c. \( C = \begin{bmatrix} 2 & 0 & 2 \\ 0 & 2 & -1 \\ 2 & -1 & 4 \end{bmatrix} \)

+   d. \( D = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 1 \end{bmatrix} \)

+   e. \( E = \begin{bmatrix} -2 & 1 & 1 \\ 1 & -1 & 1 \\ 1 & 1 & -5 \end{bmatrix} \)

+   2. Prove for any real number \( a \) the following matrix is positive semi-definite:

+   \( A = \begin{bmatrix} a^4 & a^3 & a^2 \\ a^3 & a^2 & a \\ a^2 & a & 1 \end{bmatrix} \)

Note: Principal Minor Criterion does not work here.

+   3. Prove Theorem 7.2.e.

# 7.4 APPLICATION: UNCONSTRAINED NON-LINEAR OPTIMIZATION

In this section, we apply what we have gone over thus far in the chapter in order to analyze critical points of a multivariate function and decide whether or not they are extrema. This material falls under the topic of unconstrained nonlinear optimization. Some of this material would be covered in a multivariable calculus course, however not to the extent to which we do it. In reality multivariable calculus only covers functions of two variables when it comes to unconstrained nonlinear optimization. This section will generalize the method shown in multivariable calculus to any number of variables. First, we need to introduce some definitions and terminology.

Definition 7.4 A multi-variable real-valued function \( f : \mathbb{R}^n \rightarrow \mathbb{R} \) has as input an n-tuple \( x = (x_1, x_2, \dots, x_n) \in \mathbb{R}^n \) and as output a real number \( f(x) = f(x_1, x_2, \dots, x_n) \).