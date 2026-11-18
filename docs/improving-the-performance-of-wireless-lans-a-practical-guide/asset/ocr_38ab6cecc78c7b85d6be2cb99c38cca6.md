The network throughputs versus active stations of BUMA and DCF for both an ad hoc and an infrastructure network at 80% offered load are shown in Figure 9.9a and b, respectively. It is found that BUMA has higher throughput than DCF irrespective of network architecture for N = 10 to 100 stations. For example, for an ad hoc network with N = 20 stations, BUMA's throughput is about 45% higher than that of DCF at 80% load (Figure 9.9a).

The main conclusion that can be drawn from Figures 9.8 and 9.9 is that BUMA's throughput (for both individual stations and networkwide) is significantly better than that of DCF, especially under medium to high loads.

# DELAY PERFORMANCE

The network mean packet delays of BUMA and DCF for N = 40 stations in ad hoc and infrastructure networks are shown in Figure 9.10a and b, respectively. It is observed that BUMA's mean packet delay is better (i.e., lower) than DCF's irrespective of network architecture, especially at load greater than 40%. For example, for an ad hoc network with N = 40 stations, BUMA's mean packet delay is about 96% lower than DCF's at 70% load (Figure 9.10a).

The network mean packet delays versus the number of active stations of BUMA and DCF for ad hoc and infrastructure networks are shown in Figure 9.11a and b, respectively. It is observed that BUMA's mean packet delay is lower than DCF's for both ad hoc and infrastructure networks.

The main conclusion that can be drawn from Figures 9.10 and 9.11 is that stations using BUMA have a substantially lower mean packet delay than stations using DCF, especially under medium to high loads.

# MDT FAIRNESS

A new metric for fairness called mean deviation of throughput (MDT) is defined as follows:

```
MDT = \frac{\sum |(T_i - \bar{T})|}{N} (9.15)
```

where T_i is the throughput at station i, \bar{T} is the networkwide mean throughput, and N is the number of active stations.

MDT is defined as the spread or variation of individual stations' throughput from the networkwide mean throughput. For instance, a MAC protocol is said to be 100% fair if MDT is zero (i.e., T_i = \bar{T} \forall i). The value of MDT indicates the level of unfairness of a MAC protocol. Hence,