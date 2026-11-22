The OpenMP windows give information about the team hierarchy and the relationship between tasks and source code. This will help you to identify what code the thread is executing.

You can access the OpenMP windows either by clicking the corresponding buttons on the toolbar (see Figure 11-18) or by selecting Debug ➤ Intel Parallel Debugger Extension ➤ OpenMP ➤ [window] (see Figure 11-19).

![](bbox=[0.1, 0.22, 0.6, 0.34])

![](bbox=[0.1, 0.37, 0.65, 0.73])

# Using the OpenMP Tasks Window to Investigate Variables Within a Parallel Region

Using the Tachyon solution in Listing 11-3, you can use the OpenMP windows to investigate what happened to the variables created inside of the `#pragma omp parallel` region. However, at first, it doesn't appear obvious how to find out what code (and thread) a particular OpenMP task has used.