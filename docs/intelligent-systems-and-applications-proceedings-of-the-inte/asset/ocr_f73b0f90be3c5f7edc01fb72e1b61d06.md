networks. Such multimedia data delivery is affected by a number of factors including unknown and time-varying bandwidth, jitter, and losses. There raise issues such as how to fairly share the network resources among many flows and how to efficiently perform one-to-many communication for popular content [12]. Thanks to the SDN technology, the issues can be efficiently solved by constructing a multicast tree by an application program run on the controller.

# ## 3 PROPOSED ALGORITHMS

# ### 3.1 The Proposed Load-Balancing Algorithm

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

We assume server \( s_i \) is attached to switch \( sw_i \), and a switch is attached with at most one server. Later on, we use \( s_i \) and \( sw_i \) exchangeable for convenience. Given the source switch \( sw_{src} \) to which the request client is attached, the set \( S_{dst} \) of servers, and a