and the new hole grid. Sink checks if there exists mobile nodes which the D_s is smaller than D_current. D_i indicates the distance between the mobile node and the sink. Sink selects the mobile node with maximum VF from VFM if there does not exist the mobile node which D_s is smaller than D_current. Sink checks if there exists mobile nodes which the D_s is smaller than D_current. D_i indicates the distance between the mobile node and the new hole grid. Sink selects the mobile node with maximum VF from VFM if there does not exist the mobile node which D_s is smaller than D_current. Sink selects the mobile with maximum VF and the residual energy is higher than the threshold Trecover from the candidate mobile node which the D_s is smaller than D_current. After that, sink will reallocate the other mobile node to recover the hole grid.

![](bbox=[0.26, 0.265, 0.74, 0.465])

# Fig. 5. Procedures of Network Maintaining Phase

# 3 Simulation and Results

# 3.1 Simulation Environment

In our experiments, a number of sensor nodes are randomly deployed in a square field. The static sensor nodes are randomly deployed and equipped with the same capabilities like energy, computing, transmitting, sensing, and receiving. The mobile sensor nodes have the same functionalities with static sensor nodes except mobility. Performance of the proposed protocol (GVF) was compared with the following other hole recovering mechanisms: Bidding protocol, DSEPA, and on-demand. The aim of the experiments is to measure the system lifetime, coverage ratio, message complexity, energy consumption, and average moving distance. Table 5 lists the environment parameters of the simulation [39-41].

# Table 5. Simulation Parameters

| Parameter | Values | Parameter | Values |
|---|---|---|---|
| Monitor area | 150 m x 150 m | Energy consumption (moving state) | 11.2 J/m |
| Communication radius | 20 m | Energy consumption (idle state) | 0.727 J/s |
| Sensing radius | 6 m | Energy consumption (transmitting) | 0.986 J/s |
| Initial energy of mobile node | 100 J | Energy consumption (receiving) | 0.751 J/s |
| Initial energy of static node | 20 J | Number of static sensors | 100 |