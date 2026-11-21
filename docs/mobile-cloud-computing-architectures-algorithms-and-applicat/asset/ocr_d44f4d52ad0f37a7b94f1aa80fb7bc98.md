![](bbox=[0.21, 0.11, 0.79, 0.34])

FIGURE 3.8 Architecture of clone cloud.

to take care of service cost, network cost, software cost, cooling cost, power cost, facilities cost, maintenance cost, and real estate cost.

+   2. Utilization cost: Utilization cost is the actual cost of using a resource by a user. It is dynamically elastic.

Spectra [13] and Chroma [13] are two methods that employ cost versus benefit offloading to the cloud. In Spectra, there is a tradeoff between the offloading application and energy consumption, performance, and quality. Spectra continuously monitors resources such as the CPU, battery, network, cache, and so on. For best resource placement, “self-tuning” is used to maintain user demand with available resource, observe execution, and maintain profile history of surrogates for future studies. Chroma also uses a similar “tactics,” and does resource monitoring and history-based prediction for cost estimation. Chroma trades off between attributes such as power consumption and speed using a utility function.

Scavenger's [21] framework, using a component called the scheduler, also decides whether offloading should be done. It considers various factors for cost analysis, such as the relative speed and current utilization of surrogate, network bandwidth and latency to the surrogate, task complexity, and input/output size.

MAUI [17] does the cost-benefit analysis of an application through serialization. It does the analysis based on device's energy consumption, application characteristics, and network characteristics.

Clone cloud [18] uses a “dynamic profiler” to collect data, which are then used to analyze cost and benefit. These data are fed into the “optimization solver” to decide whether offloading should be done or not. Costs are analyzed in terms of execution time, energy consumption, or resource footprint.

A cost model using parametric analysis [22] compares energy usage between cloud and mobile devices. The parameters are the network bandwidth (B), the number of bytes to be transferred (D), the speed of the remote cloud (S) and the mobile device (M), the number of instructions of the computation (C) assuming that both mobile and cloud versions have the same number of instructions, and the energy consumed by the mobile device in computing (Pc), communicating (Pc), and idling (Pi) states. If the cloud is T times faster than the