Thus, the question comes back to approximating the integral over $[0, 1]$ of $\tau \mapsto f(\xi_j + \tau(\xi_{j+1} - \xi_j))$. To this end, assuming that we have a method of type [A2.1] defined for the functions $g : [0, 1] \to \mathbb{R}$.

$I_M(g) = \sum_{m=1}^M \omega_m g(\tau_m).$ [A2.3]

Thus, we approximate $\int_a^b f(x) dx$ by the formula

$\mathscr{S}_h[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \sum_{m=1}^M \omega_m f(\xi_j + \tau_m(\xi_{j+1} - \xi_j)).$ [A2.4]

The numerical method of integration thus involves not only the point of the subdivision $\xi_1, \dots, \xi_{n+1}$, but also the intermediate points which are of the form $\xi_j + \tau_m(\xi_{j+1} - \xi_j)$.

Evidently, we do not need a numerical method of integration to calculate the integral of a polynomial function. Nevertheless, we shall see that we can link the order of approximation of a numerical integration method to its behavior for polynomials.

**DEFINITION A2.2.-** We say that a numerical integration formula is $\mathbb{P}_r-$exact if, for all polynomials $P$ of a degree smaller than or equal to $r$, we have $\mathscr{S}_h(P) = 0$.

We easily find that the rectangle method is $\mathbb{P}_0-$exact (exact for constants) and the mid-point method is $\mathbb{P}_1-$exact (exact for linear functions). The following statement gives a practical criterion for determining the order of a numerical integration method.

**THEOREM A2.3.-** If the integration formula [A2.3] is $\mathbb{P}_r-$exact, then the integration formula [A2.4] is of order $r+1$.

**PROOF -** Thanks to relation [A2.2], we start by noting that

$I[f] - \mathscr{S}_h[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \left( \int_0^1 f(\xi_j + \tau h_{j+1/2}) d\tau - \sum_{m=1}^M \omega_m f(\xi_j + \tau_m h_{j+1/2}) \right).$