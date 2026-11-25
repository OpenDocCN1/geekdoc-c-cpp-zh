
Furthermore, define the $(m-1)$-vectors $\hat{\mu}^{(j)}$ and $\hat{z}^{(j)}$ by

$$\hat{z}_k^{(j)} = z_k$$ $$\hat{\mu}_k^{(j)} = -\frac{1}{2} h_j \bar{C}_{jk}^+ \quad \text{for } k \neq j$$

Then (4.122) can be written as

$$\eta \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)})^\top (\bar{C}^{(j)})^+ \hat{z}^{(j)} + (\hat{\mu}^{(j)})^\top \hat{z}^{(j)} - \frac{1}{2} h_j^2 \bar{C}_{jj}^+ \right\} =$$ $$\eta \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)} - \bar{C}^{(j)} \hat{\mu}^{(j)})^\top (\bar{C}^{(j)})^+ (\hat{z}^{(j)} - \bar{C}^{(j)} \hat{\mu}^{(j)}) \right\} \cdot \exp \left\{ \frac{1}{2} \left( (\hat{\mu}^{(j)})^\top \bar{C}^{(j)} \hat{\mu}^{(j)} - h_j^2 \bar{C}_{jj}^+ \right) \right\}$$ (4.125)

If $\bar{p}_j$ is the rank of $\bar{C}^{(j)}$ and the $(m-1)$-vector $\bar{h}^{(j)}$ is defined by

$$\bar{h}^{(j)} = h^{(-j)} - \bar{C}^{(j)} \hat{\mu}^{(j)}$$ (4.126)

where $h^{(-j)}$ is the vector $h$ with the $j$-th element removed, then we arrive at the representation (4.121), with

$$\hat{\kappa}_j = \sqrt{\frac{\det_{p_j} \bar{C}^{(j)}}{(2\pi)^{p_j - \bar{p}_j} \det_{p_j} C}} \exp \left\{ \frac{1}{2} \left( (\hat{\mu}^{(j)})^\top \bar{C}^{(j)} \hat{\mu}^{(j)} - h_j^2 \bar{C}_{jj}^+ \right) \right\}$$

Similarly, for option gamma we have

$$\frac{\partial^2 V_t}{\partial X_t^2(t)} = P_t \frac{\partial^2 I_t}{\partial X_t^2(t)} + 2 \frac{\partial P_t}{\partial X_t(t)} \frac{\partial I_t}{\partial X_t(t)} + I_t \frac{\partial^2 P_t}{\partial X_t^2(t)}$$ (4.127)

where

$$\frac{\partial^2 P_t}{\partial X_t^2(t)} = \bar{\alpha}_i(X_i(t))^{-2} \left( X_i(t) \frac{\partial P_t}{\partial X_i(t)} - P_t \right) = \bar{\alpha}_i(\bar{\alpha}_i - 1) \frac{P_t}{(X_i(t))^2}$$ (4.128)

and

$$\frac{\partial^2 I_t}{\partial X_t^2(t)} = \sum_{j=1}^m \frac{\partial^2 h_j}{\partial X_t^2(t)} \hat{\kappa}_j$$ $$\cdot \underbrace{\int_{-\infty}^{\hat{h}_1^{(j)}} \cdots \int_{-\infty}^{\hat{h}_{m-1}^{(j)}} (2\pi)^{-\bar{p}_j (\det_{p_j} \bar{C}^{(j)})^{-1} \star \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)})^\top (\bar{C}^{(j)})^+ \hat{z}^{(j)} \right\} d\hat{z}^{(j)}}_{I_j^{(j)}}$$ $$+ \sum_{j=1}^m \frac{\partial h_j}{\partial X_t(t)} \left( \frac{\partial \hat{\kappa}_j}{\partial X_t(t)} \hat{I}_j^{(j)} + \hat{\kappa}_j \frac{\partial \hat{I}_j^{(j)}}{\partial X_t(t)} \right)$$ (4.129)

The derivative of the multivariate normal integral $\hat{I}_j^{(j)}$ with respect to $X_l(t)$ can be calculated using dIDX() on the appropriate MultivariateNormal object.

We define option vega as the sensitivity with respect to a parallel shift in the volatility function, i.e. substitute \(\sigma_{X_t}(s)\) by

\(\tilde{\sigma}_{X_t}(s) = \tilde{\sigma}_{X_t} \sigma_{X_t}(s) \quad (4.130)\)

where \(\tilde{\sigma}_{X_t}\) is a scalar constant in \(s\), and evaluate the derivative of \(V_t\) with respect to \(\tilde{\sigma}_{X_t}\) at \(\tilde{\sigma}_{X_t} = 1\).

## 4.5 American options

As opposed to European options, American options can not only be exercised at expiry, but also at any prior time. For American call options on assets for which the cost of carry is greater than or equal to the riskless rate of interest \(r \ge 0,^{40}\) we have the Merton (1973b) result that it is never rational to exercise the option early. Consider an option with strike \(K\), expiring at time \(T\). For the option price \(C(t)\) at time \(t < T\),

\(\begin{aligned} C(t) &= e^{-r(T-t)} E \left[ (S(T) - K)^+ | \mathcal{F}_t \right] \\ \Rightarrow C(t) \ge e^{-r(T-t)} E \left[ S(T) - K | \mathcal{F}_t \right] \\ &= S(t) - e^{-r(T-t)} K \\ &> S(t) - K \end{aligned}\)

Thus the value of the option prior to expiry \(C(t)\) is always greater than the payoff received from exercising the option at time \(t\). Since it is therefore never rational to make use of the right of early exercise, this right is worthless and the price of the American call option equals the price of the European call option, which can be calculated using the Black/Scholes formula.

For American put options in general, and for American call options if the cost of carry is less than the riskless rate of interest, the right to exercise early potentially has value. In this case there is no closed form formula for the option price, and numerical methods must be used, such as for example the binomial lattices of Chapter 3 or the finite difference schemes of Chapter 5. However, these methods are quite computationally intensive. Barone-Adesi and Whaley (1987) and Geske and Johnson (1984) propose approximate closed form solutions, which we will discuss in turn.

### 4.5.1 The Method of Barone-Adesi and Whaley

The method of Barone-Adesi and Whaley (1987) is based on a quadratic approximation, applied to the partial differential equation for the early exercise premium. Starting point is the observation that the early exercise premium \(\epsilon\), defined as the difference between the value of otherwise identical American

40 When defined in terms of continuous compounding, the cost of carry is \(r - q\), where \(r\) is the riskfree rate of interest, and \(q > 0\) represents a continuous income stream earned by the asset, while \(q < 0\) represents a continuous cost stream incurred by holding the asset (e.g. a storage cost).

and European options, also must satisfy the Black/Scholes PDE (4.9), i.e.

\(\frac{1}{2}\sigma^2 S^2 \frac{\partial^2 \epsilon}{\partial S^2} - r\epsilon + (r-q)S \frac{\partial \epsilon}{\partial S} + \frac{\partial \epsilon}{\partial t} = 0 \quad (4.131)\)

Setting \(\tau = T - t, M = 2r/\sigma^2\) and \(N = 2(r-q)/\sigma^2\), (4.131) becomes

\(S^2 \frac{\partial^2}{\partial S^2}\epsilon - M\epsilon + NS \frac{\partial}{\partial S}\epsilon - \frac{M}{r} \frac{\partial}{\partial t}\epsilon = 0 \quad (4.132)\)

Defining \(\epsilon(S, \kappa) = \kappa(\tau) f(S, \kappa)\) and substituting into (4.132), we have

\(S^2 \frac{\partial^2}{\partial S^2} f + NS \frac{\partial}{\partial S} f - Mf \left( 1 + \frac{\frac{\partial}{\partial \tau} \kappa}{\kappa} \left( 1 + \frac{\frac{\partial}{\partial f} \kappa}{f} \right) \right) = 0 \quad (4.133)\)

which when choosing \(\kappa(\tau) = 1 - e^{-r\tau}\) becomes

\(S^2 \frac{\partial^2}{\partial S^2} f + NS \frac{\partial}{\partial S} f - \frac{M}{\kappa} f - \underbrace{(1-\kappa)M \frac{\partial}{\partial \kappa} f}_{(*)} = 0 \quad (4.134)\)

The “quadratic approximation” of Barone-Adesi and Whaley (1987) now consists in arguing that the term (*) is close to zero, i.e. (4.134) can be approximated by dropping (*), resulting in a second-order ordinary differential equation (ODE). This ODE has two linearly independent solutions of the form \(aS^b\). Substituting \(f = aS^b\) into the ODE, we have

\(aS^b \left( b^2 + (N-1)b - \frac{M}{\kappa} \right) = 0 \quad (4.135)\)

Thus

\(b_{1,2} = \frac{1}{2} \left( -(N-1) \pm \sqrt{(N-1)^2 + 4 \frac{M}{\kappa}} \right) \quad (4.136)\)

and the general solution of the ODE is

\(f(S) = a_1 S^{b_1} + a_2 S^{b_2} \quad (4.137)\)

To determine \(a_1\) and \(a_2\), we must distinguish calls from puts. For calls, we are interested in the behaviour of the early exercise premium, and thus of (4.137), only on the interval \((0, S^*]\), for some critical \(S^* < \infty\), above which the option will be exercised early and the value of the option will equal the proceeds of early exercise \(S - K\). Conversely, for puts the interval of interest is \([S^*, \infty)\) for some critical \(S^*\), below which the option will be exercised early.

We have that since \(M/\kappa > 0, b_1 > 0\) and \(b_2 < 0\). For the American call option early exercise premium, this means that \(a_2\) must equal zero, because otherwise the early exercise premium would tend to infinity as \(S\) tends to zero, contradicting the fact that the call option price must be increasing in \(S\). For puts, the early exercise premium must tend to zero as \(S\) tends to infinity and consequently we must have \(a_1 = 0\). Expressing the American call option price

41 We cannot have \(a_2 < 0\), because the early exercise premium must always be non-negative.
