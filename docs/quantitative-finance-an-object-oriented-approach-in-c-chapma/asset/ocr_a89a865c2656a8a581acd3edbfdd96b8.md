![](bbox=[0.246, 0.117, 0.753, 0.347])

Figure 7.2 The two-stage mapping of random numbers to asset prices, to the discounted payoff

below 2 (as in Table 7.1) or continue to increase, reaching ever larger and more improbable values. The latter effectively proves the presence of a bias in the simulator. Whenever possible, an implementation of a Monte Carlo simulator should be tested on a payoff with a known closed form expectation, before proceeding to use the simulator to calculate expectations for which no closed form is available.

# 7.3 Simulating asset price processes following geometric Brownian motion

In many cases, the payoff that one wishes to evaluate may depend on the value of several assets at several points in time. It is thus convenient to view steps 2 and 3 in Algorithm 7.1 as a two-stage mapping, as illustrated in Figure 7.2: First, a set of random numbers is used to generate the required asset prices at the required points in time, based on the stochastic model. Second, the asset prices thus obtained are mapped to the discounted payoff.

We encapsulate the two steps in the template class MCMapping, the public interface of which is given in Listing 7.5. In turn, the mapping of random numbers to asset prices is delegated to the template parameter class price.process, and the asset prices are then mapped to a payoff by a class derived from the abstract base class MCPayoff.

The logic of MCMapping is best demonstrated in an example. Consider the option to exchange one asset for another in Theorem 4.7. There are two underlying assets, the dynamics of which are given by (4.50), i.e. by two geometric Brownian motions driven by the same (generally multidimensional) Wiener process. We can represent each asset by the BlackScholesAsset class introduced in Chapter 4. Assume that the dimension of the driving Wiener