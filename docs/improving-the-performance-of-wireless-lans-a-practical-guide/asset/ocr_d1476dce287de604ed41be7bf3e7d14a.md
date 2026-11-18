![](bbox=[0.11, 0.08, 0.91, 0.35])

FIGURE 11.14 Packet delay versus simulation time (N = 100, NS = 5 m/s, PL = 1,000 bytes).

Figure 11.14 compares the packet delays of AODV, DSR, OLSR, and TORA for N = 100 nodes. We observe that TORA has a higher packet delay than AODV and OLSR. Both AODV and OLSR achieved smaller delays. However, DSR's delay increases and exceeds that of TORA between 400 and 600 s of simulation time. DSR uses a reactive behavior in the sense that packets wait in the buffer before a route is found, and therefore contribute to high delays. OLSR performed well in a large network for N = 100 nodes; however, the results are obvious that OLSR does decrease its performance as time passes. TORA, on the other hand, performs well in a large network and maintains a consistent performance. Unfortunately, it has a higher retransmission rate, which therefore leads to higher delays. OLSR and AODV maintain a good delay performance in a large network. Despite the drawbacks, the results show that OLSR and TORA are capable of running in a large network with more advantages for TORA than for OLSR.

# Impact of Increasing Node Speed

This section presents results obtained from network scenarios 4, 5, and 6. We study the impact of node mobility (20 and 30 ms) on routing protocols in three different network sizes (small, medium, and large).