# Tuning Performance

After correcting errors in the parallel code, the next step is to tune the application with respect to parallelism. Typically, you need to address the following issues:

+   - Parallel overhead
+   - Load balancing
+   - Scalability

In Activity 13-7, you solve the load-balancing problem using Intel Parallel Amplifier XE (refer to Chapter 9 for more details). Using Amplifier to analyze the code shows the newly parallel code apparently performing well. Amplifier reports that all 12 logical CPUs are fully utilized (see Figure 13-16). The color of the scale indicates how good the concurrency is. The color of the scale indicates how good the concurrency is. In this case, the large histogram block in the Ideal section (colored green on your PC) shows excellent CPU usage.

![](bbox=[0.095, 0.39, 0.74, 0.56])

FIGURE 13-16: Apparently all the cores are being used, which hides an underlying problem

On closer examination, you can see that although the CPU usage is high, the number of simultaneously running threads is poor (see Figure 13-17).

![](bbox=[0.095, 0.66, 0.71, 0.85])

FIGURE 13-17: The program is running with very poor concurrency

Looking at the time line, you can see a lot of vertical transition lines (see Figure 13-18). A healthy program should not be dominated by these transitions.