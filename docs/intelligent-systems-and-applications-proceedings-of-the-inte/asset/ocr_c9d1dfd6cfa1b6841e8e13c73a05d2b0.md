![](bbox=[0.13, 0.07, 0.86, 0.33])

Fig. 4. The illustration of the area covered for the computation of Eq. (2).

# 2.3 Call admission control

In order to maximize the usage of bandwidth in the volatile wireless network environment, a well-designed call admission control [5] is required inevitably because the call admission control can be used to adaptively find if the newly arriving calls and handoffs should be accepted. Besides, call admission control also focuses on finding the balance between high utilization of the precious bandwidth and the satisfaction of the requested bandwidth of the MS. Based on the derived handoff probability and the reserved bandwidth estimated in the preceding subsections, whether there is enough free bandwidth for the new arriving connections or the handoffs can be determined easily. Notably, a state-of-art bandwidth borrowing mechanism [3] is adopted in this work for handoffs because it is more important to prevent the users from being dropped suddenly during the connection. The free bandwidth left in the neighboring femtocell indexed by i can be expressed by,

$R_c() = BW_t - \sum_{\alpha=1}^n BU_{t,o}() + \sum_{\alpha=1}^n (BU_{t,\alpha}() \times P_{out,\alpha}()) - \sum_{l=1}^k (BE_{l,t}())$, (4)

where BW_t stands for the total bandwidth of the ith femtocell, BE_{l,t}() represents the reserved bandwidth of the lth MS in the fth femtocell, BU_{t,o}() denotes the bandwidth currently used by the MS indexed by o, and P_{out,\alpha}() is the probability that the MS moves out of the transmission range of the ith AP during the next time period.

# 3 Simulation Results

A series of simulations were conducted to evaluate the proposed resource management schemes. The proposed resource management schemes (PBRM) are