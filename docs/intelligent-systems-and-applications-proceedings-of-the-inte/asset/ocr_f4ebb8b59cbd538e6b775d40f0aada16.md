ate transmission protocol used for data collection. It takes too long to collect each node's data by using polling manner.

A mesh routing protocol is used in WANET and it is generally divided into three types. These three types of routing protocol are proactive [6], reactive [7], [8], [9], [10], [11] and hybrid routing protocol [12], [13], [14], [15]. In proactive routing protocol, each node has to maintain a routing table which contains route information to another node and it needs to upgrade the routing table frequently. It is not appropriate using in wireless sensor network because the architecture of the WSN is not stable and the bandwidth is small. A reactive routing protocol whereby routes are created on-demand like AODV is better than proactive routing protocol using in WSN. Thus, we compare AODV routing protocol with linked list routing protocol when using in a data collecting wireless network. The comparison is shown below :

| Protocol Comparison | AODV | Linked list routing protocol |
|---|---|---|
| Construct route in data collection. | It takes some time in path discovery whenever a sink node needs to collect data | It doesn't take additional time in reconstruct route because once a linked list network is constructed. It won't change unless there is a new node. |
| When a new node wants to join an existing network. | When a new node wants to join an existing network, data collector needs to construct a path to this node. | When a new node wants to join an existing network, it only communicates with nodes nearby. |
| The stability of data collecting time. | The path is unstable, resulting in an unstable data collecting time. | The path is simple and the data collecting time is stable. |
| The manner of data collection. | Using polling manner in data collection to avoid collision, resulting in worse overall network performance. | Collecting data at one time by using only one command. |
| Application | Mostly used in data transmission. | |

# ## 2.2 General discussion

Based on the above comparison and discussion, we know that the characteristics and advantages of a linked list network is shown below :

+   - To avoid unnecessary time of the route construction, the route doesn't change after finishing constructing a route unless there is a new node.
+   - A new node joins a network quickly and doesn't interfere with other irrelevant nodes.
+   - The routing table and the neighbor table are simple and stable.