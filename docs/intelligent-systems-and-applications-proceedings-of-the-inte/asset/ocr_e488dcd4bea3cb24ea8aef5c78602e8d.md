![](bbox=[0.32, 0.08, 0.68, 0.19])

Figure 2. An example of normal node’s location. (a) The normal node is still inside A’s communication range at time slot t+1. (b) The normal node is still inside B’s communication range at time slot t+1.

![](bbox=[0.35, 0.28, 0.65, 0.45])

Figure 3. The moving direction of $a_3$ for $A_4$.

4. Finally, we find a rectangle to cover the points $a_{11}, a_{12}, a_{21}, a_{22}, a_{31}, 	ext{and } a_{32}$. We use the center point of the rectangle to represent the position of the normal node.

In order to compare the same situation in MCL. We use Fig. 5(a) and Fig. 5(b) to illustrate the situation in MCL. If normal node hears anchor node $A$ and $B$ in the current slot, the samples are distributed in the intersection area of the communication ranges of anchor node $A$ and $B$. When the normal node, anchor node $A$ and $B$ move to next time slot, the candidate samples is located inside the gray area in Fig. 5(b). MCL algorithm has to take time to generate the valid samples which are located inside the communication range of heard anchor nodes. Besides, if normal node has no neighboring anchor node, the samples can not be updated. In our method, normal node can still get a estimated moving direction after leaving the communication range of anchor node.

# 4 Simulation

The algorithm is implemented in NS-2 with latest version 2.34 on cygwin platform. We use PC with 4 cores of Intel Quad CPU 2.66 GHz and 2GB memory to execute the program. We the network simulator in order to verify the efficiency