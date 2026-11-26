| Athlete | Robert | Sally | Nicole | Larry | Kent |
|---|---|---|---|---|---|
| Robert | 0 | 0 | 0 | 1 | 1 |
| Sally | 0 | 0 | 0 | 1 | 0 |
| Nicole | 1 | 0 | 0 | 0 | 0 |
| Larry | 1 | 1 | 0 | 0 | 0 |
| Kent | 1 | 0 | 0 | 1 | 0 |

group are represented as nodes while their social friends are the edges [5]. The maximum clique of Facebook can then be interpreted as follows:

Of all n number of friends one has, the maximum clique is the number of all the friends that are friends with each other, illustrating the strong connection between the group [6].

Table 6.1 illustrates the maximum clique problem and summarizes the top selected athletes who play common sports for one of the elementary schools in a state. The table only shows the names of the top five athletes. The entry of i, j is 1 if athletes i and j play a common sport, and 0 otherwise. The diagonal entries are 0 in this case. Referring to the table, Robert and Larry happen to play the same sport; therefore, the entry for (i, j) = (1, 4) is 1. Meanwhile, Robert and Sally do not play any sport in common; therefore, the entry for (i, j) = (1, 2) is 0.

The information from Table 6.1 can be represented conveniently in a graph. The nodes represent the athletes and they are represented as undirected edges if and only if the corresponding athletes play a common sport. The resulting undirected graph of Table 6.1 is shown in Figure 6.1, where the graph is G(V, E) with V = {v1, v2, v3, v4, v5} and edge set E ⊆ V × V. In this graph, the nodes represent Robert, Sally, Nicole, Larry, and Kent, respectively. For example, athletes v2 and v1 play the same sport; therefore, an undirected edge connects these two nodes.

The cliques of cardinality of two or higher in the graph in Figure 6.1 are

+   - {v1, v4, v5}
+   - {v1, v4}
+   - {v1, v5}
+   - {v4, v5}
+   - {v1, v3}
+   - {v2, v1}

Obviously, the maximum clique of the graph in this example is {v1, v4, v5} with ω(G) = 3. This represents Robert, Larry, and Kent as the maximum clique of the top athletes playing common sports in the school.

# ## 6.1.1 Greedy Algorithm for Finding the Maximum Clique

We discuss a greedy algorithm for finding the maximum clique. The graph G(V, E) has nodes V = {v1, v2, ..., vn}. The algorithm starts with finding the nodes adjacent to the first node, v1. The nodes are adjacent only if ei,j ∈ E and {vj, vi} ⊆ V. Once all the adjacent nodes to v1 have been determined, the total number of adjacent nodes is stored as variable k1. At the same time, all the adjacent nodes to v1 are stored in an array p1[k1] = vj. Next, among all the