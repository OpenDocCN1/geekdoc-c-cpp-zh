
## Computing the Shortest Path

### 4.1 Problem Description

In a weighted graph, a pair of nodes can be linked in one or more unique paths. The objective here is to find the path with the minimum sum of the weights along its path. The shortest path SP between two nodes, the source, and its destination in a graph G(V, E) is defined as follows:

Given a weighted and connected graph G(V, E) with n nodes, find the minimal cost linking a pair of nodes in the graph.

Cost in this problem is normally measured as the total sum of the weights along the path between the two nodes. The source in this path is the starting node while the destination is the ending node. There may exist m different paths from the source to the destination, and the shortest path always refers to the one with the minimal cost.

The shortest path is a fundamental problem in network design. Several references discuss the topic for many applications in network design. The problem of finding more than one shortest path or k shortest paths of a graph is discussed in [1]. This problem applies in the design of alternative routes in the shortest path problem that is widely implemented in the Global Positioning System (GPS). In [2], a constraint is imposed in the shortest path problem for planning the routing model for heavy goods vehicles traveling in a city since they are only allowed on the city streets during certain hours of the working day. Also, the graph theoretical models for interconnection network models are discussed in detail in [34].

In discrete optimization the shortest path problem can be represented by the following equation:

```
SP(source, destination) = min \sum_{ij} x_{ij}w_{ij}

subject to x_{ij} \ge 0 and \sum_{j} x_{ij} - \sum_{j} x_{ji} = \begin{cases} 1 & i = \text{source} \\ -1 & i = \text{destination} \\ 0 & \text{otherwise.} \end{cases}
```

In the above equation, \(x_{ij}\) is a variable, and \(w_{ij}\) is the cost or weight from the source \(v_i\) to its destination \(v_j\).

The longest path LP is the opposite of the shortest problem defined in a similar manner: Given a weighted and connected graph G with n nodes, find the maximal cost linking a pair of nodes in the graph.

\(LP(\text{source}, \text{destination}) = \max \sum_{ij} x_{ij} w_{ij}\).

Finding the shortest path between the two nodes is a very common problem as it has many real-world applications. For example, the shortest path is needed whenever a driver navigates his or her car to a destination and would like to take the quickest route, or a truck driver needs to distribute the gasoline he or she is carrying to a number of gas stations in a city in a way that the whole job can be completed in the shortest time before moving on to another city.

The shortest path is also important in the wiring between pairs of pins in a compact printed circuit board, which contributes toward making the circuits organized and keeping congestion in the board low. A compact but complete design is also important to minimize the heat generated from of the friction between the components in the circuitry.

The longest path problem also has some real-world applications. For example, in a transportation problem the maximal cost for a path applies to the maximum profit to be collected from various supply centers in a geographical region by visiting the most number of centers. In this case, the maximal cost may refer to the longest path that connects most nodes in the network. Very often, the longest path may end up as finding the Hamiltonian path of the graph as the maximum distance results from visiting all the nodes of the graph.

The bold lines in Figure 4.1 show the shortest path between v1 and vn in a weighted graph. The radius of the graph is 2 while the diameter is 3. The shortest or longest paths of the graph are not necessarily on the paths through the radius and diameter of the graph.

![](img/a8606142bc4a7ea7790e3e66c279b754_104_0.png)

FIGURE 4.1 Shortest path between v1 and vn in a weighted graph.

There are many paths between \(v_1\) and \(v_4\) with their costs indicated as \(C(v_1, v_4)\) as the sum of the weights along the paths. Among them are

```
C(v1, v4) = C(5 : 1 -> 2, 7 : 2 -> 3, 8 : 3 -> 4) = 20
C(v1, v4) = C(5 : 1 -> 2, 7 : 2 -> 3, 4 : 3 -> 6, 5 : 6 -> 4) = 21
C(v1, v4) = C(5 : 1 -> 2, 9 : 2 -> 8, 4 : 8 -> 7, 5 : 7 -> 3, 8 : 3 -> 4) = 31
C(v1, v4) = C(5 : 1 -> 2, 2 : 2 -> 6, 5 : 6 -> 4) = 12
C(v1, v4) = C(5 : 1 -> 2, 2 : 2 -> 6, 3 : 6 -> 5, 1 : 5 -> 4) = 11.
```

Since the size of the graph is small, it can easily be seen that the shortest path SP(\(v_1, v_4\)) is 11, which is along the path \(v_1 \rightarrow v_2 \rightarrow v_6 \rightarrow v_5 \rightarrow v_4\) or

```
SP(v1, v4) = C(5 : 1 -> 2, 2 : 2 -> 6, 3 : 6 -> 5, 1 : 5 -> 4) = 11.
```

At the same time, the longest path LP(\(v_1, v_4\)) of the graph is 31, which is the path \(v_1 \rightarrow v_2 \rightarrow v_8 \rightarrow v_7 \rightarrow v_3 \rightarrow v_4\) or

```
LP(v1, v4) = C(5 : 1 -> 2, 9 : 2 -> 8, 4 : 8 -> 7, 5 : 7 -> 3, 8 : 3 -> 4) = 31.
```

In most cases, the shortest path problem has many more practical and relevant applications in the real world compared to the longest path problem. Therefore, in this chapter we will concentrate our discussion on the shortest path problem.

We now present four different programs related to the shortest path problems: Code4A, Code4B, Code4C, and Code4D. Code4A is the greedy algorithm solution using Dijkstra's algorithm for the single-source shortest path problem, while Code4B is the dynamic programming approach to the all-pairs shortest path problem using the Floyd-Warshall's algorithm. Code4C is an extension of Code4A with a specific application to designing a simple GPS. Finally, Code4D is another derivation of Code4A for routing a multistage interconnection network (MIN).

### 4.2 Single-Source Shortest Path Problem

The shortest path Dijkstra has its solutions in the form of greedy algorithms, the most common being the Dijkstra, Bellman-Ford, and Floyd-Warshall algorithms. The first two algorithms compute the shortest paths from a single source, while the last computes the shortest paths between all pairs of nodes in a graph. Dijkstra's algorithm is a graph search algorithm that computes the shortest paths on a weighted graph whose weights are nonnegative. The algorithm will not function properly if one or more edges have negative weight values. For edges with negative weights, a good solution is Bellman-Ford's algorithm.

#### 4.2.1 Dijkstra's Algorithm

Dijkstra's algorithm is the most widely used search algorithm for the shortest path problem. The algorithm was proposed by the Dutch computer scientist Edsger Dijkstra in 1959. Dijkstra's algorithm computes the shortest path by recursively selecting the unvisited vertex with the lowest distance to each unvisited neighbor. For a graph with n nodes having nonnegative weights on the edges, the method computes the path with the least cost between a pair of nodes with a complexity of O(n^2). Dijkstra's algorithm computes the shortest path from the source node to its destination by recursively computing the shortest paths from the source node to all other nodes in the graph first. The last node is the destination node whose minimum distance from the source node is obtained after the shortest paths to other nodes have been computed.

The algorithm starts with the source node as the initial node s0. It then searches for all nodes adjacent to s0 and the costs from s0 to the nodes are noted. The vertex s1 with the minimum cost is marked. Next, the costs from s0 to the adjacent nodes of s1 through s1 are calculated. The costs are compared to the costs from the other adjacent nodes of s0 and the lowest values for the nodes are marked as the costs from s0 to the nodes. The process is repeated to other nodes to produce the shortest paths s_j for j = 2, 3, ..., n - 1 until the destination node is reached. The minimum cost for the destination node (the last node) is marked as s_n, and this value stands as the final solution.

Dijkstra's algorithm involves a loop for updating the shortest distances from the source node to other nodes in the recursive process. It is summarized as follows:

```
Given:
Graph G(V, E) for V = [v], E = [W(i, j)] with |V| = n for i, j = 1, 2, ..., n.
Problem:
To find the shortest path from the source Sv to destination Dv, for Sv, Dv ∈ V.
Initialization:
Let count = 0;
Unmark v_i by setting the flag fv_i = 0 for i = 1, 2, ..., n;
Let the cost from Sv to v_o, or D[i] = ∞ and D[Sv] = 0;
Let the Pv_i = -1 be the predecessor node to v_i.
Process:
While (count < n)
Find v_amod the closest unmarked node from Sv;
Mark v_amod by setting the flag fv_i = 1;
For i = 1 to n
If v_i is unmarked, or fv_i = 0
If D[i] > D[v_amod] + W(i, v_amod)
Update D[i] = D[v_amod] + W(i, v_amod);
Assign Pv_i = v_amod;
Endif
Endfor
count++;
Endwhile
Output:
The shortest path SP(Sv, Dv) = D[Dv].
```

Figure 4.2 shows the implementation of Dijkstra's algorithm on the weighted graph G(V, E) with n = |V| = 8. The process starts by marking the source node v1 and the minimum cost
