relative to spot. In cases where the underlying asset is tradeable and easily storable, (16.1) is a tightly bound relationship. In commodity markets, however, some assets are inherently difficult to store, increasing storage costs, disincentivizing investors from pursuing the arbitrage, and weakening the relationship. In the next section, we discuss the implications of storage challenges on futures curves.

In futures markets, equity and commodity curves are said to be in contango, or backwardation, depending on whether they are upward sloping, or inverted respectively:

+   • Contango: F > S0: An upward sloping futures curve defined by futures that increase with time to expiry.

+   • Backwardation: F < S0 A downward sloping, or inverted, futures curve defined by futures that are declining by expiry.

# 16.2.2 Futures Curves of Hard to Store Assets

In many cases, even in commodity markets, it is relatively inexpensive to hold the underlying asset, making the relationship between spot and forward trivial and generally uninteresting. Gold, for example, is a commodity that is inherently storable, albeit at some cost. That is, we need to pay for a safe, potentially with a trusted security guard, each of which might be costly, but it is undoubtedly storable. Commodities like oil and natural gas, on the other hand, are much harder, and in some cases dangerous to store. This unsurprisingly significantly increases the cost of storage. Even more extreme, for some assets, the spot is completely untradeable. The VIX index, a frequently monitored proxy for market implied volatility, is a common example of this, where futures and options are liquid, however, the spot is not accessible.

In the case of underlying assets that are difficult or impossible to hold / store, the trivial relationship between spot and forward expressed in (16.1) becomes much more nuanced. In the absence of this iron-clad arbitrage argument, futures prices can be driven by many other factors, including risk premia and the convenience of owning spot in different periods.

In these cases, the concept of an implied dividend is introduced. That is, we look at the value of the dividend that equilibrates the relationship between the spot and forward. This implied dividend incorporates storage costs, as well as supply and demand dynamics of different futures contracts vs. the spot. We could then look to extract a risk premia from the implied dividend using some of the econometric techniques presented in other chapters. The implied dividend can be found by solving (16.1) for q:

```
q = r - \frac{\log \left( \frac{F}{S_0} \right)}{T} (16.2)
```

A negative implied dividend pushes the forward curve up relative to the spot, whereas a positive value would decrease the forward vs. spot. In the case of VIX in particular, this quantity is highly volatile depending on the market regime.