approximated solution to the problem [2.2] in the form of a trigonometric polynomial \(u^{(N)}(x) = \sum_{j=1}^N u_j \sin(j\pi x)\). The numerical unknown \(\mathbb{U}^{(N)} = (u_1^{(N)}, ..., u_N^{(N)}) \in \mathbb{R}^N\) is obtained as a solution to the linear system

```
\begin{cases} \mathbb{A}^{(N)} \mathbb{U}^{(N)} = \mathbb{S}^{(N)}, \\ \mathbb{A}_{j\ell}^{(N)} = 2\pi^2 j\ell \int_0^1 k(x) \cos(\pi j x) \cos(\pi \ell x) \, \mathrm{d}x, \quad j, \ell \in \{1, ..., N\}, \\ \mathbb{S}_j^{(N)} = 2 \int_0^1 \sin(\pi j x) f(x) \, \mathrm{d}x, \quad j \in \{1, ..., N\}. \end{cases} [2.32]
```

![](bbox=[0.22, 0.33, 0.76, 0.62])

Figure 2.20. Example 1: error curve in \(L^\infty\) norm for the FE-\(\mathbb{P}_3\) method on a uniform grid (log-log scale, line with slope 3). For the color version of this figure, see www.ite.co.uk/goudon/mathmodel.zip

The matrix \(\mathbb{A}^{(N)}\) is symmetric. We verify that it is positive definite because for any vector \(\xi \in \mathbb{R}^N \setminus \{0\}\), we have

```
\begin{aligned} \mathbb{A}^{(N)}\xi \cdot \xi &= \sum_{j,\ell=1}^N 2\pi^2 j\ell \int_0^1 k(x) \cos(\pi j x) \cos(\pi \ell x) \xi_j \xi_\ell \, \mathrm{d}x \\ &= 2\pi^2 \int_0^1 k(x) \left( \sum_{j=1}^N j \cos(\pi j x) \xi_j \right)^2 \, \mathrm{d}x > 0, \end{aligned}
```