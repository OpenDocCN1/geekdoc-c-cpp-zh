# Delving into an A* on a grid example

Imagine an NPC navigating a grid-based game world filled with obstacles such as walls that block direct paths. The NPC must travel from point A to point B (see Figure 9.9). Each grid cell has an associated movement cost; for instance, moving from one cell to an adjacent cell incurs a cost of 1:

+   1. The algorithm begins at point A, calculates f(n) for all reachable cells (e.g., cells (2, 1) and (2, 2)), and adds these cells to the priority queue.
+   2. It then selects the node with the lowest f(n), calculates g(n) and h(n) for its neighbors, and updates the path.
+   3. The process repeats until the target (point B) is reached, and the path is reconstructed by tracing back through the nodes.

![](bbox=[0.17, 0.36, 0.84, 0.83])

Figure 9.9 – An NPC walks from point A to point B on a grid map