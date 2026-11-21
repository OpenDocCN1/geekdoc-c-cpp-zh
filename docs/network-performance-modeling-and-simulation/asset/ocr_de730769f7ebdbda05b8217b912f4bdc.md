case we performed a simulation experiment (the reason for taking resort to simulation is that deterministic collect intervals do not fit in the framework of BMAP). Customers arrive according to Poisson processes with rate 1, the mean service time of a customer is 0.5.

Figure 7.6 illustrates the possibility of the BMAP framework to obtain insight in queueing systems with dependence between interarrival and service times, in particular when this dependence is the result of a collection/reservation mechanism. The first observation in Figure 7.6 is that both mean waiting times and busy period lengths are decreasing as the intercollection interval becomes 'more deterministic' - as one would expect. Secondly, and less obviously, the performance measures appear to be almost linear functions of the coefficient of variation of the intercollection interval distribution. Finally, not shown here, we observed that the coefficient of variation of the busy period remains almost constant.

![](bbox=[0.2, 0.44, 0.9, 0.7])

FIGURE 7.6: The effect of the intercollection interval distribution on mean waiting times and mean busy period lengths.

# 7.5. INTEGRATING VARIOUS DEPENDENCE STRUCTURES

In general one considers three types of dependence in queueing systems: between consecutive interarrival times, between consecutive ser-