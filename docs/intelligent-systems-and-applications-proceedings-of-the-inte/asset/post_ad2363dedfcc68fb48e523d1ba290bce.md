
the Internet of Things can effectively facilitate the integration of material production and service management, the integration of the physical world and the digital world. With development of IOT technologies, the most important IOT application areas cover infrastructure construction, public security, environment protection, modern agriculture, intelligent industry, urban management, business service and other fields [1].

Wireless sensor networks (WSN) can be one of the important data sources of IOT [4]. It has been an area of significant research in recent years. Sensor technology has enabled a broad range of ubiquitous computing applications, such as agricultural, industrial, and environmental monitoring [3]. Sensor technologies are important technology in the near future. However, sensor networks are different from traditional networking. Sensor networks have some physical resource constraints and special properties. Thus, we need to redesign the management methodology for them. Physical resource constraints of sensor networks include the limited bandwidth and QoS, limited computation power, limited memory sizes, and limited supply of energy. Effective lifetime of the sensor is determined by its power supply. Energy conservation is one of the main system design issues. As shown in [6], the power consumption of each sensor node is dominated by the cost of transmission.

In scientific settings, WSN can act as intelligent data collection instruments, one might task the relevant subset of nodes to sense the physical world and send the sensed values, using multi-hop communication paths, towards a base station where all the processing takes place. Since the energy cost of processing data is one order of magnitude smaller than the energy cost of transmitting the same data [7], it is more energy-efficient to do as much processing as possible inside the WSN, as this is likely to reduce the number of bytes that are transmitted to the base station.

In this paper, we propose a real-time query processing framework for WSN. Assume the sensors have a query plan, then, we need to derive a feasible query propagation plan to transmit data packets. In real-time applications, the main challenge is to guarantee that the data packet meets its deadline. In such applications, such as a natural disaster monitoring system, the energy consumption is of secondary importance. To support real-time query in WSN, the routing path shall be adjusted to the packet deadlines and try to minimize the energy consumption. However, how to assign the time budget of each routing segment is not an easy problem. To provide the optimal assignment of time budgets, we provide DP-based solutions to derive the assignments.

The rest of this paper is organized as follows: Section 2 provides the network model and problem definition. Section 3 proposes a path generation framework. In section 4, two FPTAS DP algorithms for budget assignment will be discussed. Section 5 is the conclusion.

## 2 Network Model and Problem Definition

Consider an example, a user asks the sink an urgent question by a declarative query, just as in a database system, and then the sink generates a high level query plan for the query. Finally, the infrastructure conducts a query propagation plan from the query plan to efficiently collect and process the data within the sensor network.

In this paper, we study a power-efficient networking problem to generate a data gathering path that does not violate the given deadline. In this section, we present a network model for research on real time query processing. Related terminologies and a problem definition are also defined.

### 2.1 Query Processing and Network Model

The purpose of this paper is to generate a data gathering path of a query plan that it does not violate the given deadline D and the total energy consumption is minimized. We consider a homogeneous wireless sensor network (WSN). A WSN consists of a set of sensor nodes S = {s1, s2, ... , sM}. There is a set of given K discrete power levels P = {P1, P2, ..., PK} for sensor nodes, where Pi > Pj if i > j such that a higher power level results in a larger range to send data to other sensor nodes in WSN. Each power level Pi is associated with a fixed range Ri for signal transmissions and an energy consumption amount C(Pi), where Ri > Rj and C(Pi) > C(Pj) if Pi > Pj.

Assume sensor nodes can change power level in runtime. The set of edges, denoted as E*, would include all possible edges. An edge ei,j ∈ E* represents that sensor nodes si and sj are connected. Furthermore, each edge ei,j ∈ E* could be associated with a weight ei,j that is equal to C(Pi), where a weight denotes the energy consumption in the signal transmission. As pointed out in [6], the energy consumption for a node to transmit signals to another node increases as the n power of the distance between the two nodes, for n ≥ 2. Assume that node si transmits k bits of data and the distance to node sj is d, the energy consumption function is as follows:

```
C_{i,j}(k, d) = \epsilon_{amp} \times k \times d^2
```

In this paper, we study the path generation methodology for query propagation plan, that we formulate as the real-time query processing (RTQP) problem to find a data gathering path of the given query plan that does not violate the given deadline D and the total energy consumption is minimized.

### 2.2 Problem Definition

We formulate the real-time query processing (RTQP) problem (as shown in Figure 1) explored in this paper as follows:

## Problem 1.

```
Algorithm 1 Propagation Plan Generation
Input: A sensor network WSN = (V, E*), a query plan Q = (V, E^q), deadline D
Output: Find a set of sequences of execution paths EP={EP_{i,j}}
1: PROCEDURE: PropagationPlanGeneration(WSN, Q)
2: EP <- MinimalCostPathFinding(WSN, Q)
3: CP <- CriticalPathFinding.PERT(WSN, EP)
4: If finishing time of CP violates deadline then
5: BudgetReassignment(Q)
6: ...
7: end if
8: Return path EP
```

Input: Given a wireless sensor network WSN = (V, E*) with a query plan QP = (V, E^q) and a given deadline D.
Output: A query propagation plan EP = (V, E^p).
Goal: This problem is to find a sequence of execution path EP_{s,t} which starts from v_s and ends at v_t. (E_{p,s,t} transfers data before EP_{t'=t,v} such that ft(sink) <= D and \sum_{i,j} \sum_{e_{i,j} \in EP} p(e_{i,j}) d(e_{i,j}^q) is minimized.

This problem is very hard to solve directly. We transfer this problem into two sub problems to reduce complexity. The first one is time budget assignment problem that we summarize in problem 2, and the other is one is RSP problem that we summarize in problem 3.

![](img/207b1156b3e1975e9436d1783250becc_270_0.png)

Fig. 1. The problem definition.

## Problem 2.

Input: Given DAG G = (V, E) and a budget B. Each edge e_{m,n} \in E represents there is a need to transfer k_{m,n} = tr(e_{m,n}) bytes of data from v_m to v_n with distance \(d_{m,n} = dis(e_{m,n})\). Edge \(e_{m,n}\) is associated with a power consumption function \(p_{m,n} = p(k_{m,n}, b_{m,n}, d_{m,n})\). Output: A DAG \(GB = (V, E^b)\). Each edge \(b_{m,n} \in E^b\) represents the budget of \(G\). Goal: The critical path of \(GB\) is \(CP = (V', E^{b'}) \in GB\). This problem is to find an assignment of \(B\) such that \(\sum E^{b'} \le GB\), and the power consumption \(\sum_{e \in G} p(k_{m,n}, b_{m,n}, d_{m,n})\) is minimal.

## Problem 3.

Input: Given a sensor network \(WSN = (V, E)\), with a start node \(s\), a target node \(t\), and a deadline \(D\). Each edge \(e_{ij} \in E\) has an associated positive integral cost \(c_{ij}\) and a positive integral delay \(d_{ij}\). Output: Find a path \(s\) to \(t\). The cost (respectively, delay) of a path is defined as the summation of the costs (respectively, delay) along all of its edges. Goal: Find the minimum cost s-t path in \(WSN\) such that delay along this path does not exceed a given bound D.

The real-time query processing problem is NP-hard, we prove it as Theorem 1:

Theorem 1 (NP-hardness). The RTQP problem is NP-hard.

Proof. It comes directly from a special case when we only consider one segment of query plan and a deadline D. It reduces to a RSP [5] problem.

## 3 A Path Generation Framework With DP Budget Assignment

### 3.1 Path Generation Framework

In this section, we explain the proposed framework consequently. It contains four major procedures: minimal cost path finding, critical path finding, budget reassignment, and path regenerating.

Algorithm 1 shows the propagation plan generation. It is the major framework of our proposed mechanism. At the beginning, the algorithm assumes that all nodes are set with the minimal transmission range. This algorithm will invoke an algorithm to derive the paths of the query plan with minimal cost (Line 2). Then, it invokes Algorithm 2 to determine which path is the critical path (Line 3). If the derived path violates the deadline, this algorithm would invoke the proposed DP Algorithm (shown in next section) to reassign the time budget and then generate a new path by Algorithm 4.

To assign feasible time budgets, it is necessary to know the longest path of the transmission. Algorithm 2 shows how to find the critical path under the PERT algorithm (Line 2-8) [9]. In this paper, we design a DP algorithm and a FPTAS DP algorithm to derive the optimal assignment of time budgets. Finally, we adopt Algorithm 4 to generate the execution path.
