ing matrix, we choose one of nodes in the highest cost of sub-chain to move to the lowest cost of sub-chain, if the node can be moved. After adjusting the logical chain, we iterate the same process until the cost of sub-chain is balanced.

# 3 LP-based Chain Construction

In addition to the logical circular chain construction problem convert to the traveling salesman problem (TSP), we also utilize linear programming techniques to convert the load-balancing logical circular chain construction problem to a combinatorial optimization problem. Load-balancing logical circular chain is defined as the maximum length difference among sub-chains is minimized. The problem is, therefore, defined as a min-max model.

# Given Parameters:

+   - D={1,2, ..., m} : Index set of original destination pairs. Original destination pairs are composed of sinks, where m is the number of sinks.
+   - N={1,2, ..., n} : Index set of sensors. It includes both nodes and sinks.
+   - L : Index set of links. (i,j) \in L. It means that link between sensor i and j.
+   - u_i : Extra variables. It avoids the multiple chain problems.
+   - C_ij : The cost of link(Lj).

# Decision Variables:

$x_{ij}^d : 1, \text{if a link is chosen by link(L(j)) and } 0 \text{ otherwise, } d \in D.$

# Objective Function:

```
obj: min z
```

# Subject to:

```
\sum_{(j|ij \in L)} x_{ij}^d - \sum_{(j|ji \in L)} x_{ji}^d = \begin{cases} -1, & \forall i = \text{source node} \\ 1, & \forall i = \text{destination node} \\ 0, & \text{else} \end{cases} (2)
\sum_{d \in D} \sum_{(j|(i,j) \in L)} x_{ij}^d = 1, \forall i \in N (3)
\sum_{d \in D} \sum_{(j|(i,j) \in L)} x_{ji}^d = 1, \forall i \in N (4)
\sum_{(j|(i,j) \in L)} c_{ij} x_{ij}^d \le z, \forall d \in D (5)
u_i - u_j + n x_{ij} \le n-1, 2 \le i \neq j \le n (6)
x_{ij}^d \in \{0/1\}, d \in D, (ij) \in L, u_k \ge 0, k \in N (7)
```