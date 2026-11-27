in inflation. Additionally, bonds may contain many other features, such as gradual repayment of principal⁵ or have coupons that vary with a certain reference rate. More information is provided on modeling debt instruments in chapter 13.

# 1.4.3 Forwards & Futures

Forwards and futures are, generally speaking, the simplest derivatives instrument. A forward or futures contract is an agreement to buy or sell a specific asset or security at a predetermined date. Importantly, in a forward or futures contract it is required that the security be bought or sold at the predetermined price, regardless of whether it is economically advantageous to the investor. Forwards and futures contracts themselves are quite similar, with the main differentiating factor being that forwards are over-the-counter contracts and futures are exchange traded.

Forward and futures contracts can be used to hedge against price changes in a given asset by locking in the price today. As an example, an investor with foreign currency exposure may choose to hedge that currency risk via a forward contract rather than bear the risk that the currency will move in an adverse way.

The payoff for a long position in a forward contract can be written as:

$V_0 = S_T - F$ (1.2)

where $F$ is the agreed upon delivery price and $S_T$ is the asset price on the delivery date. Similarly, a short position in a forward contract can be written as:

$V_0 = F - S_T$ (1.3)

$F$ is typically chosen such that the value of the forward contract when initiating the, $V_0$, is equal to zero [179].

Replication arguments can be used to find the relationship between spot (current asset) prices and forward prices. To see this, consider the following two portfolios:

+   - Long Position in Forward Contract
+   - Borrow $S_0$ dollars at Risk Free Rate & Buy Asset for $S_0$ dollars.

The following table summarizes the payoffs of these respective portfolios both at trade initiation ($t = 0$) and expiry ($t = T$):

| Time | Portfolio 1: Long Forward | Portfolio 2: Borrow and Long Stock |
|---|---|---|
| 0 | 0 | 0 |
| T | $S_T - F$ | $S_T - S_0 \exp(rT)$ |

Note that we are assuming a constant interest rate, no transactions costs and that the underlying asset does not pay dividends. As you can see, the value of both of these portfolios at $t = 0$ is zero. The value at expiry in both cases depends on $S_T$, and the other terms, such as $F$, are known at trade initiation.