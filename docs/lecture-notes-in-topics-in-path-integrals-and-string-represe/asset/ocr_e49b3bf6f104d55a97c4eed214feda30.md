The Green's function \( K(x, y, \zeta) \) has the asymptotic expansion

```
\(\lim_{\zeta \to 0^+} K(x, y; \zeta) \sim K_0(x, y; \zeta) \left( \sum_{n=0}^{\infty} \zeta^n H_n(x, y) \right), \quad \text{(C-4)}\)
```

where \( K(x, y, \zeta) \) is the evolution kernel for the \( n \)-dimensional Laplacian \( (-\partial^2) \). By substituting Eq. (C-4) into Eq. (C-3) and taking the coinciding limit \( x \to y \), we obtain the following recurrence relation for the coefficients \( H_n(x, x) \):

```
\(\sum_{n=0}^{\infty} \frac{1}{n!} \zeta^n H_{n+1}(x, x) = - \left( \sum_{n=0}^{\infty} \frac{\zeta^n}{n!} (-\partial_x^2) H_n(x, x) \right.\)
\(\left. + a_\mu(x) \sum_{n=0}^{\infty} \frac{\zeta^n}{n!} \partial_\mu H_n(x, x) \right.\)
\(\left. + V(x) \sum_{n=0}^{\infty} \frac{\zeta^n}{n!} H_n(x, x) \right). \quad \text{(C-5)}\)
```

For \( D=4 \), Eq. (C-5) yields the coefficients

```
\( H_0(x, x) = \mathbf{1}_{4 \times 4}, \)
\( H_1(x, x) = -V(x), \)
\( H_2(x, x) = 2[-\partial_x^2 V(x) + a_\mu(x) \partial_\mu V(x) + V^2(x)]. \quad \text{(C-6)}\)
```

Now substituting the value \( a_\mu(x) = [-\zeta \partial_\mu \phi(x)] \mathbf{1}_{4 \times 4} \) and \( V(x) = [(-\zeta \partial_x^2 + \partial_x \phi)^2] \mathbf{1}_{4 \times 4} \) into Eq. (C-6) we obtain the result Eqs. (B-14) and (B-15) quoted in the main text.

# 6.9 References

+   [1] K. Fujikawa, Phys. Rev. **D 21**, 2848 (1980); R. Roskies and F. Schaposnik, *ibid.* **23**, 518 (1981).
+   [2] L. Botelho, Phys. Rev. **D 31**, 1503 (1985); A. Das and C.R. Hagen, *ibid.* **32**, 2024 (1985).
+   [3] L. Botelho, Phys. Rev. **D 33**, 1195 (1986).
+   [4] O. Alvarez, Nucl. Phys. **B 238**, 61 (1984).
+   [5] V. Romanov and A. Schwarz, Teor. Mat. Fiz. **41**, 190 (1979).
+   [6] K. Osterwalder and R. Schrader, Helv. Phys. Acta **46**, 277 (1973).
+   [7] P.B. Gilkey, in *Proceedings of Symposium on Pure Mathematics*, Stanford, California, 1973, edited by S.S. Chern and R. Osserman (American Mathematical Society, Providence, RI, 1975), Vol. 127, Pt. II, p. 265.