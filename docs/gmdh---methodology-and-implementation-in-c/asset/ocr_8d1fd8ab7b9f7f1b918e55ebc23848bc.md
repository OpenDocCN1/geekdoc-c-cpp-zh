# 5.2 Polynomial Harmonic Approximation

The approximation problem can be formulated as follows. Given a data series \( D = \{(x_i, y_i)\}_{i=1}^N \) of vectors \( x_i \) from real data \( x_i \in R \) and corresponding values, \( y_i \in R \), the goal is to find the best function model \( y = f(x), f \in L_2 [y] \), which on average converges to the true unknown mapping \( \hat{f}(x) \). Time series models are often described by high-order multi-variate polynomials which belong to the class of discrete Volterra models [6]:

\( F(x, t) = a_0 + \sum_i a_i \varphi_i(x, t) + \sum_i \sum_j a_{ij} \varphi_{ij}(x, t) + \sum_i \sum_j \sum_k a_{ijk} \varphi_{ijk}(x, t) + \dots \) (5.1)

where: \( a_i \) are term coefficients (weights), \( \mathbf{x} \) is an input vector \( x = (x_{t-d}, x_{t-d-1}, \dots, x_{t-1}) \), \( d \) is the input dimension and \( \varphi(x, t), \varphi_{ij}(x, t), \varphi_{ijk}(x, t), \dots \) are functions of first, second, third, etc., order (degree). It is assumed that the observations of \( x_{t-d}, \dots, x_{t-1} \) are recorded at discrete time intervals \( t = 1, 2, \dots, N \) with \( \Delta t = 1 \).

The Weierstrass theorem shows that these polynomials are a universal format for non-linear function modeling as they can approximate any continuous function on a compact set to an arbitrary precision, in an average-squared residual (ASR) sense, if, there is a sufficient number of terms. In practice, the polynomials are truncated by design decisions so that they contain a finite number of terms.

# 5.2.1 Polynomial, harmonic and hybrid terms

There are different approaches to the selection of simple functions \( \varphi_i(x, t), \varphi_{ij}(x, t), \varphi_{ijk}(x, t), \dots \) that build the polynomial models \( F(x, t) \). Most neural network approaches use polynomial terms \( P_i(x, t) \equiv \varphi_i(x, t) \) defined as first-order univariate functions of the input variables:

\( \varphi_i(x, t) \equiv P_i(x, t) = x_{t-i} \) (5.2)

where: \( x_{t-i} \) is the variable values \( i \) time units behind \( t, i \le d \).

When real-world time series data featuring oscillating characteristics are provided, one should consider the power series terms as well as trigonometric terms [7, 8]. The trigonometric terms, also called harmonic terms \( H_i(t) \), can be written as cosine waves in the following way:

\( \varphi_i(x, t) \equiv H_i(x, t) = C_i \cos(w_i t - \varphi_i) \) (5.3)

where: \( i \) is the harmonic number \( 1 \le i \le h \), \( C_i \) is the real-value harmonic amplitude, \( w_i \) is the harmonic frequency \( 0 < w_i < \pi \), such that \( w_k \neq w_j \)