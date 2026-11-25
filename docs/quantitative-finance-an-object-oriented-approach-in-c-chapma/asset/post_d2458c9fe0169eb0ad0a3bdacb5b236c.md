
the maturity of the European option.$^{13}$ Suppose that the asset $X$ pays a fixed dividend of $\delta_x$ at time $t < \tau < T$. Then the call option becomes

$$(X(t) - \delta_x e^{-r(T-t)})N(h_1) - Ke^{-r(T-t)}N(h_2) \quad (4.40)$$

with

$$h_{1,2} = \frac{\ln \frac{X(t) - \delta_x e^{-r(T-t)}}{K} + r(T - t) \pm \frac{1}{2} \int_t^T \sigma_x^2(s)ds}{\sqrt{\int_t^T \sigma_x^2(s)ds}} \quad (4.41)$$

If one instead makes the modelling assumption that $X$ pays a *proportional* dividend of $\delta_x$ some time $\tau$ between $t$ and $T$, i.e. the amount paid as a dividend will be $\delta_x X(\tau)$, then the present value of this dividend is $\delta_x X(t)$ (regardless of $\tau$), and the call option formula becomes

$$(1 - \delta_x)X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \quad (4.42)$$

with

$$h_{1,2} = \frac{\ln \frac{(1-\delta_x)X(t)}{K} + r(T - t) \pm \int_t^T \sigma_x^2(s)ds}{\sqrt{\int_t^T \sigma_x^2(s)ds}} \quad (4.43)$$

### 4.2.3 Time-varying interest rates and dividend yields

Theorem 4.7 is easily extended to deterministically time-varying interest rates and dividend yields. First of all, one should note that the distinction between interest rates and dividend yields is purely semantic in the context of the present model: E.g. when using Theorem 4.7 to price a call option on foreign currency, we set the dividend yield of $X$ to the foreign interest rate and the dividend yield of $Y$ to the domestic interest rate. The exchange rate $X(t)$ gives the value in domestic currency at time $t$ of a position in one unit of foreign currency, and foreign currency generates income at the foreign rate of interest, while the “strike” $Y$ is paid in domestic currency, a position in which generates income at the domestic rate of interest. Making the domestic and foreign continuously compounded spot interest rates $r$ and $\bar{r}$ deterministically time-varying, one unit of domestic currency invested at time $t$ accumulates to

$$\exp \left\{ \int_t^T r(s)ds \right\}$$

at $T$, while the value in domestic currency at time $T$ of one unit of foreign currency invested at time $t$ is

$$X(T) \exp \left\{ \int_t^T \bar{r}(s)ds \right\}$$

As long as $r$ and $\tilde{r}$ are deterministic,$^{14}$ we can replace $(T - t)d$ in Theorem 4.7 by $\int_t^T r(s)ds$ to obtain the currency call option formula

$X(t) \exp \left\{ - \int_t^T r(s)ds \right\} \mathcal{N}(h_1(t)) - K \exp \left\{ - \int_t^T r(s)ds \right\} \mathcal{N}(h_2(t))$ (4.44)

with

$h_{1,2}(t) = \frac{\ln \frac{X(t)}{K} + \int_t^T (r(s) - \tilde{r}(s)) ds \pm \frac{1}{2} \int_t^T \sigma_X^2(s)ds}{\sqrt{\int_t^T \sigma_X^2(s)ds}}$ (4.45)

or in terms of the zero coupon bond prices (discount factors)

$B(t, T) = \exp \left\{ - \int_t^T r(s)ds \right\}$ (4.46)

one can write (4.44) as

$B(t, T) \left( \frac{X(t)\tilde{B}(t, T)}{B(t, T)} \mathcal{N}(h_1(t)) - K \mathcal{N}(h_2(t)) \right)$ (4.47)

with

$h_{1,2}(t) = \frac{\ln \frac{X(t)\tilde{B}(t, T)}{B(t, T)} \pm \frac{1}{2} \int_t^T \sigma_X^2(s)ds}{\sqrt{\int_t^T \sigma_X^2(s)ds}}$ (4.48)

Written in this form, this is the Black (1976) formula for a currency call option.

## 4.3 Exotic options with closed form solutions

An option to exchange one asset for another, the option priced in Theorem 4.7 would commonly be considered an “exotic” option, as opposed to the standard “plain vanilla” European calls and puts. However, this case also illustrated how standard options are special cases of a more general, “exotic” payoff structure. Skipper and Buchen (2003) took this to the next level with their “Quintessential Option Pricing Formula.”$^{15}$ It covers a very large class of derivatives, the payoff of which may depend on several underlying assets and several *event dates*, e.g. discrete barrier or lookback monitoring dates. For derivatives with continuous monitoring, the work of Buchen and Konstandatos$^{16}$ points the way toward a similarly comprehensive framework.$^{17}$

14 Chapter 8 shows how to extend this to stochastic interest rates.
15 See also Buchen (2012).
16 See Buchen (2001), Konstandatos (2004, 2008) and Buchen and Konstandatos (2005).
17 As will be seen in what follows, the formulae for the case of discrete “event dates” can be written to allow for a non-flat term structure of interest rates and time-varying (but still deterministic) volatility. For the continuous monitoring case, this is not straightforward; see, for this case, Ait-Sahalia and Carr (1997) for the standard literature on closed form solutions for exotic option (see e.g. Zhang (1998)) and restrict ourselves to constant interest rates and constant volatility.

In either case, a generalisation of binary options$^{18}$ is used to form the building blocks from which the exotic options are assembled. This leads intuitively to a highly flexible approach to implementing exotic option pricing formulae.

18 These derivatives are also known as digital options.

### 4.3.1 M-Binaries and the “Quintessential Option Pricing Formula”

Consider a set of assets \(X_i, i = 1, ..., N\), with dividend yield \(d_X\). As discussed in Section 4.2.3, we generalise the previously used dynamics (4.36) by allowing for deterministically time-varying interest rates and dividend yields.$^{19}$ In analogy to zero coupon bond prices, define the “dividend discount factors”

\(D_l(t, T) = \exp \left\{ - \int_t^T d_X(s) ds \right\}\) (4.49)

Under the risk neutral measure, the assets follow the dynamics

\(X_l(t) = \frac{X_l(0)D_l(0, t)}{B(0, t)} \exp \left\{ \int_0^t \sigma_X(s) dW(s) - \frac{1}{2} \int_0^t \sigma_X^2(s) ds \right\}\) (4.50)

Skipper and Buchen (2003) define an M-Binary as a derivative financial instrument, the payoff of which depends on the prices of a subset of the assets \(X_i\) observed at a set of discrete times \(T_k, k = 1, ..., M\), and can be represented as

\(V_{T_M} = \underbrace{\left( \prod_{j=1}^n (X_{\tilde{i}(j)}(T_{\tilde{k}(j)}))^{\alpha_j} \right)}_{\text{payoff amount}} \underbrace{\prod_{l=1}^m \mathbb{I} \left\{ S_{l,l} \prod_{j=1}^n (X_{\tilde{i}(j)}(T_{\tilde{k}(j)}))^{A_{l,j}} > S_{l,l} a_l \right\}}_{\text{payoff indicator}}\) (4.51)

The M-Binary is a European derivative in the sense that payoff is assumed to occur at time \(T_M\). \(n\) is the payoff dimension, i.e. the number of (asset, time) combinations, on which the payoff of the M-Binary depends. Thus \(1 \le n \le N \cdot M\) and the index mapping functions \(\tilde{i}(\cdot)\) and \(\tilde{k}(\cdot)\) serve to select (asset, time) combinations from the \(X \times T\) set of possible combinations. \(m\) is the exercise dimension, i.e. the number of indicator functions of events determining whether a payoff occurs or not. The payoff amount must be representable as a product of powers \(\alpha_j\) of asset prices.$^{20}$ Similarly, the indicator functions condition on the product of (possibly different) powers \(A_{l,j}\) of asset prices being greater than some constants \(a_l\), where this inequality can be reversed by setting \(S_{l,l} = -1\) (instead of \(S_{l,l} = 1\) for the “greater than” case). The products of powers of lognormally distributed asset prices are also

19 Skipper and Buchen (2003) assume constant r, d and \(\sigma\), but their results are immediately applicable to the case of time-dependent interest rates, dividend yields and volatilities. Chapter 8 shows how to integrate stochastic interest rates into the present setting.
20 This is also excluded by this representation: the arithmetic average or Asian option. This option does not have a closed form solution; it is priced numerically in Chapter 7.

lognormal, allowing one to calculate the time \( t < T_1 \) value of the M-Binary as

\( V_i = B(t, T_m) E[V_{T_m}] = \beta N_m(Sh; SCS) \prod_{j=1}^n (X_{i(j)}(t))^{\alpha_j} \quad (4.52) \)

where \( N_m(\cdot; SCS) \) is the cumulative distribution function of the \( m \)-variate normal distribution with mean 0 and covariance matrix \( SCS \), and

\(\begin{aligned} \beta &= B(t, T) \exp \left\{ \alpha^\top \mu + \frac{1}{2} \alpha^\top \Gamma \alpha \right\} & \text{scalar} \\ h &= D^{-1}(\ell + A(\mu + D \alpha)) & \text{vector} \\ C &= D^{-1}(A \Gamma A^T) D^{-1} & \text{matrix} \end{aligned}\)

\( A \) and \( S \) are matrices and \( \alpha \) is a vector as per (4.51), and \( \mu \) is an \( n \)-dimensional vector with

\( \mu_j = - \ln \frac{B(t, T_{k(j)})}{T_{k(j)}(t, T_{k(j)})} - \frac{1}{2} \int_t^{T_{k(j)}} \sigma^2_{X_{i(j)}}(s) ds \quad (4.53) \)

\( \Gamma \) is the \( n \times n \) covariance matrix of logarithmic asset prices for the \( n \) (asset,time) combinations, i.e.,

\( \Gamma_{jl} = \int_t^{\min(T_{k(j)}, T_{k(l)})} \sigma_{X_{i(j)}}(s) \sigma_{X_{i(l)}}(s) ds \quad (4.54) \)

Furthermore, \( \ell \) is an \( m \)-dimensional vector with

\( \ell_i = \left( \sum_{j=1}^n A_{ji} \ln X_{i(j)}(t) \right) - \ln a_i \quad (4.55) \)

Lastly, \( D \) is an \( m \times m \) diagonal matrix given by

\( D^2 = \text{diag}(A \Gamma A^T) \quad (4.56) \)

### 4.3.2 M-Binaries with exercise dimension one

In (4.52), the dimension of the required normal distribution is the *exercise dimension*, i.e. the number of indicator functions multiplied together to form the “payoff indicator”. For a substantial number of common exotic payoffs, this dimension is one, and thus only a univariate normal distribution is required to price these options.

The simplest M-Binary is a cash-or-nothing option with payoff

\( \mathbb{I}\{S X_1(T_1) > a_1\} \quad (4.57) \)

i.e. we have \( N = M = n = m = 1 \) and

\( \alpha = 0 \quad A = 1 \quad a = a_1 \quad i(1) = 1 \quad \bar{k}(1) = 1 \)

where \( S = 1 \) or \( -1 \) depending on whether we have an “up” or “down” type
