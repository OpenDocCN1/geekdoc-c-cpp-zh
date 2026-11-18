![](bbox=[0.13, 0.08, 0.85, 0.44])

FIGURE 11.18 Packet delay versus simulation time (N = 10, NS = 20 and 30 m/s, PL = 1,000 bytes).

is 30 m/s than when it is 20 m/s. AODV, on the other hand, maintains lower retransmission attempts.

Figure 11.18 compares packet delays of AODV, DSR, OLSR, and TORA for varying node speeds. TORA obtained longer delays at both node speeds than other routing protocols. DSR with a node speed of 30 m/s incurred high delays. AODV and OLSR maintained consistency and achieved lower delays than DSR. When node speed increases, DSR has a high probability of having stale routes and link breakage as a result of cache routes. The aggressive broadcast messages sent for obtaining a valid route in a limited number of nodes may also contribute increased delay.

TORA reacts favorably with increasing node speed; as node speed increases, throughput increases and delay decreases. Traditionally, TORA performs well in high-density networks; it also performs well in small networks with high node mobility. TORA reacts more quickly to changing topology using multipaths, and therefore achieved higher throughput and lower delays.