
implementation on parallel computers. Simultaneous adjustment means that equation (5.120) can be evaluated at all mesh points in parallel with the maximum possible parallelism of \(n^2\). Typically \(n = 32\) to 256, so that the parallelism varies from about 1000 to about 64000. This leads to satisfactorily long vectors for efficient manipulation on pipelined computers. On the other hand for processor arrays such as the ICL DAP, the mesh can probably be chosen to fit the PE array exactly or be a simple multiple of it, thus allowing the computer to be used with all its processors active (for example, the solution of a \(64 \times 64\) mesh problem on a \(64 \times 64\) PE ICL DAP). Furthermore all the variables referred to in the adjustment equation (5.120) are nearest neighbours in the PE array and so may be referenced without the need for routing operations. In fact the ICL DAP was obviously designed with this kind of application in mind.

The fact that a single iteration of the simultaneous replacement method can be efficiently implemented on parallel computers does not necessarily mean that it is a good method to use, because we must also consider the number of iterations that are required to obtain satisfactory convergence. The convergence rate cannot be found simply for the general equation (5.119b) but analytic results are well known for the simpler case of Poisson's equation in the square with zero values (Dirichlet conditions) on the boundary. This corresponds to taking \(a_{p,q} = b_{p,q} = c_{p,q} = d_{p,q} = 1\) and \(e_{p,q} = -4\) for all mesh points, and is often called the model problem. We emphasise that iterative methods should never be used actually to solve the model problem, because the direct transform methods of §5.6.2 are at least 10 times faster. The model problem is introduced here only to indicate the rate of convergence that might be expected when iterative methods are used to solve the general difference equation (5.119b), on which fast transform methods cannot be used.

It may be shown (see e.g. Varga 1962) that, asymptotically after a large number of iterations, the factor by which the norm† of the error vector is reduced at every iteration of the Jacobi method is given by:

\(\lambda_j = \cos(\pi/n) \simeq 1 - \frac{1}{2}\pi^2/n^2.\) (5.121a)

The above convergence factor, \(\lambda_j\), can be used to calculate \(t^*_\dagger\), the number of iterations required to reduce the error by a factor \(10^{-p}\):

\(t^*_\dagger = \frac{-p}{\log_{10} \lambda_j} \simeq \frac{2}{\pi^2 \log_{10} e} pn^2 \simeq \frac{pn^2}{2}.\) (5.121b)

† The sum over all mesh points of the square of the difference between the approximate and exact solution of the equations.

Thus a modest error reduction of \(10^{-3}\) on a typical \(128 \times 128\) mesh would require about 24000 iterations. Such slow convergence makes the Jacobi method useless for practical computation, even though it is highly suitable for implementation on parallel computers.

The most commonly used iterative method on serial computers is the method of successive over-relaxation by points or sor. In this method a weighted average of the 'old' and starred values is used as the 'new' value according to

\(\phi_{p,q}^{new} = \omega \phi_{p,q}^* + (1 - \omega) \phi_{p,q}^{\text{old}} \quad (5.122a)\)

where \(\omega\) is a constant relaxation factor, normally in the range \(1 \leqslant \omega \leqslant 2\), that is chosen to improve the rate of convergence. For the model problem, it may be shown that the best rate of convergence is obtained with:

\(\omega = \omega_b = \frac{2}{1 + (1 - \rho^2)^{1/2}} \quad (5.122b)\)

when \(\lambda = \omega_b - 1\) and where \(\rho\) is the convergence factor of the corresponding Jacobi iteration. Hence \(\rho = \cos(\pi/n)\) for the model problem. Normally the mesh points are processed sequentially point-by-point and line-by-line, as in reading the words of a book or typing a page of text. The improved convergence relies on the fact that new values replace old values as soon as they are computed; hence the values on the right-hand side of equation (5.120), that are used to calculate \(\phi^*\), are a mixture of old and new values, and equation (5.120) cannot be computed for all points in parallel as it can in the Jacobi method. It would appear therefore that the sor method, although it has superior convergence properties, is essentially a sequential method and unsuitable for implementation on parallel computers. However, Hunt (1979) has shown how the principle of macroscopic pipelining can be used to implement sor with a maximum parallelism of \(n^2/2\).

Fortunately the improved convergence of the sor method can be obtained for other patterns of sweeping the mesh points. One of the best procedures is odd/even ordering with Chebyshev acceleration. In this method the mesh points are divided into two groups according to whether \(p + q\) is odd or even. This is shown in figure 5.23(a), where the even points are shown as circles and the odd points as crosses. The method proceeds in half iterations, during each of which only half the points are adjusted (alternately the odd and even set of points) according to equations (5.120) and (5.122). In addition the value of \(\omega\) changes at each half iteration according to:

\(\omega^{(0)} = 1\)
\(\omega^{(1/2)} = 1 / (1 - \frac{1}{2}\rho^2) \quad (5.123a)\)

![](img/e827a1dffa5276576313dc41ef4c7c70_545_0.png)
![](img/e827a1dffa5276576313dc41ef4c7c70_545_1.png)
![](img/e827a1dffa5276576313dc41ef4c7c70_545_2.png)
![](img/e827a1dffa5276576313dc41ef4c7c70_545_3.png)

FIGURE 5.23 The pattern of related data in various iterative methods: (a) point successive over-relaxation (sor); (b) successive line over-relaxation (slor); (c) and (d) the alternating direction implicit method (adi). The multiple Fourier transform direct method (mft) relates data in the same way as adi. The arrowed lines link data that are related in either a Fourier transform or a tridiagonal system of equations.

\(\omega^{(t+1/2)} = 1 / (1 - \frac{1}{4} \rho^2 \omega^{(t)}), \quad t = \frac{1}{2}, 1, ..., \infty,\)

where the superscript \(t\) designates the iteration number. It may be shown that \(\omega\) tends, for large \(t\), to the limit \(\omega^{(\infty)} = \omega_b\), the constant relaxation factor that is used throughout the traditional sor procedure of equation (5.122b). The asymptotic convergence factor is therefore the same for both methods of formulating sor and is given by:

\(\lambda_{sor} = \omega_b - 1 \simeq 1 - 2\pi/n.\) (5.123b)

The number of iterations for a \(10^{-p}\) error reduction is therefore

\(t^*_{sor} \simeq \frac{np}{2\pi \log_{10} e} \simeq \frac{np}{3}.\) (5.123c)

Using equation (5.123c) we conclude that a \(10^{-3}\) error reduction on a \(128 \times 128\) mesh would require about 128 iterations, compared with 24000 for the Jacobi method. The importance of using a well convergent iterative method is apparent. It may also be shown (see Varga 1962) that the maximum norm of the error vector is bound to decrease in the Chebyshev accelerated sor method with variable \(\omega\) that has just been described, whereas it may and frequently does increase in the early stages of the traditional sor with constant \(\omega\) and typewriter ordering (see Hockney 1970, figures 7 and 9). Since the Chebyshev sor method requires no extra arithmetic yet has more favourable initial error decay properties, there seems to be no sound reason for not always using it.

The Chebyshev sor method has additional advantages when one considers its implementation on parallel computers. We note from equation (5.120) that the starred value at an odd mesh point depends only on old values at the neighbouring even points that were computed during the last half iteration. Thus all the odd points can be adjusted in parallel with parallelism \(n^2/2\) during one half iteration, and similarly all the even points in parallel during the next half iteration. The time for one complete iteration on a computer with a half-performance length of \(n_{1/2}\) is therefore proportional to

\(t_1 = 24(n_{1/2} + n^2/2),\) (5.124a)

since equations (5.120) and (5.122a) require 12 arithmetic operations per mesh point (note: \(1-\omega\) is precalculated and stored as a single constant). The sor method can alternatively be implemented with a parallelism of \(n/2\) by defining a vector to be the \(n/2\) odd (or even) values from a line of the mesh, and progressing sequentially through the \(n\) lines. The time for a complete iteration is then proportional to

\(t_2 = 24n(n_{1/2} + n/2).\) (5.124b)

An alternative strategy of Chebyshev over-relaxation is illustrated in figure 5.23(b). The points are divided into odd and even sets by lines, as indicated by the broken and full lines. The adjustment equation (5.120) is written for all points of a line, assuming all points in the line above and the line below are correct. The starred values are then computed line at a time for \(p = 1, 2, ..., n\) from:

\(c_{p,q}\phi^*_{p-1, q} + e_{p,q}\phi^*_{p, q} + d_{p,q}\phi^*_{p+1, q} = f_{p,q} - a_{p,q}\phi_{p,q-1} - b_{p,q}\phi_{p,q+1}.\) (5.125)

Equation (5.125) is a tridiagonal system for all the starred values along a
