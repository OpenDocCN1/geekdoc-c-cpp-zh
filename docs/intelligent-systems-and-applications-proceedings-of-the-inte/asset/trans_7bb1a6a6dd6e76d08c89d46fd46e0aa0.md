

网络。此类多媒体数据传输受多种因素影响，包括未知且时变的带宽、抖动和丢失。会出现诸如如何在多个流之间公平共享网络资源以及如何针对热门内容高效执行一对多通信等问题 [12]。得益于SDN技术，可通过运行在控制器上的应用程序构建组播树来高效解决这些问题。

## 3 PROPOSED ALGORITHMS

### 3.1 The Proposed Load-Balancing Algorithm

In this paper we adopt the concept of virtual IP (VIP) for achieving load-balancing. The client just sends a request to the VIP, and the request will be deflected to one of the multiple servers. Using naive algorithms, such as the round robin algorithm and the randomized algorithm, in wide-area-network load balancing has the possibility to forward a request to the farthest server. This is not efficient because the request and the replied data will go across the network and consume a lot of bandwidth of the whole network. In SDN, the controller has the global information of the whole network, and can decide to forward the request to the nearest server by finding the shortest path with the extended Dijkstra's algorithm from the client to a server, where the shortest path means the path with the smallest summation of node weights and edge weights.

| Proposed Load-Balancing Algorithm |
| :--- |
| Input: \( sw_{src} \), \( S_{dst} \), \( \theta \) |
| Output: \( s_i \in S_{dst} \) |
| 1: \( P \leftarrow\) Dijkstra(\( sw_{src} \), \( S_{dst} \)); \( Q \leftarrow \emptyset \) //P and Q are path sets |
| 2: for every \( p_i \in P \) |
| 3: if \( p_i.server.ll > \theta \) then move \( p_i \) from \( P \) to \( Q \) |
| 4: if \( P \neq \emptyset \) then |
| 5: \( s \leftarrow min(P).server \) |
| 6: else |
| 7: \( s \leftarrow min(Q).server \) |
| 8: return \( s \) |

**Fig. 2** The proposed load balancing algorithm

Fig. 2 shows the proposed load balancing algorithm. The basic idea is to forward each request to the nearest server with the link load (utilization of the link between the server and the switch) lower than a pre-specified threshold \(\theta\). However, if all the servers have link loads larger than the threshold, the algorithm still choose the nearest server. In this way, we can prevent congestion on the servers.

We assume server \( s_i \) is attached to switch \( sw_i \), and a switch is attached with at most one server. Later on, we use \( s_i \) and \( sw_i \) exchangeable for convenience. Given the source switch \( sw_{src} \) to which the request client is attached, the set \( S_{dst} \) of servers, and a prespecified threshold \(\theta\), the proposed algorithm will return the best server for load-balancing.

The link load \(ll_i\) of server \( s_i \) (the utilization of the link \(<s_i, sw_i>\) between the server \( s_i \) and the switch \( sw_i \)) is defined as follows:

$$ll_i = \frac{current\ traffic\ of\ link\ <s_i, sw_i>}{maximum\ bandwidth\ of\ <s_i, sw_i>} \quad (3)$$

Since the proposed algorithm is based on the extended Dijkstra's algorithm [6], we also take the same mechanism to obtain the node weights and the edge weights. Note that \(Edijkstra(sw_{src}, S_{dst})\) will use the extended Dijkstra's algorithm to return a set \(P\) of shortest paths from the source switch \(sw_{src}\) to every server in the server set \(S_{dst}\). Also note that \(p_i.server\) stands for the server associated with the path \(p_i\), and hence \(p_i.server.ll\) stands for the link load of the server associated with the path \(p_i\). Furthermore, the function \(min(P)\) (resp., \(min(Q)\)) will return the shortest one among all shortest paths in \(P\) (resp., \(Q\)).

### 3.2 The proposed multicast algorithm

The proposed multicast algorithm is based on the multicast tree construction algorithm using the extended Dijkstra's algorithm for a multicast group publisher \(p\) to send data packets to all members in the multicast group MG of subscribers. The multicast tree construction algorithm for the proposed multicast algorithm is called the EDSPT (Extended Dijkstra's Shortest Path Tree) algorithm, as shown in Fig. 3. We just add an array \(pred[j]\) to keep track of the predecessor of every node \(i\) so that we can construct a tree \(T\) rooted at \(p\) to span all nodes, in term deriving the subtree MG of \(T\) associated with MG to make all subscribers in the multicast group MG reachable from the publisher \(p\).

| Extended Dijkstra's Shortest Path Tree Algorithm |
| :--- |
| Input: G = (V, E), ev, nw, p, MG |
| Output: MT |
| 1: T={p}; d[p]=0; d[u]=∞ and pred[j]=nil for each u∈V |
| 2: insert u with key d[u] into the priority queue Q, for each u∈V |
| 3: while (Q ≠ ∅) |
| 4: j ← Extract-Min(Q) |
| 5: for every node i, i ∈ T and i is adjacent to j |
| 6: alt = d[j] + ev(i, j) + nw (j) |
| 7: if alt < d[i] then |
| 8: d[i] ← alt |
| 9: pred[j] ← i // set i as a child node of j |
| 10: add i into T |
| 11: return MT, the subtree of T rooted at p associated with MG |

Fig. 3. The extended Dijkstra's shortest path tree (EDSPT) algorithm

## 4 SIMULATION

### 4.1 Simulation for the Proposed Load-Balancing Algorithm

According to the Abilene core topology, we set up an OpenFlow POX controller and 11 OpenFlow switches as SDN nodes, each of which was linked to the controller logically, as shown in Fig. 4. For the load balancing testing, we assumed two web servers are placed and spread in two different locations in the Abilene network which clients will send requests to. We implemented the proposed load-balancing algorithm and two basic algorithms using Pyretic for the purpose of simulation.

In the simulation testing, we generated Transmission Control Protocol (TCP) data stream from the clients to the servers using Iperf. To extend information, we also used the Netperf to generate request from clients. We defined the request size to 1024 bytes and the response size to be 65536 bytes. For every testing we set the number of clients to be 4, 8, and 12. This simulation was run on a PC with AMD Phenom(tm) 9650 Quad-Core Processor and 8GB of RAM. We compared the proposed algorithm with the round robin and randomized algorithms which do not consider the shortest paths.

![](img/207b1156b3e1975e9436d1783250becc_2161_0.png)

**Fig. 4.** The scenario of the Abilene network used in the simulation

The simulation results show that the proposed algorithm is better than the two naive algorithms in the term of end-to-end latency, as shown in Fig. 5. The end-to-end latency is measured by using the ping tool to send 30 packets whose packet size is 65507 bytes from clients to the servers for 30 seconds. The superiority is because the proposed algorithm considers the shortest paths and also the congestion control. On the contrary, it is possible for the naive algorithms to forward requests to the far server to go through some switches. In the real network, a high performance IP routers and switches add approximately 200 microseconds of latency to the link due to packet processing. It means, if the request is deflected to the farthest server to go through a lot of switches, the latency will increase significantly.

We also simulate the response time for each algorithm, where the response time is the time that is needed for a client sending a request to have the reply from the server. To get this response time we generated requests using the Netperf for 30 seconds. The request size is set to 1024 bytes and the response size is set to 512 kilobytes. As shown in Fig. 6, the proposed algorithm has the best average response time.

Throughput is the rate of successful message delivery over a communication channel. In our simulation, the throughput was measured by generating TCP data packets from the clients to the servers with the Iperf tool for 30 seconds. As shown in Figs. 7, the proposed algorithm has higher throughput than the round robin and the randomized algorithms. By considering the shortest paths and the link utilization, the proposed algorithm achieves the highest throughput. The round robin and the randomized algorithms may deflect requests to the far server and even may cause links to be congested. This is why the throughput of the two naive algorithms is lower than that of the proposed algorithm.

The Iperf has the client and the server side program. In the server side program, we can get the value of server loads. This information was used to depict the server load variation by calculating the standard deviation of each server's loads. The standard deviation measures the amount of variation or dispersion from the average server load. As shown in Fig. 8, the proposed algorithm also has the best (smallest) standard server load deviation.

![](img/207b1156b3e1975e9436d1783250becc_2162_0.png)

![](img/207b1156b3e1975e9436d1783250becc_2162_1.png)

![](img/207b1156b3e1975e9436d1783250becc_2162_2.png)

![](img/207b1156b3e1975e9436d1783250becc_2162_3.png)

### 4.2 Simulation for the Proposed Multicast Algorithm

We simulate the multicast algorithms based on multicast tree construction algorithms using the breadth first search algorithm, the original Dijkstra's algorithm, and the extended Dijkstra's algorithm, respectively. Those multicast tree construction

