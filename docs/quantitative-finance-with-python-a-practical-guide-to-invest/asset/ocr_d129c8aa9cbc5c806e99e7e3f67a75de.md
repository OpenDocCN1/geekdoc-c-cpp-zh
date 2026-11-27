indices. Investors may then not want to bear the risk that these foreign currencies will depreciate, lessening the value of their investments, or cashflows in their domestic currency. To obviate this, an investor would use the currency markets to implement a hedge. As is the case in other asset classes, the first decision in implementing a hedging strategy is deciding on a single or set of hedging instruments.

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