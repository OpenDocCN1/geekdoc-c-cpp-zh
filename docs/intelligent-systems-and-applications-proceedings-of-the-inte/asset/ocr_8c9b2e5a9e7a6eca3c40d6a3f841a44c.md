# The LOAD-BALANCED Routing In Industrial Wireless Sensor Network

¹ Ching-Lung Chang, ² Hao-Ting Lee, ³ Chien-Chung Chen,
Institute of Computer Science and Information Engineering,
National Yunlin University of Science and Technology
{¹Chang, ¹M0117023, ¹M0117009}@yuntech.edu.tw

**Abstract.** Wireless sensor network in industrial environment (denoted IWSN) has data delivery time constraint from sensor node to sink node. Due to the dynamic routing and transmission collision, the data delivery time in IWSN is unpredictable. Considering the power consumption, the sensor node closing to the sink node will incur more power consumption for help other data forwarding. In this paper, a proactive routing which constructs the sensor nodes into a logical circular chain topology (i.e, ring topology) to avoiding the data collision problem and to provide bounded transmission delay. We propose two schemes to construct a load-balanced logical circular chain for prolonging the network lifetime. The first one is to convert IWSN circular channel construction problem to the traveling salesman problem (TSP) with genetic algorithm and heuristic algorithm, and the other one is linear programming scheme with simulated anneal algorithm. A Ping-Pong Token mechanism which can prolong the network life time and balance residual power of each node is applied. Simulation results reveal that the linear programming scheme with Ping-Pong Token has the less data delivery time and power consumption.

**Keywords:** wireless sensor network, linear programming, simulated anneal algorithm, load balance

# 1 Introduction

In recent years, wireless sensor networks (denoted WSN) are widely used in environment surveillance, factory surveillance [1][2] and ocean exploration [3]. In general, wireless sensor networks are composed of a large number of inexpensive power-limit sensor nodes and sink nodes. The sensor node periodical sensing the environment status, such as temperature, humidity, light intensity, pressure, or carbon dioxide, and forward the sensing data to the sink node. Then the sink forwards the collected sensing data to the control centre via wire communication interface for further processing. Finally, the control centre analyses the sensing data and decides an action to response the environment.

Due to sensor nodes are battery-powered, how to reduce power consumption of sensor node is an important issue. In addition, in the industrial wireless sensor net-