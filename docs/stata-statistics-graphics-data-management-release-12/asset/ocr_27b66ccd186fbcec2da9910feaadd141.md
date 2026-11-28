# F

```
f = Fden(n1, n2, Fstat)
p = F(n1, n2, Fstat)
q = Ftail(n1, n2, Fstat)
Fstat = invF(n1, n2, p)
Fstat = invFtail(n1, n2, q)
```

# Gamma

```
f = gammaden(a, b, g, x)
p = gammap(a, x)
q = gammaptail(a, x)
x = invgammap(a, p)
x = invgammatail(a, q)
dg/da = dgammapda(a, x)
dg/dx = gammadpdax(a, x)
d2g/da2 = dgammapdada(a, x)
d2g/dadx = dgammapdadx(a, x)
d2g/dx2 = dgammadpdx(a, x)
```

# Hypergeometric

```
pk = hypergeometricp(N, K, n, k)
p = hypergeometric(N, K, n, k)
```

# Negative binomial

```
pk = nbinomialp(n, k, p)
p = nbinomial(n, k, p)
q = nbinomialtail(n, k, p)
p = invnbinomial(n, k, p)
pi = invnbinomialtail(n, k, q)
```

# Noncentral Beta

```
f = nbetaden(a, b, L, x)
p = nbeta(a, b, L, x)
x = invnbeta(a, b, L, p)
```

# Noncentral chi-squared

```
p = nchi2(n, L, x)
x = invnchi2(n, L, p)
L = npnchi2(n, x, p)
```