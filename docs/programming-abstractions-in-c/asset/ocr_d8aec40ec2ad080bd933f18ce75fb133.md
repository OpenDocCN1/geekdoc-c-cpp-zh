As you read through the implementation of Dijkstra's algorithm, it is useful to keep the following points in mind:

+   • Paths are explored in order of the total distance rather than the number of hops. Thus, the connections beginning with San Francisco → Portland → Seattle are explored before those of either San Francisco → Denver or San Francisco → Dallas, because the total distance is shorter.

+   • The distance to a node is fixed when a path is dequeued, not when it is enqueued. The first path to Boston stored in the priority queue is the one that goes through Portland and Seattle, which is not the shortest available path. The total distance along the path San Francisco → Portland → Seattle → Boston is 3169. Because the minimum distance is only 3140, the San Francisco → Portland → Seattle → Boston path is still in the priority queue when the algorithm finishes its operation.

+   • The arcs from each node are scanned at most once. The inner loop of the algorithm is executed only when the distance to that node is fixed, which happens only once for each node. As a result, the total number of cycles executed within the inner loop is the product of the number of nodes and the maximum number of arcs leading from a node. A complete analysis of Dijkstra's algorithm is beyond the scope of this text, but the running time is O(M log N), where N is the number of nodes and M is either N or the number of arcs, whichever is larger.

# 19.7 Implementing priority queues

As is often the case, the performance of Dijkstra's algorithm depends to a large extent on how well its underlying operations are implemented. For example, if you can improve the efficiency of the priority queue implementation, Dijkstra's algorithm will run more quickly, because it depends on the priority queue package. If you implement priority queues using the strategy described in exercise 4 from Chapter 11, the enqueue method in the PriorityQueue class requires O(N) time. You can improve the performance of the priority queue package to O(log N) by using a data structure called a partially ordered tree, which is a binary tree in which the following two properties hold:

+   1. The nodes of the tree are arranged in a pattern as close to that of a completely symmetrical tree as possible. Thus, the number of nodes along any path in the tree can never differ by more than one. Moreover, the bottom level must be filled in a strictly left-to-right order.

+   2. Each node contains a key that is always less than or equal to the key in its children. Thus, the smallest key in the tree is always at the root.