and a tunable parameter. These can be viewed as parameterized optimization problems, which belong to the class parametric cost function approximation (or CFA).

CFA policies are widely used in practice, but have received very little attention in the academic literature outside of the specific application of learning policies such as our diabetes application. We are going to see this idea applied in a very different setting in chapter 6.

# Chapter 5 - Static stochastic shortest paths -

Our first stochastic shortest path problem assumed that a traveler incurred stochastic costs, but these were learned only after traversing a link. This assumption allowed us to solve the problem as a deterministic shortest path problem, which is easily solved using Bellman's equation, giving us a policy that is given by

\(X_t^\pi(S_t = i) = \arg \min_{j \in \mathcal{N}_i^+} (\tilde{c}_{tij} + V_{t+1}(S_{t+1} = j)).\) (7.13)

where \(S_t = N_t = i\) is the node where the traveler is located. The value functions \(V_t(S_t)\) are computed by working backward in time, starting at \(t = T\) where we set \(V_T(S_T) = 0\) for all nodes \(S_T\). This is a form of policy based on value function approximations, and this is a rare case where a VFA policy is actually optimal.

We then transitioned to a harder problem where a traveler is allowed to see the costs \(\tilde{c}_{tij}\) out of node \(i = N_t\). For this problem, the state variable becomes \(S_t = (N_t, \tilde{c}_{t,N_t,j}, j \in \mathcal{N}_i^+))\). For this problem we had to approximate the value function using the post-decision state \(S_t^\pi = N_t^\pi\) where \(N_t^\pi\) is the node we have chosen to go to after making our decision \(x_t\) when we are at node \(N_t\). In this case our policy looked like

\(X_t^\pi(S_t = i) = \arg \min_{j \in \mathcal{N}_i^+} (\tilde{c}_{tij} + \overline{V_t^\pi}(S_t^\pi)).\) (7.14)

This again is a VFA-based policy, but this time it is no longer optimal since \(\overline{V_t^\pi}(S_t^\pi)\) is an approximation we had to estimate from data. With some care, however, we can devise an asymptotically optimal policy.