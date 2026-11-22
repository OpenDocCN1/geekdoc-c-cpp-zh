The bottom pane of Figure 3-21 shows how these threads were used during execution. It shows a profile analysis timeline of the threads. You may need to move to the boundaries between upper and lower panes, and move parts of your display around to get the same view, or just use the scroll buttons to view.

The top five timelines show the activity of the main (serial) thread, mainCRTStartup, and the four Cilk Plus worker threads. Notice the main thread does six spurts of work, which correspond to the outer loop of the program being iterated, doing some work, and then entering the parallel regions. Try changing the iteration count of the outer loop to 4 and see what happens.

The next timeline, CPU Usage, shows that usage was very nearly consistently 100 percent. The final timeline, Thread Concurrency, shows a nearly 100 percent thread concurrency usage. Indeed, when the percentage of concurrency usage dropped, it coincided with the main thread doing its work in serial.

+   5. Finally, for now, select the Summary tab along the top of the Amplifier to obtain summary information. Scroll down until you get to the view shown in Figure 3-22. This shows the time spent when 0, 1, 2, 3, and 4 threads were running concurrently. For most of the time four threads were running in concurrent operation, which led to an overall average of concurrency of 3.74 — the speedup achieved by parallelizing the serial program.

![](bbox=[0.211, 0.471, 0.852, 0.69])

FIGURE 3-22: Amplifier information showing thread concurrency for the Cilk Plus program

All this Amplifier information shows that the Cilk Plus program is highly efficient and concurrent. As such, no further tuning is required.

# EXAMPLE 2: WORKING WITH OPENMP

The following sections assume that you are using the Intel C++ compiler. However, note that Microsoft Visual C++ compiler also supports OpenMP, should you want to use it.