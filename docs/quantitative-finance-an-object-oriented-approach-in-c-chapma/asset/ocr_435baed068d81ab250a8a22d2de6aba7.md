![](bbox=[0.1, 0.1, 0.9, 0.2])

Figure 3.13 A simple interest rate lattice...

Figure 3.14 ... and the corresponding zero coupon bond prices for p = 0.5.

therefore specific to the contract being priced. Consequently, the convergence results of Leisen and Reimer (1996) do not readily apply to options other than European calls and puts; in fact, they show that in their approach, as in previous models, American put option prices converge with order 1. However, in there is evidence, reproduced here in Figure 3.12, that although the order of convergence is the same, the initial error in the Leisen/Reimer lattice is lower, leading to considerable higher accuracy at the same computational effort.15

# ## 3.5 Lattice models for the term structure of interest rates

# ### 3.5.1 General construction

Suppose now that we wish to model the evolution of interest rates as a random process. Naively, we might construct a binomial lattice as in Figure 3.13 for the single-period interest rate with simple compounding. The question then arises how one should choose the risk-neutral probabilities in order to preclude arbitrage. It can be seen by the following argument that is a non-trivial issue: Via the relationship

```
B_{i,j}(t_i, t_{i+1}) = (1 + (t_{i+1} - t_i)r_{ij})^{-1} (3.42)
```

we can calculate the one-period zero coupon bond price at each node j in each period i. Furthermore, given the risk-neutral transition probabilities p, one can calculate the two-period zero coupon bond price at each node j in period i from the one-period zero coupon bond prices in the next period via

```
B_{i,j}(t_i, t_{i+2}) = \underbrace{B_{i,j}(t_i, t_{i+1})}_{discounting} \left( pB_{i+1,j+1}(t_{i+1}, t_{i+2}) + (1-p)B_{i+1,j}(t_{i+1}, t_{i+2}) \right) \underbrace{}_{expected future value} (3.43)
```

15 As in Leisen and Reimer (1996), Figure 3.12 plots the logarithm of the root mean squared error (RMSE) of the binomial put option prices in 2500 random replications calculated using the "correct" American put prices from the logarithm of the number of time steps used in the trinomial American models against the logarithm of the number of steps used in the Cox/Ross/Rubinstein model at a very high refinement of 20,000 time steps (the maximum number of time steps used in Figure 3.12 is 800).