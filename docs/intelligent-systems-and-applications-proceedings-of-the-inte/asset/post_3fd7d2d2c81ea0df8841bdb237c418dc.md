
## 3.2 Budget Reassignment

How shall we dispatch time budget? Data dissemination from the sink to sensor nodes. We can formulate this problem as a budget reassignment problem.

### Problem 4.
**Input:** Given a query plan Q, a sensor network \(WSN = (V, E)\), with a start node \(s\), a target node \(t\), and a deadline \(D\). Each edge \(e_{ij} \in E\) has an associated positive integral cost \(c_{ij}\) and a positive integral delay \(d_{ij}\). Assume we need transfer 1 data units on \(edge_{ij}\) in Q. Let \(H_{ij}\) be the Hop number of \(edge_{ij}\), \(r_i\) denote the receive time of \(node_i\).
**Output:** Find time budget of nodes.
**Goal:**

```
\(Min : \alpha \Sigma \frac{H_{ij}^2}{T_{ij}}\)
```

such that

```
\(T_{ij} = r_i - r_j\)
\(r_s - r_t \le D\)
```

For all edges:

```
\(r_i = r_j + T_{ij}\)
\(T_{ij} \ge 1\)
```

This is not a LP format, we need consider to derive other solutions. In this paper, we design a Dynamic programming algorithm to derive the optimal assignment of time budgets. Nonlinear optimal control problems of the above type are typically hard to solve, computational expensive problems. Common solution techniques are based on dynamic programming (DP) and the Hamilton-Jacobi-Bellman method [8]. Dynamic programming (DP) is a very powerful algorithmic paradigm in which a problem is solved by identifying a collection of subproblems and tackling them one by one, smallest first, using the answers to small problems to help figure out larger ones, until the whole lot of them is solved. To provide best assignment of budgets, we solve this problem using DP, and formulate the budget assignment as follow:

```
\(f_X(t) = \min_{0 \le t_X \le t - Base_X} \min_{\forall l \in adj(X)} \sum \{g_X(t_X) + f_l(t - t_X)\} \quad (2)\)
```

such that:

```
\(g_{X1} = \frac{H_{X1}^2}{t_X}\)
\(f_s = 0\)
\(t > 0\)
```

where \(g\) is the energy consumption function, \(Base_X\) is the minimal time requirement of \(node_X\).

For this program, the running time is $O(nT^*) = O(nT_{total})$, where $T^*$ is the maximum time budget $\le$ total time budget.

We now prove that any DP-based budget assignment is optimal via Theorem 2.

### Theorem 2. [Optimality] The assignment of time budget is optimal.

Proof. A problem is said to satisfy the Principle of Optimality if the subsolutions of an optimal solution to the problem are themselves optimal solutions for their subproblems.

Let BT be the tree corresponding to the optimal way of assigning budget for tree T. BT has a set of subtree SBT1, SBT2, ..., SBTi for subtrees STi of T.

The cost corresponding to BT is

$Cost(BT) = g_{X1}(t_X) + \sum_i Cost(SBT_i)$

for the Principle of Optimality [2] to hold, we need to show that SBT1 is the best tree of ST1.

The proof is by contradiction. If SBT1 is not optimal, then there would be a better tree SBT'1 for ST1.

$Cost(BT') = g_{X1}(t_X) + Cost(SBT'_1) + \sum_{i, i \neq 1} Cost(SBT_i)$

$< g_{X1}(t_X) + \sum_i Cost(SBT_i) = Cost(BT)$

Thus, $Cost(BT') < Cost(BT)$, which contradicts the fact that $BT$ was the best assignment tree for $T$. Therefore, $BT$ must be optimal. Q.E.D.

![](img/207b1156b3e1975e9436d1783250becc_273_0.png)

Fig. 2. Budget reassignment via DP.

## Algorithm 2 Critical Path Finding

```
Input: A sensor network WSN = (V, E^r), a query plan Q = (V, E^s)
Output: Critical Path CP
1: PROCEDURE: CriticalPathFinding.PERT(WSN, Q)
2: Initialize fin[v] <- 0
3: for all vertex v_i ∈ V, Consider vertices v in topological order do
4:   for each edge v = w do
5:   set fin[w] = max[fin[w], fin[v] + time(w)]
6:   set Distance[w] = max(Distance[w], Distance[v] + distance[v][w])
7: end for
8: CP <- Report.PERT.Critical.Path()
```

## 4 FPTAS Algorithm for Budget Assignment

Since the DP algorithm is not polynomial in input size. We shall redesign a feasible algorithm to derive the budget assignments. To overcome it, we shall derive the scaling factor, and then use it to adjust the algorithm.

Since \( g_{X_i} = \frac{H_{X_i}^2}{t_{X_i}} \), we chose an integer \( M \) and let \( t'_i = \lfloor \frac{t_i}{M} \rfloor \), where \( t_i \) is the time budget. Then, we derive the optimal solution for the rounded time budgets as follow:

```
\( Mt'_i \ge M(\frac{t_i}{M} - 1) = t_i - M \quad t_i \le Mt'_i + M \)
```

For an optimal solution \( \varphi \) on the rounded time budget:

```
\(\sum_{t_i \in \mathcal{P}} \frac{H_i^2}{t_i} \ge \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{Mt'_i + M} = \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{Mt'_i} \{ \frac{Mt'_i}{Mt'_i + M} \}\)
\( = \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{Mt'_i} (\frac{t'_i}{t'_i + 1}) = \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{Mt'_i} \{ \frac{1}{1 + \frac{1}{t'_i}} \}\)
\(\sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{t_i} (\frac{1}{1 + \frac{1}{t'_i}}) \ge \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{Mt'_i}\)
\(\sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{t_i} \{ 1 + \frac{M}{t_i} \} \ge \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{Mt'_i}\)
```

For our FPTAS solution, we can transform the DP algorithm as follow:

**Goal:** \(\sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{t_i} \frac{M}{t_i} \le \epsilon \cdot OPT = \epsilon \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{t_i}\)

Option 1: Let \( M = \epsilon \cdot smallest(t_i) \) of the paths of the WSN:

```
\(\sum_{t_i \in \mathcal{P}} \frac{H_i^2}{t_i} \{ 1 + \frac{\epsilon \cdot t_i}{t_i} \} = OPT \{ 1 + \frac{\epsilon \cdot t_i}{t_i} \}\)
```

\ge OPT\{1 + \frac{\epsilon \cdot t_{min}}{t_i}\} = OPT\{1 + \frac{M}{t_i}\} \ge \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{M \cdot t_i}

Therefore, OPT(1+\epsilon) \ge \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{M \cdot t_i}. For this algorithm, the FPTAS DP running time is O(n^(totalBudget)).

## Algorithm 3 Path Generator Algorithm

```
Input: A sensor network WSN = (V, E^s), a query plan Q = (V, E^p), Time Budget TB, deadline D
Output: Find a set of sequence of execution path EP={EP_{i,j}}
1: PROCEDURE: PathGenerating(WSN, Q)
2: for all vertex v_i \in V do
3:   status[i] \leftarrow WAITING
4:   edge_status[i] \leftarrow WAITING
5: end for
6: repeat
7:   choose the leaf node CP_j from CP
8:   EdgeGenerating(j)
9:   remove CP_j from CP
10: until CP has no element
11:
12: PROCEDURE: EdgeGenerating(j)
13: status[j] \leftarrow COMPUTING
14: for all vertex v_i \in Adj[j] do
15:   if status[i] = WAITING then
16:     EdgeGenerating(i)
17:   end if
18: end for
19: for all vertex v_i \in Adj[j] do
20:   if edge_status[i][j] = WAITING then
21:     if RS.P[i] = \infty then
22:       RS.P[j] \leftarrow 0
23:     end if
24:     RS[j][i] \leftarrow RS.P[i]
25:     Budget \leftarrow B[i][j] + S[i][j] + RS[i][j]
26:     EP_{i,j} \leftarrow edge Routing(P_{i,j}, Budget) {Find path for P_{i,j} using RSP algorithm}
27:     RS.P[i] \leftarrow Min(RS.P[i], remaining budget)
28:     edge_status[i][j] \leftarrow COMPUTED
29:   end if
30: end for
31: status[j] \leftarrow COMPUTED
```
note: this version of algorithm didn't consider this scenario: if two Path using the same edge e_{i,j}.

Option 2: Assume the smallest time budget of the critical path |CP| is t_CP_min. Let M = \epsilon \cdot t_CP_min.

\sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{t_i} \{1 + \frac{\epsilon \cdot t_i}{t_i}\} = OPT\{1 + \frac{\epsilon \cdot t_i}{t_i}\}
\ge OPT\{1 + \frac{\epsilon \cdot t_{CP_{min}}}{t_i}\} = OPT\{1 + \frac{M}{t_i}\} \ge \sum_{t'_i \in \mathcal{P}} M \cdot \frac{H_i^2}{t_i}

Therefore, OPT(1+\epsilon) \ge \sum_{t'_i \in \mathcal{P}} \frac{H_i^2}{M \cdot t_i}. For this algorithm, the FPTAS DP running time is O(n^(totalBudget / t_CP_min)).

## 5 Conclusion

The WSN is a key component in IOT application systems. WSN can act as intelligent data collection instruments, we can use it as a database for IOT. We assume the sink can generate a feasible query plan, then, the sensor nodes can derive a feasible query propagation plan in run time. This paper proposes a path generation methodology for query propagation plan, that we formulate as the real-time query processing (RTQP) problem, to find a data gathering path of the given query plan that does not violate the given deadline D and the total energy consumption is minimized. FPTAS algorithms were also presented to derive near optimal assignments of the time budgets. The properties of the proposed algorithms were also discussed.

## References

- 1. Luigi Atzori, Antonio Iera, and Giacomo Morabito. The internet of things: A survey. Comput. Netw., 54(15):2787–2805, October 2010.

- 2. Richard Ernest Bellman. Dynamic Programming. Dover Publications, Incorporated, 2003.

- 3. Chiara Buratti, Andrea Conti, Davide Dardari, and Roberto Verdone. An overview on wireless sensor networks technology and evolution. Sensors, 9(9):6869–6896, 2009.

- 4. Delphine Christin, Andreas Reinhardt, Parag Mogre, and Ralf Steinmetz. Wireless sensor networks and the internet of things: Selected challenges. In Proceedings of the 8th GI/ITG KuVS Fachgespräch Drahtlose Sensornetze; Hamburg, Germany, pages 31–34, Aug 2009.
