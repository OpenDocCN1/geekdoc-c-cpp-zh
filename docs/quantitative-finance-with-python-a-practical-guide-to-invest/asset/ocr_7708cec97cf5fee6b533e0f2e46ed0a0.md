be required for the option to move toward the payoff zone, and the theta may be significantly negative.

Butterflies, like spreads, are also of direct interest because of their connection to the risk neutral distributionof the underlying asset. In particular, as we explore in chapter 12, a butterfly option with closely spaced strikes approximates the PDF of the risk neutral distribution.

# 11.9.6 Condors

Condor options are conceptually very similar to butterflies except that the two units of short option positions are disentangled and replaced with short positions at two distinct strikes. The following table and payoff diagram show the updated structure:

| Long/Short | Units | Instrument |
| :--- | :--- | :--- |
| Long | 1 | Call Option with Strike \(K_1\) |
| Short | -1 | Call Option with Strike \(K_2\) |
| Short | -1 | Call Option with Strike \(K_3\) |
| Long | 1 | Call Option with Strike \(K_4\) |

![](bbox=[0.253, 0.45, 0.747, 0.69])

Due to their similar nature, condors have similar properties to butterflies. In particular, depending on where the strikes \(K_2\) and \(K_3\) are relative to the spot asset price, the structure may have positive or negative gamma (and consequently negative or positive theta).

# 11.9.7 Calendar Spreads

Calendar spreads are a fundamental options structure that enables traders to isolate the term structure of volatility. Unlike the previously considered structures, which focused on options trades expiring at the same time, a calendar spread isolates the term structure, or slope of the volatility surface with respect to expiry, by combining