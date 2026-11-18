# 3.2 Cluster Assembling

BS broadcasts a Cluster Assembling Beginning packet to start cluster assembly. Each NCHN candidate starts to send join message to CHN whose hop states are maximum in respective NCHN candidate's Queue.

The decision as to whether a node can be a CHN's member is then very simple and efficient. When a CHN does not collect enough NCHN for the required coverage, the CHN will reply an ACCEPT message immediately when it receives a new JOIN message. When the required number of NCHNs is achieved, the CHN will stop the collection process and broadcast COMPLETION message to notify other nodes that are still stuck in backoff time to abandon the CHN. When NCHN candidates get COMPLETION message from CHN, they will eliminate that CHN from their Queue. Of course, a node receiving a COMPLETION message does not mean that the node cannot be a NCHN in the current round. It can still request to join other clusters until its Queue is empty or BS broadcasts Time Out message. When its Queue is empty or BS broadcasts Time Out message, it sleeps in this round.

This method will guarantee that the members of a cluster are all recruited with the NCHNs with more energy that the range can provide. The number of nodes deployed in a deployment region is usually redundant in order to take duty in turn and prolong the network lifespan. For each cluster, only a part of NCHNs are activated for each round. For the sake of energy saving, the number of active nodes should be minimized while still satisfying the required coverage ratio. Fig.1 is the flow chart for Ch3.2.

![](bbox=[0.102, 0.502, 0.891, 0.852])

Fig. 1. Flow chart