| Traffic Model | Throughput Best | Throughput Worst | Packet Delay Best | Packet Delay Worst | MDT Fairness Best | MDT Fairness Worst | Packet Drop Ratio Best | Packet Drop Ratio Worst | Traffic Load-Dependent Performance |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CBR | TCP UDP | | | TCP UDP | | TCP UDP | | TCP UDP | Yes |
| Poisson | | TCP UDP | UDP | | TCP UDP | | TCP UDP | | No |
| Pareto Exponential | | | TCP | | | | | | With UDP |

and CBR, respectively. In the case of Poisson arrivals, they appear rather at the extreme, for reasons mentioned in the “Impact of Traffic Arrival Distributions on Network Fairness” section.

The last column of Table 13.5 shows that the network performance (mean throughput, packet delay, MDT fairness, and packet drop ratio) for CBR largely depends on traffic load for both TCP and UDP. In contrast, the network performance for Poisson arrivals is almost independent of traffic load for both TCP and UDP. However, for both the Pareto and exponential the network performance is almost independent for TCP traffic, but is sensitive to UDP traffic.

# SYSTEM IMPLICATIONS

The results presented in the “Simulation Results and Comparative Analysis” section provide some insight into the impact of the choice of traffic distribution model and transport protocols on assessing WLAN performance. Results obtained show that the traffic arrival distribution has a significant effect on the network mean throughput, packet delay, MDT fairness, and packet drop ratio of a typical 802.11b ad hoc network for TCP and UDP.

From a real application point of view a question may arise about the choice of the right traffic distribution model for a particular application. Figure 13.10 illustrates the best model to use for an application to meet a certain quality of service (QoS) requirement (in terms of data rate and packet delays). For instance, if an application requires high bandwidth (data rate), then CBR is the best model to use for TCP and UDP. For another application requiring low mean packet delay for TCP traffic, Pareto is the best model to use for this application.