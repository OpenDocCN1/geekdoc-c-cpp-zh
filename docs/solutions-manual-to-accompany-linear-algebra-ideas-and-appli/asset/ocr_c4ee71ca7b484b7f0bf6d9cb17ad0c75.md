The coefficients \( f, l_{0,0} \) and \( h(f)_{j,k} \) could be computed by, say, numerical integration, although techniques similar to those described in Exercise 6.66 would be better. Then, for a sufficiently large value of \( m \), we send only the coefficients of \( G(m) \) from which the remote computer can compute \( G(m) \) and use it to produce a facsimile of Figure 6.16.

# EXERCISES

+   6.61 Find \( h(f)_{j,k} \) where \( f(x) = x^2 \).

+   6.62 Find \( h(g)_{j,k} \) and \( h(g)_0 \) for the function \( g \in \mathcal{F}([0, 1)) \) defined below. State the values of \( j \) and \( k \) for which the formula is meaningful.

```
\( g(x) = x^2, 0 \le x < 1 \)
```

+   6.63 Prove formula (6.44) on page 345.

+   6.64 Prove formula (6.47) on page 346.

+   6.65 Let \( f(x) \in \mathcal{F}([0, 1)) \) and \( g(x) = f(2^{k_0}x) \) where \( k_0 \in \mathbb{Z} \). Then \( g(x) \in \mathcal{F}([0, 2^{-k_0})) \). Prove that for \( 0 \le j < 2^{-k_0} \)

```
\( h(g)_{j,k} = 2^{-\frac{k_0}{2}} h(f)_{j,k+k_0} \h(g)_0 = 2^{-\frac{k_0}{2}} h(f)_0 \)
```

[Hint: Make a change of variables in (6.50) on page 347.]

+   6.66 For \( f \in \mathcal{F}([0, 1)) \) and integers \( j, k \) where \( k \ge 0 \) and \( 0 \le j < 2^k \) let

```
\( c(f)_{j,k} = 2^{k/2} \int_{2^{-j}}^{2^{-k}(j+1)} f(x) dx \)
```

Let \( C(f)_k \) and \( H(f)_k \) be the \( 1 \times 2^k \) matrices defined by respectively

```
\( C(f)_k = [c(f)_{0,k}, \dots, c(f)_{2^k-1,k}]^t \h(f)_k = [h(f)_{0,k}, \dots, h(f)_{2^k-1,k}]^t \)
```

+   (a) Show that

```
\( C(f)_k = S_{2k}(C(f)_{k+1}) \)
```