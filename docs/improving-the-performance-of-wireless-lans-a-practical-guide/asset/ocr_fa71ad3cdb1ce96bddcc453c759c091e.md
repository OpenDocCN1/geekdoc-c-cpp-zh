+   - All nodes, including the destination, are mobile and are moving at consistent allocated speeds.
+   - Not all the nodes in a network are moving at a given time.
+   - All the nodes are using the same routing protocol (DSR, AODV, OLSR, or TORA).

# Simulation Environment and Parameter Settings

An OPNET-based model is developed to study the impact of routing protocols on a typical 802.11b MANET performance. The system simulation experiments are set up in an area of 2,000 m². Small, medium, and large networks are constructed with nodes N = 10, 50, and 100, respectively. The node mobility model is random waypoint. The node speeds are 5, 20, and 30 m/s corresponding to movement of people, war machines, and slow car speed, respectively. The File Transfer Protocol (FTP) data traffic is used in the investigation. The packet lengths of data traffic are 1,000, 5,000, and 50,000 bytes, reflecting normal, medium, and high loads. Each simulation run lasted for 900 s, in which the first 0 s was the transient period. The observations collected during the transient period were not included in the final simulation results. Tables 11.2 to 11.6 list the parameter values used in the simulation.

# Modeling the Network

Figure 11.2 shows the network simulation model with N = 100 nodes. The nodes are labeled according to the number of nodes present in the network. For example, N58 represents node number 58 in the network. N10 is a server (destination) configured to support and service FTP traffic. N58, as another

TABLE 11.2 General Parameters Used in Simulation

| Parameter | Value |
| :--- | :--- |
| Simulation area | 2,000 x 2,000 m |
| Node density | 10, 50, 100 nodes |
| Node mobility | 20, 30 (m/s) |
| Mobility model | Random waypoint, 0 pause time |
| Wireless cards/data rate | 802.11b, 11 Mbps |
| Propagation range | 250 m |
| Transmitter power | 0.005 watt |
| Traffic/packet length | FTP/1,000 bytes |
| Simulation duration | 900 s |