

with the formula

\(\sigma^2_{(A)_T} = \frac{\langle A^2 \rangle - \langle A \rangle^2}{T - 1} (1 + 2\tau_A) \simeq (\langle A^2 \rangle - \langle A \rangle^2) \frac{2\tau_A}{T}\)

where the last expression is valid for \( T \gg 1 \) (which is always true) and for \( \tau_A \gg 1 \) (which is often true). In Section 20.3 we show other methods to correctly estimate the statistical errors of a measurement.

### 20.2.3 How to identify a phase transition

So far, we only measured the average magnetization, \(\langle m \rangle_T\), and the average energy \(\langle e \rangle_T\). These averages do not give us much information on the existence, and possibly the location, of a critical point though. Indeed, the first average is zero by definition at each temperature, and the second one behaves in a rather regular way with the temperature (plot the data you have gathered so far). Hence, we clearly need to introduce some more significant quantity in order to identify possible critical points.

From the solution of the Ising model, we know that the order parameter of the phase transition, i.e., the quantity measuring how ordered the system is, is the absolute value of the magnetization. So, we could measure \(\langle |m| \rangle_T\) or also \(\langle m^2 \rangle_T\), because both these averages become nonzero when the temperature decreases below \(T_c\). The main problem when working with these averages is that their value is very small around the critical point. Therefore, the ratio between signal and noise is low. Moreover, the finite size corrections cause these averages to be nonzero even for temperatures well above the critical one.

Additionally we could measure the derivatives of \(\langle |m| \rangle_T\), and of \(\langle e \rangle_T\) with respect to the temperature. In practice, by taking advantage of the relation (20.7), we should measure the covariance between observables. For the Ising model, in the limit \(N \to \infty\), these two derivatives diverge at the critical point, signaling in this way its position. Nevertheless, in a system of finite size no measure can actually diverge. Indeed, the derivatives have a maximum in the vicinity of \(T_c\). In practice, we would need to perform a study of the finite size effects (see Section 20.3.4).

A better choice is to study a quantity that asymptotically tends towards two different values for \(T > T_c\) and for \(T < T_c\) (for example 0 and 1) and having some particular property at the critical point. To study the transition of the Ising model this quantity is the so-called Binder parameter,

defined by the expression

\( B(T, L) \equiv \frac{1}{2} \left( 3 - \frac{(m^4)_T}{(m^2)_T^2} \right). \quad (20.10) \)

Observe that for the averages of the magnetization moments we could have used in a completely equivalent way the extensive magnetization. In the definition of the Binder parameter \( B(T, L) \) we make explicit its dependence on the temperature \( T \) and the system size \( L \). In Figure 20.4(top) we show \( B(T, L) \) in a temperature interval around \( T_c \) for various values of \( L \). This plot should clarify the advantage of using this parameter. Indeed, \( B(T, L) \) varies between 0 and 1, and the curves for different values of \( L \) intersect at the critical point! Indeed, a fundamental property of the Binder parameter is that, at the critical point, its value is universal and independent of \( L \) in the limit of large \( L \).

![](img/570d1241c963f2cc16893c13be889b10_662_0.png)

![](img/570d1241c963f2cc16893c13be889b10_662_1.png)

Fig. 20.4. The Binder parameter measured for the Ising model of size \( L \times L \) (top) and its behavior in the limit \( L \gg 1 \) (bottom).

The choice of the factors, 1/2 and 3, appearing in the definition (20.10) of the Binder parameter is such that B(T,L) tends to zero for T > Tc and tends to one for T < Tc. Indeed, for T > Tc the distribution of the magnetization is a Gaussian centered around the origin (at least for large values of L) and for a normal distribution it is known that <m^4> = 3<m^2>^2, from which we find that B(T > Tc, L >> 1) = 0. The other way around, for T < Tc, the magnetization distribution consists of two parts strongly concentrated around the values of the spontaneous magnetization ±m0, from which <m^2> ≃ m0^2, <m^4> ≃ m0^4 and B(T < Tc, L >> 1) = 1. The probability distributions of the magnetization, together with the asymptotic value B(T, ∞) are shown in Figure 20.4(bottom).

When studying a phase transition it is very important to know how to identify its position in a precise way. In all these cases it is fundamental that we fit a parameter analogous to the Binder one for the Ising model. For example, in the percolation study, a good parameter is the probability that a configuration with density p is percolating. This probability varies between 0 and 1 as p increases and the curves for various values of the lattice size intersects at the percolating critical point. In Section 20.3.4 we further analyse the importance of this type of parameter when studying the critical region around the transition point.

### Hands on 20.3 - Ising model in 3 dimensions

![](img/570d1241c963f2cc16893c13be889b10_663_0.png)

Repeat for the Ising model in three spatial dimensions (using a cubic lattice with periodic boundary conditions) all studies we carried out in this section for the two-dimensional Ising model. In particular, try to identify the critical point.

## 20.3 Data analysis

In Section 20.2.2 we study the problem of the time correlations when measuring an observable and how these reduce the precision with which we can compute its average. Unfortunately, the procedure studied in Section 20.2.2 to estimate the correct statistical error is quite demanding. We first need to compute the correlation function and then estimate the correlation time with an interpolation or an integration. An alternative, generally more efficient way is the so-called block average.

### 20.3.1 Block averages

We consider a time series of $\mathcal{T}$ measures $\{A_t\}_{t=0,\dots,\mathcal{T}-1}$ (note we use the indices as in a C array, starting from 0). From this, we want to estimate the true average of the process that generated the data. It is well-known that the best estimator of the true average is the data average value

$$\langle\langle A \rangle\rangle \equiv \frac{1}{\mathcal{T}} \sum_{t=0}^{\mathcal{T}-1} A_t \ , \quad \text{with error} \quad \sigma_{\langle\langle A \rangle\rangle} = \sqrt{\frac{\text{var}(A_t)}{\mathcal{T}-1}} \ . \quad (20.11)$$

The expression for the uncertainty of the average $\sigma_{\langle\langle A \rangle\rangle}$ is correct only if the $\mathcal{T}$ measures are fully uncorrelated from each other. With the symbol $\text{var}(A_t)$ we indicate the variance of the data series defined by

$$\text{var}(A_t) \equiv \frac{1}{\mathcal{T}} \sum_{t=0}^{\mathcal{T}-1} (A_t - \langle\langle A \rangle\rangle)^2 = \frac{1}{\mathcal{T}} \sum_{t=0}^{\mathcal{T}-1} A_t^2 - \langle\langle A \rangle\rangle^2 = \langle\langle A^2 \rangle\rangle - \langle\langle A \rangle\rangle^2 \ .$$

If the measures are correlated the expression (20.11) underestimates the statistical uncertainty when determining the average; hence we need a more refined analysis.

Suppose the measures are correlated with a correlation time $\tau_A$. We now show how to proceed in order to get a correct estimate of the error on the average. We group the measures in blocks containing $b$ consecutive measures each and we call $A_t^{(b)}$ the average of the measurements in the $t$th block,

$$A_t^{(b)} = \frac{1}{b} \sum_{u=bt}^{b(t+1)-1} A_u \ .$$

The number of blocks, and therefore, the length of the new data sequence $\{A_t^{(b)}\}$ is $\mathcal{T}/b$. In particular, note how the $A_t^{(1)}$ are the original data and that the average value of the data $\langle\langle A \rangle\rangle$, does not change when these are combined in blocks of equal size (the average value remains the best estimate of the true average).

For $b < \tau_A$, the data of the sequence $\{A_t^{(b)}\}$ are still correlated (with a correlation time of about $\tau_A/b$), while, for $b > \tau_A$, the data become uncorrelated, because the largest part of the temporal correlations is inside the blocks. Let us take advantage of this property in order to correctly estimate the statistical error, $\sigma_{\langle\langle A \rangle\rangle}$, of the average estimate. We define

$$\sigma_{\langle\langle A \rangle\rangle}^{(b)} \equiv \sqrt{\frac{\text{var}(A_t^{(b)})}{(\mathcal{T}/b) - 1}} \ ,$$

In order to simplify the formulas, we are assuming $\mathcal{T}$ to be multiple of $b$; otherwise we could have to treat differently the last block, if smaller.

