
```
class MBinary {
public:
MBinary(
    /// Vector of pointers to underlying assets.
    const std::vector<const BlackScholesAsset&> xUnderlying,
    /// (Deterministic) term structure of interest rates.
    const TermStructure& xts,
    /// Time line collecting all event dates.
    const Array<double,1>& xtimeline,
    /// A 2 x N matrix of indices, where each column represents
    /// the indices of an (asset,time) combination affecting
    /// the payoff.
    const Array<int,2>& xindex,
    /// Payoff powers.
    const Array<double,1>& xalpha,
    /// Exercise indicators.
    const Array<int,2>& xS,
    /// Exercise condition matrix.
    const Array<double,2>& xA,
    /// Strike vector.
    const Array<double,1>& xa
);
/* ... */
};
```

Listing 4.1: Declaration of the MBinary constructor.

functions. However, these will be discussed in the relevant context in Chapters 7 and 8.

### 4.4.2 Prices and hedge sensitivities of options with discrete event dates

Consider any one of the options with discrete event dates described in Section 4.3, for example the barrier options in Table 4.2 — taken together with a set of event dates \(T_k\) and an underlying BlackScholesAsset, the entries in this table completely characterise the option. Thus, in general, the constructor of the class `MBinary` requires the inputs in Listing 4.1, with the vectors `a` (input `xa`), \(\alpha\) (input `xalpha`) and matrices `S` (input `xS`), `A` (input `xA`) defined as in (4.51), and where the \(2 \times n\) matrix of indices represents the index mappings \(\tilde{i}(i)\) and \(\tilde{k}(k)\) (recall that \(n\) is the `payoff` dimension of the payoff representation). Thus for a barrier option on a single underlying asset with 4 monitoring dates, where \(\tilde{i}(i) = 1\) and \(\tilde{k}(k) = k\), we have (note the shift of the asset indices because C++ indexing starts from zero):

```
xindex = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 2 & 3 & 4 \end{pmatrix} (4.116)
```

| 1 | 4.475086394 |
|---|---|
| 2 | 0.494481802 |
| 3 | 0.176394120 |
| 4 | 0.089075387 |
| 5 | 0.053365158 |
| 6 | 0.035431662 |
| 7 | 0.025206325 |
| 8 | 0.018846073 |

Table 4.9 The first eight eigenvalues of the covariance matrix for observations of an underlying asset at 52 weekly event dates over a year. The volatility of the underlying asset is constant at 42% per annum.

For an M-Binary paying the maximum of two assets, where \(\tilde{i}(i) = i\) and \(\tilde{k}(k) = 1\), we have

```
xindex = \left( \begin{array}{ c c }
0 & 1 \\
1 & 1
\end{array} \right)
```

With these inputs, we are then in a position to initialise the variables \(\beta\), \(h\) and \(C\) as defined in Section 4.3.1. This is done in `MBinary::initialise()`.

To price the option via (4.52), one calls the member function `price()`. Here, the only remaining task is to evaluate the cumulative distribution function of the multivariate normal distribution. This task is delegated to an instance of the class `MultivariateNormal`, introduced in Section 2.2.3.

For some types of payoffs, for example barrier or lookback options with a large number of event dates, one might question the usefulness of the Skipper/Buchen approach: If the best way to evaluate a very high-dimensional normal distribution is by Monte Carlo methods, might it not be better to implement the option price directly by Monte Carlo simulation, as will be done in Chapter 7? One might say that if the multivariate cumulative distribution function is evaluated by Monte Carlo simulation, the two approaches are essentially equivalent.34 However, especially when there is a large number of event dates, the covariance matrix numerically will not have a full rank, in the sense that not all eigenvalues will be sufficiently different from zero to matter in the calculation. As an example, Table 4.9 gives the first eight eigenvalues of the covariance matrix for a set of 52 weekly event dates over a year. Only the leading eigenvalues are large enough to be relevant, significantly reducing the computational effort — in this example, the first eigenvalue covers more than 80% of the variability, the first two cover about 90%, the first five more than 95%, and the first eight about 97.5%. This is particularly important

34 Formulas such as (4.52) are still commonly considered “closed form” even though the evaluation of a high-dimensional normal cumulative distribution function is everything but, which goes to show that the distinction between “closed form” and numerical solutions is more semantic than practical.

when using quasi-random methods.35 Furthermore, in cases of nearly continuous monitoring (e.g. of barriers or lookbacks), the corresponding continuously monitored options give a very close approximation of the correct price. The formulae presented in Section 4.3.5 express these options as combinations of building blocks, which are M-Binaries with a very low exercise dimension (e.g. 1 or 2). From our perspective, the main advantage of the Skipper/Buchen formula is that it allows us to adopt an “implement once” approach, i.e. the pricing formula is implemented once and a very large class of exotic options can be priced simply by specifying their payoffs.

This “implement once” strategy also applies to hedge sensitivities (the “Greeks”). If V_t denotes the price of the M-Binary at time t, we are primarily interested in the first and second derivatives of V_t with respect to the underlying asset(s) (the option delta and gamma) and the first derivative with respect to volatility (the option vega).36

In order to perform the required differentiation, we express the cumulative distribution function of the multivariate normal in (4.52) as the multiple integral

```
\int_{-\infty}^{a_1} \cdots \int_{-\infty}^{a_n} (2\pi)^{-\frac{1}{2}p} \det_p(\rho SCS)^{-\frac{1}{2}} \exp \left\{ -\frac{1}{2} z^\top (SCS)^+ z \right\} dz \quad (4.118)
```

where z is an m-dimensional vector. This representation of the multivariate normal density from van Pelt–ten Kleij (2004) allows for a singular covariance matrix SCS, in which case (SCS)^+ is the Moore/Penrose inverse37 of SCS. p is the rank of the covariance matrix and det_p SCS is the product of the p positive eigenvalues. When p = m, (4.118) coincides with the representation of the multivariate normal typically found in the literature.38

To facilitate implementation, represent V_t as P_t I_t, where I_t is given by (4.118) and

```
P_t = \beta \prod_{j=1}^n (X_{(j|t)}(t))^{\alpha_j}
```

For the option delta, we have

```
\frac{\partial V_t}{\partial X_t(t)} = P_t \frac{\partial I_t}{\partial X_t(t)} + I_t \frac{\partial P_t}{\partial X_t(t)} \quad (4.119)
```

The two partial derivatives are implemented in the private member functions dPX(int i) and dIX(int i). For the former,

```
\frac{\partial P_t}{\partial X_t(i)} = \tilde{\alpha}_i \frac{P_t}{X_t(i)} \quad (4.120)
```

where \(\tilde{\alpha}_i\) is the sum of \(\alpha_j\) for all \(\bar{t}(j) = i\). To implement dIX(int i), note that this can be written as

```
\frac{\partial I_t}{\partial X_t(i)} = \sum_{j=1}^m \frac{\partial h_j}{\partial X_t(i)} \int_{-\infty}^{h_1} \dots \int_{-\infty}^{h_{m-(i)}} (2\pi)^{-\frac{1}{2}p} (\det p_j \hat{C}^{(j)})^{-\frac{1}{2}} \exp \left\{ -\frac{1}{2} (\underline{z}^{(j)})^T (\hat{C}^{(j)})^+ \underline{z}^{(j)} \right\} d\underline{z}^{(j)} \quad (4.121)
```

To arrive at the "hat" parameters, reduce the dimension of the multidimensional integral (4.118) by one by "freezing" \(z_j = h_j\) since we are applying chain rule and taking the derivative with respect to \(h_j\), which is the upper bound of integration on one of the integrals): Simplifying notation by defining

```
\hat{C} = SCS \quad \text{and} \quad \eta = (2\pi)^{-\frac{1}{2}p} \det(p_t S C S)^{-\frac{1}{2}}
```

the density becomes

```
\eta \exp \left\{ -\frac{1}{2} \sum_{l=1}^m \sum_{k=1}^m z_l \hat{C}_{lk}^{+-} z_k \right\}
```

and after setting \(z_j = h_j\),

```
\eta \exp \left\{ -\frac{1}{2} \sum_{\substack{l \neq j \\ k \neq j}} z_l \hat{C}_{lk}^{+-} z_k - \frac{1}{2} \sum_{l \neq j} h_j \hat{C}_{jl}^{+-} z_l - \frac{1}{2} h_j^2 \hat{C}_{jj}^{+-} \right\} \quad (4.122)
```

Note that 39 for any valid covariance matrix \(H\) and \(n\)-vectors \(\mu\) and \(y

```
\exp \left\{ -\frac{1}{2} (y - H\mu)^T H^+ (y - H\mu) \right\} = \exp \left\{ \mu^T \underline{y} - \frac{1}{2} \mu^T H \mu \right\} \exp \left\{ -\frac{1}{2} \underline{y}^T H^+ \underline{y} \right\} \quad (4.123)
```

Now define a new \((n-1) \times (m-1)\) matrix \(\hat{C}^{(j)}\) by setting

```
(\hat{C}^{(j)})_{kl}^+ = \hat{C}_{lk}^{+-} \text{ for } l, k \neq j \quad (4.124)
```

and dropping the \(j\)-th row and column, \(\hat{C}^{(j)}\) is then calculated by

```
\hat{C}^{(j)} = \left( (\hat{C}^{(j)})^+ \right)^+
```

35 For a further discussion of this issue, see Chapter 7. 36 Other sensitivities, with respect to time, interest rate and strike, can be similarly calculated, but are of less practical significance. Time and strike are simply features of the option contract, while any uncertainty in interest rates is typically dominated by the volatility of the underlying asset — when this is not the case, stochastic interest rates can be explicitly modelled; see Chapter 8. 37 In our context, where SCS is a positive semidefinite matrix, the Moore/Penrose inverse A^+ of a matrix A is the singular value decomposition (SVD). If the SVD of SCS is UAU^T, where A is the diagonal matrix of eigenvalues of SCS, then (SCS)^+ = UA^+U^T, with A^+ a diagonal matrix with (A^+)^{ii} = (A_{ii})^{-1}. 38 See e.g. Kotz, Balakrishnan and Johnson (2000).
