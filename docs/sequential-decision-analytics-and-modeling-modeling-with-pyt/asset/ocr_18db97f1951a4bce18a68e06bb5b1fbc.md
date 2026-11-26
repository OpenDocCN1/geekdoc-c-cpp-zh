of each node, but we are leveraging the fact that our post-decision state variable is fairly simple (in this case, it is just the node where we are sitting).

# 5.7 What did we learn?

+   - This is the first (and only) time we have a problem where we can find the optimal policy for a sequential decision problem. Although we are optimizing over a stochastic network, the traveler does not receive any advance information about a link before traveling over the link, which means he has to make his choice based on expected costs.
+   - Since the basic model reduces to a deterministic shortest path problem, we can solve this optimally, which is a rare example of being able to solve the base problem optimally (in fact, this is the only time this will happen in this book).
+   - We then introduce the dimension that costs are revealed before the traveler traverses the link. We reformulate the problem, showing that the state variable now becomes much more complex, consisting of the node where the traveler is located and the costs of links out of the node. This problem can no longer be solved exactly using dynamic programming.
+   - We introduce and describe an approximate dynamic programming algorithm using the concept of a post-decision state variable which eliminates the expectation imbedded in Bellman's equation, and reduces the state space back to just the set of nodes.
+   - This is an example of a VFA policy. Since we cannot compute the value functions exactly, we cannot guarantee that it is an optimal policy.