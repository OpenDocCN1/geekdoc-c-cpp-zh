$S^N(t) = \frac{S(t)}{N(t)}$ (13.22)

In standard pricing problems in other asset classes, the numeraire is a zero-coupon bond, that is: $N(t) = \exp(rt)$. However, arbitrage free pricing dictates that the following holds:

$\frac{V(s)}{N(s)} = \mathbb{E}^Q \left[ \frac{V(T)}{N(T)} \right]$ (13.23)

where $N(s)$ is today's value of the chosen numeraire and $N(T)$ is the value of the chosen numeraire at expiry. It will be convenient to choose numeraires where this term is equal to 1, such as will be the case for a Zero-Coupon Bond. If we do this, we are left with:

$V(s) = N(s) \mathbb{E}^Q [V(T)]$ (13.24)

When working with caplets, the T Forward Numeraire will be of particular interest. It is the numeraire that is defined by the price of a zero coupon bond at time t that matures at time T. This numeraire arises naturally when pricing instruments with maturity T, such as a Libor rate. In fact, it can be proven that Libor rates are martingales under the T-Forward measure. This will make the T-Forward numeraire convenient for pricing derivatives whose payoffs are linked to Libor rates, such as caplets.

# 13.7.2 Caplets/Floorlets via Black's Model

As we saw that Libor rates are martingales in the T-Forward measure, the price of a caplet, which is a call option on an underlying Libor rate, can be written as:

$C(K) = \delta D(0, T + \delta) \mathbb{E} \left[ (F_T - K)^+ \right]$ (13.25)

where $D(0, T + \delta)$ is the discount factor from time $T + \delta$, $\delta$ is the year-fraction spanned by the Libor rate$^{13}$ and $F_T$ is the Libor rate at option expiry. The reader should notice that this discounting term is similar to that of risk neutral measure, except that we are now discounting from the end of the Libor accrual period until today rather than the expiry of the option. This is why we see the discount factor range from 0 to $T + \delta$ instead of the standard $T$ in the risk neutral measure.

Pricing of caplets & floorlets can then be done by specifying a set of dynamics for the underlying Libor rate. For example, if we are to use the dynamics of the Black-Scholes model$^{14}$, then the pricing equation for a caplet would become: