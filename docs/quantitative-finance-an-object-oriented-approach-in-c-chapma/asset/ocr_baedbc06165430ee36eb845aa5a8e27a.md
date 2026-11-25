![](bbox=[0.2, 0.08, 0.8, 0.42])

# Figure 3.8 Rolling a payoff back through the lattice

Computationally, this is an important feature of the model, since it means that the number of nodes after the i-th period is i + 1, so the total number of nodes in an n-period lattice is (n + 1)(n + 2) / 2. If the binomial paths did not recombine, the number of nodes would grow exponentially, severely limiting the number of periods which can be computed in a reasonable amount of time.

To price an option to buy the underlying asset for a strike of 90 at the end of the second period, one can follow these steps to roll the discounted expected payoff backwards through the lattice as in Figure 3.8:

+   1. Calculate the payoffs at expiry: In the uppermost state after two periods, the payoff is 144 - 90 = 54, in the middle state 96 - 90 = 6 and in the lowest state the option expires out of the money, so the payoff is zero.

+   2. To calculate expectations, the risk neutral probabilities are needed:
+   
+   $$p_{up} = \frac{R - d}{u - d} = \frac{1.1 - 0.8}{1.2 - 0.8} = \frac{3}{4}$$

+   3. We can treat the two-period lattice as consisting of three one-period lattices, one in the first period and two in the second. To roll the value of the option at the end of the second period (i.e. the option payoff at maturity) back to the beginning of the second period/end of the first period, we calculate discounted expected values. For the uppermost node at the end of

3 In this case one could correctly speak of a binomial tree.