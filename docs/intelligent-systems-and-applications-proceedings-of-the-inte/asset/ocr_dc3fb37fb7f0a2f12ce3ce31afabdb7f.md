algorithm based on the sender - the recipient DMTS [3] and the flooding time synchronization protocol (FTSP) [4]. In wireless sensor networks for structural health monitoring of time synchronization mechanism research, literature [5] on the basis of the study of RBS and DMTS, proposed to improve the time synchronization protocol, applied in structural health monitoring of civil engineering. Literature [6] will improve FTSP algorithm applied in the bridge structural health monitoring system, obtain the synchronization precision of the subtle level, and satisfy the demand of the system. Literature [7] FTSP algorithm was applied to Imote2 node, gain time synchronization error is an average of 10 us, the largest 80 us time error, verify the feasibility of FTSP algorithm in structural health monitoring, and points out that the time synchronization accuracy of FTSP is much higher than the required precision of time synchronization in the structural health monitoring.

From the existing time synchronization of structural health monitoring, FTSP time synchronization protocol has the characteristics of high precision and low cost, can meet the demand of structural health monitoring of synchronization. But FTSP algorithm also has shortcomings, that is easily affected by abnormal data, time drift rate increase, affect the synchronization effect.

Structure of this article will focus on monitoring the time synchronization requirements, an improved FTSP algorithm, the maximum to eliminate the influence of abnormal data, while maintaining the high precision, low cost and stability of the time synchronization at the same time.

# 2 The flooding time synchronization protocol

FTSP synchronization mechanism is the core idea is through linear regression algorithm to compensate the drift of sensor node hardware clock, which realize the time synchronization between the nodes in the network.

# 2.1 FTSP time synchronization mechanism

FTSP synchronization protocol implement the sending node using a one-way broadcast messages to accept, the time synchronization between the nodes to the sender, the cluster head nodes, as a network of global standard time node or the source node. Then periodic broadcast synchronous package and reliable time synchronization was achieved by linear regression. Specific steps are as follows:

+   (1) Source node sender (time) radio synchronous package, the complete lead code byte after launch, at the MAC layer marking multiple timestamp, after standardized correction [8] get time scale \(T_{send}\) and record the synchronous package. Each send a new synchronous package, sync the serial number of the SeqNum automatically add 1 ;

+   (2) The receiver node record time lead code finally arrived, after standardized correction accepted time scale \(T_{receive}\) ;

+   (3) The receiver node according to obtain the time scale of \(T_{drive}\) and \(T_{send}\), calculated the local clock and the clock offset between the sending