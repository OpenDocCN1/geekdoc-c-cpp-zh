first node of the sub-chain forward the token to the successor node. Then the node which receives a data packet from the predecessor adds sensing information to the received data packet, and forward resulting packet to the successor node. Finally, the last node of sub-chain receives the data to complete a round of transmission and forward the sensing data of sub-chain to control centre for deciding of an action to response the environment. At this time, the direction of transmission will be inverted. The last node of the subchain will be the first node, it means the sequence of sub-chain is inverted. Each time the direction of transmission is inverted when the sub-chain complete a round of transmission, which is called Ping-Pong Token based delivery mechanism.

Figure 8 compares Token-based mechanisms with Ping-Pong Token mechanism in network lifetime. The results reveal that the Ping-Pong Token improves the network lifetime obliviously in all of cases.

# 6 Conclusion

This paper constructs a virtual load-balanced circular chain to meet the transmission time constrain and reduce the power consumption in IWSN. We propose TSP-based scheme and LP-based scheme to construct load-balanced circular logic chain. In LP-based, we formulate load-balancing problem as a min-max mathematical optimization model where the load-balancing is the objective. Then, the simulated annealing algorithm is developed to solve the optimization problem. The simulation results reveal the LP-based scheme can achieve load-balanced chain construction and get better result in power consumption. In addition, we propose a Ping-Pong Token mechanism which can efficiently balance the power consumption and prolong network lifetime.

# Acknowledgements.

This work is supported by the National Science Council, Taiwan, Republic of China, under grant number NSC100-2218-E-224-012-MY3.

# References.

+   1. Liqun Huo, Neil W. Bergmann, “Novel Industrial Wireless Sensor Networks for Machine Condition Monitoring and Fault Diagnosis,” IEEE TRANSACTIONS ON INSTRUMENTATION AND MEASUREMENT, Vol. 61, No. 10, pp. 2787-2798, October 2012.
+   2. Vehbi C. Gungor, Gerhard P. Hancke, “Industrial Wireless Sensor Networks: Challenges Design Principles and Technical Approaches,” IEEE TRANSACTIONS ON INDUSTRIAL ELECTRONICS, Vol. 56, No. 10, pp. 4258-4265, OCTOBER 2009.
+   3. D.Roehmich, G.C.Johnson, S.Riser, R.Davis, J.Gilson, W.B.Owens, S.L. Garzoli, C.Schmid, M.Ignaszewski, “The Argo Program: Observing the global ocean with profiling floats,” Oceanography, Vol. 22, No. 2, pp. 34-43, 2009.