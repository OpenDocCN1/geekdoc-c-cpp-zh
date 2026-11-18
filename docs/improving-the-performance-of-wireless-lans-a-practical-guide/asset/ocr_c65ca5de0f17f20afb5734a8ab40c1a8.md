Comment: DSR achieved higher throughput as well as high packet delays. TORA has high routing loads as well as packet delays. This is because each node is required to transmit at least one hello message per beacon period. However, OLSR maintains a high throughput and a low packet delay. Among the three reactive protocols, AODV performs better than TORA and DSR. Of the four routing protocols, both OLSR and AODV perform best in a medium-sized network.

# Scenario 3: Large-Sized Network (N = 100, NS = 5 m/s, PL = 1,000 bytes)

Figure 11.11 compares throughputs of DSR, OLSR, TORA, and AODV for N = 100 nodes. Throughput results show that OLSR performed particularly better than the three reactive protocols studied. However, it starts to decrease after 300 s of simulation time. TORA maintains a steady increase, outperforming other reactive protocols. AODV maintains a consistent throughput, but lower than that of TORA. DSR’s throughput is also lower than that of TORA and slightly increases toward the end of the simulation period. Throughputs of OLSR, TORA, AODV, and DSR are 120,000, 30,000, 25,000, and 20,000 bits/s, respectively. Of the three reactive routing protocols, TORA outperformed AODV and DSR.

Figure 11.12 compares routing loads of OLSR, AODV, DSR, and TORA for N = 100 nodes. DSR has a higher routing load of 22,500 bits/s compared to its throughput of 20,000 bits/s. The routing loads of TORA and AODV became consistent after 500 s of simulation time, while that of DSR

![](bbox=[0.14, 0.64, 0.86, 0.86])

FIGURE 11.11 Throughput versus simulation time (N = 100, NS = 5 m/s, PL = 1,000 bytes).