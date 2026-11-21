the additional thread. Thus, for a desired parallelism of N only, N-1 timer threads need to be used. However, the more efficient code (not shown) is also a little more complex.

Figure 3-4 and Figure 3-5 plot the execution time versus the workload size using the N-1 and the N timer strategy respectively. There is not a significant difference between these except that with the N timer plot one can clearly see the overhead of parallelism as the separation between the in-line and the 1-thread curves. However one would not use either scheme unless one was interested in at least two-way parallelism. Table 3-1 lists some of these crossover points.

The jitter plots are shown in Figure 3-6 and Figure 3-7. There are small, though, insignificant differences.

# Concurrency Using N-1 Timers W/ CountDownLatch

![](bbox=[0.19, 0.27, 0.87, 0.6])

# Figure 3-4. The TimerTask with CountDownLatch and N-1 Threads