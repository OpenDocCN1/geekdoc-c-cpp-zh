
## FIGURE 19-9 Steps in the execution of Dijkstra's algorithm

Fix the distance to San Francisco at 0

Process the arcs out of San Francisco (Dallas, Denver, Portland)
- Enqueue the path: San Francisco → Dallas (1468)
- Enqueue the path: San Francisco → Denver (954)
- Enqueue the path: San Francisco → Portland (550)

Dequeue the shortest path: San Francisco → Portland (550)

Fix the distance to Portland at 550

Process the arcs out of Portland (San Francisco, Seattle)
- Ignore San Francisco because its distance is known
- Enqueue the path: San Francisco → Portland → Seattle (680)

Dequeue the shortest path: San Francisco → Portland → Seattle (680)

Fix the distance to Seattle at 680

Process the arcs out of Seattle (Boston, Portland)
- Enqueue the path: San Francisco → Portland → Seattle → Boston (3169)
- Ignore Portland because its distance is known

Dequeue the shortest path: San Francisco → Denver (954)

Fix the distance to Denver at 954

Process the arcs out of Denver (Chicago, Dallas, San Francisco)
- Ignore San Francisco because its distance is known
- Enqueue the path: San Francisco → Denver → Chicago (1661)
- Enqueue the path: San Francisco → Denver → Dallas (1604)

Dequeue the shortest path: San Francisco → Dallas (1468)

Fix the distance to Dallas at 1468

Process the arcs out of Dallas (Atlanta, Denver, Los Angeles, San Francisco)
- Ignore Denver and San Francisco because their distances are known
- Enqueue the path: San Francisco → Dallas → Atlanta (2193)
- Enqueue the path: San Francisco → Dallas → Los Angeles (2708)

Dequeue the shortest path: San Francisco → Denver → Dallas (1604)

Ignore Dallas because its distance is known

Dequeue the shortest path: San Francisco → Denver → Chicago (1661)

Fix the distance to Chicago at 1661

Process the arcs out of Chicago (Atlanta, Denver)
- Ignore Denver because its distance is known
- Enqueue the path: San Francisco → Denver → Chicago → Atlanta (2460)

Dequeue the shortest path: San Francisco → Dallas → Atlanta (2193)

Fix the distance to Atlanta at 2193

Process the arcs out of Atlanta (Chicago, Dallas, New York)
- Ignore Chicago and Dallas because their distances are known
- Enqueue the path: San Francisco → Dallas → Atlanta → New York (2949)

Dequeue the shortest path: San Francisco → Denver → Chicago → Atlanta (2460)

Ignore Atlanta because its distance is known

Dequeue the shortest path: San Francisco → Dallas → Los Angeles (2708)

Fix the distance to Los Angeles at 2708

Process the arcs out of Los Angeles (Dallas)
- Ignore Dallas because its distance is known

Dequeue the shortest path: San Francisco → Dallas → Atlanta → New York (2949)

Fix the distance to New York at 2949

Process the arcs out of New York (Atlanta, Boston)
- Ignore Atlanta because its distance is known
- Enqueue the path: San Francisco → Dallas → Atlanta → New York → Boston (3140)

Dequeue the shortest path: San Francisco → Dallas → Atlanta → New York → Boston (3140)

As you read through the implementation of Dijkstra's algorithm, it is useful to keep the following points in mind:

- Paths are explored in order of the total distance rather than the number of hops. Thus, the connections beginning with San Francisco → Portland → Seattle are explored before those of either San Francisco → Denver or San Francisco → Dallas, because the total distance is shorter.

- The distance to a node is fixed when a path is dequeued, not when it is enqueued. The first path to Boston stored in the priority queue is the one that goes through Portland and Seattle, which is not the shortest available path. The total distance along the path San Francisco → Portland → Seattle → Boston is 3169. Because the minimum distance is only 3140, the San Francisco → Portland → Seattle → Boston path is still in the priority queue when the algorithm finishes its operation.

- The arcs from each node are scanned at most once. The inner loop of the algorithm is executed only when the distance to that node is fixed, which happens only once for each node. As a result, the total number of cycles executed within the inner loop is the product of the number of nodes and the maximum number of arcs leading from a node. A complete analysis of Dijkstra's algorithm is beyond the scope of this text, but the running time is O(M log N), where N is the number of nodes and M is either N or the number of arcs, whichever is larger.

## 19.7 Implementing priority queues

As is often the case, the performance of Dijkstra's algorithm depends to a large extent on how well its underlying operations are implemented. For example, if you can improve the efficiency of the priority queue implementation, Dijkstra's algorithm will run more quickly, because it depends on the priority queue package. If you implement priority queues using the strategy described in exercise 4 from Chapter 11, the enqueue method in the PriorityQueue class requires O(N) time. You can improve the performance of the priority queue package to O(log N) by using a data structure called a partially ordered tree, which is a binary tree in which the following two properties hold:

- 1. The nodes of the tree are arranged in a pattern as close to that of a completely symmetrical tree as possible. Thus, the number of nodes along any path in the tree can never differ by more than one. Moreover, the bottom level must be filled in a strictly left-to-right order.

- 2. Each node contains a key that is always less than or equal to the key in its children. Thus, the smallest key in the tree is always at the root.

As an example, the following diagram shows a partially ordered tree with four nodes, each of which contains a numeric key:

![](img/0b1a45d6f24e03accf8c3b950de16661_838_0.png)

The second level of the tree is completely filled, and the third level is in the process of being filled from left to right, as required by the first property of partially ordered trees. The second property holds because the key in each node is always less than the keys in its children.

Suppose that you want to add a node with the key 2193. It is clear where the new node goes. The requirement that the lowest level of the tree be filled from left to right dictates that the new node be added at the following position:

![](img/0b1a45d6f24e03accf8c3b950de16661_838_1.png)

This diagram, however, violates the second property of partially ordered trees, because the key 2193 is smaller than the 2708 in its parent. To fix the problem, you begin by exchanging the keys in those nodes, like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_838_2.png)

In general, it is possible that the newly inserted key would have to be exchanged with its parent in a cascading sequence of changes that proceed up through the levels of the tree. In this specific case, the process of exchanging keys stops here because 2193 is greater than 1604. In any event, the structure of the tree guarantees that the total number of such exchanges will never require more than O(log N) time.

The structure of the partially ordered tree means that the smallest value in the tree is always at the root. Removing the root node, however, takes a little more work because you have to arrange for the node that actually disappears to be the rightmost node in the bottom level. The standard approach is to replace the key in the root with the key in the node to be deleted and then swap keys down the tree until the ordering property is restored. If you wanted, for example, to delete the root node from the preceding tree diagram, the first step would be to replace the key in the root node with the 2708 in the rightmost node from the lowest level, as follows:

![](img/0b1a45d6f24e03accf8c3b950de16661_839_0.png)

Then, because the nodes of the tree no longer have correctly ordered keys, you need to exchange the key 2708 with the smaller of the two keys in its children, like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_839_1.png)

Although a single interchange is enough to restore the ordering property of the tree in this example, the general process of finding the correct position for the key that was moved into the root position may require you to swap that element through each of the levels in the tree. As with insertion, deleting the smallest key requires O(log N) time.

The operations that define the partially ordered tree are precisely the ones you need to implement priority queues. The enqueue operation consists of inserting a new node into the partially ordered tree. The dequeue operation consists of removing the lowest value. Thus, if you use partially ordered trees as the underlying representation, you can implement the priority queue package so that it runs in O(log N) time.

Although you can implement partially ordered trees using a pointer-based structure, priority queues are usually implemented using an array-based structure called a heap, which simulates the operation of a partially ordered tree. (The terminology is confusing at first, because the heap data structure bears no
