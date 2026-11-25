
volatility skew and smile), is to allow volatility to evolve stochastically. 16 Following Wilmott (2000), one might specify the dynamics of the underlying asset $S(t)$ as

\[
dS(t) = \mu(t)S(t)dt + \sigma(t)S(t)dW(t) \quad (6.34)
\]

and assume that volatility \(\sigma(t)\) follows the stochastic differential equation

\[
d\sigma(t) = p(S(t), \sigma(t), t)dt + q(S(t), \sigma(t), t)dW_2(t) \quad (6.35)
\]

with the quadratic variation of the two driving Brownian motions given by

\[
<dW_1, dW_2> = \rho dt
\]

Given an additional asset V, the time t price of which depends on current volatility \(\sigma(t)\), one can proceed analogously to the derivation of the Black-Scholes PDE (4.9) in Section 4.2.1. For some derivative financial instrument \(C(t, S(t), \sigma(t))\), construct a portfolio \(V\) long one unit of \(C\), short \(\Delta\) units of \(S\), and short \(\Delta_1\) units of \(V_1\). The change in value of this portfolio is given by

\[
\begin{aligned}
dV = \bigg(& \partial_1 C(t, S(t), \sigma(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t), \sigma(t)) S(t)^2 \sigma^2 \\
& + \partial_{2,3} C(t, S(t), \sigma(t)) \rho \sigma(t) q(t) S(t) \\
& + \frac{1}{2} \partial_{3,3} C(t, S(t), \sigma(t)) q^2(S(t), \sigma(t), t) \bigg) dt \\
- \Delta_1 \bigg(& \partial_1 V_1(t, S(t), \sigma(t)) + \frac{1}{2} \partial_{2,2} V_1(t, S(t), \sigma(t)) S(t)^2 \sigma^2 \\
& + \partial_{2,3} V_1(t, S(t), \sigma(t)) \rho \sigma q(t) S(t) \\
& + \frac{1}{2} \partial_{3,3} V_1(t, S(t), \sigma(t)) q^2(S(t), \sigma(t), t) \bigg) dt \\
+ \bigg(& \partial_2 C(t, S(t), \sigma(t)) - \Delta_1 \partial_2 V_1(t, S(t), \sigma(t)) - \Delta \bigg) dS(t) \\
+ \bigg(& \partial_3 C(t, S(t), \sigma(t)) - \Delta_1 \partial_3 V_1(t, S(t), \sigma(t)) \bigg) d\sigma(t) \quad (6.36)
\end{aligned}
\]

Choosing \(\Delta\) and \(\Delta_1\) to solve

\[
\begin{aligned}
\partial_2 C(t, S(t), \sigma(t)) - \Delta_1 \partial_2 V_1(t, S(t), \sigma(t)) - \Delta &= 0 \\
\partial_3 C(t, S(t), \sigma(t)) - \Delta_1 \partial_3 V_1(t, S(t), \sigma(t)) &= 0
\end{aligned}
\]

16 An alternative would be to assume a jump-diffusion process for the underlying stock price. In either case, an option can no longer be replicated by a dynamic hedging strategy in the underlying and a riskless asset alone - to complete the market, further tradeable instruments are required. There is surprisingly little literature on this, with a notable exception of the work of Carr and Schoutens (2007), who extend the stochastic volatility model of Heston (1993) to allow for jumps to derive closed form pricing formulas for options involving credit default swaps and variance swaps as hedge instruments in addition to the underlying and a riskless asset.

eliminates all randomness in (6.36). In this case, the terms involving \(dS(t)\) and \(d\sigma(t)\) in (6.36) are zero, leaving only the terms involving \(dt\). Additionally assuming a constant risk-free interest rate \(r\), we must have

\[
dV = \dots dt = rVdt - rC(t, S(t), \sigma(t))dt - \Delta S(t) dt - \Delta_1 V_1(t, S(t), \sigma(t))dt \quad (6.37)
\]

Wilmott (2000) notes that one can collect all terms involving \(C\) on the left-hand side and all terms involving \(V_1\) on the right-hand side, i.e. (shortening notation by omitting function arguments)

\[
\frac{\partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma S \partial_{2,3} C + \frac{1}{4}q^2 \partial_{3,3} C + rS \partial_2 C - rC}{\partial_3 C} = \dots \quad (6.38)
\]

and therefore, since \(C\) and \(V_1\) will be derivative financial instruments with different contract specifications, both sides can only be functions of the independent variables \(S\), \(\sigma\) and \(t\). This can be expressed as

\[
\partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma S \partial_{2,3} C + \frac{1}{2}q^2 \partial_{3,3} C + rS \partial_2 C - C = \Psi(S, \sigma, t) \partial_3 C \quad (6.39)
\]

This function \(\Psi\) can be expressed in terms of a market price of volatility risk (which could be calibrated to observed option prices). Again following Wilmott (2000), consider a position in \(C(t, S(t), \sigma(t))\) which is delta-hedged against changes in the value of underlying asset \(S\) only, i.e.

\[
V = C(t, S(t), \sigma(t)) - \Delta S(t).
\]

The change in this portfolio value is

\[
dV = \left( \partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma q S \partial_{2,3} C + \frac{1}{2}q^2 \partial_{3,3} C \right) dt + (\partial_2 C - \Delta) dS + \partial_3 C d\sigma \quad (6.40)
\]

with \(\Delta = \partial_2 C\). Comparing the change in \(V\) with what a risk-free investment of the same value would earn results in

\[
dV - rV dt = \left( \partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma q S \partial_{2,3} C + \frac{1}{2}q^2 \partial_{3,3} C - rS \partial_2 C - rC \right) dt + \partial_3 C d\sigma = \Psi(S, \sigma, t) \partial_3 C dt + (p dt + q dW_2(t)) \partial_3 C \quad (6.41)
\]

Defining a function \(\lambda\) by

\[
\lambda(S, \sigma, t) = \frac{\Psi(S, \sigma, t) + p(S, \sigma, t)}{q(S, \sigma, t)}
\]

we have

\[
dV - rV dt = (\lambda(S, \sigma, t) dt + q(S, \sigma, t) dW_2(t)) \partial_3 C(t, S, \sigma)
\]

Thus for every unit of volatility risk, represented by the diffusion term $dW_2(t)$, there are $\lambda(S, \sigma, t)$ units of expected return above the risk-free rate. It is in this that $\lambda(S, \sigma, t)$ can be interpreted as the market price of volatility risk, if the model dynamics (6.34)-(6.35) were specified under the objective (real-world) probability measure.

Within this general framework, due to its tractability, the model of Heston (1993) has found widespread application. As the model is typically calibrated to option prices observed in the market and used primarily to price more exotic instruments relative to the market, it is usually set up directly under the risk neutral measure, rather than under the objective measure. In this case, the dynamics of the underlying asset $S(t)$ are given by

\[
dS(t) = r(t)S(t)dt + \sqrt{V(t)}S(t)dW_1(t) \quad (6.42)
\]

where \(r(t)\) is the (deterministic) continuously compounded short rate of interest and \(V(t)\) follows a Cox, Ingersoll and Ross (1985)-type “square root” process

\[
dv(t) = k(\theta - v(t))dt + \eta\sqrt{v(t)}dW_2(t) \quad (6.43)
\]

\(k\) is the speed of mean reversion of \(v(t)\) to its long-run mean \(\theta\), and \(\eta\) is the “volatility of volatility” parameter.

In the original work of Heston (1993), a semi-analytical pricing formula for standard European options is derived using a Fourier transform technique. However, the characteristic function derived by Heston can be difficult to integrate numerically due to discontinuities. Also using Fourier transforms, Gatheral (2006) derives an equivalent semi-analytical pricing formula in which the characteristic function to be integrated numerically seems to be continuous over the full range of integration, though a rigorous mathematical proof — that it is indeed always continuous — remains outstanding.

Let us focus on the solution presented by Gatheral (2006). Define $x$ as the logarithmic forward moneyness of the option, i.e. at time $t$ with option maturity $T$ and strike $K$, we have

\[
x := \ln \left( \frac{F_{K,T}}{K} \right)
\]
\[
F_{t,T} = \frac{S(t)}{B(t,T)}
\]

where $B(t,T)$ is the time $t$ price of a zero bond maturing in T. The Heston model satisfies the requisite technical conditions for the existence of a spot risk neutral measure (associated with taking the continuously compounded savings account as the numeraire) as well as the equivalent martingale measure associated with taking the underlying $S(t)$ as the numeraire, and thus forward price of a European call option can be represented as

\[
\hat{C}(x, v, \tau) = K(e^x P_1(x, v, \tau) - P_0(x, v, \tau)) \quad \tau := T - t \quad (6.44)
\]

where $P_0$ is the probability of exercise under the spot risk neutral measure and $P_1$ is the probability of exercise under the equivalent martingale measure
