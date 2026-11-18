$K_d$ represents the value of $d$-$th$ dimensional coordinate. $P_{nm}$ is the $m$-$th$ attribute of peer $n$. $Max_n$ and $Min_n$ are the maximum and minimum values of that attribute. Thus, once the target values of all dimensions are calculated, the target point ($T_n$) of a peer is the set of target value of all dimensions, shown as follows:

\( T_n = \{K_{n1}, K_{n2}, \cdots K_{nm} | \forall n, d \in N\} \quad (3) \)

$K_{n1}$ is the value of the first coordinate of peer $n$, $K_{n2}$ is the value of the second coordinate of peer $n$ and so forth. As our mechanism is built on algorithm CAN, DRPE is totally distributed without the need of central server. Every peer has to maintain small size of information of peers and resources. Each peer just needs to maintain the information of the domain that it is in and the neighbor peer of the domain without the knowledge of the virtual coordinate axis. Therefore, when the enquired target peer is not known to the source peer, the source peers will use greedy algorithm to get the information of target point.

# 4 Simulation and results

Our DRPE mechanism is evaluated by computer simulations with PeerSim [15]. PeerSim is designed to simulate a large distributed network environment using program language of Java. The numbers of peers in simulation are 128 to 65k. The simulation time is $10^6$ seconds. We let 30 peers randomly join the network and 25 peers randomly leave the network every 10000 cycles. The distribution of peers is exponential distribution and the simulation network topology is shown in Figure 3. The performance metrics are average hop numbers of enquiry packets and query packet numbers.

![](bbox=[0.255, 0.575, 0.745, 0.795])

**Fig. 3.** Simulation network topology

Figure 4 shows the result of average hop number of enquiry packets. It is found that when the number of nodes is less than 1024, the average hop number of proposed DRPE mechanism is little less than that of CAN. However, when the number of nodes