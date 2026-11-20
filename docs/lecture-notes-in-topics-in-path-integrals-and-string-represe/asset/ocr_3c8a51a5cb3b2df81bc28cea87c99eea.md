Field theories with the “Free kinetic operator” defined through the Minlos’s theorem on a finite volume region \(\Omega \subset R^4\)

```
\(\begin{aligned} \exp \left\{ -\frac{1}{2} \int_{R^4} d^4x \int_{R^4} d^4y \right. \\ \quad \times j(x) \left\{ \chi_\Omega(x) \left[ (-\Delta^2)^{-\alpha} + m_0^2 \right] \chi_\Omega(y) \right\} j(y) \\ = \int_{d_{\alpha, m_0}^{-1}} \mu(\varphi) \exp \left( i \int_{R^4} \varphi(x) j(x) d^4x \right) \}. \end{aligned}\) (7.30-a)
```

Here the Integral Kernel of the square \(D\)-dimensional Laplacean is given by (for \(\alpha > 1\))

```
\((-\Delta^2)^{-\alpha} = \frac{\Gamma(\frac{D}{2} - \alpha)}{\Gamma(2\alpha) 2^{2\alpha} \pi^{D/2}} (|x-y|^{[4\alpha - D]}).\) (7.30-b)
```

Finally, we call attention that into another publication we will address to the “differentiability” of the generating functional eq. (7.1) at \(\alpha \to 1\) as defined in the Bulk of this section. However it is straithforward to obtain such differentiability for sources \(j(x)\) coupled to field configurations interaction of the form \(\exp(-\delta \varphi^2(x))\varphi(x)\). Note that in this case, the \(N\)-point Taylor’s Coefficients of \(Z[j(x)]\) are explicitly given by

```
\(\begin{aligned} \frac{\delta^N Z[j(x)]}{\delta j(x_1) \cdots \delta j(x_N)} |_{j(x)=0} \\ = \int_{C(\Omega)} (d_{\xi^{-1}} \mu)(\varphi) \left( \prod_{\ell=1}^N (\exp(-\delta \varphi^2(x_\ell)) \varphi(x_\ell)) \right) \\ < \infty, \end{aligned}\) (7.31)
```

since the domain of the above functional integral for \(\alpha > 1\) is the space of measurable square integrable functions on \(\Omega\) (and for \(\delta > 0\))

```
\(\| e^{-\delta \varphi^2(x)} \varphi(x) \|_{L^2(R)} = (\max_{x \in R} [e^{-\delta \varphi^2 x}]) = C < \infty,\) (7.32)
```

leading to the finiteness of eq. (7.31) by the use of the Lebesgue dominated convergence theorem.

The limit of \(\delta \to 0\) on the momentums eq. (7.31) will appears elsewhere.

Finally we wish to point out that non trivial homological topology of the compact planar two-dimensional domain ([8]) in ours path integral can be easily taken into account by the \(\Omega\) set indicator function \(\chi_\Omega(\Omega)\) on eq. (7.30-a) of this section, specially on Fourier Space by means of the \(\Omega\)-domain Fourier form factor for \(\Omega\) with holes inside

```
\(\hat{I}_k(\Omega) = \left( \int_\Omega d^2\xi \exp(ik\xi) \right);\) (7.33)
```