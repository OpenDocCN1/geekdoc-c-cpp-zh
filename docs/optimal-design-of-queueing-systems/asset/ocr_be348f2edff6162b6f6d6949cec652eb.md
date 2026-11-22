![](bbox=[0.18, 0.08, 0.82, 0.32])

Figure 3.1 Period-Doubling Bifurcations

# 3.2.2.4 Stability, Bifurcation and Chaos: An Illustration

This section illustrates the asymptotic behavior of the price/arrival-rate dynamics under adaptive expectations. For simplicity, we consider the case of an $M/M/1$ queue ($eta = 2$). Since $eta' = 0$, for the lower value $	ilde{\mu}_- = 0 < \mu$ in (3.21) can be ignored. The remaining bifurcation value $	ilde{\mu}_+$ is given by

$$\tilde{\mu}_+ = \Lambda' + \kappa - \Lambda' - 2(1 - \omega)[\Lambda' \mu / (\omega(2 - \omega))]^{1/2} \le \Lambda' < \Lambda. \quad (3.22)$$

Clearly if $\Lambda' \le \mu$, then the equilibrium is stable for all service capacities $\mu > 0$. We therefore restrict attention to the more interesting case in which $\Lambda' > \mu$.

To illustrate the asymptotic behavior of prices we rescale cost and time units by setting $h = 1$ and $\Lambda = 1$, respectively, and choose lower and upper bounds on customer values equal to $d = 2$ and $a = 5$, respectively. We also let $\omega = 0.7$.

The bifurcation diagram in Figure 3.1 displays attracting price values $\hat{x}$ over a range of service rates $\mu$. The bifurcation diagram was constructed by iterating the mapping $\tilde{H}_\mu$ for 200 fixed service rates in the discretized interval from 0.2 to $\Lambda = 1$. The plotted points at each fixed service rate are the sequence of prices experienced after a transient period of 5000 iterations.

As expected, prices converged to a single point, namely the stable equilibrium $\pi^*_\mu$, when the capacity $\mu$ is at least $\mu_a \approx 0.97$. A period-doubling bifurcation of the equilibrium occurs as $\mu$ is decreased below $\tilde{\mu}_+$. For capacities $\mu$ just below $\tilde{\mu}_+$, prices alternate between a stable 2-cycle. Near $\mu = 0.86$ we see the 2-cycle split into a 4-cycle, which then in turn splits into an 8-cycle near $\mu = 0.82$. A period-doubling cascade then ensues as the service rate parameter is decreased further. The band of Li/Yorke chaos begins for $\mu \le \tilde{\mu}_a \approx 0.65$ and continues until $\mu$ drops below $\tilde{\mu}_- \approx 0.28$. Notice the large window of stable period-3 prices on the left side of this chaotic region for $\mu \ge \tilde{\mu}_-$. The presence of such a 3-cycle is a well-known sign of a chaotic mapping [130].