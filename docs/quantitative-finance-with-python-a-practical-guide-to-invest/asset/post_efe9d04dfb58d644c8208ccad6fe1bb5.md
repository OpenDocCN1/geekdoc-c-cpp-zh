
exchange rates at the expiry of the dual digital. Similarly, a put dual digital can be written as:

$p_0 = \tilde{\mathbb{E}} \left[ e^{-rT} 1_{S_T > K_1} 1_{X_T < K_2} \right]$ (15.28)

Note that the barrier on one asset may be above while the other may be below. Dual digitals are European in nature. That is, they are only a function of the value of the two assets at expiry, and are therefore path independent. This makes them simpler to model, however, the introduction of a second asset increases the complexity. The expectation in (15.27) can be written as

$c_0 = e^{-rT} \int_{K_1}^{\infty} \int_{K_2}^{\infty} \phi(S_T, X_T) dS_T dX_T$ (15.29)

Importantly, we can see that, if the joint distribution is known, however, then quadrature techniques can be used to price dual digitals. It is noteworthy that for a dual digital that this would involve a two-dimensional integral and a bi-variate joint distribution. Modeling of dual digitals can also be done via simulation techniques, where we would pick an underlying stochastic process for each underlying exchange rate, as well as some additional correlation parameters. The choice of these parameters is typically obtained via a calibration of each individual exchange rates to the European volatility surface. The additional correlation parameters, however, can be more challenging to model as there is often no market instrument for which to calibrate this correlation. This, coupled with their OTC nature, is one of the main challenges to valuation of dual digitals. In addition to simulation from a given stochastic process such as Heston or Variance Gamma, we could also look to employ a more non-parametric approach. Along these lines, the weighted Monte Carlo framework introduced in chapter 12 is a convenient choice for doing so. Alternatively, copula techniques, which ensure that the marginal densities match while also embedding a correlation structure, can be used. In this case, we would be able to match the risk neutral densities of the individual exchange rates while also embedding a Gaussian, or other correlation structure assumption. More information on copulas can be found in [136].

More generally, just as single asset digital options are tightly linked to the CDF of the risk-neutral distribution for the asset, a dual digital will likely be closely related to the CDF of this two dimensional, joint distribution, which we can see clearly in (15.29). This makes dual digitals an interesting instrument from a quants perspective because they provide us with a mechanism for precisely buying or selling parts of a joint distribution.

## 15.5 INVESTMENT PERSPECTIVE: TRADED STRUCTURES

### 15.5.1 Hedging Currency Risk

Perhaps the most fundamental reason to enter the currency, or FX derivatives market is to hedge existing currency risk. This currency exposure may arise from a firm that operates globally and generates profits in foreign countries. From an asset managers perspective, it also may emanate from equity investments in foreign companies or indices. Investors may then not want to bear the risk that these foreign currencies will depreciate, lessening the value of their investments, or cashflows in their domestic currency. To obviate this, an investor would use the currency markets to implement a hedge. As is the case in other asset classes, the first decision in implementing a hedging strategy is deciding on a single or set of hedging instruments.

In some cases, a simple linear hedge will be effective. In this case, the use of FX forwards is most appropriate. In other cases, investors may want to benefit from appreciation of the foreign currency while still hedging the risk to a depreciation. In this case, options structures, ranging from vanilla options to customized exotic structured products, may be preferred. Options structures have the benefit of a conditional payout, meaning that our return is capped should the value of our hedge go against us. Forward contracts, in contrast, do not have this feature. Conversely, forward contracts do not require an upfront cost, whereas options structures require an initial premium outlay. Thus, there is a trade-off between the two. If we are concerned with the foreign currency appreciating substantially, then the payoff of an options structure may be more appealing than a forward. If we feel the price of this extra optionality is unjustifiably high, however, we would lean toward a forwards contract in lieu of an option.

As an example, consider a US based investor who owns a significant amount of stock in an EUR denominated company. The return to this investor will, of course, be a function of the price appreciation and dividends of the stock. As the investor is US based, however, they will need to convert their profits from EUR to USD in order to utilize them. As such, this investor is exposed to a change in the EURUSD exchange rate. If EUR appreciates relative to USD, meaning the EURUSD rate increases, then the profits will be worth more when converted to dollars. If EUR depreciates, meaning the EURUSD rate decreases, however, the value of the profits converted back to USD will be lower, leading to a worse return for the investor. To avoid this risk of EUR depreciation relative to USD, the investor can lock in the rate at which their future profits are converted at using a forward contract. Alternatively, they can hedge against the EURUSD exchange rate decreasing by buying a put option on EURUSD. If they prefer, they can even make this option a one-touch, barrier, or other exotic structure.

The dynamics of this currency component, along with the equity investment have an interesting interplay that has potential repercussions for such investors making hedging decisions. As we noted above, the return of an equity investment to a foreign investor, $r_f$ is a function of the local return of the equity market, $r_l$, as well as the currency return, $r_c$:

```
$r_f \approx r_l + r_c$ (15.30)
```

Should the foreign investor choose to hedge, their return stream can be written as:

```
$r_f = r_l + h$ (15.31)
```

where $h$ represents the costs of hedging the given currency.

If we assume that currencies have zero expected returns over the long-term, as the currency market is inherently a zero sum game, and ignore hedging costs, then from a return perspective we are indifferent between hedging our currency risk or not. These are both potentially dubious assumptions in practice, but nonetheless it illustrates a key point about hedging currency risk. We can similarly write the volatility, or variance of returns from the perspective of a foreign investor approximately as the variance of the sum of two random variables, as shown below:

\(\sigma_{r_f}^2 \approx \sigma_{r_l}^2 + \sigma_{r_c}^2 + 2\rho\sigma_{r_l}\sigma_{r_c}\) (15.32)

where \(\sigma_{r_f}^2\) is the variance of returns to the foreign investor, \(\sigma_{r_l}^2\) is the variance of returns to the local investor, \(\sigma_{r_c}^2\) is the variance of returns of the currency, and \(\rho\) is the correlation between the return of the currency and return of the local equity market. For the hedged investor, the last two terms would disappear and the variance would simply be a function of the variance of the local equity market.

More generally, we can see that, unsurprisingly the variance of the returns to an unhedged foreign investor depends on the correlation between fx returns and local equity returns. If the two return streams are uncorrelated, then we can see from (15.32) that introducing fx risk increases the variance from a foreign investors perspective relative to a hedged investor. We can also see that the variance to a foreign investor is lowest when the fx and local equity returns are perfectly negatively correlated, and is highest when they are perfectly positively correlated. This means that, ultimately, the attractiveness of hedging currency risk is closely related to the correlation between the FX rate and the equity. If there is positive correlation between FX and equity returns, hedging may seem like an attractive way to reduce volatility, in the absence of a strong view of the currencies expected return. When they are strongly negatively correlated, however, leaving the currency unhedged can actually reduce the volatility from the perspective of a foreign investor.

In FX markets the dynamics of this correlation can depend greatly on the currency pair and macroeconomic landscape. There are certain persistent safe-havens or flight to quality currencies, such as CHF, JPY and USD. These currencies are thus likely to significantly appreciate in the presence of equity market stress. This appreciation in times of stress leads to potential significant negative correlation with equity returns. As such, foreign investors may desire to leave this type of currency risk unhedged. On the other hand, EM currencies like BRL are likely to have a completely different picture, with the tendency to depreciate significantly in risk-off events. This is likely to drive positive correlation between fx and local equities, making hedging a relatively more attractive proposition.

### 15.5.2 Harvesting Carry in FX Markets

In addition to hedging, many participants enter FX markets in order to generate positive investment returns through systematic or discretionary trading strategies. One such approach is based on harvesting risk premia. Risk premia is a common theme in this text, and one that permeates asset classes and traded structures. The
