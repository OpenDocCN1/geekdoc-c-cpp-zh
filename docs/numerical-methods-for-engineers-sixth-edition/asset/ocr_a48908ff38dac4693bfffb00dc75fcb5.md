# 30.4.1 Comparison of One-Dimensional Methods

Equation (30.1) can be solved analytically. For example, a solution is available for the case where the rod's temperature is initially at zero. At t = 0, the boundary condition at x = L is instantaneously increased to a constant level of T while T(0) is held at zero. For this case, the temperature can be computed by

\(T = \bar{T} \left[ \frac{x}{L} + \sum_{n=0}^{\infty} \frac{2}{n\pi} (-1)^n \sin \left( \frac{n\pi x}{L} \right) \exp \left( - \frac{n^2 \pi^2 k t}{L^2} \right) \right]\) (30.17)

where L = total length of the rod. This equation can be employed to compute the evolution of the temperature distribution for each boundary condition. Then, the total solution can be determined by superposition.

# EXAMPLE 30.4 Comparison of Analytical and Numerical Solutions

Problem Statement. Compare the analytical solution from Eq. (30.17) with numerical results obtained with the explicit, simple implicit, and Crank-Nicolson techniques. Perform the comparison for the rod employed in Examples 30.1, 30.2, and 30.3.

Solution. Recall from the previous examples that k = 0.835 cm²/s, L = 10 cm, and Δx = 2 cm. For this case, Eq. (30.17) can be used to predict that the temperature at x = 2 cm, and t = 10 s would equal 64.8018. Table 30.1 presents numerical predictions of T(2, 10). Notice that a range of time steps are employed. These results indicate a number of properties of the numerical methods. First, it can be seen that the explicit method is unstable for high values of λ. This instability is not manifested by either implicit approach. Second, the Crank-Nicolson method converges more rapidly as λ is decreased and provides moderately accurate results even when λ is relatively high. These outcomes are as expected because Crank-Nicolson is second-order accurate with respect to both independent variables. Finally, notice that as Δx decreases, the methods seem to be converging on a value of 64.73 that is different than the analytical result of 64.80. This should not be surprising because a fixed value of Δx = 2 is used to characterize the x dimension. If both Δx and Δt were decreased as λ was decreased (that is, more spatial segments were used), the numerical solution would more closely approach the analytical result.

TABLE 30.1 Comparison of three methods of solving a parabolic PDE: the heated rod. The results shown are for temperature at t = 10 s at x = 2 cm for the rod from Examples 30.1 through 30.3. Note that the analytical solution is T(2, 10) = 64.8018.

| Δt | λ | Explicit | Implicit | Crank-Nicolson |
|---|---|---|---|---|
| 10 | 2.0875 | 208.75 | 53.01 | 79.77 |
| 5 | 1.04375 | -9.13 | 58.49 | 64.79 |
| 2 | 0.4175 | 67.12 | 62.22 | 64.87 |
| 1 | 0.20875 | 65.91 | 63.49 | 64.77 |
| 0.5 | 0.104375 | 65.33 | 64.12 | 64.74 |
| 0.2 | 0.04175 | 64.97 | 64.49 | 64.73 |