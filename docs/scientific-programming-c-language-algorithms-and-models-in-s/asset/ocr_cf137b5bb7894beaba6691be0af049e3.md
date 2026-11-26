The choice of the factors, 1/2 and 3, appearing in the definition (20.10) of the Binder parameter is such that B(T,L) tends to zero for T > Tc and tends to one for T < Tc. Indeed, for T > Tc the distribution of the magnetization is a Gaussian centered around the origin (at least for large values of L) and for a normal distribution it is known that <m^4> = 3<m^2>^2, from which we find that B(T > Tc, L >> 1) = 0. The other way around, for T < Tc, the magnetization distribution consists of two parts strongly concentrated around the values of the spontaneous magnetization ±m0, from which <m^2> ≃ m0^2, <m^4> ≃ m0^4 and B(T < Tc, L >> 1) = 1. The probability distributions of the magnetization, together with the asymptotic value B(T, ∞) are shown in Figure 20.4(bottom).

When studying a phase transition it is very important to know how to identify its position in a precise way. In all these cases it is fundamental that we fit a parameter analogous to the Binder one for the Ising model. For example, in the percolation study, a good parameter is the probability that a configuration with density p is percolating. This probability varies between 0 and 1 as p increases and the curves for various values of the lattice size intersects at the percolating critical point. In Section 20.3.4 we further analyse the importance of this type of parameter when studying the critical region around the transition point.

# # Hands on 20.3 - Ising model in 3 dimensions

![](bbox=[0.1, 0.6, 0.25, 0.66])

Repeat for the Ising model in three spatial dimensions (using a cubic lattice with periodic boundary conditions) all studies we carried out in this section for the two-dimensional Ising model. In particular, try to identify the critical point.

# # 20.3 Data analysis

In Section 20.2.2 we study the problem of the time correlations when measuring an observable and how these reduce the precision with which we can compute its average. Unfortunately, the procedure studied in Section 20.2.2 to estimate the correct statistical error is quite demanding. We first need to compute the correlation function and then estimate the correlation time with an interpolation or an integration. An alternative, generally more efficient way is the so-called block average.