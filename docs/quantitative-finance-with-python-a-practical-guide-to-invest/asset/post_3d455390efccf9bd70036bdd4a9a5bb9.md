
in inflation. Additionally, bonds may contain many other features, such as gradual repayment of principal⁵ or have coupons that vary with a certain reference rate. More information is provided on modeling debt instruments in chapter 13.

### 1.4.3 Forwards & Futures

Forwards and futures are, generally speaking, the simplest derivatives instrument. A forward or futures contract is an agreement to buy or sell a specific asset or security at a predetermined date. Importantly, in a forward or futures contract it is required that the security be bought or sold at the predetermined price, regardless of whether it is economically advantageous to the investor. Forwards and futures contracts themselves are quite similar, with the main differentiating factor being that forwards are over-the-counter contracts and futures are exchange traded.

Forward and futures contracts can be used to hedge against price changes in a given asset by locking in the price today. As an example, an investor with foreign currency exposure may choose to hedge that currency risk via a forward contract rather than bear the risk that the currency will move in an adverse way.

The payoff for a long position in a forward contract can be written as:

$V_0 = S_T - F$ (1.2)

where $F$ is the agreed upon delivery price and $S_T$ is the asset price on the delivery date. Similarly, a short position in a forward contract can be written as:

$V_0 = F - S_T$ (1.3)

$F$ is typically chosen such that the value of the forward contract when initiating it, $V_0$, is equal to zero [179].

Replication arguments can be used to find the relationship between spot (current asset) prices and forward prices. To see this, consider the following two portfolios:

- Long Position in Forward Contract
- Borrow $S_0$ dollars at Risk Free Rate & Buy Asset for $S_0$ dollars.

The following table summarizes the payoffs of these respective portfolios both at trade initiation ($t = 0$) and expiry ($t = T$):

| Time | Portfolio 1: Long Forward | Portfolio 2: Borrow and Long Stock |
|---|---|---|
| 0 | 0 | 0 |
| T | $S_T - F$ | $S_T - S_0 \exp(rT)$ |

Note that we are assuming a constant interest rate, no transactions costs and that the underlying asset does not pay dividends. As you can see, the value of both of these portfolios at $t = 0$ is zero. The value at expiry in both cases depends on $S_T$, and the other terms, such as $F$, are known at trade initiation.

These portfolios have the same economics, in that they both provide exposure to the underlying asset on the expiry/delivery date. To see this, consider a portfolio that is long portfolio 1 and short portfolio 2. In that case, the payoff for this investor becomes:

$V_0 = 0$ (1.4)
$V_T = F - S_0 \exp(rT)$ (1.5)

This portfolio has zero cost, therefore, in the absence of arbitrage, its payoff must also be equal to zero. This leads to a forward pricing equation of:

$F = S_0 \exp(rT)$ (1.6)

If the forward prices diverges from this, it can easily be shown that this results in an arbitrage opportunity. For example, if $F - S_0 \exp(rT) > 0$, then we can go long a forward contract, sell the stock at the current price and lend the proceeds. Conversely, if $F - S_0 \exp(rT) < 0$, then we can enter a short position in the forward contract and borrow money to buy the stock at the current price.

It should be emphasized that this replication is static. This means that we build a single replicating portfolio and were able to wait until expiry without adjusting our hedge. Later in the book we will use replication arguments to value option payoffs, and in this case dynamic replication will be required.

These forward pricing replication arguments can easily be extended to include dividends [100]. Incorporation of dividends leads to the following formula for forward pricing:

$F = S_0 \exp((r - q)T)$ (1.7)

where $q$ is an asset's dividend yield. Under certain assumptions, such as constant or deterministic interest rates, it can also be shown that futures and forward prices will be the same.

Forward contracts are particularly common in foreign exchange markets. Equity and commodity markets, in contrast, have liquid markets for many index futures. In interest rate markets, both forwards and futures contracts are traded, and the role of a stochastic discount factor creates another level of complexity in valuing and differentiating between the two. Futures and forwards contracts in these different markets are discussed in more detail in section III. Additionally, more detailed treatment of forwards and futures contracts can be found in [100].

### 1.4.4 Options

An option provides an investor with the right, rather than the obligation to buy or sell an asset at a predetermined price on a specified date. This contrasts with a forward contract where that exchange is required. Thus, as the name implies, an option provides the investor with a choice of whether to engage in the transaction depending on whether it is economically favorable⁸. It turns out that this right to choose whether to exercise leads to some interesting and subtle mathematical properties.

The most common options are call and put options which are often referred to as vanilla options. A call option provides an investor the right to buy a security or asset for a given price at the option's expiry date. Clearly, situations when the asset price at expiry are highest are best for holders of call options.

A put option, conversely, gives an investor the right to sell a security for a pre-specified price at expiry. Put options will be most valuable when the asset price at expiry is lowest. The agreed upon price specified in an option is referred to as the strike price.

The payoff for a call option, C and put option, P, respectively, can be written as:

```
C = max(S_T - K, 0) (1.8)
P = max(K - S_T, 0) (1.9)
```

where the max in the payoff functions reflects that investors will only exercise their option if it makes sense economically⁹. We can see that a call option payoff looks like a long position in a forward contract when the option is exercised, and will only be exercised if S_T > K. Similarly, a put option payoff is similar to a short position in a forward contract conditional on the option being exercised, which will only happen if S_T < K.

In the following chart, we can see what a payoff diagram for a call and put option look like:

![](img/4b80eed2aec45e14a32c7bb728dac10f_51_0.png)

As we can see, the payoff of a long position in a call or a put option is always greater than or equal to zero. As a result, in contrast to forwards, where the upfront cost is zero, options will require an upfront payment to receive this potential positive payment in the future. Additionally, we can see that the inclusion of the max function, created by an option holder's right to choose, leads to non-linearity in the payoff function.

A significant portion of this book is dedicated to understanding, modeling and trading these types of options structures. In particular, chapter 2 and section II provide the foundational tools for modeling options.

### 1.4.5 Option Straddles in Practice

A commonly traded option strategy is a so-called straddle, where we combine a long position in a put option with a long position in a call option at the same strike. In the following chart, we can see the payoff diagram for this options portfolio:

![](img/4b80eed2aec45e14a32c7bb728dac10f_52_0.png)

From the payoff diagram, we can see an interesting feature of this strategy is that the payoff is high when the underlying asset moves in either direction. It is also defined by a strictly non-negative payoff, meaning that we should expect to pay a premium for it. At first glance, this appears to be an appealing proposition for investors. We are indifferent in how the asset moves, we just need to wait for it to move in order for us to profit. The truth, however, turns out to be far more nuanced. Nonetheless, straddles are fundamental options structures that we will continue to explore throughout the book, most notably in chapter 11.

### 1.4.6 Put-Call Parity

A relationship between call and put options can also be established via a static replication argument akin to the one we saw earlier for forward contracts. This relationship is known as put-call parity, and is based on the fact that a long position in a call, combined with a short position in a put, replicates a forward contract in the underlying asset.
