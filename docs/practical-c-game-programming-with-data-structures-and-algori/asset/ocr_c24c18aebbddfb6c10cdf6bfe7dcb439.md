```
}
return BT_RUNNING;
}
```

Now that you understand how to control character animations and how an NPC makes decisions, a new challenge arises: navigation. When the NPC moves toward the player, it naturally takes the shortest straight path. However, in most games, obstacles often block the direct route. How can the NPC navigate around these obstacles, follow accessible paths, and determine the best route to the target position?

This challenge introduces the concept of pathfinding, a fundamental aspect of game AI. Among the various pathfinding algorithms, the widely used A* (A-star) algorithm will be our next focus.

# ## Understanding A* pathfinding

A* (A-star) is a widely used algorithm in game development for pathfinding and decision-making. It helps characters, such as NPCs, navigate around obstacles to reach a target efficiently. The algorithm combines two essential strategies: graph traversal and heuristic search, enabling it to find the shortest and most cost-effective path to a destination.

# ## How A* works

At its core, A* explores a search space, such as a grid, graph, or navigation mesh, to find the best path from a starting point to a target. It evaluates paths by considering both the cost to reach a given node and an estimate of the cost to get from that node to the target.

In the next section, we'll start by introducing the concept of a priority queue (also known as the open list) and its function, which is a basic data structure used by the A* algorithm.

# ## Processing data with a priority queue

Before diving into the details of the A* algorithm, it's essential to understand the concept of a priority queue.

A priority queue is a specialized data structure where elements are arranged based on their priority values. Unlike a standard queue, where elements are processed with the First-In, First-Out (FIFO) strategy, a priority queue retrieves or removes elements with the highest priority first. Each element in a priority queue is associated with a priority value that determines its order in the queue. When a new item is added to the queue, it is positioned according to its priority value.