where \(\mu\) and \(b\) are given by the following formulae

\(\mu(t, T) = f(t, t) - \alpha^*(t, T) + \frac{1}{2}[\sigma^*(t, T)]^2, \quad b(t, T) = -\sigma^*(t, T) \quad (8.5)\)

and for any \(t \in [0, T]\) we have

\(\alpha^*(t, T) = \int_t^T \alpha(t, u) du \quad , \quad \sigma^*(t, T) = \int_t^T \sigma(t, u) du\)

To derive the forward rate dynamics under the spot martingale measure, i.e. the equivalent martingale measure \(\mathbf{P}_\beta\) associated with the numeraire

\(\beta(t) = \exp \left\{ \int_0^t r(s) ds \right\} \quad (8.6)\)

note that the bond price dynamics must be

\(dB(t, T) = B(t, T)(r(t) dt - \sigma^*(t, T) dW_\beta(t)) \quad (8.7)\)

where \(W_\beta\) is a standard Brownian motion under \(\mathbf{P}_\beta\), and so under this measure

\(\alpha^*(t, T) = \frac{1}{2}[\sigma^*(t, T)]^2 \quad (8.8)\)

Differentiating with respect to \(T\) on either side of (8.8) yields \(\alpha(t, T)\) in terms of \(\sigma(t, \cdot)\), and so the forward rate satisfies

\(df(t, T) = \sigma(t, T)\sigma^*(t, T) dt + \sigma(t, T) dW_\beta(t) \quad (8.9)\)

The continuously compounded short rate is given by

\(r(t) = f(0, t) + \int_0^t \sigma(u, t) \sigma^*(u, t) du + \int_0^t \sigma(u, t) dW_\beta(u) \quad (8.10)\)

# 8.2 Gauss/Markov HJM

The most tractable — in the sense of ease of derivation of closed-form pricing formulas for interest rate derivatives — of the models within the HJM framework is one in which the volatility function \(\sigma(t, T)\) is specified in such a way that \(\sigma(t, T)\) is a deterministic function of process time \(t\) and maturity \(T\), and the model is *Markovan*$^4$ with respect to a limited set of state variables, say just \(r(t)\) in the one-factor case. To achieve the desired properties, set

\(b_i(t, T) = \frac{\nu_i(t)}{a_i} (e^{-\alpha_i(T-t)} - 1) \quad \forall t \le T \le T^* \quad (8.11)\)

$^4$ A stochastic process X has the Markov property (i.e. is *Markovian*) with respect to a probability measure Q if for all \(s \le t \le T^*\) \(Eq[h(X(t))|\mathcal{F}_s] = Eq[h(X(t))|X(s)]\) for any (bounded Borel-measurable) function \(h : \mathbf{R} \to \mathbf{R}\) Note that, in general, this is a measure-dependent property.