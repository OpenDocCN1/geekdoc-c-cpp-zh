$$X_t^q(S_t) = argmax_x \left( C(S_t, x_t) + \mathbb{E} \left[ \max_{x_{t+1}} \mathbb{E} \left[ \sum_{k=t+1}^T c(S_k, X_k^q(S_k)) \mid S_{t+1} \right] \mid S_t, x_t \right] \right)$$

![](bbox=[0.2, 0.18, 0.8, 0.38])

Figure 11.2: Illustration of lookahead policy as a decision tree (from Powell, 2022).

might be able to guess that this is the case if we see that the time to fill the orders we are placing are taking a long time to be filled.

We then have to simulate the unknown policies. While we are trying to build a very sophisticated stochastic lookahead policy for agent $q$ at time $t$, we suggest using the much simpler policies we have suggested earlier, not just for the other agents, but also for agent $q$ in future time periods.

So, given these approximations, would a stochastic lookahead policy outperform one of the simpler policies we sketched above? This would be a nice research question, but the lookahead policy overcomes a major limitation of the simpler parametric policies. Specifically, the lookahead policy naturally captures the complex state of this system such as the history of previous orders as well as any forecasts of future events. The parametric policies are suited to stationary problems, while the lookahead naturally adapts to behavior that may be highly nonstationary.