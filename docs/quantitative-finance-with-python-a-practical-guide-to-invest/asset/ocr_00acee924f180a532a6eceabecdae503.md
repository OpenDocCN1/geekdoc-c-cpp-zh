```
C = \delta P(0, T + \delta) [F_0 N(d_1) - K N(d_2)] \quad (13.26)

d_1 = \frac{\log(\frac{F_0}{K}) + \frac{1}{2}\sigma^2 T}{\sigma \sqrt{T}} \quad (13.27)

d_2 = \frac{\log(\frac{F_0}{K}) - \frac{1}{2}\sigma^2 T}{\sigma \sqrt{T}} \quad (13.28)
```

A similar pricing formula exists for floorlets, which are put options on a Libor rate. In fact, we can see that these formulas are very similar to the Black-Scholes pricing formulas presented in (8.2). The fundamental difference between the formulas is a slightly different numeraire term. Instead of using the common risk neutral discounting we see in other asset classes we are working in the T-Forward measure, resulting in a different zero-coupon bond, or discount factor being used as the numeraire term. The price of this zero-coupon bond in the numeraire term can easily be calculated from today's yield curve using (13.18).

# 13.7.3 Stripping Cap/Floor Volatilities

Caps are baskets of caplets consisting of multiple options each linked to a different LIBOR forward rate. As caps are baskets of caplets, their pricing equation can be written as:

```
C(K) = \sum_i \{ \delta P(0, T_i + \delta) \mathbb{E} [(F_{T_i} - K)^+] \} \quad (13.29)
```

where i indicates that we are looping over all individual caplets. We can see that the cap pricing formula is just a sum of the individual caplets which are defined in equation (13.25).

In practice, the market trades caps rather than caplets and caps are quoted in terms of a single (Black) implied volatility. This single implied volatility is interpreted as the _constant volatility_ that allows us to match the price of the entire string of caplets. In order to obtain volatilities from individual caplets we need to extract them from the constant cap vols. This process is referred to as **stripping caplet volatilities**.

There are two main approaches to stripping caplet volatilities from a series of cap prices or volatilities:

+   - **Bootstrapping**: iterate through the universe of caps starting with the shortest expiry. Calculate the caplet vols at each step that enable you to recover the market price.
+   - **Optimization**: start with a parameterized function for the caplet volatilities and perform an optimization that minimizes the pricing error over the set of parameters in the function.

This procedure mimics the process we saw when constructing the yield curve with a different objective function and underlying pricing formulas.