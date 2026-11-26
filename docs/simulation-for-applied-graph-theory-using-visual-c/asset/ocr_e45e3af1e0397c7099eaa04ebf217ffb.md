of the paths from v_i to v_j where the solution is already described in Floyd-Warshall's algorithm. The matrix is obtained by replacing the weights between the pairs of nodes with the binary values of 1 if the directed edge exists and 0 otherwise.

# 4.3.1 Code4B: Implementing Floyd-Warshall's Algorithm

Code4B is the implementation of Floyd-Warshall's algorithm for finding the shortest paths between all pairs of nodes in the weighted graph G(V, E) for n = |V| = 20. Figure 4.5 shows the output of Code4B, which displays the shortest paths between all the nodes as a matrix in the top list view table and its weight matrix at the bottom. The application allows the user to select a pair of source-destination nodes by left-clicking the mouse on the respective nodes, which draws the shortest path between them. The graph is generated randomly and is refreshed with the click of the New Graph button.

Code4B has a single class called CCode4B with source files Code4B.h and Code4B.cpp. Table 4.2 lists some important objects and variables in the program. One particular variable of interest is the three-dimensional array called alpha that computes the shortest path between the source and destination nodes represented by its first two elements. The path goes through several intermediate nodes that are represented as its third element in the array.

Figure 4.6 is the organization of Code4B showing all the functions. The application starts with the constructor CCode4B() that creates the main window and the New Graph button.

![](bbox=[0.12, 0.49, 0.5, 0.88])

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 99 | 0 | 13 | 10 | 6 | 12 | 11 | 9 | 9 | 9 |
| 99 | 99 | 0 | 7 | 4 | 5 | 15 | 15 | 9 | 9 |
| 99 | 10 | 10 | 0 | 5 | 5 | 6 | 12 | 3 | 3 |
| 99 | 99 | 99 | 99 | 0 | 5 | 12 | 13 | 3 | 3 |
| 6 | 99 | 12 | 2 | 5 | 7 | 0 | 14 | 5 | 5 |
| 99 | 99 | 11 | 2 | 5 | 6 | 0 | 13 | 5 | 5 |
| 8 | 99 | 11 | 15 | 10 | 14 | 13 | 0 | 10 | 11 |
| 99 | 99 | 99 | 4 | 3 | 4 | 5 | 3 | 11 | 0 |
| 11 | 99 | 8 | 4 | 3 | 4 | 5 | 3 | 10 | 4 |
| 99 | 99 | 8 | 6 | 5 | 3 | 7 | 3 | 10 | 4 |
| 11 | 99 | 8 | 6 | 5 | 3 | 7 | 3 | 10 | 4 |
| 13 | 99 | 1 | 12 | 9 | 4 | 11 | 10 | 3 | 0 |
| 14 | 99 | 1 | 12 | 9 | 4 | 11 | 10 | 3 | 0 |
| 14 | 99 | 4 | 5 | 4 | 8 | 6 | 7 | 15 | 5 |
| 16 | 99 | 4 | 5 | 4 | 8 | 6 | 7 | 15 | 5 |
| 16 | 99 | 7 | 6 | 3 | 2 | 5 | 4 | 9 | 2 |

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 99 | 0 | 99 | 99 | 99 | 99 | 2 | 99 | 99 | 99 |
| 99 | 99 | 0 | 99 | 99 | 99 | 2 | 3 | 99 | 99 |
| 99 | 99 | 99 | 0 | 99 | 99 | 99 | 99 | 99 | 99 |
| 99 | 99 | 99 | 99 | 0 | 99 | 99 | 99 | 99 | 99 |
| 6 | 99 | 99 | 2 | 99 | 0 | 99 | 99 | 99 | 99 |
| 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 | 99 | 99 |
| 8 | 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 | 99 |
| 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 0 | 99 |
| 10 | 99 | 99 | 7 | 99 | 6 | 1 | 99 | 99 | 99 |
| 11 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 12 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 13 | 99 | 1 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 14 | 99 | 1 | 99 | 99 | 99 | 99 | 99 | 99 | 99 |
| 15 | 99 | 99 | 99 | 4 | 99 | 1 | 4 | 99 | 99 |
| 16 | 99 | 99 | 8 | 99 | 99 | 5 | 4 | 99 | 99 |

FIGURE 4.5 Output from Code4B.