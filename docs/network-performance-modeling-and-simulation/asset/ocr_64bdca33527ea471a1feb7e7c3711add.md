![](bbox=[0.28, 0.145, 0.715, 0.445])

Figure 1.13: Examples of Dimension-order routing in a 2-D torus. Only input buffers are shown. Some buffers are omitted for simplicity. Packets are routed from node (3,1) to (0,3) and from (1,3) to (2,1). Half of the upper channels are never used (shaded buffers) because the maximum packet distance is half the torus size due to wrap-around connections.

destination in any dimension is half of the torus size, half of the higher level virtual channels will never be used (shaded buffers in Fig. 1.13). In spite of the simplicity of the dimension-order routing algorithm, it performs considerably well under the uniform random traffic condition. However, the performance degrades quickly if there are some hot spots in the traffic patterns. Furthermore, there is no fault-tolerance capability in the dimension-order routing algorithm.

# 1.4.2. Fully Adaptive Routing

In a multiprocessor network, there are usually multiple paths from a source to a destination. In adaptive routing, the routing function R may have more than one output channel as a candidate, and the selection function S will choose one of them based on the local traffic condition F. If a routing algorithm can use all possible shortest paths between any pair of source and destination nodes, then it is a fully adaptive routing