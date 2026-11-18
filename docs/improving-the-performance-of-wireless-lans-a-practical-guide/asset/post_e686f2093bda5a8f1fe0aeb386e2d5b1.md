
![](img/05f64174de24f24a990b134b347a6569_281_0.png)

FIGURE 11.25 Retransmission versus simulation time (N = 100, NS = 20 and 30 m/s, PL = 1,000 bytes).

## Impact of Increasing Traffic Load

This section presents simulation results obtained from scenarios 7, 8, and 9. The impact of increasing traffic loads on MANET routing protocols in three different network sizes is investigated.

## Scenario 7: Varying Traffic Load in a Small-Sized Network (N = 10, NS = 30 m/s, PL = 5,000 and 50,000 bytes)

Figure 11.27 compares the throughputs of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) and a constant node speed of 30 m/s for a network of N = 10 nodes. We observe that OLSR drops packets more than 50% for low mobility and less traffic loads. OLSR did not react with packet lengths, and the throughput remains the same in packet lengths of both 5,000 and 50,000 bytes. This behavior applies to throughputs of TORA and DSR. TORA keeps a consistent throughput of 600 bits/s for both packet lengths considered.

When employing TORA in a small network (N = 10), both node speed and traffic load do not have a great impact on throughput performance. TORA's throughput is the same as before for a node speed of 5 m/s and a packet length of 1,000 bytes (Figure 11.3). AODV reacted differently in this scenario; as the packet length increases, its throughput starts to increase after 500 s of simulation time (better performance than TORA). AODV's throughput increases and passes OLSR for a packet length of 50,000 bytes.

Overall, the throughput results are as follows: OLSR achieved 2,000 bits/s for data traffic loads of 5,000 and 50,000 bytes. The throughputs of TORA and DSR are 500 and 100 bits/s, respectively. AODV achieved 600 bits/s at a packet length of 5,000 bytes and 2,500 bits/s for a packet length of 50,000 bytes.

![](img/05f64174de24f24a990b134b347a6569_282_0.png)

FIGURE 11.26 Packet delay versus simulation time (N = 100, NS = 20 and 30 m/s, PL = 1,000 bytes).

![](img/05f64174de24f24a990b134b347a6569_282_1.png)

FIGURE 11.27 Throughput versus simulation time (N = 10, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

![](img/05f64174de24f24a990b134b347a6569_283_0.png)

FIGURE 11.28 Routing load versus simulation time (N = 10, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

Figure 11.28 compares routing loads of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) and a constant node speed of 30 m/s for N = 10 nodes. Most routing protocols have the same behavior as their throughput characteristics. The only routing protocol that differs in routing load is OLSR, as its routing load does not have a big drop compared to its throughput (see Figure 11.27) and maintains a load of 2,000 bits/s.

Figure 11.29 shows the packet retransmission characteristics of the four routing protocols considered. OLSR has high retransmissions of 0.2 packets/s for both packet lengths. AODV with a packet length of 50,000 bytes achieved a high throughput, but the retransmission attempt is also high, 0.3 packets/s. AODV with packet length of 5,000 bytes has the lowest retransmission rate of 0.1 packets/s.

![](img/05f64174de24f24a990b134b347a6569_284_0.png)

FIGURE 11.29 Retransmission versus simulation time (N = 10, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

Figure 11.30 compares packet delays of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) and a constant node speed of 30 m/s for a network of N = 10 nodes. DSR, in both packet lengths, maintains a low delay regardless of the increase in traffic loads. OLSR reacts in the same way as DSR. TORA has the second highest delay of 0.0015 s, and it does not vary greatly regardless of packet length. AODV, on the other hand, attains the highest delay when packet length is 50,000 bytes. AODV has a lower delay than TORA with a packet length of 5,000 bytes.

OLSR, in most scenarios, maintains a lower packet delay. This is because of the efficient route maintenance, and there is less likelihood of packets being sent through invalid paths or in an event of link failure. We observe that AODV's packet delivery rate increased with traffic load, especially in small networks. AODV's transmission overhead is sharply increased, resulting in a much higher delay than the other three protocols studied.

In a small network with high node speed and high traffic load, OLSR degrades throughput while AODV maintains good performance. DSR, the winner in small networks, maintains a low delay by sacrificing its throughput. Results obtained have shown that both AODV and OLSR are the winners. Both the throughput and packet delay are independent of traffic load with the exception of AODV. AODV may be recommended for a network scenario with a consistent traffic load and node speed of 30 m/s. However, it may not be suited for applications where high delay is not acceptable.

## Scenario 8: Varying Traffic Load in a Medium-Sized Network (N = 50, NS = 30 m/s, PL = 5,000 and 50,000 bytes)

Figure 11.31 compares throughputs of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) and a constant node speed of 30 m/s for a network of N = 50 nodes. The increase in the number of nodes causes a distinguished reaction to packet lengths. OLSR performance dropped from 36,000 bits/s to 30,000 bits/s when traffic load increased from 5,000 to 50,000 bits/s. TORA's reaction was different for both packet lengths. The throughput increases up to a simulation time of 100 s, and then decreases at a 300-s simulation time. TORA mobilizes the situation with a packet length of 50,000 bytes. TORA gains throughput of 40,000 bits/s over OLSR when the packet length is 50,000 bytes. At a packet length of 5,000 bytes, TORA maintains a throughput of 10,000 bits/s. AODV maintains the same reaction toward node mobility; as packet length increases from 5,000 to 50,000 bytes, throughput increases from 5,000 to 9,000 bits/s, respectively. DSR's performance is different in medium-sized networks than in small networks. DSR achieved throughputs of 4,000 and 8,000 bits/s for packet lengths of 5,000 and 50,000 bytes, respectively.

![](img/05f64174de24f24a990b134b347a6569_286_0.png)

FIGURE 11.31 Throughput versus simulation time (N = 50, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

Figure 11.32 compares routing loads of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) with a node speed of 30 m/s for a network of N = 50 nodes. OLSR maintains a consistent network load and varies slightly when traffic load increases. The routing load characteristics of TORA, AODV, and DSR are similar to those of their throughput performance. TORA attains routing loads of 8,000 and 37,000 bits/s for packet lengths of 5,000 and 50,000 bytes, respectively. OLSR has routing loads of 14,000 and 13,900 bits/s. AODV achieved routing loads of 5,000 and 9,000 bits/s, whereas DSR has loads of 2,500 and 6,500 bits/s.

Figure 11.33 compares retransmission rates of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) with a node speed of 30 m/s for a network of N = 50 nodes. TORA has the highest retransmission attempts at a packet length of 5,000 bytes. DSR achieved the second highest at a packet length of 50,000 bytes. AODV has a pattern similar to that of TORA and achieved the lowest retransmission rate.

![](img/05f64174de24f24a990b134b347a6569_287_0.png)

FIGURE 11.32 Routing load versus simulation time (N = 50, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

![](img/05f64174de24f24a990b134b347a6569_287_1.png)

FIGURE 11.33 Retransmission versus simulation time (N = 50, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

![](img/05f64174de24f24a990b134b347a6569_288_0.png)

FIGURE 11.34 Packet delay versus simulation time (N = 50, NS = 30 m/s, PL = 5,000 and 50,000 bytes).

Figure 11.34 compares packet delays of TORA, AODV, OLSR, and DSR in varying traffic loads (5,000 and 50,000 bytes) with a node speed of 30 m/s for N = 50 nodes. The results show that TORA has a lower delay with a packet length of 50,000 bytes than a packet length of 5,000 bytes. DSR with the packet length of 50,000 bytes has a higher traffic delay than it does with a packet length 5,000 bytes. OLSR and AODV maintained a lower delay. AODV has a higher delay with packet length of 50,000 bytes than a packet length of 5,000 bytes.

The number of nodes in a network plays an important role when it comes to the performance of routing protocols. The delay performances of both DSR and AODV increase with traffic load. This is because data packets can use multiple routes to a destination. AODV performs better than DSR in situations with large numbers of nodes. TORA maintains the same sensitivity to packet drop as a result of its characteristics of multiple routes to a destination. It establishes a route quickly, minimizing communication overhead by localizing the algorithmic reaction to topological changes in a high-mobility network environment. TORA has a steep rise in routing loads, which may result in increased packet drops, causing congestion.
