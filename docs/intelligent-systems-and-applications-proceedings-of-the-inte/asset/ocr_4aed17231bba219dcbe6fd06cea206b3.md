In conclusion, by utilizing this multipath routing strategy and expected link lifetime algorithm, EMP-AODV has good performances in VANETs.

# 2.3 The Node-Disjoint Multipath Routing Strategy

The node-disjoint multipath routing has good performances in MANETs [5], we use a multipath strategy to establish routing between source - destination nodes, so as to balance the network load, and make full use of network resources.

![](bbox=[0.33, 0.26, 0.7, 0.44])

Fig. 1. Node-Disjoint Multipath routing

As shown in Figure 1, the node-disjoint multipath routing were established. Destination node (D) receive RREQ message from upstream nodes and uses the next hop node to send a Routing Response (RREP) packet to Sources node (S). Figure2 shows when a node receives the first RREQ, it saves RREQ in cache, then the node compares the message in received RREQ with the RREQ In Cache (RIC) as follows:

+   1. **Compare source ID**: If the ID in RREQ is the same as in RIC, go to step 2, otherwise save the RREQ in cache and go to step 5.
+   2. **Compare broadcast ID**: If the ID in RREQ is the same as in RIC, go to step 3, otherwise, go to step 4.
+   3. **Compare hop count**: If hop in RREQ is greater than in RIC (such as hop(s,k,d) = 4 >> hop(s,k,d) = 3), remove RR and go to step 5, otherwise replace RR with RIC and go to step 5.
+   4. **Compare intermediate nodes' ID**: If one intermediate nodes' ID (inID) in RR is equal to the ID in RIC (such as Rmid(s,k,d) ^ RCinID(s,k,d) = b) go to step 3, otherwise, save RR in cache and go to step 5.
+   5. **Rebroadcast**: If the node is intermediate node, then add the node ID in RREQ and rebroadcast, if the node is destination node, then establish routing table and send RREP to source node.