dPX(int i) and dIX(int i). For the former,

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

Note that$^{39}$ for any valid covariance matrix \(H\) and \(n\)-vectors \(\mu\) and \(y\)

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