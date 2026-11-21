If the idle percentage of the remaining Firewall Worker instances during the firewall's busiest period is still less than 50%, head to the later chapters for optimization steps to get that idle percentage up.

# 6-12 Cores Recommendations

Systems in this range by default have 2 SND/IRQ instances, with the remaining cores allocated as Firewall Worker instances. Unless there are 10Gbps interfaces present or numerous 1Gbps interfaces running at high sustained utilization (>90%), the default CoreXL settings will generally be sufficient. However if RX-DRP is over 0.1% on one or more interfaces, it is advised to allocate more cores to SND/IRQ processing. In general it is not a good idea to ever increase RX ring buffers on a system with 6 or more cores; other tuning avenues will provide much better results.

# 16-40 Cores Recommendations

By default systems with 16-20 cores have 2 cores allocated for SND/IRQ with the remainder assigned as Firewall Worker instances. Systems with 24 or more cores have 4 cores allocated for SND/IRQ, with the remainder assigned as Firewall Worker instances. Firewalls at this level pushing any significant amount of network traffic will almost always need more SND/IRQ cores allocated to obtain <0.1% RX-DRP, especially if numerous 10Gbps or faster interfaces are present. In general it is not a good idea to increase RX ring buffers on a system with 16 or more cores; other tuning avenues should provide much better results.

# 40+ Cores: User Space Firewall (USFW)

On firewalls utilizing the Gaia 3.10 kernel, the presence of 40 or more cores is one condition that will cause User Space Firewall (USFW) to be enabled by default.