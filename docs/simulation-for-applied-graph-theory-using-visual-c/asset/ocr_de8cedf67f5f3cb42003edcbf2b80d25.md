# # Computing the Shortest Path

# ## 4.1 Problem Description

In a weighted graph, a pair of nodes can be linked in one or more unique paths. The objective here is to find the path with the minimum sum of the weights along its path. The shortest path SP between two nodes, the source, and its destination in a graph G(V, E) is defined as follows:

Given a weighted and connected graph G(V, E) with n nodes, find the minimal cost linking a pair of nodes in the graph.

Cost in this problem is normally measured as the total sum of the weights along the path between the two nodes. The source in this path is the starting node while the destination is the ending node. There may exist m different paths from the source to the destination, and the shortest path always refers to the one with the minimal cost.

The shortest path is a fundamental problem in network design. Several references discuss the topic for many applications in network design. The problem of finding more than one shortest path or k shortest paths of a graph is discussed in [1]. This problem applies in the design of alternative routes in the shortest path problem that is widely implemented in the Global Positioning System (GPS). In [2], a constraint is imposed in the shortest path problem for planning the routing model for heavy goods vehicles traveling in a city since they are only allowed on the city streets during certain hours of the working day. Also, the graph theoretical models for interconnection network models are discussed in detail in [34].

In discrete optimization the shortest path problem can be represented by the following equation:

```
SP(source, destination) = min \sum_{ij} x_{ij}w_{ij}

subject to x_{ij} \ge 0 and \sum_{j} x_{ij} - \sum_{j} x_{ji} = \begin{cases} 1 & i = \text{source} \\ -1 & i = \text{destination} \\ 0 & \text{otherwise.} \end{cases}
```