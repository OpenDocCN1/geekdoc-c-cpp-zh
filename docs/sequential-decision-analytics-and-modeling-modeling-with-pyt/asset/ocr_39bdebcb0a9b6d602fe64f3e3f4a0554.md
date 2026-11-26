# ## 6.2 Basic model

Assume that when we have to make a decision at time $t$, we have an updated estimate of travel costs based on *current* congestion levels (by tracking the speed at which our smartphones are moving through traffic). We are going to represent these times using

$$\bar{c}_{tk\ell} = \text{the estimated cost of traversing link } (k, \ell) \text{ at time } t, \text{ using estimates based on what we know at time } t.$$

For now, we are not going to try to model the cost if we arrive at a point in time $t' > t$ given what we know at time $t$. So, we may estimate, at 3pm, that we are going to arrive at a link at 5pm, but we are going to use our 3pm estimate (as Google does now).

# ### 6.2.1 State variables

A traveler at node $N_t = i$ at time $t$ is assumed to be given a set of forecasts

$$\bar{c}_t = (\bar{c}_{ttk\ell})_{k,\ell \in \mathcal{N}}, = \text{the vector of estimates of the cost to traverse link } (k, \ell) \text{ at time } t, \text{ given what is known at time } t.$$

The traveler's state $S_t$ at time $t$ is then

$$S_t = (N_t, \bar{c}_t).$$

Note that this state variable is *very* large; it consists of a vector of estimates of link costs for *every* link in the network.

# ### 6.2.2 Decision variables

The decision variables are the same as with the static stochastic shortest path problem

$$x_{tij} = \begin{cases} 1 & \text{if we traverse link } i \text{ to } j \text{ when we are at } i \text{ at time } t, \\ 0 & \text{otherwise.} \end{cases}$$