
et-forwarding policies [3]. Pyretic is a Python-based language that is extended from Frenetic. Pyretic raises the level of network abstraction and enables programmers to create modular software for SDN [4].

The paper [5] extends the well-known Dijkstra's shortest path algorithm to consider not only the edge weights but also the node weights for a graph derived from the underlying SDN topology. As shown by the simulation results in [5], the extended Dijkstra's algorithm outperforms the Dijkstra's algorithm and the non-weighted Dijkstra's algorithm under the Abilene network [6] in terms of end-to-end latency. This is because the extended Dijkstra's algorithm takes edge weights as transmission delays over edges and takes node weights as process delays over nodes, while the other two algorithms consider only edge weights or no weights.

To show the advantage of the extended Dijkstra's algorithm, this paper proposes a load-balancing algorithm and a multicast algorithm using the extended Dijkstra's algorithm for SDN-based wide area networks. We use Pyretic to implement the proposed algorithms and compare it with related basic algorithms, i.e., the round-robin load-balancing algorithm and the randomized load-balancing algorithm, the breadth-first search tree multicast algorithm and the original Dijkstra's shortest path tree multicast algorithm, under the Abilene network topology with the Mininet emulation tool [7]. As shown by the comparisons, the proposed algorithms outperform the others. The remainder of this paper is organized as follows. In Section 2, we introduce some related work. Section 3 describes the proposed algorithms, and Section 4 shows the simulation results. Finally, this paper is concluded with Section 5.

## 2 RELATED WORK

### 2.1 The Extended Dijkstra's Algorithm

Given a weighted, directed graph G=(V, E) and a single source node s, the classical Dijkstra's algorithm can return a shortest path from the source node s to every other node, where V is the set of nodes and E is the set of edges, each of which is associated with a non-negative weight (or length). In the original Dijkstra's algorithm, nodes are associated with no weight. The paper [5] shows how to extend the original algorithm to consider both the edge weights and the node weights.

Fig. 1 shows the extended Dijkstra's algorithm, whose input is a given graph G=(V, E), the edge weight setting ew, the node weight setting nw, and the single source node s. The extended algorithm uses d[u] to store the distance of the current shortest path from the source node s to the destination node u, and uses p[u] to store the previous node preceding u on the current shortest path. Initially, d[s]=0, d[u]=∞ for u ∈ V, u ≠ s, and p[u]=null for u ∈ V.

Note that the original Dijkstra's algorithm cannot achieve the same result just by adding node weights into edge weights. This is because the node weight should be considered only at the outgoing edge of an intermediate node on the path. Adding node weights into edge weights implies that an extra node weight of the destination node is added into the total weight of every shortest path, making the algorithm return the wrong result.

The extended Dijkstra's algorithm is very useful in deriving the best routing path to send a packet from a specific source node to another node (i.e., the destination node) for the SDN environment in which significant latency occurs when the packet goes through intermediate nodes and edges (or links). Below, we show how to define the edge weights and node weights so that the extended Dijkstra's algorithm can be applied to derive routing path for some specific SDN environment.

Assume that we can derive from the SDN topology a graph G=(V, E), which is weighted, directed, and connected. For a node v∈V and an edge e∈E, let Flow(v) and Flow(e) denote the set of all the flows passing through v and e, respectively, let Capacity(v) be the capacity of v (i.e., the number of bits that v can process per second), and let Bandwidth(e) be the bandwidth of e (i.e., the number of bits that e can transmit per second). The node weight nw[v] of v is defined according to Eq. (1), and the edge weight ew[e] of e is defined according to Eq. (2).

nw[v] = \frac{\sum_{f \in Flow(v)} Bits(f)}{Capacity(v)} \quad (1)

where Bits(f) stands for the number of flow f's bits processed by node v per second.

ew[e] = \frac{\sum_{f \in Flow(e)} Bits(f)}{Bandwidth(e)} \quad (2)

where Bits(f) stands for the number of flow f's bits passing through edge e per second.

Note that we can easily obtain the number of a flow's bits processed by a node or passing through an edge with the help of the “counters field” of the OpenFlow switches’ flow tables. Also note that the numerators in Eq. (1) and Eq. (2) are of the unit of “bits”, and the denominators are of the unit of “bits per second”. Therefore, the node weight nw[v] and the edge weight ew[e] are of the unit of “second”. When we accumulate all the node weights and all the edge weights along a path, we can obtain the end-to-end latency from one end to the other end of the path.

```
Extended Dijkstra's Algorithm
Input: G=(V, E), ew, nw, s
Output: d[][], P[][], P[][]
1: d[s]←0; d[u]←∞, for each u≠s, u∈V'
2: insert u with key d[u] into the priority queue Q, for each u∈V'
3: while (Q≠∅)
4: u←Extract-Min(Q)
5: for each v adjacent to u
6: if d[v] > d[u]+ew[u,v]+nw[u] then
7: d[v]←d[u]+ew[u,v]+nw[u]
8: P[v]←d[u]
```

Fig. 1. The extended Dijkstra's algorithm [5]

### 2.2 SDN-based Load-Balancing

Load balancing is an important concept in networking. The purpose of the load balancing application is to distribute loads among multiple servers in order to get the best performance [8]. Online services such as e-commerce, e-government, web sites, and social networks often use multiple servers to get reliability and high availability. Those systems use a load balancer in the front-end to map requests from the client to the servers. The use of hardware load balancer can be a solution, but it suffers from the expensive price. Furthermore, the hardware load balancer is too rigid because the policy was designed by the company. The emergence of SDN enables users to design their own software load balancer that is suitable for their system and also has a lower price.

Some load balancing methods using the SDN technology are recently proposed. The paper [8] proposed a load balancing algorithm, named LABERIO (LoAd-BalancEd Routing with OpenFlow), to minimize latency and response time and to maximize the network throughput by better utilizing available resources. The algorithm uses ToR (Top of Rack) Switch-to-ToR Switch Paths Table (S2SPT) and Load Allocation Table (LAT). However, maintaining S2SPT becomes a problem for the LABERIO, if the network topology changes. So, LABERIO is not suitable in wide area network because in the wide area we cannot predict the topology changes. The paper [9] proposed the Plug-n-Serve system implementing a load balancing algorithm, called LOBUS (Load-Balancing over Unstructured networks), using OpenFlow for unstructured networks. LOBUS maintains the network topology and link status, and greedily chooses the client-server pair that yields the lowest total response time for each newly arriving request. The paper [10] developed a load balancing algorithm for handling multiple services (called LBMS) by the SDN technology. It uses the FlowVisor, an SDN device to achieve network virtualization, to coordinate multiple controllers each of which handles requests destined for different services. In this paper, we will not compare the proposed load-balancing algorithm with LABERIO, LOBUS, or LBMS, since they are intended for scenarios different from that of the proposed algorithm.

### 2.3 SDN-based Multicast

Recently, Aakash Lyer et al. [11] developed a new multicast algorithm, called Avalanche Routing Algorithm (AvRA), attempting to minimize the size of the routing tree created for each multicast group. Instead of trying to find the shortest path from a group member to the source node of the group, the AvRA tries to find the shortest path to the existing multicast tree node. AvRA is designed for typical data center topologies like the FatTree structure. However we will not compare the proposed algorithm with AvRA, because AvRA is designed for special topologies used in data centers, while the paper focuses on general SDN-based wide area networks.

The multimedia data (e.g., video and audio data) has been a major source of data to be delivered by the multicast algorithm [12]. The growth and popularity of the Internet in the mid-1990's motivated multimedia data delivery over best-effort packet
