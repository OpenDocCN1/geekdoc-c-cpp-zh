
in the latter model as accurately as we wish. In [4] we were only able to obtain the first moment of the busy period.

- Second approach. Here we let J1 generate batch arrivals, but we also have the bus visit the bus stop when the number of customers at the bus stop reaches M. Hence every time J2 is in state M - 1, the next transition, bus or customer, generates a batch arrival. For this model, for the case M = 3, Figures 7.3 and 7.4 show the transition rate diagram for (J1, J2) and the matrices D0, D1, ..., D3 respectively.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_201_0.png)

FIGURE 7.3: Transition rate diagram for the collector model with finite bus capacity and no blocking of customers.

\( D = \left[ \begin{array}{ c c c } -\lambda & \lambda & 0 \\ \gamma & -(\lambda + \gamma) & \lambda \\ \lambda + \gamma & 0 & -(\lambda + \gamma) \end{array} \right] \, , \, D_0 = \left[ \begin{array}{ c c c } -\lambda & \lambda & 0 \\ 0 & -(\lambda + \gamma) & \lambda \\ 0 & 0 & -(\lambda + \gamma) \end{array} \right] \, , \)

\( D_1 = \left[ \begin{array}{ c c c } 0 & 0 & 0 \\ \gamma & 0 & 0 \\ 0 & 0 & 0 \end{array} \right] \, , \, D_2 = \left[ \begin{array}{ c c c } 0 & 0 & 0 \\ 0 & 0 & 0 \\ \gamma & 0 & 0 \end{array} \right] \, , \, D_3 = \left[ \begin{array}{ c c c } 0 & 0 & 0 \\ 0 & 0 & 0 \\ \lambda & 0 & 0 \end{array} \right] \)

FIGURE 7.4: Generator matrices for the collector model with finite bus capacity and no blocking of customers.

**Remark 7.3.1:** In the first example, the batch size of an arrival is equal to the state of J2 at the moment of an arrival. In the second example, a batch arrival may be caused by the arrival of a bus or by the arrival of the M-th customer at the bus stop. Hence, when a batch arrival occurs while J2 is in state M - 1, the batch size is with probability \(\frac{\lambda}{\lambda + \gamma}\) equal to M - 1, and with probability \(\frac{\gamma}{\lambda + \gamma}\) equal to M. In general, the state of J2 may describe a batch size distribution, rather than just being the number of customers in a batch.

- Variant 2: General arrival processes.

In the original collector model of Borst et al.[4] the arrival process of customers at the bus stop and the arrival process of busses are both Poisson. For more general arrival processes it seems hard to extend the approach of [4] to obtain analytical results. However, when the interarrival times of busses and customers are of semi-Markov type, the BMAP modelling can provide approximations for the case of infinite bus capacity, and exact results for the case of finite bus capacity. Here we remark that most results on the BMAP/G/1 theoretically seem to extend for the case of a countable underlying Markov chain. However, numerical methods available are mainly developed for the case of a finite underlying Markov chain.

As an example of more general arrival processes we present the case in which the interarrival times of busses are Erlang-2 distributed, the customers arrive according to a Poisson process at the bus stop, and customers are rejected once the bus stop is full. Figure 7.5 shows the corresponding transition rate diagram for the case M = 3. The nodes (j1, j2) ∈ {0, 1} × {0, 1, 2, 3} in Figure 7.5 represent the state of (J1, J2), J1 being the state of the bus interarrival process, J2 representing the number of customers at the bus stop.

![](img/ee6f45e0bb55740277c3dd78c38f2d88_202_0.png)

FIGURE 7.5: Transition rate diagram for the collector model with Erlang-2 distributed interarrival times of batches.

- Variant 3: Other types of correlation.

The above mentioned variants of the model with customer collection all consider a positive correlation between the interarrival and service time of a batch customer. More specific, the batch size distribution is stochastically non-decreasing as a function of the interarrival time. In particular, the Markov chain in the first example (cf. Figure 7.1) is related to a birth process. An obvious extension is to construct a negative correlation between interarrival and service times, for example by letting the batch size distribution be stochastically non-increasing as a function of the interarrival time. A second extension is to model customer behaviour at the bus stop; customers may for example leave the bus stop after a while when the bus is ‘late’. This queueing model with impatient customers can be adequately modeled with Markov processes J1 and J2.

- An extended BMAP/G/1 queue.

In the previous examples the service time of a batch consisted of a number of service requests, with the number of requests being dependent on the interarrival time. Boxma & Combe[5] study a dependence structure (cf. (2)) in which the service time of a batch(super) customer consists of two components: a component that is dependent on the interarrival time and a component that is independent of the interarrival time (viz. a set-up time).

We remark that the analysis of the virtual waiting time process of the BMAP/G/1 queue (cf. Lucantoni[15]) can be extended to the case where a batch arrival consists of a batch of service requests plus an additional service time component. The batch size is defined in the standard way by the matrices Di, single service requests have distribution function H(·) with LST h(·). The additional service time component that is added to each batch has a general distribution function, say A(·) with LST α(·). For the single server queue with this work arrival process as input process the expression for the LST of the virtual waiting time can analytically be determined and in fact is quite similar to the expression for the virtual waiting time in the ordinary BMAP/G/1 queue.

With this extended BMAP process it is possible to model the dependence structure of [5] for the case where the dependent component can be associated with a compound Poisson process (viz. a customer collecting procedure). A much larger range of correlation structures between interarrival times and service times in queueing models can thus be modelled. And when the actual dependence structure is not known, but the dependence between interarrival and service times has been measured (correlation coefficient, first and second moments of interarrival and service times, etc.), then the (extended) BMAP might

## 7.4. NUMERICAL RESULTS

In this section we numerically illustrate the possibilities of our model. We show how infinite collector models might adequately be approximated by a BMAP/G/1 queue. We pay attention to the effect of the maximum batch size and we also investigate the influence of the distribution of the intercollecting interval on performance measures of the queueing model. The performance measures considered are the waiting time and the busy period length.

We have restricted ourselves to a few examples, because numerical exploration of BMAP/G/1 procedures is not the main purpose of this chapter. Both for batches as well as for individual customers, Lucantoni[15] presents many results and numerical procedures; see also the appendix below.

*Approximating infinite bus capacity.* While discussing variant 2 we remarked that most numerical methods for the BMAP/G/1 queue are mainly for the case of a finite underlying Markov chain. In Table 7.1 we examine various performance measures as a function of the dimension of this Markov chain for the case of Poisson arrivals of customers and exponentially distributed intercollecting intervals (variant 1). Three service time distributions are considered: exponential, deterministic and hyperexponential H2. For M -> infinity exact results are adopted from Borst et al.[4]. The terms unforced collect and forced collect which are used in Table 7.1 refer respectively to the first and second approach of variant 1. In the example, the arrival rate lambda of customers at the bus stop is 1, the mean service time of a customer is 0.5, and the intercollecting distribution has parameter 1. For the collector model one can distinguish between two types of busy periods: busy periods B that also include busy periods of length 0, i.e. busy periods started by empty busses, and 'real' busy periods B', for which only strictly positive busy periods are taken into account. In the table we concentrate on B'.

We notice that for moderate M the values of the mean waiting times EW and mean busy period length EB' are already reasonably close to these values for M = infinity. The difference for M small is explained by
