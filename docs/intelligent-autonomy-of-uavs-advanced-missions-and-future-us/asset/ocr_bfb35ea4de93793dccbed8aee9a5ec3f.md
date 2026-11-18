or twice for duplicated edge. The Chinese postperson problem works well for applications where it is necessary to traverse every part of the space.

# Algorithm 4 Chinese Postperson Problem Algorithm

+   1. Input : s (start vertex), G (connected graph where each edge has a cost value)
+   2. Output : P (value if tour found or empty is no tour found)
+   3. For i = 2, ..., n - 1 do
+   4. if s∈even(G), then P=FindEulerCycle(G,s)
+   5. else
+      O = FindOddVertices(G)
+      O' = FindAllPairsShortestPath(O)
+      Mate = FindMinMatching(O')
+      G' = (G, Mate)
+      P = FindEulerCycle(G', s)
+   6. end
+   7. end
+   8. Return P

The environment is initially known in the form of a prior map. This prior map is converted into a graph structure with goal locations as nodes in the graph and paths between goals as edges in the graph. The first step in solving the coverage problem is to assume the prior map is accurate and generate a tour that covers all the edges in the graph. This Chinese postperson problem pseudo-code can be represented as Algorithm 4. Its optimal tour consists of traversing all the edges in the graph at least once and starting and ending at the same node.

The first step in Algorithm 4 is to calculate the degree of each vertex. If all the vertices have even degree, then the algorithm finds an Euler tour using the End-Pairing technique pairing. If any vertices have odd degree, a minimum weighted matching among the odd degree vertices is found using an all pairs shortest path graph of the odd vertices. Because the matching algorithm requires a complete graph, all pairs' shortest path algorithm is a way to optimally connect all the odd vertices. The matching finds the minimum cost set of edges that connect the odd nodes. Finally, the algorithm finds a tour on the new Eulerian graph. The end-pairing technique is used to generate the Eulerian cycle from the graph, consisting of two steps:

+   1. First, it builds cycles that intersect at least one vertex.
+   2. Next, the cycles are merged together two at a time by adding one cycle onto another at the intersecting vertex.