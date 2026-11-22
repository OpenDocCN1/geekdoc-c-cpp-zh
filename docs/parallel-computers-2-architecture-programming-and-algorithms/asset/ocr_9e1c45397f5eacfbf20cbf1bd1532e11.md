Thus a modest error reduction of \(10^{-3}\) on a typical \(128 \times 128\) mesh would require about 24000 iterations. Such slow convergence makes the Jacobi method useless for practical computation, even though it is highly suitable for implementation on parallel computers.

The most commonly used iterative method on serial computers is the method of successive over-relaxation by points or sor. In this method a weighted average of the 'old' and starred values is used as the 'new' value according to

\(\phi_{p,q}^{n*} = \omega \phi_{p,q}^* + (1 - \omega) \phi_{p,q}^{\text{old}} \quad (5.122a)\)

where \(\omega\) is a constant relaxation factor, normally in the range \(1 \leqslant \omega \leqslant 2\), that is chosen to improve the rate of convergence. For the model problem, it may be shown that the best rate of convergence is obtained with:

\(\omega = \omega_b = \frac{2}{1 + (1 - \rho^2)^{1/2}} \quad (5.122b)\)

when \(\lambda = \omega_b - 1\) and where \(\rho\) is the convergence factor of the corresponding Jacobi iteration. Hence \(\rho = \cos(\pi/n)\) for the model problem. Normally the mesh points are processed sequentially point-by-point and line-by-line, as in reading the words of a book or typing a page of text. The improved convergence relies on the fact that new values replace old values as soon as they are computed; hence the values on the right-hand side of equation (5.120), that are used to calculate \(\phi^*\), are a mixture of old and new values, and equation (5.120) cannot be computed for all points in parallel as it can in the Jacobi method. It would appear therefore that the sor method, although it has superior convergence properties, is essentially a sequential method and unsuitable for implementation on parallel computers. However, Hunt (1979) has shown how the principle of macroscopic pipelining can be used to implement sor with a maximum parallelism of \(n^2/2\).

Fortunately the improved convergence of the sor method can be obtained for other patterns of sweeping the mesh points. One of the best procedures is odd/even ordering with Chebyshev acceleration. In this method the mesh points are divided into two groups according to whether \(p + q\) is odd or even. This is shown in figure 5.23(a), where the even points are shown as circles and the odd points as crosses. The method proceeds in half iterations, during each of which only half the points are adjusted (alternately the odd and even set of points) according to equations (5.120) and (5.122). In addition the value of \(\omega\) changes at each half iteration according to:

\(\omega^{(0)} = 1\)
\(\omega^{(1/2)} = 1 / (1 - \frac{1}{2}\rho^2) \quad (5.123a)\)