Where $E_i$ corresponds to the maximum execution time of task $i$ and $T_i$ corresponds to the execution period of task $i$. In other words, $E_i / T_i$ corresponds to the fraction of CPU time required to execute task $i$. Table 2.1 (page 50) shows the value for size $n(2^{1/m} - 1)$ based on the number of tasks. The upper bound for an infinite number of tasks is given by ln(2), or 0.693, which means that to meet all hard real-time deadlines based on RMS, CPU use of all time-critical tasks should be less than 70 percent! Note that you can still have non-time-critical tasks in a system and thus use 100 percent of the CPU's time. Using 100 percent of your CPU's time is not a desirable goal because it does not allow for code changes and added features. As a rule of thumb, you should always design a system to use less than 60 to 70 percent of your CPU.

RMS says that the highest rate task has the highest priority. In some cases, the highest rate task might not be the most important task. Your application dictates how you need to assign priorities. However, RMS is an interesting starting point.

# Figure 2.9 Assigning task priorities based on task execution rate.

![](bbox=[0.24, 0.34, 0.74, 0.58])

# 2.18 Mutual Exclusion

The easiest way for tasks to communicate with each other is through shared data structures. This process is especially easy when all tasks exist in a single address space and can reference elements, such as global variables, pointers, buffers, linked lists, and ring buffers. Although sharing data simplifies the exchange of information, you must ensure that each task has exclusive access to the data to avoid contention and data corruption. The most common methods of obtaining exclusive access to shared resources are

+   - disabling interrupts,
+   - performing test-and-set operations,
+   - disabling scheduling, and
+   - using semaphores.