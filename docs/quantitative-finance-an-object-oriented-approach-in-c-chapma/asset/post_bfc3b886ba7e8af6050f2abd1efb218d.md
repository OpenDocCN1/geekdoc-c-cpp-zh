
- the present value of the underlying asset $S$ times the risk neutral probability (using $S$ as the numeraire) that the option will be exercised and
- the present value of the strike price times the risk neutral probability (using the riskless asset as the numeraire) that the option will be exercised.

**Remark 3.11** For a fixed time horizon $T$, Cox, Ross and Rubinstein (1979) set the period length $\Delta t = T/n$ and

$$
u = e^{\sigma\sqrt{\Delta t}} \qquad d = e^{-\sigma\sqrt{\Delta t}} \qquad R = e^{r\Delta t} \tag{3.13}
$$

where $\sigma$ is the per annum volatility of the underlying asset and $r$ is the continuously compounded interest rate. If $S_0$ is the initial stock price, the stock price at time $T$ is given by

$$
u^i d^{n-i} S_0 = \exp\{\ln S_0 + i \ln u + (n-i) \ln d\} \tag{3.14}
$$

where $i$ is the (random) number of “up” moves in the binomial model. We have

$$
i \ln u + (n-i) \ln d = 2i\sigma\sqrt{\Delta t} - n\sigma\sqrt{\Delta t} \tag{3.15}
$$

and, using the properties of the binomial distribution,

$$
E[2i\sigma\sqrt{\Delta t} - n\sigma\sqrt{\Delta t}] = 2\sigma\sqrt{T}\sqrt{np} - \sigma\sqrt{T}\sqrt{n} \tag{3.16}
$$

$$
\text{Var}[2i\sigma\sqrt{\Delta t}] = 4\sigma^2 T p(1-p) \tag{3.17}
$$

By the Central Limit Theorem, as $n$ tends to infinity, the distribution of $2i\sigma\sqrt{\Delta t}$ will approach a normal distribution with matching mean and variance, i.e.

$$
\lim_{n \to \infty} E[2\sigma\sqrt{\Delta t}i - n\sigma\sqrt{\Delta t}] = \lim_{n \to \infty} \sigma\sqrt{T}\sqrt{n} \frac{2(e^{\frac{\sigma}{\sqrt{n}}\sqrt{T}} - e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}) - e^{\sigma\frac{\sqrt{T}}{\sqrt{n}}} + e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}}{e^{\frac{\sigma}{\sqrt{n}}\sqrt{T}} - e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}} = \lim_{\Delta t \to 0} \sigma T \frac{2e^{r\Delta t} - e^{\sigma\sqrt{\Delta t}} - e^{-\sigma\sqrt{\Delta t}}}{\sqrt{\Delta t}(e^{\sigma\sqrt{\Delta t}} - e^{-\sigma\sqrt{\Delta t}})} \tag{3.18}
$$

5 See e.g. Kendall and Stuart (1969).

and using L'Hôpital's Rule⁶

$$
= \sigma T \lim_{\Delta t \to 0} \frac{2re^{\Delta t} + (e^{-\sigma \sqrt{\Delta t}} - e^{\sigma \sqrt{\Delta t}})\frac{1}{2}\sigma \Delta t^{-\frac{1}{2}}}{\frac{1}{2}\Delta t^{-\frac{1}{2}}(e^{\sigma \sqrt{\Delta t}} - e^{-\sigma \sqrt{\Delta t}}) + \sqrt{\Delta t}(e^{\sigma \sqrt{\Delta t}} - e^{-\sigma \sqrt{\Delta t}})\frac{1}{2}\sigma \Delta t^{-\frac{1}{2}}} \tag{3.19}
$$

Furthermore, again using L'Hôpital's Rule, we can write

$$
\lim_{\Delta t \to 0} \frac{e^{\sigma \sqrt{\Delta t}} - e^{-\sigma \sqrt{\Delta t}}}{\sqrt{\Delta t}} = \lim_{\Delta t \to 0} \frac{(e^{\sigma \sqrt{\Delta t}} + e^{-\sigma \sqrt{\Delta t}})\frac{1}{2}\sigma \Delta t^{-\frac{1}{2}}}{\frac{1}{2}\Delta t^{-\frac{1}{2}}} = 2\sigma \tag{3.20}
$$

so using the properties of limits, (3.18) becomes

$$
\lim_{n \to \infty} E[2i\sigma \sqrt{\Delta t} - n\sigma \sqrt{\Delta t}] = \sigma T \frac{2r - \sigma^2}{\sigma + \sigma} = rT - \frac{1}{2}\sigma^2 T \tag{3.21}
$$

Similarly, under \(\tilde{p}\)

$$
\lim_{n \to \infty} \tilde{E}[2i\sigma \sqrt{\Delta t} - n\sigma \sqrt{\Delta t}] = rT + \frac{1}{2}\sigma^2 T \tag{3.22}
$$

and under \(p\) as well as \(\tilde{p}\)

$$
\lim_{n \to \infty} \text{Var}[2i\sigma \sqrt{\Delta t}] = \sigma^2 T \tag{3.23}
$$

Thus

$$
\lim_{n \to \infty} \sum_{i=0}^n \binom{n}{i} \tilde{p}^i (1 - \tilde{p})^{n-i} = N(h_1) \tag{3.24}
$$

$$
\lim_{n \to \infty} \sum_{i=0}^n \binom{n}{i} p^i (1 - p)^{n-i} = N(h_2) \tag{3.25}
$$

where \(N(\cdot)\) is the cumulative distribution function of the standard normal distribution and

$$
h_{1,2} = \frac{\ln \frac{S}{K} + (r \pm \frac{1}{2}\sigma^2)T}{\sigma \sqrt{T}} \tag{3.26}
$$

So (3.12) becomes

$$
C = SN(h_1) - Ke^{-rT}N(h_2) \tag{3.27}
$$

Thus the limit of the Cox, Ross and Rubinstein (1979) option pricing formula is the well-known Black and Scholes (1973) formula. In fact, when one considers not just the terminal distribution, but the entire binomial price process, it

⁶ For the present calculation, we use the version of L'Hôpital's Rule which states that if f and g are differentiable functions on an open interval containing x₀, with g'(x) ≠ 0 for all x in the interval, and if

$$
\lim_{x \to x_0} f(x) = \lim_{x \to x_0} g(x) = 0 \quad \text{and} \quad \lim_{x \to x_0} \frac{f'(x)}{g'(x)} = c,
$$

then

$$
\lim_{x \to x_0} \frac{f(x)}{g(x)} = c.
$$

can be shown that by the Functional Central Limit Theorem$^7$ the price process converges to the geometric Brownian motion underlying the Black/Scholes model discussed in Chapter 4. In this sense, the binomial lattice represents one possible numerical method to calculate, say, American put option prices in the Black/Scholes model.

## 3.2.4 Dividend-paying assets in the binomial model

Many real-life assets pay the holder an income stream over time; e.g. stocks pay dividends, instruments in a foreign currency earn interest and holding a commodity can incur a storage cost (generating a negative income). Stock indices are portfolios of the component stocks, and their dividend payments are typically aggregated into a *dividend yield* assumed to be paid continuously.

In order to maintain market completeness (permitting us to price options by arbitrage arguments), we assume that any cashflows generated by the underlying asset are deterministic. For this, there are three common modelling choices:

- 1. A dividend yield paid continuously (expressed in terms of either simple or continuous compounding).
- 2. Proportional dividends paid at discrete points in time.
- 3. Fixed dividends paid at discrete points in time.

It is relatively straightforward to deal with dividend yields in the existing model framework. Given a dividend yield $y_d$, define

$D = 1 + \Delta t y_d$ (3.28)

for simple compounding, or

$D = e^{y_d \Delta t}$ (3.29)

for continuous compounding, for each period of length $\Delta t$. Then, if dividends are reinvested, the value of one share with price $S$ at the beginning of a period becomes either $uSD$ or $dSD$ at the end of the period. The absence of arbitrage requires

$S = \frac{1}{R}(puSD + (1-p)dSD)$ (3.30)

\(\Longleftrightarrow p = \frac{R-d}{u-d}\) (3.31)

i.e. dividend yields can be incorporated into the existing binomial framework by simply adjusting the risk neutral probabilities.

Suppose now that instead of receiving a dividend each period, discrete dividends are received only at set points in time. Maintaining the absence of arbitrage in the model, with the risk-neutral probabilities unchanged, this means that the share price drops by the amount of the dividend per share when the stock goes ex-dividend. This means that a recombining lattice can only be constructed for the case of dividends proportional to the share price: Given a dividend \(\delta_t\) at time \(t_i\), consider

\((S(t_{i-1})u)(1-\delta_t)d = (S(t_{i-1})d)(1-\delta_t)u\) (3.32)

i.e. the left hand side, representing an “up” move in the stock price from time \(t_{i-1}\) to \(t_i\) and a “down” move from \(t_i\) to \(t_{i+1}\), is equal to the right hand side, representing a “down” move followed by an “up” move. Thus the lattice recombines. This property is lost if the dividend is given as a fixed absolute amount, i.e.

\((S(t_{i-1})u - \delta_t)d \neq (S(t_{i-1})d - \delta_t)u\) (3.33)

This substantially increases the number of nodes required for a given refinement of the time line. Therefore it is best to deal with this case using other methods.

## 3.3 Defining a general lattice model interface

As described in Section 3.2.2, the general method to price a contingent claim such as an option in a binomial lattice model is to calculate the payoff in each state at maturity and then “roll back” this payoff through the lattice by calculating discounted expected values in each time step, possibly applying additional conditions along the way (such as for example the early exercise condition in the case of an American option). In Listing 3.1, we define a class BinomialLattice^8, which represents a generic binomial lattice model and supplies public member functions performing these tasks.

The constructor takes the parameters needed to set up the model: An object encapsulating relevant characteristics of the underlying asset S, the constant continuously compounded rate of interest r, the time horizon T and the number of time points N (this includes the initial time point t0 = 0, so the number of time steps is n = N − 1). Since by Remark 3.11 the binomial lattice can be seen as a discretisation of a Black and Scholes (1973) model, the underlying asset is represented by an instance of the class BlackScholesAsset^9, which can be queried for properties such as the time zero (“today”) asset value and the asset’s (deterministic) volatility σ.

The member function apply_payoff(i, f) applies the payoff function f to the underlying in each node in period i. The payoff function is represented as a boost::function object taking a double argument and returning a double.^10 The payoff can then be “rolled back” from the i-th period to period 0 using the member function rollback() and the time zero option value can be read using the member function result(). In Listing 3.2, a European call option
