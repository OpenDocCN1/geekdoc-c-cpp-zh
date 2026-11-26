+   Approximating the value function $\overline{V}_t^{i,n}(S_t^n = i)$ is much simpler since the post-decision state $S_t^n$ is now just a scalar, which is much easier to estimate than a higher-dimensional function.

One challenge with Equation (5.16) is that we are going to need initial values for $\overline{V}_t^{i,0}(i)$. A natural choice would be to solve the deterministic version of this problem where the costs $\hat{c}_{tij}$ are set equal to estimates of their means, and then obtain initial estimates of the cost incurred to get from each node to the destination.

An alternative method is to use the estimates $\overline{V}^{t,n-1}(i)$ to make decisions using

\(x_t^n(i) = \arg \min_{j \in \mathcal{N}^+} (\hat{c}_{tij}^n + \overline{V}_t^{i,n-1}(j)). \quad (5.19)\)

The decision $i^n = x_t^n(i)$ gives us the next node after node $i$ based on the sampled costs $\hat{c}_{tij}^n$ and the estimates of the cost $\overline{V}_t^{i,n-1}(j)$ to get from node $j$ to the destination node $r$. When we arrive at $r$, we have an entire path consisting of the nodes

\((q, i_1^n, i_2^n, \dots, r).\)

We also have the sampled costs $\hat{c}_{t,i_t^n,i_{t+1}^n}^n$ over the entire path. Assume there are $T$ links in the path. We then traverse backward over the path starting with $\hat{v}_T^n(r) = 0$, and computing

\(\hat{c}_t^n(i_t^n) = \hat{c}_{t,i_t^n,i_{t+1}^n}^n + \hat{v}_{t+1}^n(i_{t+1}^n). \quad (5.20)\)

We then use these estimates in our smoothing process in Equation (5.17).

This procedure is a form of *approximate dynamic programming* (alternatively known as *reinforcement learning*). More specifically, it is a form of *forward approximate dynamic programming* since it progresses by stepping forward through time. We have illustrated a pure forward pass procedure using Equation (5.16), which requires single passes through the network, and a double pass procedure using Equation (5.20), which consists of first stepping forward through the graph simulating decisions, and then backward for updating the value of being at each state.

This method is very robust with respect to complex pre-decision states. For example, we do not care how many links might be going out