# # 4 SIMULATION

# ## 4.1 Simulation for the Proposed Load-Balancing algorithm

According to the Abilene core topology, we set up an OpenFlow POX controller and 11 OpenFlow switches as SDN nodes, each of which was linked to the controller logically, as shown in Fig. 4. For the load balancing testing, we assumed two web servers are placed and spread in two different locations in the Abilene network which clients will send requests to. We implemented the proposed load-balancing algorithm and two basic algorithms using Pyretic for the purpose of simulation.

In the simulation testing, we generated Transmission Control Protocol (TCP) data stream from the clients to the servers using Iperf. To extend information, we also used the Netperf to generate request from clients. We defined the request size to 1024 bytes and the response size to be 65536 bytes. For every testing we set the number of clients to be 4, 8, and 12. This simulation was run on a PC with AMD Phenom(tm) 9650 Quad-Core Processor and 8GB of RAM. We compared the proposed algorithm with the round robin and randomized algorithms which do not consider the shortest paths.

![](bbox=[0.205, 0.412, 0.795, 0.602])

**Fig. 4.** The scenario of the Abilene network used in the simulation

The simulation results show that the proposed algorithm is better than the two naive algorithms in the term of end-to-end latency, as shown in Fig. 5. The end-to-end latency is measured by using the ping tool to send 30 packets whose packet size is 65507 bytes from clients to the servers for 30 seconds. The superiority is because the proposed algorithm considers the shortest paths and also the congestion control. On the contrary, it is possible for the naive algorithms to forward requests to the far server to go through some switches. In the real network, a high performance IP routers and switches add approximately 200 microseconds of latency to the link due to packet processing. It means, if the request is deflected to the farthest server to go through a lot of switches, the latency will increase significantly.

We also simulate the response time for each algorithm, where the response time is the time that is needed for a client sending a request to have the reply from the server. To get this response time we generated requests using the Netperf for 30 seconds. The