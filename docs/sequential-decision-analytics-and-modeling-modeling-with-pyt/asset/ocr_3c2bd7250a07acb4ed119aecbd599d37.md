# 5.8 Exercises

# Review questions

+   5.1 — In the original stochastic shortest path problem in Section 5.2 where we only observe the actual cost after we traverse the link, explain why this can be solved exactly as a simple deterministic shortest path problem.

+   5.2 — For the version where we observe the actual cost over a link before we choose which direction to move, give the pre-decision and post-decision state variables.

+   5.3 — In Equation (5.17), we use the sampled value \(\hat{v}_t^{x,n}(i)\) of being in state \(S_t\) to update the estimated value of being at the previous post-decision state given by \(\overline{V}_{t-1}^{n}(i)\). Create a small numerical example to illustrate this equation.

# Problem solving questions

+   5.4 — A traveler needs to traverse the graph shown in Figure 5.4 from node 1 to node 11. There is a probability that each link can be traversed, which is shown on the graph (these probabilities are known in advance). When the traveler arrives at nodes i, she gets to see which links (if any) can be traversed out of node i. If no links can be traversed, then the trip stops with failure. The goal is to choose a path that maximizes the product of these probabilities, but she is limited to traveling over links that are available.

+   a) Describe an appropriate state variable for this problem (with notation).

+   b) Imagine the traveler is at node 6 by following the path 1-2-6 and then sees that links 6-9 and 6-10 are available (but 6-8 is not available); what is her (pre-decision) state? I am looking for the numerical values of the state variables you provided in part (a).

+   c) Assume that the traveler is able to move to node 9, and decides to do this. What is the post-decision state after making this decision?