Step 4:
Go to Step 2 to re-select the cluster heads of level-1 clusters, and start the next round.

For example, suppose a sensor S is located in the hexagon with index (3,2,1), the routing path will be (3,2,1) → (3,2,0) → (3,0,0) → (0,0,0).

# 5 Simulation Results

In this section we evaluated the performance of our proposed HHCM protocol and other three established protocols, namely, LEACH, DEEC, and HEEC, for various heterogeneous WSNs. We considered a wireless sensor network of 600 nodes randomly distributed in a 500m × 500m field. The base station was installed at the center of the monitored region (i.e., coordinate (0, 0)). The total initial energy of all the sensors in the network was 600J. We assumed that the network was composed of 80% of normal sensors and 20% of advanced sensors, and the initial energy of each normal sensor and each advanced sensor was 0.81 and 1.81, respectively. All the parameters used in our simulation are summarized in Table 1.

# Table 1: Simulation parameters

| Parameters | Values |
| :--- | :--- |
| monitored region | 500m × 500m |
| base station location | (0, 0) |
| number of sensors (20% advanced nodes, 80% normal nodes) | 600 |
| normal nodes | |
| initial energy of a normal node | 0.8 1 |
| initial energy of an advanced node | 1.8 1 |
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

$E_{Tx}(k, d)$ and $E_{RX}(k)$ are the power dissipations for transmitter and receiver, respectively. $E_{elec}$ is the energy dissipated per bit to run the transmitter or the receiver