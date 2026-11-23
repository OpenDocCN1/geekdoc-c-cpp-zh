![](bbox=[0.386, 0.126, 0.584, 0.198])

![](bbox=[0.674, 0.132, 0.778, 0.194])

For directed graphs, the concept of connectivity is somewhat more complicated. If a directed graph contains a path connecting every pair of nodes, the graph is **strongly connected**. A directed graph is **weakly connected** if eliminating the directions on the arcs creates a connected graph. For example, the graph

![](bbox=[0.542, 0.292, 0.638, 0.352])

is not strongly connected because you cannot travel from the node on the lower right to the node on the upper left moving only in the directions specified by the arcs. On the other hand, it is weakly connected because the undirected graph formed by eliminating the arrows is a connected graph. If you reverse the direction of the top arc, the resulting graph

![](bbox=[0.542, 0.462, 0.638, 0.522])

is strongly connected.

# ## 19.2 Representation strategies

Like most abstract structures, graphs can be implemented in several different ways. The primary feature that differentiates these implementations is the strategy used to represent connections between nodes. In practice, the most common strategies are:

+   - Storing the connections for each node in an *adjacency list*.
+   - Storing the connections for the entire graph in an *adjacency matrix*.
+   - Storing the connections for each node as a *set of arcs*.

These representation strategies are described in greater detail in the sections that follow.