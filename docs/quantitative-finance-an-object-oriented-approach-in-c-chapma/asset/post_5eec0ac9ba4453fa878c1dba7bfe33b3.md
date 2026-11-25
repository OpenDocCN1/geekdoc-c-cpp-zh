
binary. Following the notation used by Buchen and Konstandatos (2005), we write the time \( t \) value of (4.57) as

\( B_{a_1}^S(X_1(t), \tau) = B(t, t+\tau) E [\mathbb{I}\{SX_1(T_1) > a_1\}] \\
= B(t, T_1) \mathcal{N} \left( S \frac{\ln \frac{X_1(t) D_1(t, T_1)}{a_1 B(t, T_1)} + \frac{1}{2} \int_t^{T_1} \sigma_{X_1}^2(s) ds}{\sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds}} \right) \) (4.58)

with \(\tau = T_1 - t\) the time to maturity.

The values for the asset-or-nothing option with payoff

\( X_1(T_1)\mathbb{I}\{SX_1(T_1) > a_1\} \) (4.59)

are the same, except that here \(\alpha = 1\). Thus the time \( t \) value of (4.59) is

\( A_{a_1}^S(X_1(t), \tau) = X_1(t) D_1(t, T_1) \mathcal{N} \left( S \frac{\ln \frac{X_1(t) D_1(t, T_1)}{a_1 B(t, T_1)} + \frac{1}{2} \int_t^{T_1} \sigma_{X_1}^2(s) ds}{\sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds}} \right) \) (4.60)

A long position in one unit of an "up" (4.59) and a short position of \( a_1 \) units of an "up" (4.57) results in the payoff of a European call option on \( X_1 \) with strike \( a_1 \), i.e.

\( X_1(T_1)\mathbb{I}\{SX_1(T_1) > a_1\} - a_1\mathbb{I}\{SX_1(T_1) > a_1\} \) (4.61)

and applying (4.52) results in the Black-Scholes formula in the current setting, i.e.

\( X_1(t) D_1(t, T_1) \mathcal{N}(h') - B(t, T_1) a_1 \mathcal{N}(h) \)

with

\( h' = \frac{\ln \frac{X_1(t) D_1(t, T_1)}{a_1 B(t, T_1)} + \frac{1}{2} \int_t^{T_1} \sigma_{X_1}^2(s) ds}{\sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds}} \\
\( h = h' - \sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds} \)

Setting \( S = -1 \) and reversing the long and short positions results in the corresponding put. For an option to obtain \( K_1 \) units of the asset \( X_1 \) in exchange for \( K_2 \) units of the asset \( X_2 \), define the two M-Binaries \( V^{(1)} \) and \( V^{(2)} \) by setting \( N = n = 2, M = m = 1, i(t) = i, \hat{k}(k) = 1 \) and

\( \alpha^{(1)} = \binom{1}{0} \quad S^{(1)} = 1 \quad A^{(1)} = (1-1) \quad a^{(1)} = \frac{K_2}{K_1} \\
\alpha^{(2)} = \binom{0}{1} \quad S^{(2)} = 1 \quad A^{(2)} = (1-1) \quad a^{(2)} = \frac{K_2}{K_1} \)

Using (4.52) to calculate the value of \( K_1 V_t^{(1)} - K_2 V_t^{(2)} \) yields the exchange option pricing formula of Theorem 4.7.

*Options on the discrete geometric mean.* These derivatives give the holder the right to exchange the geometric mean of the asset price observed at discrete points in time \( T_k \), i.e.

\(\bar{X}_{\text{Geo}}(T_{\bar{N}}) = \sqrt[\bar{N}]{\prod_{k=1}^{\bar{N}} X(T_k)}\) (4.62)

for either a cash amount (the “fixed strike” case) or the value of the underlying asset at maturity (the “floating strike” case). The time \( T_N \) payoff is thus given by

\(\left( \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} - K \right) \mathbb{I} \left\{ \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} > K \right\}\) (4.63)

and

\(\left( X(T_{\bar{N}}) - K \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} \right) \mathbb{I} \left\{ X(T_{\bar{N}}) > K \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} \right\}\) (4.64)

respectively. If the option already has been in existence for a while and the current geometric mean is \(\bar{X}_{\text{Geo}}(t)\) based on \(\bar{N}\) observations, then, supposing that there are still \( N \) observations to follow, (4.62) becomes

\(X_{\text{Geo}}(T_{\bar{N}}) = (X_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} \prod_{k=1}^{\bar{N}} X(T_k)^{\frac{1}{\pi+N}}\) (4.65)

and the payoff expressions change accordingly. For this latter, more general case, we write the price of a fixed strike geometric average option as

\((\bar{X}_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} V_t^{(1)} - K V_t^{(2)}\) (4.66)

and the floating strike geometric average option as

\(V_t^{(1)} - K(\bar{X}_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} V_t^{(2)}\) (4.67)

where the inputs for (4.52) to calculate \( V_t^{(1)} \) and \( V_t^{(2)} \) in each of the two cases are given in Table 4.1.

*Forward start options.* These are options expiring at some time \( T_2 \), the exercise price of which is set equal to the observed asset price \( X_1(T_1) \) at some (pre-determined) future date \( T_1 < T_2 \). The time \( T_2 \) payoff of a forward start call is thus

\(\max(X_1(T_2) - X_1(T_1), 0)\)

and the Skipper/Buchen inputs are \( N = 1, M = n = 2, m = 1, \bar{i}(i) = 1, \bar{k}(k) = k \),

\(S = 1 \quad A = (-1 \ 1) \quad a = 1\)

| | Fixed strike | | Floating strike | |
|---|---|---|---|---|
| | V<sup>(1)</sup> | V<sup>(2)</sup> | V<sup>(1)</sup> | V<sup>(2)</sup> |
| # of assets N = | 1 | | 1 | |
| Payoff dimension n = | $\bar{N}$ | | $\bar{N}$ | |
| # of observation times M = | $\bar{N}$ | | $\bar{N}$ | |
| Exercise dimension m = | 1 | | 1 | |
| Asset index mapping \(\tilde{i}(i) = \) | 1 | | 1 | |
| Time index mapping \(\tilde{k}(k) = k \) | k | | k | |
| Payoff powers \(\alpha\) | $\frac{1}{N+\bar{N}}$ | 0 | $\alpha_{\bar{N}} = 1$<br>$\alpha_{i \neq \bar{N}} = 0$ | $\frac{1}{N+\bar{N}}$ |
| Sign matrix S | 1 | 1 | 1 | 1 |
| Indicator powers A | $\frac{1}{N+\bar{N}}$ | $\frac{1}{N+\bar{N}}$ | $A_{1,\bar{N}} = 1 - \frac{1}{\bar{N}}$<br>$A_{1,j \neq \bar{N}} = -\frac{1}{\bar{N}}$ | $A_{1,\bar{N}} = 1 - \frac{1}{\bar{N}}$<br>$A_{1,j \neq \bar{N}} = -\frac{1}{\bar{N}}$ |
| Thresholds a | $K(\bar{X}_{\text{Geo}}(t))^{\frac{N}{N+\bar{N}}}$ | $K(\bar{X}_{\text{Geo}}(t))^{-\frac{\bar{N}}{N+\bar{N}}}$ | $K(\bar{X}_{\text{Geo}}(t))^{\frac{N}{N+\bar{N}}}$ | $K(\bar{X}_{\text{Geo}}(t))^{-\frac{\bar{N}}{N+\bar{N}}}$ |

Table 4.1 Inputs to calculate the price of fixed and floating strike discretely monitored geometric average options using the Skipper/Buchen formula.

and the payoff powers are, respectively,

\(\alpha^{(1)} = \binom{0}{1} \text{ and } \alpha^{(2)} = \binom{1}{0}\)

for M-Binaries \(V^{(1)}\) and \(V^{(2)}\) in the time \(t\) option price given by

\(S(V_t^{(1)} - V_t^{(2)})\)

For the forward start put, all inputs remain the same, with the exception of \(S = -1\).

### 4.3.3 M-Binaries with higher exercise dimensions

Discretely monitored barrier options. The payoff indicator functions for these options condition on whether the underlying asset price breached a pre-set barrier at any of the monitoring times over the life of the option. For example, the payoff of a down-and-out call option on asset \(X_1\) with strike \(K\) and barrier \(H\) can be written as

\((X(T_M) - K)\mathbb{I}\{X(T_M) > K\} \prod_{k=1}^M \mathbb{I}\{X(T_k) > H\} \quad (4.68)\)

i.e., the option has the same payoff as a European call option if and only if the asset price was above the barrier at all monitoring times (otherwise the option is "knocked out" and worthless). The exercise dimension of this option is thus \(m = M + 1\).

Conversely, if the option pays only if the asset price was below the barrier at all monitoring times, one speaks of an up-and-out option. Since both the up-and-out and down-and-out could either be a call or a put, we have a total of four different "out" options, the Skipper/Buchen inputs for which are given in Tables 4.2 and 4.3.

Alternatively, instead of being "knocked out," an option could be "knocked in," i.e. the option has the same payoff as a European option if and only if the barrier was breached at at least one of the monitoring times. This condition does not fit the M-Binary framework. However, the observation that the sum of a knock-out option and the corresponding knock-in option is equal to the corresponding standard option, e.g.

down-and-out call + down-and-in call = standard European call

allows the knock-in options to be priced as the difference of the standard option and a knock-out option, thus allowing us to price all eight possible barrier options.

21 Strictly speaking, this then requires a very high dimensional multivariate normal distribution to evaluate, but this can be reduced by focusing only on the most significant eigenvalues of the covariance matrix (see Section 4.4). In the limit, for continuously monitored barriers, the resulting formula can be expressed in terms of the cumulative distribution function of the univariate standard normal distribution (see Section 4.3.5).
