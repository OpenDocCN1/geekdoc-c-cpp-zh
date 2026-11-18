algorithms are called BFST, DSPT, and EDSPT algorithms. We assume 1 publisher as the source node (host5) located at switch 5, and 12 subscribers located in different areas of the Abilene network topology shown in Fig. 9. The bandwidth of the edges (links) was set randomly within the range from 100Mbps to 1Gbps, and the capability of nodes was set randomly from 3Gbps to 7Gbps. However the BFST algorithm considered all edge weights as 1.

We used POX as the OpenFlow controller and implemented the multicast tree algorithms using Pyretic. We ran to measure the following network performance metrics, namely, throughput and jitter, for the multicast algorithms using BFST, DSPT, and EDSPT. We used Iperf to create Transmission Control Protocol (TCP) and User Datagram Protocol (UDP) data stream packets. The experiment time for every test case was 30 seconds.

Fig. 10 shows the throughput for different numbers of multicast group subscribers We can see that the multicast algorithm using EDSPT (i.e., the proposed algorithm) outperforms the algorithms using BFST and DSPT.

We also conducted the jitter measurement. By using Iperf the publisher sends UDP packets to the subscribers for 30 seconds. Fig.11 shows the jitter for different numbers of subscribers. We can see that the multicast algorithm using EDSPT outperforms the algorithms using BFST and DSPT.

![](bbox=[0.25, 0.43, 0.75, 0.58])

Fig. 9. The network environment for simulating multicast algorithms

![](bbox=[0.102, 0.61, 0.48, 0.75])

Fig. 10. The throughput comparisons

![](bbox=[0.5, 0.61, 0.895, 0.75])

Fig. 11. The jitter comparisons

# ## 5 CONCLUSION

This paper proposes a load-balancing algorithm and a multicast algorithm on the basis of the extended Dijkstra's shortest path algorithm for SDN. The extended Djiks-