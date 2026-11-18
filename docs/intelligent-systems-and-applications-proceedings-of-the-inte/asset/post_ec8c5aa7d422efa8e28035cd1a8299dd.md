
the number of sensors is large and the desired area is small, the lifetime of the entire networks will decrease sharply due to frequent message exchanges. Thus, message number should be limited when designing time synchronization approaches in densely connected WSNs.

In this paper, we incorporate the RRP and SRP to present a novel energy-efficient time synchronization approach, namely STETS. Our approach takes advantage of the property of RRP, namely being able to synchronize a large number of nodes at one time. This can help reducing number of messages and thus energy. Also, by using SRP, STETS successfully synchronize the unsynchronized nodes caused by RRP. In STETS, only a small number of nodes in WSNs have the right to send information and each of these nodes only needs to send one message in a single round of time synchronization. Moreover, all messages in our approach are in the form of broadcast for the purpose of decreasing protocol overhead. Thus, energy-efficiency can be ensured in STETS.

The rest of this paper is organized as follows. In section 2, we present the system model of our algorithm. In section 3, we give our algorithm design. In section 4, we simulate STETS and other two approaches and present comparisons on time synchronization error and energy consumption. Finally, we give our conclusion in section 5.

## 2 Model and Strategy

### 2.1 Assumption

We assume that the sensor nodes have unique identifiers. Each node is aware of the set of nodes with which it can directly communicate. These nodes are also termed as the neighboring nodes. We also assume that each node knows the distance to each of its neighboring nodes. This can be achieved through various distance estimation algorithms such as TOA (Time of Arrival) [8], TDOA (Time Difference of Arrival) [9], RSSI (Received Signal Strength Indicator) [10].

![](img/207b1156b3e1975e9436d1783250becc_1576_0.png)

Fig. 1. Spanning tree structure in WSNs

### 2.2 Node Classification

The sensor nodes in the entire WSNs are classified into three categories: undefined node (UN), backbone node (BN) and passive node (PN). Let \( b_i (i \ge 0) \) denote the BN; let \( p_{i,j} (i \ge 0, j \ge 1) \) denote the PN which is the slave node of \( b_i \); The explanations of these nodes are as follows:

- Undefined node (UN): the initial state of each node in WSNs. These nodes will become either BN or PN during the time synchronization.

- Backbone node (BN): the nodes of this state form a spanning tree structure in the network (Figure 1). One certain BN on level \( l (0 < l \le n) \) can communicate with only one BN on level \( l-1 \) and the BN on level \( l \) synchronizes with the BN on level \( l-1 \) through SRP. In the spanning tree, every branch node or root node has one or more child nodes. Not all the leave nodes are distributed on the last level.

- Passive node (PN): each BN except for the one on level 0 takes charge of a group of nodes which are called PNs (Figure 1). These PNs do not belong to any level. By listening to the communication among BNs, these PNs synchronize with their master node, namely the BN who takes charge of them.

If a BN on level \( l (0 < l \le n) \) synchronizes with a BN on level \( l-1 \), the former is the child node of the latter while the latter is the father node of the former. If a PN synchronizes with a BN, the former is the slave node of the latter while the latter is the master node of the former. It should be noted that the BN on level 0 has neither father node nor slave node.

### 2.3 Message Format

There is only one type of message called Sync in the form of broadcast in STETS for the purpose of reducing complexity. The following are the contents of the message:

- ID: the unique identifier of the sender who broadcasts this Sync message.

- FatherID: the unique identifier of the sender’s father node.

- L: the level on which the sender lies.

- RT: If the sender has already received a Sync message from its father node and recorded the timestamp at its arrival, the RT should not be NULL but be filled with the timestamp.

- ST: the timestamp the sender records when sending this Sync message.

## 3 Algorithm Design

In STETS the layering and time synchronization are carried out together. At the time when all the BNs and PNs have been elected in WSNs, time synchronization of all the nodes has also been completed.

### 3.1 BNs and PNs Election

In our approach, the BNs and PNs election process is divided into three phases.

Phase 1: at the beginning of the round of time synchronization, the randomly elected b0 broadcasts a Sync message to all the UNs in the broadcast range. Each of these UNs setups a timer after it receives the Sync message. The initial value of the timer is inversely proportional to the distance between the UN and b0. In this way, elected BNs can be relatively evenly distributed in the WSNs.

Phase 2: when the timer of one certain UN expires, the node becomes a BN. It assigns itself a level, one greater than the level it has received. Then the node broadcasts a Sync message.

Phase 3: Each UN who has received a Sync message in phase 2 checks the FatherID field. If the UN has already received a Sync message from the BN having the identifier FatherID, It will immediately cancel its running timer. And the UN becomes a PN of the BN who sent the message in phase 2. The PN will ignore any other Sync message during the round of synchronization. Otherwise, the UN will setup a timer.

![](img/207b1156b3e1975e9436d1783250becc_1578_0.png)

Fig. 2. WSNs topology using STETS

Then the phase 2 and 3 will be executed repeatedly until the last BN broadcasts a Sync message and it does not receives any Sync message from its child node. This means no child BN will be generated and no Sync message will be broadcasted. At that time, each UN in the network has become either a BN or a PN. Finally, a topology shown in Figure 2 will be created. 31 UNs becomes 9 BNs and 22 PNs. The 9 BNs form a 3-level spanning tree structure in the WSNs.

### 3.2 Time Synchronization

When an UN becomes BN, it will broadcast Sync message. By taking advantage of the time and identifier information contained in the Sync messages, time synchronization can also be achieved.

Assume there is a BN $b_i (i \ge 0)$ on level $l (l \ge 0)$ and it has a child node $b_j (j \ge 0)$ on level $l + 1$. There also exist a group of PNs $p_{j,x} (x \ge 1)$ which are slave nodes of $b_j$. The Sync message broadcasted by either $b_i$ or $b_j$ can certainly be received by $p_{j,x}$ according to the BNs and PNs election. Let $sync1$ and $sync2$ respectively represent the $Sync$ messages from $b_i$ and $b_j$.

- 1. BN Time Synchronization: $b_i$ synchronizes with $b_j$ via the algorithm provided in SRP [5]. At the time when $sync1$ is broadcasted, a timestamp $T_1$ is recorded by the local clock of $b_i$. $sync2$ contains two timestamps $T_2$ in the $RT$ field and $T_3$ in the $ST$ field. When $sync2$ is received by $b_j$, the BN records a timestamp $T_4$. Then, $b_i$ can calculate the time offset between $b_i$ and $b_j$ through $T_1, T_2, T_3, T_4$: $\Delta_{b_i \rightarrow b_j} = \frac{(T_2 - T_1) - (T_4 - T_3)}{2}$ (1)

- 2. PN Time Synchronization: $p_{j,x}$ synchronizes with its master node $b_j$ via the algorithm provided in RRP [3]. At the time when $sync1$ is broadcasted, a timestamp $T_5$ is recorded by the local clock of $p_{j,x}$. By eavesdropping the $sync2$, $p_{j,x}$ knows the timestamp $T_2$. Thus, $p_{j,x}$ can calculate the time offset between $p_{j,x}$ and $b_j$ through $T_2, T_5$: $\Delta_{p_{j,x} \rightarrow b_j} = T_3 - T_5$ (2)

$p_{j,x}$ uses such time offset to synchronize with $b_j$. In the end, each PN will synchronize with its master node while each BN except for $b_0$ will synchronize with its father node.

## 4 Simulation and Performance Evaluation

### 4.1 Simulation Setup

We evaluated the performance of our proposed algorithm by performing STETS and other approaches using the network simulator NS-2. These approaches include Time synchronization based on spanning tree for wireless sensor networks (TSBST) [6] and TPSN [5] which are both based on spanning tree structure for WSNs. The simulation scenario was set as follows: 240 nodes were deployed randomly in a 500m×500m area in which the network density varies as 10, 20, 30, 40, 50 and 60. Here, we define the network density as the average number of neighboring nodes of each sensor node. The density was controlled by setting the communication range.

Our evaluation metrics are energy consumption, global and local time synchronization error. We performed 10000 cycles of time synchronization for each network and we averaged the observed values of these cycles. Each time synchronization cycle lasts 10 seconds because this duration is sufficient for all the nodes in the network to be synchronized and for all the necessary broadcasts to avoid collision. Each message for the three approaches is in the form of broadcast for the purpose of ensuring fairness.
