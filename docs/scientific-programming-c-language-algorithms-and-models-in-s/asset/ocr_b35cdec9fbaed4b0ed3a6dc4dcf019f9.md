origin to the beginning of this part, such that we can write

\(\langle A \rangle_T \simeq \frac{1}{\mathcal{T}} \sum_{t=1}^\mathcal{T} A(s(t)) \equiv \frac{1}{\mathcal{T}} \sum_{t=1}^\mathcal{T} A_t \equiv \langle\langle A \rangle\rangle, \quad (20.9)\)

where \(\mathcal{T}\) is the total number of MCS at equilibrium. In order to simplify the notation we introduced the symbol \(A_t \equiv A(s(t))\) and the double angular brackets indicate the time average, i.e., over the dynamical equilibrium process. The latter average is the best estimate of the ensemble average and the two coincide in the limit \(\mathcal{T} \to \infty\).

The algorithm attempts to update all variables of the model at each MCS. Still, the configurations at two successive time steps may be very correlated, especially near the critical point. This implies we cannot simply calculate the statistical error on the estimate (20.9) of \(\langle A \rangle_T\) with the formula

\(\sigma^2_{(A)_T} \simeq \frac{1}{\mathcal{T}(\mathcal{T}-1)} \sum_{t=1}^\mathcal{T} \left( A_t - \langle\langle A \rangle\rangle \right)^2 = \frac{\langle\langle A^2 \rangle\rangle - \langle\langle A \rangle\rangle^2}{\mathcal{T}},\)

that assumes two consecutive measurements \(A_t\) and \(A_{t+1}\) to be completely uncorrelated. To correct the estimate of the statistical error we need to know how strong the correlations between the measurements \(A_t\) are. We introduce a function by which we compute these correlations, \(C_A(\Delta t) = \phi_A(\Delta t)/\phi_A(0)\) where

\(\phi_A(\Delta t) = \frac{\sum_{t=1}^{\mathcal{T}-\Delta t} A_t A_{t+\Delta t}}{\mathcal{T}-\Delta t} - \left( \frac{\sum_{t=1}^{\mathcal{T}-\Delta t} A_t}{\mathcal{T}-\Delta t} \right) \left( \frac{\sum_{t=1}^{\mathcal{T}-\Delta t} A_{t+\Delta t}}{\mathcal{T}-\Delta t} \right),\)

and the averages in \(\phi_A(\Delta t)\) are taken over just \(\mathcal{T} - \Delta t\) terms. \(C_A(\Delta t)\) is called the *connected autocorrelation function* of the observable \(A(s)\). This function tells us how correlated two measurements of this quantity are at a distance of \(\Delta t\) MCS. By definition, we have that \(C_A(0) = 1\), while \(\lim_{\Delta t \to \infty} C_A(\Delta t) = 0\). This is because, for large time differences, in the definition of \(\phi_A(\Delta t)\) the terms of the first sum are certainly uncorrelated and their average coincides with the product of the averages given by the other two sums.

In Figure 20.3 we show the equilibrium autocorrelation function of the magnetization, \(C_M(\Delta t)\), for two sizes of the model (\(L = 20\) and \(L = 50\)) and various temperatures. From the figure it is clear that the time needed for two magnetization measures to become uncorrelated grows as the temperature is lowered. Moreover, while at \(T = 2.5\) the two curves corresponding to the two values of \(L\) are very similar, at lower temperatures the finite size effects appear and create a discrepancy between the two curves.