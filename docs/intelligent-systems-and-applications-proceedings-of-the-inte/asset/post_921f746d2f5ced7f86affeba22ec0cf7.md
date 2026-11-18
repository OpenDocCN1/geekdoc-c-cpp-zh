
### Step 2:

Repeatedly perform step 1, with k=k-1, until the level-0 Gosper island (i.e., the primitive hexagon) that contains S is found.

### Step 3:

Return the identified primitive hexagon's index with the k-tuple (d_k,d_{k-1},...,d_1).

## 4 The Proposed Protocol

The proposed protocol HHCM is based on the hexagon tessellation and the recursive hexagon structures, i.e., Gosper islands. As stated in last section, under the same radius of the circumscribed circle, hexagon tessellation uses less number of polygons to cover the entire plane than that of triangle tessellation and square tessellation. In the HHCM, we make the following assumptions:

- 1. Each sensor knows its own location. (This can be done by installing GPS for each sensor or applying any renowned localization methods in the literature.)
- 2. The entire monitored area is covered by a level-k Gosper island such that the centers of the boundary Gosper islands fall in the monitor region. (This can be done by controlling the length of the primitive hexagon or deploying extra sensors if necessary.)
- 3. Each sensor knows the boundary of the monitor region and the length of the regular hexagons that tessellates the region.
- 4. Each sensor can use power control to adjust the amount of transmit power and has ability to transmit its data packets to the base station.

The algorithm of HHCM is stated as follows:

### Step 1:

Each sensor finds its belonging level-1 to level-k clusters by the procedure presented in section 3. (i.e., each sensor identifies the index, say (d_k,d_{k-1},...,d_1), of the hexagon where it belongs.)

### Step 2: set up phase

- a. Each sensor broadcasts a hello message in its level-1 cluster. The hello message contains the sensor's ID, cluster number, and residual energy.
- b. Each sensor keeps the hello message that has maximum residual energy. Tie is broken in favor of the one with smaller ID.
- c. Each sensor regards the sensor with the maximum energy in its cluster as the level-1 cluster head.

### Step 3: steady phase

- a. Each sensor sends the sensing data to its level-1 cluster head.
- b. For i=2 to k do ... After collecting data from member sensors, each level-i cluster head sends the aggregated data to the center cluster at the same level. (Suppose the level-i cluster head is in a primitive hexagon with index (d_k,...,d_i,0,...,0), the message will be sent to the cluster head in the hexagon with index (d_k,...,d_{i-1},0,...,0).)

### Step 4:

Go to Step 2 to re-select the cluster heads of level-1 clusters, and start the next round.

For example, suppose a sensor S is located in the hexagon with index (3,2,1), the routing path will be (3,2,1) → (3,2,0) → (3,0,0) → (0,0,0).

## 5 Simulation Results

In this section we evaluated the performance of our proposed HHCM protocol and other three established protocols, namely, LEACH, DEEC, and HEEC, for various heterogeneous WSNs. We considered a wireless sensor network of 600 nodes randomly distributed in a 500m × 500m field. The base station was installed at the center of the monitored region (i.e., coordinate (0, 0)). The total initial energy of all the sensors in the network was 600J. We assumed that the network was composed of 80% of normal sensors and 20% of advanced sensors, and the initial energy of each normal sensor and each advanced sensor was 0.81 and 1.81, respectively. All the parameters used in our simulation are summarized in Table 1.

### Table 1: Simulation parameters

| Parameters | Values |
| :--- | :--- |
| monitored region | 500m × 500m |
| base station location | (0, 0) |
| number of sensors (20% advanced nodes, 80% normal nodes) | 600 |
| normal nodes | |
| initial energy of a normal node | 0.81 |
| initial energy of an advanced node | 1.81 |
| data packet size | 4000 bits |
| information package size | 100 bits |
| $E_{elec}$ (the energy dissipated per bit) | 50 nJ/bit |
| $E_{fs}$ (amplifier energy for distance square) | 10 pJ/bit/m$^2$ |
| $E_{mp}$ (amplifier energy for distance quartic) | 0.0013 pJ/bit/m$^4$ |
| Data aggregation energy consumption | 5 nJ/bit |
| Data compression ratio of aggregation | 60% |
| Frames per epoch in steady stage | 4 |

The hexagon length in the HHCM was 50m for the experiments. The probability to become a cluster head in LEACH is 0.05 as suggested in [1]. We use a simple model for the radio energy dissipation as in [1], where the transmitter dissipates energy to run the radio electronics and the power amplifier, and the receiver dissipates energy to run the radio electronics. Suppose the distance between the sender and the receiver is d, and there are k bits to be transferred. The power dissipation formulas are:

```
$$E_{Tx}(k, d) = \begin{cases} kE_{elec} + k\epsilon_{fs}d^2, & d < d_0 \\ kE_{elec} + k\epsilon_{mp}d^4, & d \ge d_0 \end{cases} \qquad E_{RX}(k) = E_{elec} \times k$$
```

$E_{Tx}(k, d)$ and $E_{RX}(k)$ are the power dissipations for transmitter and receiver, respectively. $E_{elec}$ is the energy dissipated per bit to run the transmitter or the receiver circuit, and \(\epsilon_{fs}d^2\) or \(\epsilon_{mp}d^4\) is the amplifier energy that depends on the transmitter amplifier model. \(d_0\) is set to \(\sqrt{\epsilon_{fs}/\epsilon_{mp}}\) , which is the threshold of power consumption.

![](img/207b1156b3e1975e9436d1783250becc_1667_0.png)

Fig. 3. Simulation results: (a), the number of nodes alive over time (the initial node number is 600). (b), the number of packets received by the base station over time. (c), the total energy remaining in the sensor network over time (the initial total energy is 600J)

Figure 3(a) shows the number of nodes alive over time (by rounds). From the simulation we can see that HHCHM has more alive nodes than other protocols for most of the time. Since LEACH protocol chooses the cluster heads without consider the energy status of the sensors, the normal nodes will use up their energy before the advanced nodes do. Although both DEEC and HEEC consider the energy status while choosing the cluster heads, they suffer from uneven sized of the clusters. For the larger sized clusters, the cluster heads need to send larger aggregated data. Therefore, they may use up energy faster than other sensors. HHCHM uses equal sized cluster and chooses cluster head depending on the residual energy of the sensors. Thus HHCHM can have better performance.

We consider a network as an invalid network if it exists less than 50% of nodes alive. According to the simulation, in average, LEACH becomes invalid after 90 rounds, DEEC becomes invalid after 344 rounds, HEEC becomes invalid after 505 rounds, and HHCHM does not become invalid until 606 rounds. Therefore, HHCHM prolongs the network life 5.7 times in comparison to LEACH.

Figure 3(b) shows the amount of packets received by the base station over time. HHCHM received more packets than other protocols. Figure 3(c) shows the dissipation of energy of the entire sensor network over time. The cluster heads of LEACH and DEEC send the aggregate data directly to the base station. Since most of the distances between cluster heads and base station are greater than the threshold of the power dissipation stated in [1], the energy dissipations of LEACH and DEEC are greater than HHCHM and HEHC.

## 6 Conclusions

In this study, we proposed a static hierarchical clustering protocol for the WSNs. We use regular hexagons to tessellate the monitor region. The recursive hierarchical structures of tessellated hexagons are explored. In our proposed protocol, sensors in a hexagon forms a primary cluster and seven hexagons form a super cluster. The formation of hierarchical clusters is scalable, which can be mapped to the known Gosper islands in fractal computational geometry.

We compared the performance of our proposed protocol HHCHM with three established protocols, namely, LEACH, DEEC, and HEHC. From our experiments, HHCHM outperformed the other three protocols in terms of energy consumption, number of alive nodes, and the number of packets received by the base station.

## References

- 1. Heinzelman, W.R.; Chandrakasan, A.; Balakrishnan, H. Energy-efficient Communication Protocol for Wireless Microsensor Networks, In proceedings of the 33rd Hawaii International Conference on System Sciences, 2000, vol. 2, pp. 1-10.
- 2. Qing, L.; Zhu, Q.X.; Wang, M. W. Design of a distributed energy-efficient clustering algorithm for heterogeneous wireless sensor networks, Computer communications, 2006, 29(12), pp. 2230-2237..
- 3. Mamunya, M.A.; Koi, Y.; Nakaya, N.; Hagiwara, Y.; Chakraborty, G. HEHC: Heterogeneous-Aware Enhanced Hierarchical Clustered Scheme for Wireless Sensor Networks, In proceedings of IEEE Annual Conference, Tokyo, Japan, 2011, pp.1517-1522.
- 4. Du, X.; Xiao, Y. Energy efficient chessboard clustering and routing in heterogeneous sensor networks, International Journal of Wireless and Mobile Computing, 2006, 1(2), pp.121-130.
- 5. AlShawi, I. S.; Yan, L.; Pan, W.; Luo, B. Fuzzy chessboard clustering and artificial bee colony routing method for energy-efficient heterogeneous wireless sensor networks, International Journal of Communication Systems, 2013, online version.
- 6. Ball, W. W. R. Mathematical Recreations and Essays, 13th ed. New York: Dover Publications, 2010, pp.105-107.
- 7. Gardner, M. In which “monster” curves force redefinition of the word “curve”, Scientific American, 1976, 235 (December), pp. 124-133.
- 8. Fisher, R. Hexagonal Coordinate Systems, accessed on 2014/8/27 from webpage http://homepages.inf.ed.ac.uk/rbf/CVonline/LOCAL_COPIES/AV0405/MARTIN/Hex.pdf
