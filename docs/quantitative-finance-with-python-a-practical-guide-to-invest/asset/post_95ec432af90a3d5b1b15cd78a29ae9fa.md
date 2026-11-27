
forward rate is a martingale and then will employ Girsanov's theorem to calculate the drift terms of the additional forward rates. The LMM setup is generic enough to support various underlying SDEs in (13.45). Having said that, we must choose a set of dynamics such that the problem is tractable as a unified model. In the following sections, we provide an overview for how a Libor Market Model would be implemented in the case of log-normal and SABR dynamics, respectively. All of the details and practicalities of LMM implementations are beyond the scope of this book, instead the goal here is to provide a foundation and some intuition. Interested readers should consult [164] for more details.

### 13.10.2 Log-Normal Libor Market Model

Specifying log-normal dynamics leads to the following dynamics in LMM:

$$dF_t^i = \mu_i(t)dt + \sigma_t^i F_t^i dW_i(t)$$ (13.46)

where each forward rate would have a separate volatility, $\sigma_t^i$. When working with a log-normal LMM a set of $\sigma_t^i$'s need to be specified for each forward rate. Additionally, the correlations between each forward rate will also need to be specified:

$$\rho_{i,j} = Cov(dW^i(t), dW^j(t))$$ (13.47)

In practice, we will need to fit these parameters to a set of market data, as we saw in the calibration section of 9.

This choice of dynamics has many attractive properties, most notably analytical tractability. Additionally, use of a log-normal LMM will lead to Black's formula in (13.26) for pricing caplets & floorlets. Conversely, although a log-normal implementation will be useful for modeling the at-the-money volatility surface, it will not enable us to recover realistic market skews which will prevent us from fitting the entire volatility cube. To do this, a stochastic volatility model, such as SABR, can be used.

### 13.10.3 SABR Libor Market Model

The market standard for modeling the interest rate volatility cube is a Libor Market Model where each underlying forward rate is governed by a SABR model. In comparison to the log-normal LMM mentioned in the previous section, the advantage of SABR underlying dynamics is in their ability to match volatility smiles for the underlying Libor rates. In order to use SABR in the context of a unified Libor Market Model, we not only need to be able to solve one-dimensional SABR problems, we also need to be able to connect the SABR processes for the different forwards.

Fortunately, Rebonato and others [164] have created an enhanced SABR model that does just this: it connects the individual SABR models of the underlying forwards into a multi-dimensional model for all underlying rates. The SABR/LMM model is defined by the following SDEs:

```
dF_t^i = \sigma_t F_t^{\beta^i} dW_t^i

d\sigma_t = \alpha^i \sigma dZ_t^i

Cov(dW_t^i, dZ_t^i) = \rho^i dt

Cov(dW_t^i, dW_t^j) = \Omega_{i,j}

Cov(dZ_t^i, dZ_t^j) = \Theta_{i,j}
```

We know that the classic SABR model is defined by the model parameters \(\alpha\), \(\beta\), \(\rho\) and \(\sigma_0\). In the case of a SABR/LMM we have a much richer parameterization. In particular, we have the classic SABR parameters for each forward rate, \(\alpha^i\), \(\beta^i\), \(\rho^i\) and \(\sigma_0^i\). We also have a correlation structure of different forward rates and different volatilities. Lastly, we have the cross correlation between forward rates and volatilities. In some cases this will consist of a traditional SABR correlation parameter (\(\rho\)), but not in all cases.

To make the problem more tractable, we generally specify a set of parsimonious functions that reduce the number of required parameters. For example, as intuitively it makes sense for correlations to be highest for rates closest together on the curve, we might specify a one or two parameter decay function that defines the entire correlation matrix. Lastly, recall that each forward rate will potentially have a different drift term depending on the T-Forward measure we are working in.

### 13.10.4 Valuation of Swaptions in an LMM Framework

Because the stochastic variables in our LMM framework are the same underlying Libor rates that caps/floors are based, pricing of caps & floors in an LMM will be seamless. To see this, recall that the pricing equation for caps can be written as:

```
C(K) = \sum_i \{ \delta_i P(0, T_i + \delta) \mathbb{E} [(F_{T_i} - K)^+] \} (13.48)
```

Pricing of caps requires modeling the underlying \(F_T\)'s as stochastic variables, which is exactly what we do in LMM. Further, because caps are a basket of options, we can price each caplet separately. Importantly this means we can work in a different numeraire for each caplet and do not have to worry about drift terms when pricing caps via LMM.

Swaptions, however, turn out to be more challenging as the annuity numeraire is not accessible to us given the way we defined the dynamics. Instead we will have to price swaptions in a single T-Forward measure.\(^{18}\) Recall that the swap rate can be written as:

```
S(t, T) = \frac{\sum_{i=1}^N \delta_i L_i D(t, t_i)}{\sum_{i=1}^N \delta_i D(t, t_i)} (13.49)
```

We can see that a swap rate is essentially an option on a basket of Libors, but the discount factor terms are also stochastic and will move with the underlying stochastic Libor rate processes. As a result, swaptions are considered exotic options in the context of a LMM. To price them we can either resort to simulation methods or rely on an approximation. A simulation approach poses significant challenges in the context of calibration to market data and is therefore often not efficient enough. Instead, we can freeze the discount factor terms and try to create a more efficient approximation. If we freeze the discount factor terms the equation above becomes:

$$S(T, T) = \sum_{i=1}^N \omega_{t_i} L_{t_i}$$ (13.50)

where \(\omega_{t_i} = \frac{\delta_{t_i} D(t, t_i)}{\sum_{i=1}^N \delta_{t_i} D(t, t_i)}\) is set to an initial value using the current yield curve and then assumed to be constant.

Here we can see that under this assumption the swap rate is just a weighted combination of Libor rates, which we have already modeled as part of our LMM. To proceed, we can then create an approximation for what the dynamics of this weighted combination of Libors would be. Rebonato [164] shows that the dynamics will still follow a SABR model and provide estimates for \(\beta, \alpha, \rho\) and \(\sigma_0\) for each swap rate.

## 13.11 EXOTIC OPTIONS

### 13.11.1 Spread Options

Spread options are options on the difference between two rates. These types of options are a key component of the exotic options market and are traded exclusively over-the-counter. Spread options provide investors with a direct mechanism to bet on the slope of the yield curve, which is of direct interest to participants in terms of hedging and also expressing their macroeconomic views. Call spread options are called caps, whereas put spread options are referred to as floors. As an example, a common spread option might be a 1y 2s30s option. This would indicate that the option expires in one-year, and the payout would be based on the 30 year swap rate less the two year swap rate.

As spread options are options on the difference of two random variables, their valuation will clearly depend on the correlation between these rates. To see the intuition behind pricing spread options, recall that for two random variables \(X\) and \(Y\), the volatility of their difference, \(X - Y\), can be written as:

$$\sigma_{x-y} = \sigma_x + \sigma_y - 2\rho\sigma_x\sigma_y$$ (13.51)

This relationship is exact under certain assumptions, but does not account for the volatility smile (among other things). Regardless of whether or not the formula is an accurate approximation, which will depend on market behavior, it does provide intuition on how spread options operate. In particular, we can see that the higher the correlation between the underlying swap rates, the lower the volatility and consequently the cheaper the spread option. So, as a result, spread options are naturally correlation products, and all else equal a buyer of a spread option will benefit from more dispersion, and lower correlation. Spread options can either be priced via a term-structure model, such as SABR/LMM, or can be priced using a bi-variate copula approach.

### 13.11.2 Bermudan Swaptions

Bermudan swaptions (Berms) are some of the most complicated interest rate derivatives and present a huge modeling challenge for quants. They tend to be illiquid instruments that are traded over-the-counter. In many ways, Bermudan swaptions are an outstanding issue in rate modeling today, where different models may lead to different prices. As such, there is no single market standard pricing model. Berms are American style options that allow exercise on a pre-determined set of dates. Further complicating these instruments is the fact that at each exercise date the underlying swap that is exercised into is different.

Properly modeling the underlying exercise decision, in addition to modeling the multiple possible underlyings, is one of the harder problems quants face in rates. To value a Bermudan swaption accurately, we need a model that calibrates the entire volatility cube and understands the connection between the different potential underlyings. This can be done via a short rate model or alternatively via a Libor Market Model. Even still, most models have difficulty matching market traded Bermudan swaption prices. Model prices for Berms tend to be persistently higher than market prices, implying more optionality than is priced into the market. As a result, a common technique employed by market participants to match Berm prices is to remove certain exercise decisions, therefore reducing the optionality from the model. While this is conceptually unsatisfying, it does enable participants to match market prices for Berms.

A common Berm structure is a 5 yr no-call 30 yr Berm, which means that the first potential exercise opportunity is 5 years out, at which point additional exercise decisions would occur periodically, for example on a semi-annual or annual basis. Importantly, the length of the swap that is exercised into in this example is 30 years less the time to exercise. This means that the longer that the investors wait to exercise their Berm, the shorter the tenor of the swap that they will receive. This creates an incentive to exercise the Berm sooner, otherwise the annuity of the swap will decrease making the swap less valuable. Conversely, the residual optionality in the Berm will incentivize investors to delay exercise, creating an interesting trade-off.

As valuing Bermudan Swaptions requires valuation of an American style exercise decision, it is most natural to use a tree or PDE approach. This is because, traditionally, we calculate an optimal exercise policy for an American option involves backward induction. In this case we work backward and compare the continuation value of the option to the exercise value. However, given the dimensionality of an interest rate curve, this type of approach is not tractable and we must almost
