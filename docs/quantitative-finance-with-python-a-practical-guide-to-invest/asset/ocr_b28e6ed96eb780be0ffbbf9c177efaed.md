looking to convert their USD into AAPLE. The relevant rate for this investor then is the number of shares (AAPLE) per unit of USD. In this case the foreign, or base currency is USD and the domestic currency is AAPLE. This rate would then be one over the share price.

These conventions for how different FX pairs, or crosses, are quoted permeates the spot and derivatives market. As such, it is important for aspiring quants to build intuition and orient themselves to the quotes, and how they impact the interpretation of an appreciating or depreciating currency, respectively. This is especially important to master in this simplified context, before adding the complexity of option payoffs and modeling.

# 15.2.2 FX Forward Valuations

In chapter 1, we learned that forwards and futures contract valuations were determined by an arbitrage argument between the spot and the forward wherein we could statically replicate the forward using positions in the underlying asset, or spot, as well as borrowing or lending at the risk-free rate. In equity markets, we also saw how a dividend impacted this relationship. Specifically, a long position in the forward means foregoing any dividends that are paid in the interim. Thus, we needed to adjust the forward price lower for any intermediate dividend payments, which is often accomplished via a dividend yield term q.

In FX, dividends are not a factor in forward valuations, however, we do have to account for the local interest rate that we are able to obtain. Depending on what currency we hold, we may have access to differing deposit rates on our capital. A deposit in BRL, for example, where rates are high, is likely to earn more interest than a deposit in JPY, where rates are low. This, if we choose to hold JPY, we are implicitly foregoing the higher rate that we could earn if we were willing to hold BRL. Along these lines, the interest earned in the foreign currency that we are foregoing is akin to a dividend yield in the equities space. This leads to following foundational FX forward valuation equation [73]:

```
$F = S_0 \exp((r_d - r_f)T)$ (15.3)
```

where T is the time to expiry of the forward contract, S0 is the current exchange rate, and rd and rf are the interest rates of the domestic and foreign currency, respectively. rf in particular plays the role of a dividend that is foregone for not holding the foreign asset but instead using a forward contract. The term (rd - rf) is referred to as the interest rate differential, which in turn defines the forward curve for a currency pair relative to spot.

# 15.2.3 Carry in FX Markets: Do FX forward Realize?

In the last section, we saw that FX forward valuations were determined by an arbitrage argument that is analogous to the one presented in chapter 1, and that forward curves are ultimately determined by the difference in local interest rates. This forward then fundamentally tells us what the mean, or expected future value of the