network) that are important, but which are not changing over time. We exclude these from the dynamic state variable which needs to be as compact as possible.

The dynamic state variable $S_t$ is our inventory which we are going to call $R_t^{inv}$. For now, this is the only element of the dynamic state variable, so

$S_t = R_t^{inv}$.

Later we are going to introduce additional elements to our state variable.

+   2) The decision variable $x_t$ is how much we order at time $t$, which we assume (for now) arrives right away. We make our decisions with a policy $X^\pi(S_t)$ which we design later.

+   3) The exogenous information is the random demand for our product which we are going to denote $\hat{D}_{t+1}$, so $W_{t+1} = \hat{D}_{t+1}$.

+   4) Our transition function captures how the inventory $R_t$ evolves over time, which is given by
+   
+   $R_{t+1}^{inv} = \max\{0, R_t^{inv} + x_t - \hat{D}_{t+1}\}.$ (1.5)

+   5) Our objective function. For our inventory problem, it is most natural to compute the contribution including the purchase cost of product $x_t$ and the revenue from satisfying the demand $\hat{D}_{t+1}$, which means that our single-period contribution function would be written
+   
+   $C(S_t, x_t, \hat{D}_{t+1}) = -cx_t + p \min\{R_t + x_t, \hat{D}_{t+1}\},$

where $x_t = X^\pi(S_t)$. Given a sequence of demands $\hat{D}_1, \dots, \hat{D}_T$, the value of a policy $\hat{F}^\pi$ would be

$\hat{F}^\pi = \sum_{t=0}^T C(S_t, X^\pi(S_t), \hat{D}_{t+1}).$

Our profits $\hat{F}^\pi$ are random because it depends on a particular sequence of random demands $\hat{D}_1, \dots, \hat{D}_T$. Finally we average