to the Gibbs-Boltzmann measure

$P_{GB}(s) = \frac{e^{-E(s)/T}}{Z}, \text{ with } Z = \sum_s e^{-E(s)/T} \quad (19.21)$

A better known example of this ensemble is the ideal gas at temperature $T$, in which the molecule velocity follow the Maxwell-Boltzmann distribution

$P(\vec{v}) \propto e^{-\frac{m|\vec{v}|^2}{2k_B T}}$

which is of form (19.21), if we consider that the energy of a non-interacting molecules is just its kinetic energy $m|\vec{v}|^2/2$. From expression (19.21), we see that in the high temperature limit, $T \to \infty$, all configurations have the same probability, while in the zero temperature limit, $T \to 0$, the probability distribution is concentrated around the two configurations with minimum energy. The average over the canonical ensemble at temperature $T$ of a generic observable $A(s)$ is given by

$\langle A \rangle_T = \frac{\sum_s A(s)e^{-E(s)/T}}{\sum_s e^{-E(s)/T}} = \sum_s A(s)P_{GB}(s) \quad (19.22)$

where the sum is over all $2^N$ system configurations.

![](bbox=[0.25, 0.55, 0.75, 0.7])

Fig. 19.7 The magnetization of the Ising model on a square lattice.

The mean of the magnetization absolute value in the thermodynamic limit ($N \to \infty$) in the two-dimensional Ising model is plotted in Figure 19.7. At the critical temperature $T_c = 2/\log(1+\sqrt{2}) \simeq 2.269$ the model undergoes a phase transition, going from the paramagnetic phase ($T > T_c$) where