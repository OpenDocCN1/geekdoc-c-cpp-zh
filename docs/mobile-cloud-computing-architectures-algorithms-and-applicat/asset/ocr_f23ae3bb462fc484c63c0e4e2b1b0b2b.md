![](bbox=[0.19, 0.11, 0.8, 0.48])

**FIGURE 4.11** Social graph of mobile users.

provide face-to-face interactions among people who know each other. In MoSoNets, there are two types of connections:

+   1. Local connections: These are realized by short-range communications through Wi-Fi or Bluetooth networks.
+   2. Remote connections: These connections are realized by long-range communications through cellular networks such as EDGE, HSPA, etc. In real life, this type of communication occurs between friends only. Here, users have to pay for data transmissions. According to the social relationship of mobile users, a social graph can be drawn, as shown in Figure 4.11. Here, users who are directly connected by an edge are called friend users, and three types of communities are denoted by three different colors: light gray, gray, and black. Users in the same community form a clique. Different communities are connected by different connections.

MoSoNets are a combination of traditional social networks with opportunistic networks. In MoSoNets, both types of communications can be exploited to facilitate information dissemination. Here, information can be forwarded actively by all friend users. Similarly, information can be pulled directly from each other by all mobile users who are in contact.

# 4.8.2 Target-Set Selection

First, it needs to be proved that the information broadcast function is sub-modular. Then only the greedy algorithm can be applied to find out the target set. For any subset S of