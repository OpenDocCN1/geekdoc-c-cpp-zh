![](bbox=[0.17, 0.11, 0.46, 0.29])

![](bbox=[0.53, 0.11, 0.8, 0.29])

![](bbox=[0.17, 0.31, 0.46, 0.49])

![](bbox=[0.53, 0.31, 0.8, 0.49])

![](bbox=[0.34, 0.49, 0.66, 0.66])

# FIGURE 7.10

Example of the second pass of the parallel prefix-sum algorithm. Starting with the result of the first pass and a “fromleft” value at the root of 0, we proceed down the tree filling in fromleft fields in parallel, propagating the same fromleft value to the left-child and the fromleft value plus the left-child’s sum to the right-value. At the leaves, the fromleft value plus the (1-element) sum is precisely the correct prefix-sum value. This pass is $\Theta(n)$ work and $\Theta(\log n)$ span.

will likely require working through Figure 7.10 in detail or creating your own short example while drawing the binary tree.

This second pass is also amenable to a parallel fork-join computation. When we create a subproblem, we just need the value being passed down and the node it is