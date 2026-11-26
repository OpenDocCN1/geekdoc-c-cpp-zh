with communication cost, the presence of costs requires synchronization in the execution flow. A node having two or more predecessors can only start when its predecessor nodes have completed their executions plus the communication costs. If the costs from their predecessor nodes are different then synchronization is performed by considering the edge with the maximum cost. The node can start when its predecessor node with the maximum weight completes its execution.

Figure 8.10 is a weighted directed acyclic graph with communication costs shown on their directed edges. The edges of the graph are described as follows:

+   - \(\vec{e}_{13} = 7 : v_1 \rightarrow v_5\)
+   - \(\vec{e}_{23} = 4 : v_2 \rightarrow v_5\)
+   - \(\vec{e}_{24} = 8 : v_2 \rightarrow v_4\)
+   - \(\vec{e}_{34} = 2 : v_3 \rightarrow v_4\)

From the figure, \(v_5\) has \(v_1\) and \(v_4\) as its predecessors with the communication costs of 7 and units, respectively. The node can only start its execution when both its predecessors have completed their executions as well as satisfying the communication costs on their edges. The other node \(v_4\) has to wait for the completion of \(v_5\) and its communication cost of 2 units as well as \(v_3\) and its communication cost of 8 units.

The rules for scheduling a task \(v_j\) whose predecessor is \(v_i\) in a directed acyclic graph where \(\vec{e}_{ij} = c : v_i \rightarrow v_j\) with communication cost \(c\) onto processor \(P_\nu\) are given as follows:

+   1. If \(v_j\) is assigned to the same processor as \(v_i\), then \(v_j.start = v_i.end\) as the communication cost within the same processor is negligible, or \(\vec{e}_{ij} = 0\).
+   2. Otherwise, if \(v_j\) is scheduled in a different processor, then \(v_j.start = v_i.end + \vec{e}_{ij}\).
+   3. If more than one predecessor exists, then synchronization is performed. The earliest time that the task can start is the maximum of the sum of the execution time of the predecessor tasks and their communication costs. For example, if \(v_j\) has two predecessors \(v_i\) and \(v_t\) that are assigned to processors \(P_1\) and \(P_2\), respectively, then \(v_j.start = max(v_i.end + \vec{e}_{ij}, v_t.end + \vec{e}_{tj})\).

![](bbox=[0.35, 0.72, 0.65, 0.88])

FIGURE 8.10 Directed acyclic graph with communication costs.