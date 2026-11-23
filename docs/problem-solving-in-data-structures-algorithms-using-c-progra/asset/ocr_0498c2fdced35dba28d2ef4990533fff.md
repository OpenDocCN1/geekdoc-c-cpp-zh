corresponding to all the adjacent vertices. When the queue is empty, then we will have the distance and parent array fully populated.

# Example 13.12:

```
// Solves SSSP by Dijkstra's Algorithm
// Input: A weighted connected graph G = (V, E)
// with no negative weights, and source vertex v
// Output: The length and path from s to every v

Algorithm Dijkstra(G, s)
    for each v in V do
        D[v] = infinite // Unknown distance
        P[v] = null     //unknown previous node
        add v to PQ     //adding all nodes to priority queue

    D[source] = 0 // Distance from source to source

    while (PQ is not empty)
        u = vertex from PQ with smallest D[u]
        remove u from PQ
        for each v adjacent from u do
            alt = D[u] + length ( u , v )
            if alt < D[v] then
                D[v] = alt
                P[v] = u
    Return D[] , P[]
```

Time Complexity will be O(|E|log|V|)

Note: Dijkstra's algorithm does not work for graphs with negative edges weight.

Note: Dijkstra's algorithm is applicable to both undirected and directed graphs.

# Example 13.13:

```
void DijkstraShortestPath(GraphPtr G, int src)
```