![](bbox=[0.23, 0.08, 0.78, 0.24])

Fig. 3. Node2 broadcasts Worm Pkt. Node3, 4, 5 upgrades its Worm_addr as node2. Thus, node3 originally has a path to node4 (green arrow) and there is a new path to node2 (red arrow).

# 3.3 Data jumping

If one of a node in linked list gets broken, the operation of the whole network also gets broken. Thus, we must adopt some method to avoid this condition happening.

Whenever a node sends packet to another node, the source node waits a short time in order to receive the acknowledge packet (ACK_Pkt) from destination. If the source node does not receive the ACK_Pkt, the data jumping mechanism starts up. Source node broadcasts a packet called Find_Pkt that contains broken node’s address to search another reachable node, which Prev_addr is the same as broken node’s address if it is a forward direction (from data collector to final node) or Next_addr is the same as broken node’s address if it is a reverse direction (final node travels back to data collector). Receiving nodes that satisfies the condition updates its Next_addr or Prev_addr (depends on the transmission direction) as source node address and then responds Find_r_Pkt to source node. The source node updates its Next_addr or Prev_addr(depends on the transmission direction) as the address in packet after receiving Find_r_Pkt. Figure 4 gives an example of data jumping mechanism.

![](bbox=[0.12, 0.61, 0.6, 0.76])

| | Before | After |
|---|---|---|
| Node ID | 003 | 003 |
| Next_addr | 004 | 005 |
| Prev_addr | 002 | 002 |

| | Before | After |
|---|---|---|
| Node ID | 005 | 005 |
| Next_addr | 000 | 000 |
| Prev_addr | 000 | 003 |

Fig. 4. Suppose node4 is unreachable so node3 broadcasts Find_Pkt. Node5 responds Find_r_Pkt because its Prev_addr is node3. Node5 updates its Prev_addr as node3 after receiving Find_Pkt and node3 updates its Next_addr as node5 after receiving Find_r_Pkt.