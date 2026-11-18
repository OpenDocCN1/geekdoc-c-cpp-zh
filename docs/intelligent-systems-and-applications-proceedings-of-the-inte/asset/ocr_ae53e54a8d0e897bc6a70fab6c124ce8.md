threads' workload. Second, we reduce all cores' frequencies to consider cores' utilization while the thread does not violate the deadline in the situation. This method can reduce more power consumption.

![](bbox=[0.12, 0.15, 0.9, 0.5])

Fig. 5. Dynamic Scheduling

As shown in Figure 5, before running a multithreaded program, we set the number of cores and threads to execute. Threads use load balance approach and DVFS technique for dynamically scheduling at a run-time. Using these approaches dynamically allocates threads to cores through a pthread scheduler of each core. All threads go into pthread schedulers several times by calling the barrier function during a program execution. In other words, the same thread goes into a schedule many times, but it would be work on different cores at each time.

# 4 Evaluation

# 4.1 Simulation Flow

Figure 6 is the simulation flow, where source code can be compiled into executable code in the beginning. The executable code can be using the simulator to execute. We get information from the simulator, include power information, register data and cache miss rate, etc. Finally, using the cost model determines whether achieving energy savings or not.