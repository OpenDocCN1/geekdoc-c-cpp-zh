when using quasi-random methods.35 Furthermore, in cases of nearly continuous monitoring (e.g. of barriers or lookbacks), the corresponding continuously monitored options give a very close approximation of the correct price. The formulae presented in Section 4.3.5 express these options as combinations of building blocks, which are M-Binaries with a very low exercise dimension (e.g. 1 or 2). From our perspective, the main advantage of the Skipper/Buchen formula is that it allows us to adopt an “implement once” approach, i.e. the pricing formula is implemented once and a very large class of exotic options can be priced simply by specifying their payoffs.

This “implement once” strategy also applies to hedge sensitivities (the “Greeks”). If Vt denotes the price of the M-Binary at time t, we are primarily interested in the first and second derivatives of Vt with respect to the underlying asset(s) (the option delta and gamma) and the first derivative with respect to volatility (the option vega).36

In order to perform the required differentiation, we express the cumulative distribution function of the multivariate normal in (4.52) as the multiple integral

```
\int_{-\infty}^{a_1} \cdots \int_{-\infty}^{a_n} (2\pi)^{-\frac{1}{2}p} \det_p(\rho SCS)^{-\frac{1}{2}} \exp \left\{ -\frac{1}{2} z^\top (SCS)^+ z \right\} dz \quad (4.118)
```

where z is an m-dimensional vector. This representation of the multivariate normal density from van Pelt–ten Kleij (2004) allows for a singular covariance matrix SCS, in which case (SCS)+ is the Moore/Penrose inverse37 of SCS. p is the rank of the covariance matrix and detpSCS is the product of the p positive eigenvalues. When p = m, (4.118) coincides with the representation of the multivariate normal typically found in the literature.38

To facilitate implementation, represent Vt as PtIt, where It is given by (4.118) and

```
P_t = \beta \prod_{j=1}^n (X_{(j|t)}(t))^{\alpha_j}
```

For the option delta, we have

```
\frac{\partial V_t}{\partial X_t(t)} = P_t \frac{\partial I_t}{\partial X_t(t)} + I_t \frac{\partial P_t}{\partial X_t(t)} \quad (4.119)
```

The two partial derivatives are implemented in the private member functions

35 For a further discussion of this issue, see Chapter 7. 36 Other sensitivities, with respect time, interest rate and strike, can be similarly calculated, but are of less practical significance. Time and strike are simply features of the option contract, while any uncertainty in interest rates is typically dominated by the volatility of the underlying asset — when this is not the case, stochastic interest rates can be explicitly modelled; see Chapter 8. 37 In our context, where SCS is a positive semidefinite matrix, the Moore/Penrose inverse A+ of a matrix A is the unique value decomposition (SVD). If the SVD of SCS is UAU^T, where A is the diagonal matrix of eigenvalues of SCS, then (SCS)+ = UA+U^T, with A+ a diagonal matrix with (A+)^ii = (Aii)^-1. 38 See e.g. Kotz, Balakrishnan and Johnson (2000).