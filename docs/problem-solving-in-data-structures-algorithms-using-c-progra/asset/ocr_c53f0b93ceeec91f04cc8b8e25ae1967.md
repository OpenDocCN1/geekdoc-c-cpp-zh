# Breadth First Traversal

In BFS algorithm, a graph is traversed in layer-by-layer fashion. The graph is traversed closer to the starting point. The queue is used to implement BFS.

![](bbox=[0.28, 0.2, 0.72, 0.48])

+   **Algorithm steps for BFS**
+   1. Push the starting node into the Queue.
+   2. Loop until the Queue is empty.
+   3. Remove a node from the Queue inside loop, call this node current.
+   4. Process the current node.//print etc.
+   5. Traverse all the child nodes of the current node and push them into Queue.
+   6. Repeat steps 3 to 5 until Queue is empty.

```
Example 13.4:
void BFSQueue(GraphPtr G, int index, int* visited)
{
    int curr;
    Queue que;
    QueueInitialize(&que);

    visited[index] = 1;
    Enqueue(&que,index);
```