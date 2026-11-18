request size is set to 1024 bytes and the response size is set to 512 kilobytes. As shown in Fig. 6, the proposed algorithm has the best average response time.

Throughput is the rate of successful message delivery over a communication channel. In our simulation, the throughput was measured by generating TCP data packets from the clients to the servers with the Iperf tool for 30 seconds. As shown in Figs. 7, the proposed algorithm has higher throughput than the round robin and the randomized algorithms. By considering the shortest paths and the link utilization, the proposed algorithm achieves the highest throughput. The round robin and the randomized algorithms may deflect requests to the far server and even may cause links to be congested. This is why the throughput of the two naive algorithms is lower than that of the proposed algorithm.

The Iperf has the client and the server side program. In the server side program, we can get the value of server loads. This information was used to depict the server load variation by calculating the standard deviation of each server's loads. The standard deviation measures the amount of variation or dispersion from the average server load. As shown in Fig. 8, the proposed algorithm also has the best (smallest) standard server load deviation.

![](bbox=[0.13, 0.37, 0.48, 0.55])

![](bbox=[0.52, 0.37, 0.88, 0.55])

![](bbox=[0.13, 0.55, 0.48, 0.74])

![](bbox=[0.52, 0.55, 0.88, 0.74])

# 4.2 Simulation for the Proposed Multicast Algorithm

We simulate the multicast algorithms based on multicast tree construction algorithms using the breadth first search algorithm, the original Dijkstra's algorithm, and the extended Dijkstra's algorithm, respectively. Those multicast tree construction