Using a higher voltage consumes more energy but takes shorter execution time. So we use the energy-delay product as our paper's cost model. The model considers energy and time factors. The cost model explores our low-power methods, whether reducing energy consumption or not.

# 4.3 Experiment Results

We use the EDP (Energy Delay Product) which considers energy and time to represent our experiments. Running multi-threaded applications that use the load balance and DVFS approaches with dynamic scheduling saves power consumption. As shown in the Figure 8, it uses four or eight threads to execute on four cores with radix and fft benchmarks. The original approach uses original schedulers to run without low power techniques in all applications for comparison. We execute two applications with the original schedulers, each core has reached load balance. We can save about 20% of the EDP with using load balance and DVFS methods for dynamic scheduling.

![](bbox=[0.15, 0.37, 0.85, 0.68])

Fig. 8. Dynamic scheduling with radix and fft

# 5 Conclusion

We present a optimization technique to save dynamic power for our multicore architecture. With our approach, users can set the number of cores before running a multi-threaded application. Threads dynamically assigned to cores with using load balance and DVFS methods to save power consumption at a run-time. From the experimental results, we can see that using the load balance method reduces approxi-