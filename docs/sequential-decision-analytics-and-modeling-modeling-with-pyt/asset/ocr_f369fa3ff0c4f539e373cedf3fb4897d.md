# ## 8.2.4 Transition function

The evolution of the state variables are given by

$R_{t+1} = R_t + \eta x_t, \quad (8.1)$
$p_{t+1} = p_t + \hat{p}_{t+1}. \quad (8.2)$

This style of modeling the price process by “observing” the change in price helps us when writing the transition function. In practice, we would typically be observing \(p_{t+1}\) directly (rather than the change), in which case there is no need for an explicit transition equation. These two equations make up our transition function \(S_{t+1} = S^M(S_t, x_t, W_{t+1})\).

Later, we are going to find it useful to model the post-decision state \(S_t^x\), which is the state just after we make a decision \(x_t\), but before any new information arrives. The post-decision resource state is

$R_t^x = R_t + \eta x_t.$

Because the storage variable evolves deterministically, the transition to the next pre-decision state is just

$R_{t+1} = R_t^x.$

The price \(p_t\), on the other hand, is not affected by the decision, so the post-decision price would just be

$p_t^x = p_t.$

This means the post-decision state is

$S_t^x = (R_t^x, p_t).$

# ## 8.2.5 Objective function

In any period, the amount of money we make or lose is given by

$C(S_t, x_t) = -p_t x_t.$

Our objective function is then the canonical problem given by

\(\max_\pi \mathbb{E} \sum_{t=0}^T -p_t X^\pi(S_t),\)