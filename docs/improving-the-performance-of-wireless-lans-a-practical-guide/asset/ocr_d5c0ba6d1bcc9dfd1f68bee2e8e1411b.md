# TCP Traffic

![](bbox=[0.16, 0.09, 0.86, 0.36])

FIGURE 13.6 MDT fairness versus traffic load for TCP ($N = 10$ stations; packet length: 1,500 bytes; propagation model: shadowing with $\sigma = 7$ dB).

Figure 13.7 compares the MDT fairness for exponential, Pareto, Poisson, and CBR traffic arrival distributions for UDP. Clearly, the network suffers severe unfairness (in allocating bandwidth among active stations) for CBR, especially under medium to high loads. This unfairness performance is due to the statistical properties of CBR, in which more packets are generated at the stations, especially under high loads, contributing to worse delay and MTD fairness. However, the network achieves the best (almost 100%) MDT fairness performance for Poisson processes. These results are in accordance with the work of other network researchers [303, 304].

The main conclusions that can be drawn from Figures 13.6 and 13.7 are that when UDP is used instead of TCP, the MDT fairness degrades slightly for all traffic models used except Poisson, and that CBR arrivals fare significantly worse in both circumstances when the loads start to exceed 30%.

# Impact of Traffic Arrival Distributions on Packet Drop Ratios

Figure 13.8 plots network mean packet drop ratio against traffic load for exponential, Pareto, Poisson, and CBR with TCP. Again, the mean packet drop ratios for exponential, Pareto, and Poisson processes are almost independent of traffic load; however, the packet drop ratio for CBR increases sharply at loads of 20% and tapers off starting at 40%. Of the four traffic