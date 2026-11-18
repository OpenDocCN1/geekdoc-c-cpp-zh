
![](img/05f64174de24f24a990b134b347a6569_337_0.png)

FIGURE 13.4 Mean packet delay versus traffic load for TCP (N = 10 stations; packet length: 1,500 bytes; propagation model: shadowing with \(\sigma = 7\) dB).

achieves superior and inferior throughput performance for CBR and Poisson, respectively.

## Impact of Traffic Arrival Distributions on Network Mean Packet Delay

Figure 13.4 plots network mean packet delay against traffic load for exponential, Pareto, Poisson, and CBR arrivals for TCP. The network mean packet delays for exponential, Pareto, and Poisson processes are almost independent of traffic load, as was the throughput; however, the mean packet delay for CBR increases with traffic load. By comparing the mean packet delays of all four traffic models used, one can observe that the network experiences the shortest mean delays under medium to high loads for Pareto and the longest under CBR.

Figure 13.5 compares network mean packet delays against traffic load for exponential, Pareto, Poisson, and CBR arrivals for UDP streams. The mean packet delays for both exponential and Pareto increase with traffic load, especially under medium to high loads. The network experiences longer packet delays for CBR than for exponential, Poisson, and Pareto under all loads. The mean packet delays for Poisson are significantly lower than those for exponential, Pareto, and CBR, especially under medium to high loads. This better packet delay performance is because the network is less congested in the Poisson case.

![](img/05f64174de24f24a990b134b347a6569_338_0.png)

FIGURE 13.5 Mean packet delay versus traffic load for UDP (N = 10 stations; packet length: 1,500 bytes; propagation model: shadowing with \(\sigma = 7\) dB).

The main conclusion is that if UDP is used instead of TCP, the mean packet delay degrades as traffic loads increase, except for Poisson arrivals. This packet delay degradation is due to the fact that a UDP source does not adapt to network traffic congestion, and therefore it wastes transmission bandwidth by sending packets that will not reach the destination stations.

## Impact of Traffic Arrival Distributions on Network Fairness

In Figure 13.6, MDT fairness is plotted against traffic load for exponential, Pareto, Poisson, and CBR arrival distributions for TCP. MDT fairness for exponential, Pareto, and Poisson processes is almost independent of traffic load. By looking at the fairness graphs, one can observe that the network suffers severe unfairness for CBR arrivals, especially under medium to high loads. The network achieves slightly better fairness (lower MDT) for exponential than for Pareto. Of the four traffic models considered, Poisson arrivals result in the best fairness performance under all loads. This is an artifact of Poisson's failure to adequately model the burstiness of data traffic, which consequently generates fewer packets, thus contributing to better mean packet delay and MDT fairness [303].

## TCP Traffic

![](img/05f64174de24f24a990b134b347a6569_339_0.png)

FIGURE 13.6 MDT fairness versus traffic load for TCP ($N = 10$ stations; packet length: 1,500 bytes; propagation model: shadowing with $\sigma = 7$ dB).

Figure 13.7 compares the MDT fairness for exponential, Pareto, Poisson, and CBR traffic arrival distributions for UDP. Clearly, the network suffers severe unfairness (in allocating bandwidth among active stations) for CBR, especially under medium to high loads. This unfairness performance is due to the statistical properties of CBR, in which more packets are generated at the stations, especially under high loads, contributing to worse delay and MDT fairness. However, the network achieves the best (almost 100%) MDT fairness performance for Poisson processes. These results are in accordance with the work of other network researchers [303, 304].

The main conclusions that can be drawn from Figures 13.6 and 13.7 are that when UDP is used instead of TCP, the MDT fairness degrades slightly for all traffic models used except Poisson, and that CBR arrivals fare significantly worse in both circumstances when the loads start to exceed 30%.

## Impact of Traffic Arrival Distributions on Packet Drop Ratios

Figure 13.8 plots network mean packet drop ratio against traffic load for exponential, Pareto, Poisson, and CBR with TCP. Again, the mean packet drop ratios for exponential, Pareto, and Poisson processes are almost independent of traffic load; however, the packet drop ratio for CBR increases sharply at loads of 20% and tapers off starting at 40%. Of the four traffic

![](img/05f64174de24f24a990b134b347a6569_340_0.png)

FIGURE 13.7 MDT fairness versus traffic load for UDP (N = 10 stations; packet length: 1,500 bytes; propagation model: shadowing with σ = 7 dB).

![](img/05f64174de24f24a990b134b347a6569_340_1.png)

FIGURE 13.8 Network mean packet drop ratio versus load for TCP (N = 10 stations; packet length: 1,500 bytes; shadowing model with σ = 7 dB).

## UDP Traffic

![](img/05f64174de24f24a990b134b347a6569_341_0.png)

FIGURE 13.9 Network mean packet drop ratio versus load for UDP (N = 10 stations; packet length: 1,500 bytes; shadowing model with σ = 7 dB).

arrival distributions used, the packet drop ratio is better (in terms of fewer packets being dropped) for Poisson under all loads.

Figure 13.9 compares the mean packet drop ratios for exponential, Pareto, Poisson, and CBR for UDP. Again clearly, the mean packet drop ratio is best for Poisson and worst for CBR. The packet drop ratios for exponential and Pareto steadily increase at loads >50%.

The main conclusion is that if UDP is used instead of TCP, packets are dropped more frequently for all traffic models considered except Poisson. The network achieves superior packet drop ratios for Poisson for TCP and UDP because the network is less congested.

## Summary of Findings

Table 13.5 summarizes the performance of an 802.11b ad hoc network for four traffic models used. The highest and lowest mean throughputs for TCP and UDP streams are obtained for CBR and Poisson, respectively.

The lowest mean packet delays for TCP and UDP are achieved for Pareto and Poisson, respectively; CBR, however, gave the greatest mean packet delays for TCP and UDP streams. The best and worst MDT fairness values and packet drop ratios for TCP and UDP are obtained for Poisson

| Traffic Model | Throughput Best | Throughput Worst | Packet Delay Best | Packet Delay Worst | MDT Fairness Best | MDT Fairness Worst | Packet Drop Ratio Best | Packet Drop Ratio Worst | Traffic Load-Dependent Performance |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CBR | TCP UDP | | | TCP UDP | | TCP UDP | | TCP UDP | Yes |
| Poisson | | TCP UDP | UDP | | TCP UDP | | TCP UDP | | No |
| Pareto Exponential | | | TCP | | | | | | With UDP |

and CBR, respectively. In the case of Poisson arrivals, they appear rather at the extreme, for reasons mentioned in the “Impact of Traffic Arrival Distributions on Network Fairness” section.

The last column of Table 13.5 shows that the network performance (mean throughput, packet delay, MDT fairness, and packet drop ratio) for CBR largely depends on traffic load for both TCP and UDP. In contrast, the network performance for Poisson arrivals is almost independent of traffic load for both TCP and UDP. However, for both the Pareto and exponential the network performance is almost independent for TCP traffic, but is sensitive to UDP traffic.

## SYSTEM IMPLICATIONS

The results presented in the “Simulation Results and Comparative Analysis” section provide some insight into the impact of the choice of traffic distribution model and transport protocols on assessing WLAN performance. Results obtained show that the traffic arrival distribution has a significant effect on the network mean throughput, packet delay, MDT fairness, and packet drop ratio of a typical 802.11b ad hoc network for TCP and UDP.

From a real application point of view a question may arise about the choice of the right traffic distribution model for a particular application. Figure 13.10 illustrates the best model to use for an application to meet a certain quality of service (QoS) requirement (in terms of data rate and packet delays). For instance, if an application requires high bandwidth (data rate), then CBR is the best model to use for TCP and UDP. For another application requiring low mean packet delay for TCP traffic, Pareto is the best model to use for this application.
