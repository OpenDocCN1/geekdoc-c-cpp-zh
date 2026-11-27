| Program Graph Nodes | DD-Path Name | Case of Definition |
| :--- | :--- | :--- |
| 4 | first | 1 |
| 5–8 | A | 5 |
| 9 | B | 3 |
| 10 | C | 4 |
| 11 | D | 4 |
| 12 | E | 3 |
| 13 | F | 3 |
| 14 | H | 3 |
| 15 | I | 4 |
| 16 | J | 3 |
| 17 | K | 4 |
| 18 | L | 4 |
| 19 | M | 3 |
| 20 | N | 3 |
| 21 | G | 4 |
| 22 | O | 3 |
| 23 | last | 2 |

beyond node 8 to include node 9, we violate the indegree = outdegree = 1 criterion of a chain. If we stop at node 7, we violate the "maximal" criterion. Nodes 10, 11, 15, 17, and 18 are Case 4 DD-Paths. Nodes 9, 12, 13, 14, 16, 19, 20, and 22 are Case 3 DD-Paths. Finally, node 23 is a Case 2 DD-Path. All this is summarized in Table 9.1, where the DD-Path names correspond to node names in the DD-Path graph in Figure 9.4.

Part of the confusion with this example is that the Triangle Problem is logic intensive and computationally sparse. This combination yields many short DD-Paths. If the THEN and ELSE clauses contained blocks of computational statements, we would have longer chains, as we will see in the Commission Problem. We can now define the DD-Path graph of a program.

# Definition

Given a program written in an imperative language, its DD-Path graph is the directed graph in which nodes is DD-Paths of its program graph, and edges represent control flow between successor DD-Paths.

In effect, the DD-Path graph is a form of condensation graph (see Chapter 4); in this condensation, 2-connected components are collapsed into individual nodes that correspond to Case 5 DD-Paths. The single-node DD-Paths (corresponding to Cases 1–4) are required to preserve the convention that a statement (or statement fragment) is in exactly one DD-Path. Without this convention, we end up with rather clumsy DD-Path graphs, in which some statement fragments are in several DD-Paths. —This process should not intimidate testers — high-quality commercial tools are available, which generate the DD-Path graph of a given program. The vendors make sure that their products work for a wide variety of programming languages.