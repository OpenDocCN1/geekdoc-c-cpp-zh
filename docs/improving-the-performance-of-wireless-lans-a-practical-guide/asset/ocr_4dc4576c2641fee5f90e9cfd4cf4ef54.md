| Error Model | Description |
|---|---|
| ErrorModel80211 noise1_-104 | Used for 802.11b at 1 Mbps; BPSK Receiver noise floor is -104 dBm |
| ErrorModel80211 noise2_-101 | Used for 802.11b at 2 Mbps; QPSK Receiver noise floor is -101 dBm |
| ErrorModel80211 noise55_-97 | Used for 802.11b at 5.5 Mbps; CCK5.5 Receiver noise floor is -97 dBm |
| ErrorModel80211 noise11_-92 | Used for 802.11b at 11 Mbps; CCK11 Receiver noise floor is -92 dBm |
| ErrorModel80211 shortpreamble_1 | Used for transmitting preamble of 802.11b at 1 Mbps (BPSK) |

# Performance Results

A simulation model was developed using ns-2.31 to study the effect of wireless channel BER on the performance of a typical DCF single-hop ad hoc network (with and without request to send–clear to send [RTS–CTS] mechanisms). The modeling assumptions are essentially the same as described in Chapter 9 (in the “Modeling Assumptions” section). Recall that all stations are stationary and communicate directly using identical half-duplex systems based on DCF. The data rate is set at 11 Mbps. Data packets of lengths 512 and 1,500 bytes are generated at the stations according to the Pareto ON-OFF (Pareto) distribution. The shadowing propagation model (a realistic model for indoor radio propagation environments) is used with σ = 7 dB. All sources and receivers have an omnidirectional antenna height of 1.5 m. Hidden and exposed station problems are not considered. Both Transmission Control Protocol (TCP) and User Datagram Protocol (UDP) streams are used as network traffic content, and the source-destination pairs for each stream are randomly chosen from the set of 10 stations. A total of nine concurrent streams are competing for MAC access.

In the simulation experiments, the offered load varies from 10 to 100% to study the impact of ns-2.31 channel BER on traffic load. All simulation results report the steady-state behavior of the network and were obtained with a relative statistical error ≤1%, at the 99% confidence level. Each simulation run lasted for 10 min of simulated time, where the first minute was the transient period. The observations collected during the transient period are not included in the final simulation results. Four important network performance metrics, network throughput, packet delay, mean deviation of throughput (MDT) fairness, and packet drop ratio, are used