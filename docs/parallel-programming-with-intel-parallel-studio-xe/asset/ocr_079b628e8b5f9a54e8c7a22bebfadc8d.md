tool runs the program, analyzing what its performance characteristics might be. There is typically less than a 10 percent slowdown compared to normal program execution. However, if many task instances have a small number of executed instructions, the modeling overhead could be higher and the accuracy of the estimates may suffer. For example, if the average time for tasks is less than 0.0001 seconds (displayed in the Selected Site pane), the instrumentation overhead in the Suitability tool may cause the predicted speedups to be too small.

# The Suitability Report

The Suitability Report for NQueens appears in Figure 10-8. It displays the following panes of information. All performance data consists of modeled estimates about how the program might behave if it were parallel.

+   All Sites — Summarizes performance information about parallel sites and the whole program and contains:

+   Maximum Program Gain For All Sites — The speedup of the whole program due to all sites, for the current Target CPU Number.

+   A list of each site with their individual Maximum Site Gain (speedup), contribution to Maximum Total Gain of the program, Average Instance Time, and Total Time.

+   Model parameters — Drop-down lists for changing the Target CPU Number and Threading Model. You can select different values to see how the results behave.

+   Selected Site — Shows details about the currently selected site in the All Sites pane. The information includes:

+   Scalability of Maximum Site Gain graph — A log-log graph of the site's maximum gain versus the number of CPUs. Each vertical bar shows the range of values for that number of cores, and the ball on the bar shows the estimate with the current set of model parameters and parallel choices.

+   Green area — Good speedup (linear, or close to linear scaling)!

+   Yellow area — Some speedup but there may be opportunities for improvement.

+   Red area — No (or negative) speedup; may need significant effort to improve, or perhaps this site should be abandoned.

+   A list of tasks and locks associated with the current site along with performance information such as maximum, average, and minimum times.

+   Changes I will make to this site to improve performance — Lists five parallel choices you make about sites, tasks, and locks. This area of the pane indicates if any of these items impact performance, and if so, Advisor may recommend how to reduce the impact and what speedup might be achieved. You can change a choice by clicking in the corresponding box. (Click the underlined name for additional documentation.)

+   Reduce Site Overhead — The time to create and complete a parallel site.

+   Reduce Task Overhead — The time to start and stop a task.

+   Reduce Lock Overhead — The time to acquire and release a lock.