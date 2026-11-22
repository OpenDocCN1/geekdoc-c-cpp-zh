# Calculating path node priority values

The A* algorithm maintains a priority queue of path nodes, with each assigned a score calculated as:

```
f(n) = g(n) + h(n)
```

where:

+   - g(n) is the cost of reaching the node, n, from the starting point.

+   - h(n) is the heuristic estimate of the cost to reach the target from n.

+   - f(n) is the total estimated cost of the path through n.

A* prioritizes nodes with the lowest f(n), ensuring it explores the most promising paths first.

The question now is, how do we sample and calculate node values in different environments? This leads us to discuss the versatility of the A* algorithm.

# The versatility of A*

The A* algorithm is highly adaptable to various types of environments and applications, showcasing its versatility. This adaptability stems from its ability to customize the heuristic function and cost metrics to fit specific scenarios. There are three common types of navigation maps that serve as the foundation for pathfinding:

+   - Grids: These are ideal for tile-based games where characters navigate a 2D plane.

+   - Graphs: These are suitable for scenarios involving connections and edges—transportation networks, for example.

+   - Nav meshes: These are perfect for 3D worlds, allowing characters to navigate on surfaces, avoid obstacles, and adhere to terrain constraints.

A* is not limited to physical navigation. It can also be applied to decision-making scenarios based on graph models. For instance, in a strategy game, A* can help an AI determine the best sequence of actions to achieve a goal (e.g., gathering resources or building units).

Building on the above explanation, we will now explore an example to better understand how A* identifies the best path on a navigation map, delving deeper into the process details.