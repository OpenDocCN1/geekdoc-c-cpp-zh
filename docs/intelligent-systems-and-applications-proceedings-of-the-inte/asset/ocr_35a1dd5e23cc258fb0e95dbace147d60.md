Assume there is a BN $b_i (i \ge 0)$ on level $l (l \ge 0)$ and it has a child node $b_j (j \ge 0)$ on level $l + 1$. There also exist a group of PNs $p_{j,x} (x \ge 1)$ which are slave nodes of $b_j$. The Sync message broadcasted by either $b_i$ or $b_j$ can certainly be received by $p_{j,x}$ according to the BNs and PNs election. Let $sync1$ and $sync2$ respectively represent the $Sync$ messages from $b_i$ and $b_j$.

+   1. BN Time Synchronization: $b_i$ synchronizes with $b_j$ via the algorithm provided in SRP [5]. At the time when $sync1$ is broadcasted, a timestamp $T_1$ is recorded by the local clock of $b_i$. $sync2$ contains two timestamps $T_2$ in the $RT$ field and $T_3$ in the $ST$ field. When $sync2$ is received by $b_j$, the BN records a timestamp $T_4$. Then, $b_i$ can calculate the time offset between $b_i$ and $b_j$ through $T_1, T_2, T_3, T_4$: $\Delta_{b_i \rightarrow b_j} = \frac{(T_2 - T_1) - (T_4 - T_3)}{2}$ (1)

+   2. PN Time Synchronization: $p_{j,x}$ synchronizes with its master node $b_j$ via the algorithm provided in RRP [3]. At the time when $sync1$ is broadcasted, a timestamp $T_5$ is recorded by the local clock of $p_{j,x}$. By eavesdropping the $sync2$, $p_{j,x}$ knows the timestamp $T_2$. Thus, $p_{j,x}$ can calculate the time offset between $p_{j,x}$ and $b_j$ through $T_2, T_5$: $\Delta_{p_{j,x} \rightarrow b_j} = T_3 - T_5$ (2)

$p_{j,x}$ uses such time offset to synchronize with $b_j$. In the end, each PN will synchronize with its master node while each BN except for $b_0$ will synchronize with its father node.

# 4 Simulation and Performance Evaluation

# 4.1 Simulation Setup

We evaluated the performance of our proposed algorithm by performing STETS and other approaches using the network simulator NS-2. These approaches include Time synchronization based on spanning tree for wireless sensor networks (TSBST) [6] and TPSN [5] which are both based on spanning tree structure for WSNs. The simulation scenario was set as follows: 240 nodes were deployed randomly in a 500mX500m area in which the network density varies as 10, 20, 30, 40, 50 and 60. Here, we define the network density as the average number of neighboring nodes of each sensor node. The density was controlled by setting the communication range.

Our evaluation metrics are energy consumption, global and local time synchronization error. We performed 10000 cycles of time synchronization for each network and we averaged the observed values of these cycles. Each time synchronization cycle lasts 10 seconds because this duration is sufficient for all the nodes in the network to be synchronized and for all the necessary broadcasts to avoid collision. Each message for the three approaches is in the form of broadcast for the purpose of ensuring fairness.