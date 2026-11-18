
In summary, the throughput results show that TORA is the recommended routing protocol to be used in varying traffic loads with high node speeds in a medium-sized network of 50 nodes. OLSR did well in keeping a lower delay than TORA; however, the throughput results suggested a continuous decrease as traffic load increased. TORA's behavior favors not only mobility but also traffic load. AODV is also the winner of medium-sized networks; it comes third and behaves in the same manner as TORA. Its reaction favors traffic load; however, mobility degrades its performance. AODV could also be well recommended as an alternative option in this scenario.

## Scenario 9: Varying Traffic Load in a Large-Sized Network

(N = 100, NS = 30 m/s, PL = 5,000 and 50,000 bytes)

Figure 11.35 compares throughputs of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) with a node speed of 30 m/s for a large network of N = 100 nodes. Throughput results show that TORA performed well in large networks with high mobility and higher traffic loads. DSR, with a packet length of 50,000 bytes, increases pace after 350 s of simulation time and increases throughput over OLSR.

![](img/05f64174de24f24a990b134b347a6569_289_0.png)

FIGURE 11.35 Average throughput versus simulation time (N = 100, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

The presence of a large node size and mobility contribute to DSR's performance improvement. In large networks, DSR is able to establish multiple routes to a destination. On the other hand, DSR has a lower throughput in low traffic loads. OLSR's throughput drops independently of packet lengths (80,000 bits/s). AODV responded with the same throughput performance to both packet lengths. It also achieves the same throughput of 70,000 bits/s regardless of traffic load. TORA achieved 100,000 bits/s for a packet length of 5,000 bytes, and throughput increased to 230,000 bits/s at a packet length of 50,000 bytes. DSR achieved a throughput of 20,000 bits/s at a packet length of 5,000 bytes and increased to 150,000 bits/s at a packet length of 50,000 bytes.

Figure 11.36 compares routing loads for all routing protocols considered. OLSR maintains a low and consistent routing load throughout simulation time.

Figure 11.37 compares retransmission rates of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) with a node speed of 30 m/s for a large network of N = 100 nodes. Overall, TORA has higher retransmission attempts than DSR. We observe that TORA has

![](img/05f64174de24f24a990b134b347a6569_290_0.png)

FIGURE 11.36 Average routing load versus simulation time (N = 100, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

![](img/05f64174de24f24a990b134b347a6569_291_0.png)

FIGURE 11.37 Average retransmission versus simulation time (N = 100, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

a lower retransmission rate at a packet length of 50,000 bytes than the packet length of 5,000 bytes. However, DSR has more retransmission at a packet length of 50,000 bytes than that of 5,000 bytes.

Figure 11.38 compares packet delays of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) with a node speed of 30 m/s for a large network of N = 100 nodes. We observe that TORA has higher delays than the other three routing protocols studied. However, TORA's delay decreases with packet length. OLSR has a low delay and is consistent in both packet lengths. AODV shows a lower delay than OLSR and maintains the same delay for both packet lengths. DSR may have a lot of stale routes in its cache; however, results depicted a good throughput when mobility and traffic load are high in a large network. The result suggests that DSR can have a good scalability for node mobility in a large network with regards to packet overhead. This means that the control packets will not increase sharply when mobility increases, as shown in Figure 11.30.

In summary, TORA performed well in a large network and under high node mobility and traffic load conditions. DSR, on the other hand, can be used as well. TORA and DSR reacted well to traffic load and mobility in large networks; however, OLSR and AODV have no significant differences in varying traffic loads.

![](img/05f64174de24f24a990b134b347a6569_292_0.png)

FIGURE 11.38 Average delay versus simulation time (N = 100, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

## COMPARATIVE ANALYSIS

To investigate the combined effect of node density and mobility for OLSR, AODV, DSR, and TORA on an 802.11 MANET, we consider three different node density scenarios, N = 10, 50, and 100 nodes, and two node mobility scenarios, 20 and 30 m/s.

The combined effect of node density (N = 10, 50, and 100 nodes) and node mobility (20 and 30 m/s) on average packet delay for OLSR, AODV, DSR, and TORA is illustrated in Figure 11.39. The average packet delay increases for all routing protocols with a number of nodes higher than 50.

Of the four routing protocols studied, TORA has high packet delays, especially for a large network with high mobility. OLSR (proactive routing protocol) achieved shorter delays because each node maintains a routing table with all possible destinations and the number of hops to each destination. When a packet arrives at a node, it is either forwarded immediately or dropped off.

AODV uses the source-initiated approach in the route discovery process, but for route maintenance it uses a table-driven mechanism. AODV performs better (in terms of packet delays) than DSR when node mobility is

![](img/05f64174de24f24a990b134b347a6569_293_0.png)

FIGURE 11.39 Packet delay versus node density (20 and 30 m/s).

high. Our findings are in close agreement with the work of other researchers [196].

The combined effect of node density and node mobility on network throughput for OLSR, AODV, DSR, and TORA is illustrated in Figure 11.40. The average throughput increases quickly for TORA, OLSR, and AODV with increased node density and mobility. DSR, on the other hand, has difficulty in finding routes when both the node density and mobility are increased, even though throughput dropped slightly for the node density,

![](img/05f64174de24f24a990b134b347a6569_293_1.png)

FIGURE 11.40 Throughput versus node density (20 and 30 m/s).

![](img/05f64174de24f24a990b134b347a6569_294_0.png)

FIGURE 11.41 Routing load versus node density (20 and 30 m/s).

fewer than 50 nodes. However, OLSR achieves better throughput than the reactive protocols (TORA, AODV, and DSR) for a small- to medium-sized network. This is because OLSR senses neighboring nodes to establish a connection and finds a valid route. AODV reacted in the same way as TORA; however, the effects of mobility reduced the network throughputs. TORA offers better throughput in high mobility and a large network scenario than AODV and DSR.

The combined effect of node density and node mobility on routing load for OLSR, AODV, DSR, and TORA is illustrated in Figure 11.41. The routing load of a protocol can influence a node's efficiency of battery energy and scalability. The four routing protocols have different amounts of routing overhead. For example, OLSR has higher routing loads than AODV, DSR, and TORA for node densities smaller than 50 nodes. However, in the case of a large network (around 100 nodes), OLSR has slightly smaller routing loads than TORA. In all network scenarios, DSR has the lightest routing loads compared to the other three protocols.

The combined effect of node density and mobility on retransmission attempts for OLSR, AODV, DSR, and TORA is demonstrated in Figure 11.42. Of the four routing protocols, OLSR has the least retransmission attempts,

![](img/05f64174de24f24a990b134b347a6569_295_0.png)

FIGURE 11.42 Retransmission versus node density (20 and 30 m/s).

whereas TORA has the highest packet retransmission rate for all network scenarios. However, AODV's packet retransmission rate is slightly lower than that of DSR, especially for a large network with more than 50 nodes and high mobility.

The summary of simulation results is presented in Figure 11.43. The well-performed routing protocol for various scenarios is shown in column 3. This might help researchers in selecting the best routing protocol for a particular network scenario.

## OVERALL OBSERVATION AND INTERPRETATIONS

The simulation results presented in this chapter have provided an insight into the impact of routing protocols on WLAN performance. The presence of node mobility, network size, and traffic load implies a variety of reactions to OLSR, DSR, AODV, and TORA routing algorithms. The different properties of each routing protocol have led to a variety of differences in performance. The experimental results, discussions, and summary results (see Figure 11.43) are presented based on the effect of network size, node mobility, and packet length (i.e., traffic loads).
